# Changelog

Notable changes to the homelab (infrastructure, services, practices). Newest first.

## 2026-12
- Infrastructure as code: the main server is rebuilt by an Ansible playbook. Manual guides, setup scripts and captured inventories were replaced
- Rebuild rehearsal: the first complete run restored the real backup in an isolated VM, with all 40 steps and 31 data checks passed
- GitHub Actions builds the server from nothing on ARM64 whenever the playbook changes and once a month
- Backup: one encrypted snapshot per application every night, image versions recorded with the data, credentials in a separate bundle
- PdfSearch: releases through a pipeline with short-lived identities, manual approval and checks after the deployment
- Storage watchdog: covers all disks, stops only the affected applications and starts them again after the disk returned
- Metadata editor: published as an open-source Jellyfin plugin; the separate web app was retired
- Coding agent host: own rootless Docker, project sync with the laptop, job queue and takeover after usage limits
- Flashcards: self-hosted Anki sync server (loopback only, reachable over the VPN mesh) and an idempotent import job that turns AI-generated cards from a private repository into decks, keeps learning progress on edits, and writes daily backups

## 2026-11
- Coding agent host: headless T3 Code server in an unprivileged, memory-capped account, reachable only over the VPN mesh. The memory cgroup is now enabled on the kernel command line, and zram swap was added
- Added a self-developed Jellyfin metadata editor: delegated, audited metadata editing for non-admin users, with a narrow backend, a container without egress, and an ingress only via the VPN proxy
- Calendar planner: replaced an AI-agent workflow with a deterministic weekly job (service account with least privilege, rule validation before every write, double-booking guard, Git-backed state, alerts)
- Added OpenCloud as personal cloud storage on a dedicated HDD, replacing the previous file server (identity-aware ingress, OpenID Connect, playback-aware CPU governor)
- Controlled container image updater with dry-run mode
- Storage: fixed free-space accounting of the fast tier and cleaned up unused data

## 2026-10
- Mail archive: gated provider deletion based on signed restore proofs
- Docker-aware firewall filter for IPv4 and IPv6, tested in practice

## Foundation
- Raspberry Pi 5 main server on NVMe, tiered storage with mergerfs
- Jellyfin, PdfSearch, forest hut dashboard and hut node
- Node-RED job coordinator, including a security hardening pass (authenticated admin, per-client tokens, restricted container access)
- restic online and offline backups, Netdata monitoring
