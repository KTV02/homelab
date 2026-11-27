# Coding agent host

> The home server doubles as an always-on host for AI coding agents, so work keeps running while my laptop is closed.

| | |
|---|---|
| Type | Off-the-shelf ([T3 Code](https://github.com/pingdotgg/t3code) server), custom deployment |
| Runtime | systemd user service for a dedicated account |
| Main technologies | T3 Code, Claude Code and Codex CLIs, Git over SSH, systemd resource control, zram |
| Status | In production |

## Why

I drive coding agents from T3 Code on my laptop. The Pi 5 runs a headless T3 Code server that the laptop links to as a second environment. Before I close the laptop, I hand a job to the Pi. When my usage limit has run out, a scheduled one-time task on the Pi picks the work back up after the limit resets. Agents on the Pi clone, commit and push like any other developer machine.

## Deployment

```mermaid
flowchart LR
    L["Laptop<br/>T3 Code app"] -->|"linked environment,<br/>paired session"| P["TLS proxy<br/>over private VPN mesh"]
    P --> S["T3 Code server<br/>(loopback only)"]
    S --> A["Agent sessions<br/>Claude Code / Codex"]
    A -->|"SSH key"| GH["Git hosting"]
    subgraph Slice["Memory-capped account"]
        S
        A
    end
```

- **Dedicated, unprivileged account.** Agents can run in full-access mode, so they get their own Linux user with no sudo, no container runtime access and no read access to the other services' data. That account has its own Git SSH key. Agents can act on code repositories, but not on the homelab.
- **Loopback only, published through the VPN mesh.** The server binds to loopback. The VPN mesh's TLS proxy makes it reachable from my own devices only. The vendor's cloud relay and LAN access are off. The laptop authenticates with a one-time pairing code, and the link can be revoked from either side.
- **Survives reboots and logouts.** The server runs as a systemd user unit with lingering enabled, so it starts at boot without a login session. It restarts automatically and logs to journald.
- **Version-pinned.** The server is installed from the vendor's checksummed release archive at the same version as the laptop app, and updated deliberately.

## Protecting the homelab from the agents

An 8 GB Pi that already runs a media server, document search and a mail archive has little headroom. One agent session is comfortable and two light ones work. Heavy builds are what can hurt the rest of the system.

- **cgroup memory cap.** The agent account's systemd slice has `MemoryHigh`/`MemoryMax` limits. Runaway installs or test suites get throttled and, if necessary, killed inside that slice instead of pushing the whole host into swap.
- **Compressed swap.** zram swap sits ahead of the disk swapfile, so memory spikes are absorbed in compressed RAM first.

