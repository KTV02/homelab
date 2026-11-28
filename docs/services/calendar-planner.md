# Calendar planner

> A weekly job that measures the hours actually spent in a planning calendar, carries the difference forward, and replans the next week to a target workload, with no person or AI in the loop.

| | |
|---|---|
| Type | **Self-developed** (Python) |
| Runtime | systemd service and weekly timer on the Pi 5, running as an unprivileged user |
| Integrations | Google Calendar API (service account), private Git repository, private alert channel |
| Status | In production |

## Problem

I keep a weekly work plan as time blocks in a dedicated calendar. Blocks get stretched, shortened, or skipped during the week, and other appointments come up. Every Sunday night someone has to compare planned and actual hours, update the running balance, and fit the next week around new appointments without breaking the planning rules.

An AI agent on my laptop did this at first. It worked, but it was the wrong tool for the job. The laptop had to be awake at midnight, every run cost tokens, and the agent copied calendar data by hand between steps. In one dry run it reported a calendar as empty when it was not, and it would have moved a block that should have stayed fixed. The planning logic was already a deterministic script. The agent was only glue around it, so I replaced the glue with code.

## Flow

```mermaid
flowchart TB
    T["systemd timer<br/>Sunday 23:59"] --> L["Lock + Git pull<br/>(abort on local changes)"]
    L --> G{"Week already<br/>booked?"}
    G -->|yes| Stop["Stop, report"]
    G -->|no| R["Read calendars<br/>(Calendar API v3)"]
    R --> P["Planner dry run"]
    P --> V{"Rule validation +<br/>safety check"}
    V -->|violation| A["Change nothing,<br/>alert"]
    V -->|ok| W["Apply changes to the<br/>planning calendar only"]
    W --> C["Book the week, write report,<br/>commit + push state"]
    C --> N["Summary to alert channel"]
```

## Planning rules

- Blocks may only sit in fixed daily time windows, with a break in the middle of the day and at least 15 minutes between all appointments.
- Appointments in my private calendar are obstacles, including all-day events and events marked as "free". Birthdays, reminders, holidays, and declined invitations do not count as busy.
- The weekly target is a base workload adjusted by the running balance, capped at ±30 % per week. Nightly hours are used only when the target does not fit otherwise and the balance is not in credit.
- Blocks that already hold a commitment from a second calendar, and blocks marked as fixed, are never moved.
- Blocks change length together and move to the next day if needed. Missing hours become buffer blocks, and blocks that no longer fit are removed and reported.

## Safety

- **Least privilege.** The service account has no cloud roles. It sees only the three calendars shared with it, and it can write only to the planning calendar. The code also checks the target calendar before every write call.
- **Validate before writing.** After planning, an independent validator rebuilds the week as it would look after the changes and checks every block against the rules. If anything is off, the run changes nothing and sends an alert.
- **No lost updates.** Before each change the job re-reads the event and aborts if it was edited after the calendar was listed.
- **Idempotent.** The state file records the last booked week, so a repeated or overlapping run never counts a week twice. A lock prevents parallel runs.
- **Missed runs are visible.** If the Pi was off on Sunday night, the catch-up run outside the booking window only does a dry run and posts the command to book the missed week.
- **Secrets stay out of Git.** The service account key, webhook URL, and calendar IDs live in a root-owned configuration directory that only the service user can read.

## State in Git

The plan, the balance, and the weekly reports live in a private Git repository. The Pi and my laptop each have a clone and sync through a small script that pulls before and pushes after every change. It commits only the planner's folder. A conflict in the generated calendar export is resolved by regenerating it from the plan. Any other conflict stops the sync without overwriting either side. This gives me a full history of every weekly adjustment.

## Operations

- Every error sends an alert to the [private alert channel](../monitoring.md) with the failed step, any calendar changes already made, and the exact recovery command. A systemd `OnFailure` hook covers crashes and timeouts without sending duplicates.
- The service runs with `ProtectSystem=strict`, `NoNewPrivileges` and a private `/tmp`. It may write only to its repository clone and its state directory.
- Unit tests cover the busy filter, the validator, and the command-line contract. I tested the calendar write path end to end with a throwaway event.
