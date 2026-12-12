# CupoTotal: architecture case studies

CupoTotal is my one person automation and AI studio in Mexico. This repository is a sanitized record of what I build there: how each system is designed, which decisions shaped it, what broke along the way, and how each problem was fixed. It holds design and evidence only, never source code, credentials, client data, prices or client names.

**Author:** Alejandro Casillas, sole engineer, QA and product owner
**Links:** [LinkedIn](https://www.linkedin.com/in/casillasalex) | [GitHub](https://github.com/casi-alex) | [cupototal.com](https://cupototal.com)

## Case studies

| # | System | Stack | State (Dec 2026) |
|---|---|---|---|
| 1 | [WhatsApp appointment assistant](#case-1-whatsapp-appointment-assistant) | n8n, PostgreSQL, Google Calendar, WhatsApp | Built and tested. The pilot client left before patient launch; kept as the template for the healthcare niche |
| 2 | [Inbound sales agent](#case-2-inbound-sales-agent-on-whatsapp) | n8n, PostgreSQL, JavaScript, LLM | Live on the company WhatsApp number in admin only mode, tested with the real model |
| 3 | [Custom CRM for a client](#case-3-custom-crm-for-a-small-business) | Django, PostgreSQL, HTMX, Channels | Under construction, demoed to the client, deployment target is a small server owned by the client |

Related public repo: [adr-rag-mcp](https://github.com/casi-alex/adr-rag-mcp), an MCP server with RAG (pgvector, local embeddings) over sanitized versions of these decision records.

---

# Case 1: WhatsApp appointment assistant

## Status

| Item | State |
|---|---|
| Stage | Built and tested end to end with a medical clinic as pilot. The client chose another vendor before the patient launch, so it never served real patients |
| What happened to it | Kept switched off as a reusable template for the healthcare niche. Its entry gate, admin mode and escalation design were reused in case 2 |
| Environment | Local Docker host exposed through a tunnel, with a planned move to a VPS |
| Source code | Private. Design and evidence only, no credentials, client data or workflow exports |

This section describes what was built and tested. Designed but unfinished work is listed in [What is not done yet](#what-is-not-done-yet).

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
| Patient launch | Not happening for the pilot client. Reopening the template requires a new client and a fresh validation pass |
| Automated regression harness | Testing for this case is still largely manual. Case 2 already moved to automated tests |
| VPS migration and off server backups | Planned and costed, not executed |
| Disaster recovery runbook | Written, never rehearsed |
| Instagram, Facebook, Telegram and email channels | Designed, not built |

---

# Case 2: Inbound sales agent on WhatsApp

An agent that answers prospects who write to the company WhatsApp number: explains plans, answers questions, books a demo, and hands the conversation to me when it should.

## Design

| Decision | Why |
|---|---|
| **Classifier before the LLM** | Opt outs, greetings, echoes and abuse are resolved in code. The model only sees messages that need language |
| **Output validator after the LLM** | Every reply is checked in code before it is sent: no invented prices, no promises outside the published scope |
| **One catalog file as the single source of prices** | The public website is the source of truth. Amounts and tax are computed in code from one JSON file, never written by the model |
| **Admin mode and prospect mode on the same number** | A whitelisted number gets an admin agent (summaries, escalations, mark as handled). `/admin` and `/prospecto` switch modes for testing |
| **Opt out is final, ambiguous opt out is a pause** | "Not interested" stores an opt out. "Don't send me audios" pauses the bot and alerts a human, without unsubscribing |
| **Echo pause** | If the conversation loops, the bot goes silent for 12 hours instead of repeating itself |
| **Escalations to a human by WhatsApp** | Outside the 24 hour window a pre approved template is required, so escalation is designed around it |
| **Generated workflow, not hand edited** | The 77 node workflow is generated from a script, so code nodes are tested as plain JavaScript before import |

## Evidence

| Check | Result |
|---|---|
| Unit and SQL tests (rules, nodes, 9 tables, 8 database functions) | 232 passing |
| End to end run in a cloud n8n instance with mocks | 28 of 28 |
| Test battery against the real model, without sending WhatsApp messages | Scripted and repeatable |
| Real conversation over WhatsApp, admin and prospect paths | 6 of 6 steps passed |
| Rollback | Switch and revert scripts, both idempotent. A rerun aborts without touching anything |

Found while building it: unpublishing an n8n workflow from the CLI leaves its webhook rows behind, so the switch script cleans them explicitly.

---

# Case 3: Custom CRM for a small business

A CRM built from scratch for a client with a small team: cases, tasks, inventory, sales, payments and reporting by role. Client name, domain and commercial terms are private.

## Stack and architecture

| Layer | Choice | Notes |
|---|---|---|
| Web | Django 5.2, HTMX | Server rendered, works on a phone |
| Data | PostgreSQL 16 | SQLite in memory for fast local tests, Postgres in CI |
| Real time | Django Channels, Redis | Notices update without reload |
| Auth | django-allauth with Google | Role based plus record level permissions |
| Documents | WeasyPrint | PDF from HTML and CSS |
| Deployment | Docker Compose on a small server owned by the client | Portable: backups, scheduler and health checks included |

## Decisions worth noting

| Decision | Why |
|---|---|
| **Record level permissions instead of role screens** | One screen per entity, filtered by who can see each row. Fewer screens to keep consistent |
| **Visible errors, never silent ones** | A failed step shows the user what failed and writes it to the audit log |
| **Round half up, decided in writing** | Money reconciliation must match the client's spreadsheet to the cent. Covered by property based tests |
| **Daily official exchange rate fetched by the system** | Removes manual typing of the rate, the most common source of reconciliation errors |
| **Dead man switch on backups** | If the backup job stops reporting, someone is alerted. A silent backup is treated as a failed backup |
| **Antivirus on uploads** | Files from outside the company are scanned before they are stored |
| **Runs on the client's hardware** | The client keeps the data on site. The app is built to be moved, not tied to one host |

## Quality

| Practice | Detail |
|---|---|
| CI on every push | Ruff, migration check, Django check and pytest on two Python versions, plus a job against PostgreSQL 16 |
| Test suite | About 1,300 tests, including property based tests for money math |
| End to end | Playwright in a real browser, failing on any console error or Content Security Policy violation |
| Demo data | A fictional seed that can be reset in one command, so demos never touch real data |
| Database specific bugs | Running the suite on Postgres found defects SQLite hid. That job is informative until those fixes are merged |

---

## What these projects demonstrate

- Designing safe write paths for LLM agents: isolation, deterministic cores, identity from the transport layer
- Concurrency control with a relational database and an external calendar
- Failure mode thinking: every tool has a tested error branch, alert and role specific message
- Security work scaled to a real threat model: encryption, least exposure, fail closed access, retention
- Moving from manual testing to CI with property based and end to end tests
- QA discipline applied to my own systems: evidence based validation, a test tracker, postmortems and decision records

## Documentation practice

| Artifact | Count |
|---|---|
| Architecture decision records | 22 |
| Postmortems | 45 |
| Documented tables | 14 |
| Workflows under version control | 30+ |

Decisions are numbered once and never reused. When two records cover the same decision, the conflict is written down before either is treated as current.

## Contact

Alejandro Casillas, Guadalajara, Mexico. Open to remote roles and freelance engagements.
[alexcasillaslab@gmail.com](mailto:alexcasillaslab@gmail.com)
