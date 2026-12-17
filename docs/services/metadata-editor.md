# Jellyfin Metadata Editor

> Lets trusted users fix film and series metadata in Jellyfin without becoming Jellyfin administrators. Started as a separate web app for my own server, now an open-source Jellyfin plugin.

| | |
|---|---|
| Type | Self-developed, open source: [Jellyfin-Metadata-Editor-Plugin](https://github.com/KTV02/Jellyfin-Metadata-Editor-Plugin) |
| Current edition | Jellyfin server plugin (C#/.NET, shared web front end), public preview, in use on my server |
| First edition | Web app in a single container (Python standard library only, plain HTML/CSS/JavaScript), in use in November 2026, retired in December 2026 |

## From web app to plugin

The first edition ran next to Jellyfin and needed its own container, its own route and an administrator API key. That is a lot to set up and to protect for one function. As a plugin, the editor runs inside Jellyfin: no extra service, no API key and an installation from Jellyfin's plugin catalog. Administrators choose for each user and library who may browse, edit or review. Changes are recorded, and eligible ones can be reverted.

The plugin has replaced the first edition on my server. The old service was removed and its key revoked. Installation, limits and the verification record are in the plugin's repository.

**The rest of this page describes the first edition.** The plugin reuses its front end.

## The problem

Jellyfin's permission model is coarse. In the installed version (12.2), every metadata write requires an administrator: editing an item, refreshing it, changing artwork or applying a provider match. API keys have no scopes either. The only built-in way to let someone correct a wrong episode number or poster would be to make them a server administrator, which would also give them users, plugins, libraries and settings.

## First edition: delegated authorization behind a narrow backend

```mermaid
flowchart LR
  U[Browser on the VPN mesh] -->|TLS proxy, adds VPN identity| P[Editor backend]
  P -->|user's own token: can this user see the item?| J[Jellyfin]
  P -->|service key: only explicitly implemented operations| J
  P --- A[(Allowlist + hash-chained audit log)]
```

- **Two credentials, two purposes.** Users sign in with their normal Jellyfin account. Every read, search and access check runs with that user's own token, so Jellyfin applies its library access, parental ratings and tag restrictions. Writes use one dedicated, revocable service key. That key can never reach the browser and is not stored in the environment, the image or Git.
- **No generic proxy.** The backend exposes a short list of named operations: edit allowlisted fields, refresh, identify (by title or by IMDb ID), artwork and revert. Each maps to a fixed Jellyfin endpoint template. The backend has no route for deleting media, managing users or plugins, changing settings or reaching arbitrary API paths.
- **Explicit allowlist, deny by default.** Access is granted per Jellyfin user with a role: viewer, editor or reviewer. A grant can be limited to certain libraries or bound to specific VPN identities. The allowlist is re-read on every request, so revocation is immediate. Being on the VPN grants nothing by itself.

## Security design

| Threat | Control |
| --- | --- |
| Editing items the user may not see | Every operation first loads the item with the user's token, and the privileged read is scoped to the same user. An inaccessible item returns a plain 404. |
| Mass assignment or overwriting unrelated data | A per-field allowlist with typed validation. The backend starts from the full current item, changes only validated fields, and leaves collections it does not edit (cast, studios) untouched. A no-op round trip was checked to change nothing. Fields that affect access control, such as the parental rating, are not editable. Tags used by parental controls need a reviewer. |
| Lost updates | Optimistic concurrency: each change carries the values it was based on. A per-item lock serializes writes, and the values are compared again after the write. |
| SSRF through artwork or identify | The browser can only pick from results the server itself received from Jellyfin. Image URLs must come from an allowlist of provider hosts. The container has no internet egress at all. |
| Malicious uploads | Strict container-format parsing for JPEG, PNG and still WebP without decoding pixels. Size and dimension limits. EXIF, XMP, IPTC, text chunks and appended data are removed. |
| CSRF, XSS, DNS rebinding | `__Host-` cookie with `SameSite=Strict`, exact Origin check plus a per-session token, a strict Content Security Policy without inline code, DOM rendering via `textContent` only, and Host validation. |
| Brute force | Layered rate limits. The app also reads Jellyfin's failed-login counter and refuses to try when one more failure would lock the account. |
| Request smuggling | A live test showed that rejecting a POST without reading its body left the body on the proxy's keep-alive connection. Such responses now close the connection, and a regression test covers it. |
| Repudiation | Every change records the user, VPN identity, fields and previous and new values. The audit log is hash-chained so edits are detectable, and changes can be reverted, including artwork. Security events are logged too. |
| Bulk impact on playback | Series and season refreshes need a typed confirmation, are size- and rate-limited, and are refused while Jellyfin is transcoding for a viewer. This follows the homelab rule that playback has priority. |

## Least-privilege deployment

- **No TCP port.** The app listens on a Unix socket that only the VPN's TLS proxy and the service user can open. LAN and internet exposure are therefore structurally impossible.
- **Internal container network.** The network has no egress. The only reachable host service is Jellyfin, through an existing narrow firewall rule. Other host services were checked to be unreachable from the container.
- **Hardened container.** Non-root user, read-only root filesystem, all Linux capabilities dropped, `no-new-privileges`, a small `noexec` tmpfs, and PID and CPU limits with a lower CPU priority than Jellyfin. There is no Docker socket and no media mount.
- **Fits the existing operations.** The service is covered by the existing encrypted backup with a consistent SQLite copy, the regression service check, the post-upgrade function check (which runs the full test suite inside the deployed image), the weekly container CVE scan, the status dashboard and the start page. The automatic image updater and the registry update check deliberately treat it as a locally built image.

## Verification

- **Automated tests.** 65 tests run against an in-process Jellyfin double that enforces per-user visibility and mirrors the real update semantics. They cover authentication, revocation, CSRF, mass assignment, SSRF, uploads, review workflow and audit tampering, and include an image-parser fuzz test.
- **Live acceptance.** An isolated fixture created test libraries with synthetic three-second videos and hidden non-admin test users. A 74-check acceptance run over the real VPN TLS path confirmed every change independently by reading it back from Jellyfin. The fixture was removed afterwards. Real media was not modified.
- **Secret leakage.** Captured responses, container logs and stored data were searched for the service key and backup key. There were no matches.
- **Resource use.** At idle the service uses about 30 MB of memory and no measurable CPU. A burst of 400 mixed requests averaged about 5% of one core.

## Lessons learned

- **Check the installed API, not the docs from memory.** The installed server's OpenAPI document showed exactly which endpoints require administrator rights. A live check showed that the single-item endpoint now requires a user context and then applies that user's visibility rules even with an admin key. That behavior became a second access check.
- **Normalize provider results before applying them.** When looking up a film by IMDb ID, one provider returns the match without the IMDb ID. The backend drops matches that name a different IMDb ID and attaches the requested ID to the rest, so the ID survives the apply.
- **Hardening headers have side effects.** `Cross-Origin-Resource-Policy: same-origin` on every response also blocked the start page's cross-port reachability probe, so the tile silently disappeared. Only the probe icon is now `same-site`.
- **Test through the real proxy.** The keep-alive desync and the proxy's host-header handling for Unix-socket backends appeared only when testing end to end through the TLS proxy, not in unit tests.
