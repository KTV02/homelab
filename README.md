# Raspberry Pi Homelab

Documentation of the self-hosted home server infrastructure I design, run and maintain in my spare time.
It covers a **Raspberry Pi 5 main server** at home and a **Raspberry Pi 3B edge node** at a remote forest hut, connected through a private VPN mesh.

> This repository is documentation only. It describes architecture, design decisions and operating practices.
> Application source code lives in separate repositories (for example [Pdf-SearchEngine](https://github.com/KTV02/Pdf-SearchEngine)).
> Hostnames, addresses, ports, credentials and exact security configuration are intentionally left out.

## At a glance

| Area | What I run | Highlights |
|---|---|---|
| Platform | Raspberry Pi 5 (8 GB, ARM64, Debian 13) + Raspberry Pi 3B | systemd services and Docker Compose stacks side by side |
| Remote access | WireGuard-based VPN mesh (Tailscale) | **Zero ports exposed to the internet**, TLS for every web UI |
| Storage | 2× NVMe, 3× HDD, external SSD | Tiered media storage with mergerfs, dedicated HDD for cloud storage |
| Applications | Jellyfin, OpenCloud, PdfSearch, mail archive, forest hut dashboard, Node-RED | Several self-developed applications |
| Automation | Node-RED job coordinator, weekly calendar planner | Schedules heavy jobs around media playback with locks and heartbeats; replans a calendar to a target workload without manual steps |
| IoT | Temperature/humidity sensor, PIR, camera, smart relay | Autonomous frost protection heating at the hut |
| Backup | restic, encrypted | Snapshot per application + offline copy on a disconnected SSD |
| Infrastructure as code | Ansible, GitHub Actions | Server rebuilt from an empty disk; **full restore rehearsed with the real backup** |
| Delivery | GitHub Actions, OpenID Connect | Tested ARM64 images, approved deployments through the VPN mesh |
| Monitoring | Netdata, custom watchdogs, CVE scanning | Alerts pushed to a private chat channel; storage watchdog that repairs and restarts |

## High-level architecture

```mermaid
flowchart TB
    subgraph Clients["Trusted devices"]
        Laptop["Laptop"]
        Phone["Phone / Tablet"]
    end
    TV["TV on the home LAN"]

    Proxy["TLS proxy<br/>over private VPN mesh"]

    subgraph Home["Home site: Raspberry Pi 5"]
        subgraph Apps["Applications (loopback only)"]
            Jelly["Jellyfin<br/>media server"]
            Pdf["PdfSearch<br/>document search (OCR)"]
            Mail["Mail archive<br/>IMAP + webmail"]
            Cloud["OpenCloud<br/>files + mobile apps"]
            Dash["Forest hut dashboard"]
        end
        subgraph DNS["Private DNS"]
            Forwarder["CoreDNS forwarder"]
            PiHole["Pi-hole<br/>DNS filtering"]
        end
        subgraph Ops["Operations"]
            NR["Node-RED<br/>job coordinator"]
            Mon["Netdata + watchdogs"]
        end
        Store[("Tiered storage<br/>NVMe + HDD")]
        Bak[("Encrypted backups<br/>online + offline copy")]
    end

    subgraph Hut["Forest hut: Raspberry Pi 3B"]
        API["Hut API"]
        Dev["Sensors, camera,<br/>heating relay"]
    end

    Chat["Private alert channel"]

    Clients --> Proxy --> Apps
    Clients -->|DNS over private VPN| Forwarder
    Forwarder -->|Loopback DNS| PiHole
    Proxy -->|Admin HTTPS| PiHole
    TV -- "LAN exception" --> Jelly
    Dash -- "polls over VPN" --> API --- Dev
    Apps --- Store -. "configs + app data" .-> Bak
    NR -. "schedules heavy jobs<br/>around playback" .-> Apps
    Mon -. "alerts" .-> Chat
```

Web applications bind to the loopback interface. The VPN mesh provides a TLS endpoint for each of them that is reachable only from authenticated devices in my private network. The one deliberate exception is the media server, which TVs on the home LAN can reach directly. Nothing is published to the public internet. Authorized VPN clients send DNS queries to CoreDNS, which forwards them to Pi-hole on loopback.

## Documentation

| Topic | Page |
|---|---|
| Overall architecture and both sites | [docs/architecture.md](docs/architecture.md) |
| Hardware | [docs/hardware.md](docs/hardware.md) |
| Networking and remote access | [docs/networking.md](docs/networking.md) |
| Storage tiering | [docs/storage.md](docs/storage.md) |
| Services and applications | [docs/services/](docs/services/README.md) |
| Automation and job coordination | [docs/services/job-coordinator.md](docs/services/job-coordinator.md) |
| Backup and recovery | [docs/backup-recovery.md](docs/backup-recovery.md) |
| Infrastructure as code and restore rehearsal | [docs/infrastructure-as-code.md](docs/infrastructure-as-code.md) |
| Application delivery (CI/CD) | [docs/delivery.md](docs/delivery.md) |
| Monitoring and alerting | [docs/monitoring.md](docs/monitoring.md) |
| Security principles | [docs/security.md](docs/security.md) |
| Private DNS filtering | [docs/dns-filtering.md](docs/dns-filtering.md) |
| Roadmap / Changelog | [ROADMAP.md](ROADMAP.md) / [CHANGELOG.md](CHANGELOG.md) |

### Services

| Service | Type | Description |
|---|---|---|
| [Jellyfin](docs/services/jellyfin.md) | Off-the-shelf | Personal media server for my own videos, openly licensed films and DRM-free music and audiobooks |
| [OpenCloud](docs/services/opencloud.md) | Off-the-shelf, custom deployment | Personal cloud storage with web UI and mobile apps, three access gates and a CPU governor that protects media playback |
| [PdfSearch](docs/services/pdfsearch.md) | **Self-developed** | OCR, full-text indexing and search for PDF documents ([source](https://github.com/KTV02/Pdf-SearchEngine)) |
| [Jellyfin Metadata Editor](docs/services/metadata-editor.md) | **Self-developed**, open source | Delegated, audited metadata editing for non-admin Jellyfin users. Now a Jellyfin plugin ([source](https://github.com/KTV02/Jellyfin-Metadata-Editor-Plugin)) |
| [Mail archive](docs/services/mail-archive.md) | **Self-developed** | Tamper-evident long-term archive of my mailboxes, served read-only via IMAP and webmail |
| [Forest hut IoT](docs/services/forest-hut.md) | **Self-developed** | Sensor logging, camera, and autonomous frost protection heating at a remote site |
| [Job coordinator](docs/services/job-coordinator.md) | **Self-developed** (Node-RED) | Central scheduler for heavy background jobs |
| [Calendar planner](docs/services/calendar-planner.md) | **Self-developed** (Python) | Weekly replanning of a calendar to a target workload, with rule validation before every write |
| [Flashcards](docs/services/flashcards.md) | Off-the-shelf + **self-developed** import | Self-hosted Anki sync server for spaced repetition on the phone, fed by an AI-assisted notes-to-cards pipeline |
| [Pi-hole](docs/dns-filtering.md) | Off-the-shelf, custom deployment | Private DNS filtering with account-based access and tested failover |
| [Coding agent host](docs/services/coding-agents.md) | Off-the-shelf + **self-developed** handoff | Always-on T3 Code server for AI coding agents in an unprivileged, memory-capped account with its own rootless Docker |
| [Monitoring](docs/monitoring.md) | Off-the-shelf + custom | Netdata, watchdogs, security bulletin feed, container CVE scans |

## Skills demonstrated

- **Linux system administration**: Debian on ARM, systemd units, timers and resource control (cgroups), journald, users and permissions, sudo scoping
- **Containers**: Docker Compose, rootless Docker, hardened containers (non-root, read-only root FS, dropped capabilities, `no-new-privileges`), internal networks, images pinned by digest
- **Infrastructure as code**: Ansible, idempotent stages, tests on a simulated ARM64 host, rebuild rehearsals in a VM
- **CI/CD**: GitHub Actions, OpenID Connect instead of stored secrets, approval gates, restricted deployment entry points, automatic checks after a deployment
- **Networking**: VPN mesh design, reverse proxying with TLS, identity-aware access control, OpenID Connect, loopback-only binding, host and container firewalling for IPv4 and IPv6
- **Storage**: ext4, union filesystems (mergerfs), capacity planning, SMART monitoring
- **Backup and DR**: encrypted, deduplicated, versioned backups, offline copies, full restore rehearsals
- **Automation**: Node-RED flows, REST APIs, job queues with locks and heartbeats, idempotent scheduled jobs with Git-backed state
- **Software development**: Python (Flask, FastAPI), SQLite, nginx, OCR pipelines, IoT hardware (I²C, GPIO, camera)
- **Application security**: threat modeling, delegated authorization in front of an API without fine-grained permissions, CSRF, XSS and SSRF defenses, tamper-evident audit logging, security regression tests
- **Operations**: monitoring and alerting, vulnerability scanning, controlled update procedures, documentation
