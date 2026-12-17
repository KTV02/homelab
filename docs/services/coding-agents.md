# Coding agent host

> The home server doubles as an always-on host for AI coding agents, so work keeps running while my laptop is closed.

| | |
|---|---|
| Type | Off-the-shelf ([T3 Code](https://github.com/pingdotgg/t3code) server), custom deployment, **self-developed** handoff and job queue |
| Runtime | systemd user service for a dedicated account |
| Main technologies | T3 Code, Claude Code and Codex CLIs, Syncthing, rootless Docker, Python, systemd resource control, zram |
| Status | In production |

## Why

I drive coding agents from T3 Code on my laptop. The Pi 5 runs a headless T3 Code server that the laptop links to as a second environment. Before I close the laptop, I can hand a job to the Pi. When a usage limit interrupts work and the laptop is asleep at the reset, the Pi picks the work up by itself. Agents on the Pi clone, commit and push like any other developer machine.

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

- **Dedicated, unprivileged account.** Agents can run in full-access mode, so they get their own Linux user with no sudo, no access to the containers of the homelab and no read access to the other services' data. That account has its own Git SSH key. Agents can act on code repositories, but not on the homelab.
- **Own rootless Docker.** Membership in the `docker` group would be equal to root on the host. The agents have their own Docker daemon instead, which runs with the rights of their account. They can build and test container stacks, but cannot see the production containers.
- **Loopback only, published through the VPN mesh.** The server binds to loopback. The VPN mesh's TLS proxy makes it reachable from my own devices only. The vendor's cloud relay and LAN access are off. The laptop authenticates with a one-time pairing code, and the link can be revoked from either side.
- **Survives reboots and logouts.** The server runs as a systemd user unit with lingering enabled, so it starts at boot without a login session. It restarts automatically and logs to journald.
- **Version-pinned.** The server is installed from the vendor's checksummed release archive at the same version as the laptop app, and updated deliberately.

## Handing work over

```mermaid
flowchart LR
    M["Laptop thread hits<br/>a usage limit"] --> R["Record + transcript"]
    R -->|"Syncthing over VPN"| Q["Job queue on the Pi"]
    Q --> C{"Limit reset and<br/>laptop offline?"}
    C -->|"yes"| P["Pi continues the thread"]
    C -->|"no"| L["Laptop continues"]
```

- **Same files on both machines.** Syncthing keeps the project folders in sync over the VPN mesh, without public discovery or relay servers.
- **Never twice.** Each side claims a job before it starts. The Pi only takes over when several independent signals say that the laptop is offline.
- **One job at a time.** The queue starts one top-level job and survives restarts, so a small server is not flooded.
- **Feedback.** The laptop shows a notification when a job on the Pi has finished, paused or needs an answer.

## Protecting the homelab from the agents

An 8 GB Pi that already runs a media server, document search and a mail archive has little headroom. One agent session is comfortable and two light ones work. Heavy builds are what can hurt the rest of the system.

- **cgroup memory cap.** The agent account's systemd slice has `MemoryHigh`/`MemoryMax` limits. Runaway installs or test suites get throttled and, if necessary, killed inside that slice instead of pushing the whole host into swap.
- **Compressed swap.** zram swap sits ahead of the disk swapfile, so memory spikes are absorbed in compressed RAM first.

