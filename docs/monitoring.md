# Monitoring and alerting

## Components

| Component | Watches |
|---|---|
| [Netdata](https://www.netdata.cloud/) | CPU, memory, temperatures, disk usage and I/O, network, containers |
| Storage watchdog | Free space and lost disks. It [remounts them and restarts the affected applications](storage.md#when-a-disk-drops-out) |
| Service check | More than 200 checks against a recorded baseline: units, containers, mounts, ports, private routes, firewall. Used after changes and in the [rebuild rehearsal](infrastructure-as-code.md) |
| Function check | Application tests against the running versions, for example after updates |
| Boot monitor | System state after a reboot |
| Backup monitor | Backup age, failed backup or maintenance runs, offline backup due date |
| Delivery pipeline | Waiting approvals, finished and failed [deployments](delivery.md) |
| Container vulnerability scan | Weekly CVE scan of running images ([Trivy](https://trivy.dev/)) |
| Image update check | Newer upstream versions of deployed images |
| Security bulletin flow | VPN vendor security bulletins (RSS), deduplicated |
| Calendar planner | Failed or missed weekly runs, rule violations ([calendar-planner.md](services/calendar-planner.md)) |
| Application health endpoints | Mail archive integrity, hut node sensors / camera / heating controller |
| Antivirus | Documents added to PdfSearch are virus-scanned (ClamAV) |
| Service health dashboard | Status of all services, including OpenCloud throttling |

## Alert flow

```mermaid
flowchart LR
    subgraph Sources
        ND["Netdata alarms"]
        WD["Watchdogs"]
        BK["Backup failures<br/>+ offline reminder"]
        SB["Security bulletin feed"]
    end

    Sources --> CH["Private chat channel<br/>on my phone"]
    CH --> Me(("Me"))
    Me --> Act["Investigate via<br/>dashboards / logs"]
```

## Design decisions

- Alerts from different tools end up in the same private chat, so nothing gets lost across dashboards.
- The security bulletin flow deduplicates persistently and queues messages, so its initial baseline does not flood the channel.
- Scan results, dashboards and application health endpoints complement the push alerts for investigation.
- Backup monitoring checks the age of the newest snapshot, not just exit codes, so a run that succeeded without producing data is still noticed.
- Webhook URLs and tokens are kept in environment or credential files, never in exported flows or code.
