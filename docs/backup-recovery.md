# Backup and recovery

## Strategy

The setup is modelled on the **3-2-1 rule**: live data, an encrypted online backup on a different disk, and an encrypted offline copy on a separate device that is disconnected between runs. A copy outside my home is [planned](../ROADMAP.md).

What a backup has to contain depends on how a server is rebuilt. Since the [playbook](infrastructure-as-code.md) builds everything that is the same on every installation, the backup only needs what applications write and the credentials.

```mermaid
flowchart LR
    subgraph Live["Live system"]
        App["Applications<br/>databases, settings, documents"]
        Sec["Credentials"]
    end

    subgraph Online["Online backup (separate HDD)"]
        R1[("restic repository<br/>one snapshot per application")]
    end

    subgraph Offline["Offline backup (portable SSD)"]
        R2[("Copy of the snapshots")]
        B["Encrypted secrets bundle"]
    end

    App -->|"every night"| R1
    R1 -->|"quarterly"| R2
    Sec -->|"when one changed"| B
    Offline -. "unplugged after verification" .-> Shelf["Stored disconnected"]
    Offline ==> VM["Rebuild rehearsal<br/>in a throwaway VM"]
```

## What is backed up

| Included | Excluded (and why) |
|---|---|
| Application databases, users and settings | Media library (large, can be obtained again) |
| Documents, cloud files, learning progress | Programs, containers, virtual environments (installed by the playbook) |
| Mail archive: database snapshot, manifest, original messages | Caches, temporary files |
| Credentials, in a separate encrypted bundle | Device identities (a new server enrols as a new device) |

## Online backups

- [restic](https://restic.net/) with client-side encryption and deduplication.
- **One snapshot per application.** A list in Git names the paths, databases and credentials of each application. One application can be restored without touching the others.
- **Consistent databases.** SQLite databases are copied through SQLite's backup interface while the application runs, then checked. Other databases are dumped with their own tools. An application without a safe online copy is stopped for the short time it takes.
- **Never stalls.** A database that stays locked fails its own application with an alert. The others continue.
- **Image versions included.** Each snapshot records which container image wrote the data, so a restore starts the same version.
- **Playback guard:** backup maintenance yields while media is being streamed.
- An older repository with whole-system snapshots still runs in parallel until the new one has proven itself for longer.

## Offline backups

- Encrypted copies on a portable SSD that is connected only for the backup run.
- Refreshed about every three months; a reminder arrives when it is due.
- The refresh accepts only recent snapshots, verifies the result and unmounts the disk.
- Being disconnected, this copy is protected against ransomware, accidental deletion and server compromise.

## Recovery

| Situation | What I need |
|---|---|
| One application is broken | Its latest snapshot |
| System disk is lost | Playbook, online snapshots, secrets bundle |
| The whole server is lost | Playbook, offline SSD, passphrase of the bundle |

- Restores go to a separate directory first and are verified before anything is swapped; running databases are never overwritten with old copies.
- Application-specific rules are respected. For example, a mail archive rollback never loses the record of messages already removed from the provider.
- The mail archive **proves restorability automatically**: a test restore is checksummed and produces a signed proof, which is a precondition before any message is deleted at the provider (see [mail archive](services/mail-archive.md)).
- **The whole restore is rehearsed** with the real backup in an isolated VM. The first complete rehearsal passed in December 2026, and it is planned every quarter. [How the rehearsal works](infrastructure-as-code.md#the-rehearsal)
