# Infrastructure as code

> The main server can be rebuilt from an empty disk with one Ansible playbook and a backup. The whole rebuild is rehearsed in a throwaway virtual machine with the real backup.

| | |
|---|---|
| Scope | Raspberry Pi 5 main server: packages, storage, system settings, services, containers, restore |
| Main technologies | Ansible, restic, GnuPG, GitHub Actions, QEMU, systemd-nspawn, Python |
| Status | First complete rehearsal passed in December 2026, planned every quarter from now on |

The playbook lives in a private repository, because it describes my exact setup. This page explains how it works.

## Problem

The server grew by hand over years. I had backups, but a backup of files does not say how to get from an empty disk to a running system. A written guide helps once and is out of date after the next change. I wanted to know, not assume, that I can replace the server.

## Three sources

```mermaid
flowchart LR
    Git["Git<br/>playbook, configuration,<br/>scripts, Compose files"] --> New
    State["State snapshots<br/>databases and settings<br/>per application"] --> New
    Secrets["Secrets bundle<br/>one encrypted file,<br/>passphrase kept separately"] --> New
    New["Rebuilt server"]
```

| Source | Contents |
|---|---|
| **Git** | Everything that is the same on every installation. No credentials |
| **State** | What applications write: databases, users, settings, documents. One [encrypted snapshot](backup-recovery.md) per application, so a single application can be restored too |
| **Secrets** | Keys, tokens and passwords in one encrypted file, kept apart from the server |

Media files and anything else that can be installed or downloaded again is left out on purpose.

## Playbook

- **Stages.** Check the target, install packages, set up storage, place files, apply system settings, install runtimes, import secrets, restore state. Each stage can run on its own and can be repeated.
- **Start in groups.** Services stay masked until their data is back. Then they are started in groups, in order of their dependencies. Each group first checks that its restored files exist, are not empty and have the right owner and permissions.
- **Refuses the live server.** The playbook only runs against a machine that was confirmed as the replacement. It compares machine and disk identities first, so a typo cannot overwrite production.
- **Same versions.** Package versions are recorded. Container images are restored by digest, so an application never opens its database with an older version than the one that wrote it.
- **One place for changes.** A change to the server goes into the playbook in the same task. Separate setup scripts and captured inventories were removed.

## Testing

| When | Where | What |
|---|---|---|
| Every push | GitHub Actions | Credential scan over the whole history, validation of files and scripts, backup and restore round trip with test data, simulated disk failures |
| Playbook changed, and monthly | GitHub Actions, ARM64 | Build a Debian host from nothing without real data, start the first services, run everything a second time. The second run must change nothing |
| Quarterly (first run December 2026) | Throwaway VM on my laptop | Restore the **real** backup, start every service, check the data, compare with the live server, delete the VM |

The monthly run matters even without changes, because vendors remove old package versions from their repositories.

### The rehearsal

```mermaid
flowchart TB
    B["Build with internet<br/>packages, images, runtimes"] --> C["Cut the network<br/>and prove that it is gone"]
    C --> R["Import secrets,<br/>restore every application"]
    R --> S["Start all services,<br/>restart the VM"]
    S --> V["Check the data and compare<br/>with the live server"]
    V --> I["Back up again, then run the<br/>playbook a second time"]
    I --> D["Write a report,<br/>delete VM and secrets"]
```

- **Isolated.** A copy of production with real credentials must never act as a second production: it could fetch or delete mail, send alerts or write to calendars. The VM loses its network before the first credential is imported, and the script proves that with a test that has to succeed before and fail after.
- **Private VPN replica.** A small control server inside the VM stands in for the VPN provider, so routes, certificates and DNS filtering are tested as well.
- **Data, not just processes.** Every application reports its own numbers, such as documents, mails or users. A number that fell to zero fails the rehearsal.
- **Result in December 2026.** All 40 steps and all 31 data checks passed. The second run changed nothing.

## Limits

- A VM cannot test the Pi's hardware: firmware, boot order, hardware transcoding and the GPIO of the [forest hut](services/forest-hut.md).
- Logins to the VPN and other providers stay manual on purpose.
- The Raspberry Pi 3B at the hut is documented but has no playbook yet.

## What I learned

- **A backup is only half of a rebuild.** Most problems in the rehearsals were not missing data. They were order, ownership, permissions and services that waited for each other.
- **Running it twice finds more than running it once.** The second run showed every step that was not really idempotent.
- **Live systems drift.** A comparison with the repository still found scripts that were newer on the server. That is why changes now go through the playbook.
