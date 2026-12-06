# Flashcards (spaced repetition)

> A self-hosted Anki sync server for learning on the phone, fed by an AI-assisted pipeline that turns my study notes into flashcards and imports them without manual steps.

| | |
|---|---|
| Type | Off-the-shelf (Anki sync server, AnkiDroid) + **self-developed** import pipeline (Python) |
| Runtime | systemd service and an hourly timer on the Pi 5, both as unprivileged accounts |
| Integrations | Private Git repository for the cards, VPN mesh TLS proxy, encrypted backups |
| Status | In production |

## Problem

I take study notes in a notes app, one folder per topic (for example Kubernetes, Linux, Python). Rereading notes is a weak way to remember facts like ports, default values, or the difference between two similar concepts. Spaced repetition works better, but writing and maintaining hundreds of cards by hand does not happen in practice, and public card sync services would hold my learning data.

## Design

```mermaid
flowchart LR
    N["Study notes<br/>(one folder per topic)"] --> A["AI agent on the laptop<br/>writes / updates cards"]
    A --> R[("Private Git repo<br/>cards as YAML")]
    R -->|pull| I["Import job on the Pi<br/>(unprivileged)"]
    I <--> S["Anki sync server<br/>(loopback only)"]
    S <-->|"TLS over VPN mesh"| P["Phone<br/>(AnkiDroid)"]
    I -. "daily .colpkg" .-> B[("Encrypted backups")]
```

- **Cards as code.** Every card is a YAML entry with a stable ID, front, back and a source reference. A scanner detects new, changed and deleted notes and new topic folders. A new folder becomes a new deck automatically.
- **AI where it helps, code where it must be reliable.** An AI agent only writes the card text, following written rules (short answers, only facts worth memorizing, no lab procedures). A validator checks IDs and required fields before anything is committed. The import itself is deterministic code.
- **Idempotent import that keeps progress.** The import job first downloads the server state (reviews from the phone), then creates or updates notes by their stable ID, then uploads. Editing a card keeps its learning history. Removed cards are suspended, not deleted.
- **Scheduling.** Anki's FSRS scheduler shows wrong and half-right cards again soon and spaces out cards that were answered correctly several times. New cards are mixed across topics with a daily cap that fits a 15-minute study slot in my calendar planner.

## Security and operations

- The sync server listens on loopback only. The phone reaches it through the VPN mesh TLS proxy, so nothing is exposed to the internet, and the server's own login still applies.
- The server runs with a transient system user, a strict read-only file system view and a memory cap. It uses about 30 MB of RAM.
- Credentials live in a root-owned file outside the repository. The card repository is private and contains no secrets.
- The import job runs every hour as a fallback and can be triggered right after a push. A lock prevents parallel runs. It writes a daily Anki backup into a path covered by the encrypted backup, so review history survives a rebuild.

## What I learned

- Treating learning content like code (stable IDs, validation, idempotent sync) makes AI-generated content safe to update repeatedly.
- The official Anki sync server is small enough for a Raspberry Pi and avoids a custom app entirely.
