# CupoTotal: architecture case study

An AI appointment assistant for healthcare and beauty businesses, working inside the WhatsApp chat patients already use. This repository is a sanitized architecture case study: how the system is designed, which decisions shaped it, what broke along the way, and how each problem was fixed.

**Author:** Alejandro Casillas, sole engineer, QA and product owner
**Links:** [LinkedIn](https://www.linkedin.com/in/casillasernesto) | [GitHub](https://github.com/casi-alex) | [cupototal.com](https://cupototal.com)

## Status

| Item | State |
|---|---|
| Stage | Pilot with a medical center in Guadalajara. Paid service agreed with the client, patient launch in final validation |
| Environment today | Local Docker host exposed through a tunnel, with a planned move to a VPS |
| Patients served | Not yet. The release switch for the pilot is still off |
| Source code | Private. This repo contains design and evidence only, no credentials, client data or workflow exports |

This document describes what is built and tested. Sections that describe designed but unfinished work say so explicitly (see [What is not done yet](#what-is-not-done-yet)).

## The problem

Small clinics and salons lose appointments to unanswered messages, double bookings and manual rescheduling. The assistant lets a patient book, cancel or reschedule from WhatsApp, and lets the clinic staff manage the agenda from the same chat, without installing anything.

The engineering challenge is not the chat. It is doing calendar writes safely when an LLM sits between a user and a shared calendar: no double bookings, no data leaking between patients or businesses, no silent failures, and no personal data stored in clear text.

## What it does

| For patients | For administrators |
|---|---|
| Book, cancel and reschedule their own appointments | Book, cancel and reschedule on behalf of a patient |
| Ask for availability, get the 3 nearest options when a slot is taken | Block dates (vacations, emergencies) and move affected appointments |
| Receive a 24 hour reminder | List the agenda for a day or range, search by name or phone |
| Ask for a human, with the bot stepping aside | See and close alerts raised by the system |

## Architecture

```mermaid
flowchart LR
    P[Patient on WhatsApp] --> M[Meta WhatsApp via BSP]
    A[Admin on WhatsApp] --> M
    M --> W[Webhook: secret path, verify token, payload validation]
    W --> G[Entry gate: off / admin only / open]
    G --> N[Normalize message and channel]
    N --> R[Dedup, rate limit, fragment buffer]
    R --> S{Sender in admin whitelist?}
    S -->|yes| AA[Admin agent]
    S -->|no| PA[Patient agent]
    AA --> T[Tool sub-workflows]
    PA --> T
    T --> GC[(Google Calendar)]
    T --> DB[(PostgreSQL)]
    T --> E[Error handler and alerts]
    SCH[Scheduler: 24h reminders] --> T
```

### Components

| Layer | Technology | Notes |
|---|---|---|
| Orchestration | n8n, self hosted in Docker | 30+ workflows, exported to Git as JSON |
| Persistence | PostgreSQL | 14 tables: locks, appointments, alerts, audit log, conversation state, rate limits, buffers, config |
| Calendar | Google Calendar API, OAuth 2.0 | One calendar per business, selected from configuration |
| Messaging | WhatsApp Business (Meta) through a BSP, Twilio for the demo channel | Two channels normalized into one message format |
| LLM | Chat model through a router, one agent per role | Admin and patient agents are separate workflows |
| Public site | Static site on Cloudflare Workers | Deployed with Wrangler |

## Key design decisions

Each decision has a written ADR. The ones that shaped the system most:

| Decision | Why |
|---|---|
| **Separate admin and patient agents** with no shared action tools | A prompt injection in a patient chat cannot reach admin capabilities. Isolation is structural, not a prompt rule |
| **Deterministic work stays out of the LLM** | Overlap checks, free slot search, date arithmetic and phone matching run in code nodes. The model only decides intent and writes text |
| **Patient identity comes from the webhook, never from the model** | A patient can only see or change appointments linked to the phone that is writing. The phone is not a tool parameter the model can fill in |
| **Fixed 30 minute grid** | With a fixed grid, an exact key lock is enough to prevent overlaps, so no range types or schema migration were needed |
| **One independent Meta portfolio and one workflow per business** | Limits blast radius and legal exposure between clients |
| **Personal phone numbers are never connected** | The coexistence webhook mirrors the whole number, with no per conversation filtering |
| **Generic message to patients on technical errors, detailed error to admins, alert to the team always** | The patient never sees internals, the team never loses an incident |
| **Canonical phone format in storage, conversion at send time** | Two channels use different prefixes for the same Mexican number. One stored format removes a whole class of mismatches |
| **Field level encryption in the application layer** | Covers a leaked database dump, a leaked backup and a stolen laptop |
| **Three state release switch per business** | `off`, `admin only`, `open`. A workflow stays published and "going live" is a one row update |

## Concurrency and data integrity

Two people, or one person and the bot, can try to book the same slot at the same moment. The design combines a check against the calendar with an atomic lock row.

```mermaid
sequenceDiagram
    participant U as User
    participant WF as Booking tool
    participant DB as PostgreSQL
    participant GC as Google Calendar
    U->>WF: book 10:30
    WF->>WF: validate 30 minute grid and normalize phone
    WF->>GC: read events in range
    WF->>WF: overlap check in code
    WF->>DB: insert lock (calendar, start), do nothing on conflict
    alt lock not obtained
        WF-->>U: slot taken, 3 nearest options
    else lock obtained
        WF->>GC: create event
        alt event creation fails
            WF->>DB: delete lock (rollback)
            WF-->>U: error message by role, alert to team
        else created
            WF->>DB: save appointment with encrypted fields
            WF-->>U: confirmation
        end
    end
```

Simplified lock statement used to illustrate the pattern (not the production code):

```sql
INSERT INTO slot_locks (calendar_id, start_time)
VALUES ($1, $2)
ON CONFLICT DO NOTHING
RETURNING calendar_id;   -- no row returned means someone else holds the slot
```

Locks are released on cancel and on reschedule, and rolled back if the calendar write fails. Orphaned locks were the most frequent defect class, so they are covered by explicit tests (see the table below).

## Security and privacy

| Control | Detail |
|---|---|
| Webhook authentication | Twilio signature check (HMAC with constant time compare). For the Meta channel through a BSP the signature is not verifiable by the receiver, so the controls are a secret path, a verify token and strict payload validation |
| Public exposure | The tunnel policy denies everything except the webhook path. The n8n editor is not reachable from the internet |
| Admin access | Whitelist lookup that fails closed. Fail closed behavior was tested by forcing a real database error, not only by reading the logic |
| Abuse limits | 10 messages per minute per phone, message dedup, fragment buffer |
| Encryption | AES-256-GCM applied in the application layer, plus an HMAC blind index so a phone can still be searched without storing it in clear text. Applied across 24 workflows, plaintext columns removed |
| Auditing | Every admin action tool writes to an audit log, wired in series after a race condition was found in the parallel version |
| Retention | Execution history is purged automatically after 72 hours, because n8n stores full inputs and outputs |
| Secrets | Kept in a password manager, never in the repo or in prompts. Export files are sanitized before versioning |

## Defects found and fixed

The project keeps a postmortem for each non trivial failure (43 so far). A selection:

| Defect | Root cause | Fix |
|---|---|---|
| Orphaned slot locks blocking free slots | Cancel and reschedule never released the lock. A node named as a read was configured as a delete, so the stored start time was undefined | Corrected the HTTP method, added lock release on reschedule, validated with SQL evidence |
| Data from one execution appearing in another | n8n `Merge` plus `pairedItem` can resolve references to a different concurrent execution, silently (upstream issues #14568, #35559, #15981) | Removed the merges and moved context to per execution isolated storage |
| Whole tool response cut off | A deduplication branch ended in a node with no output, so all five action tools returned nothing when two similar alerts fell in the same window | Added a terminal node. Dedup key also collided between different patients with an unresolved phone, fixed to key on exact context |
| Booking succeeded but the user saw an error | Two branches of an origin check were left unconnected after adding audit logging, and a success path did not return the expected flag | Wired the missing branches, added the flag, retested both roles |
| Phantom item reaching the lock step during a calendar outage | A native node emitted an item on both outputs, so the overlap check was bypassed | Merge in append mode, filter for the real error, then branch |
| Agent left without a prompt on long messages | Per execution storage rejects values over 255 characters | Read long text from its source node instead of the store |
| Audit rows written with wrong data | Audit nodes wired in parallel raced with the tool output | Rewired in series with a final node that repackages the real result |
| A test suite green while the screen was wrong | A route linked in navigation pointed to the wrong view | Tests now assert template content, not only a 200 status |

## How it is tested

| Practice | Detail |
|---|---|
| Evidence over appearance | A fix is accepted when the database or calendar state proves it, not when the canvas looks green |
| Case tracker | A master test case document grouped by module, with IDs and evidence references |
| Unit tests | 32 tests for the entry gate logic (switch states, method handling, payload validation) |
| Forced failures | Calendar and database errors are provoked on purpose to check each failure path, role message and alert |
| Role coverage | Every action tool is exercised as admin and as patient, because behavior differs by origin |
| Cleanup discipline | Test appointments, locks and chat memory are removed after each session, with a checklist |
| Postmortems | Each defect is written up with root cause, fix and evidence, so a repeated class of bug is recognized faster |

## What is not done yet

| Item | State |
|---|---|
| Patient launch | Pending final validation and the on site setup session with the client |
| Formal validation of encrypted reads | Evidence exists for most cases, the closing record is pending and it blocks opening to patients |
| Automated regression harness | Deferred on purpose until the Git workflow is routine. Testing is still largely manual |
| Alert design for outages and out of scope messages | Decided and documented, not yet implemented |
| VPS migration and off server backups | Planned and costed, not executed |
| Disaster recovery runbook | Written, never rehearsed |
| Instagram, Facebook, Telegram and email channels | Designed, not built |

## What this project demonstrates

- Designing safe write paths for LLM agents: isolation, deterministic cores, identity from the transport layer
- Concurrency control with a relational database and an external calendar
- Failure mode thinking: every tool has a tested error branch, alert and role specific message
- Security work scaled to a real threat model: encryption, least exposure, fail closed access, retention
- QA discipline applied to my own system: evidence based validation, a test tracker, postmortems and decision records

## Documentation practice

| Artifact | Count |
|---|---|
| Architecture decision records | 18 |
| Postmortems | 43 |
| Documented tables | 14 |
| Workflows under version control | 30+ |

Decisions are numbered once and never reused. When two records cover the same decision, the conflict is written down before either is treated as current.

## Contact

Alejandro Casillas, Guadalajara, Mexico. Open to remote roles and freelance engagements.
[alexcasillaslab@gmail.com](mailto:alexcasillaslab@gmail.com)
