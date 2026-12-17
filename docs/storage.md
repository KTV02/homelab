# Storage

## Layout

| Tier | Media | Purpose |
|---|---|---|
| System | NVMe SSD | OS, application code, databases, mail archive data |
| Fast tier | NVMe SSD | Recently added media, working and temporary data |
| Capacity tier | 8 TB HDD (+ spare HDD) | Long-term media library, online backup repository |
| Cloud storage | 2 TB HDD | Dedicated disk for [OpenCloud](services/opencloud.md) files, uploads and buffers; also holds the [application snapshots](backup-recovery.md) |
| Offline | Portable SSD | Encrypted offline backup copy, disconnected between runs |

The internal disks use ext4. The Pi boots from NVMe; the SD card is not part of the running system.

## Tiering with mergerfs

The media library is presented to applications as **one** directory tree, although the files are spread over several physical disks. This is done with [mergerfs](https://github.com/trapexit/mergerfs), a union filesystem.

```mermaid
flowchart TB
    App["Applications<br/>(e.g. Jellyfin)"] --> Lib["Unified library view"]

    subgraph Union["mergerfs union"]
        Lib --> FastPool["Fast pool"]
        Lib --> SlowPool["Slow pool"]
    end

    FastPool --> NVMe[("NVMe SSD<br/>read/write")]
    FastPool --> Legacy[("Legacy branch<br/>existing files only")]
    SlowPool --> HDD[("8 TB HDD")]

    Mover["Scheduled mover job<br/>(via job coordinator)"] -. "moves aged files" .-> HDD
    NVMe -. "source" .-> Mover
```

**Placement rules**

- New files are created on the fast NVMe branch as long as it has more than a configured minimum of free space; otherwise they fall through to the HDD.
- A legacy branch is marked "no create": existing files stay visible, but nothing new is written there, and its free space is not counted as usable capacity.
- A mover job relocates older files from NVMe to HDD. It runs through the [job coordinator](services/job-coordinator.md) so that it never competes with media playback for disk I/O.

## Design considerations

- **Union views are not additional capacity.** Several pools can be views on the same disks, so capacity planning is based on the physical disks.
- **mergerfs is not RAID.** It provides no redundancy. Important data is protected by [backups](backup-recovery.md); the media library is treated as non-critical.
- Disk health is checked with SMART, including periodic long self-tests that are scheduled by the job coordinator.
- A storage watchdog alerts on low free space before applications start failing.

## When a disk drops out

USB disks can lose their connection for a moment. Without a guard, applications would keep writing into the empty mount point on the system disk. A self-written watchdog runs every two minutes and whenever a disk appears or disappears:

1. It stops only the applications that use the affected disk. It reads this from their mounts, so a new container needs no extra entry.
2. When the disk is back, it checks the filesystem, mounts it, does a write test and restores the mergerfs pools built on it.
3. It starts the applications that were running before and reports the result.

One alert is sent per incident, not one per check. The script is tested against simulated disks, services and containers on every push.
