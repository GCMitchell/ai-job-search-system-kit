# Templates: Sources, Plan, Connections, Events, Registry

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `sources.md` - discovery sources record [private]

Audience: internal. The operative list of where postings are looked for. The config's `discovery_sources` line is the seed; once this record exists it is the single home and the config line is removed (at most a pointer during transition). Criteria stay dataset-owned in the screen; this record owns channels only. New sources are proposed and added on the person's approval, never silently - the list is the coverage claim, so it changes by decision, logged in `log.md`.

```markdown
# Discovery Sources
Data class: private. Updated: [date]
Form: [none-chosen - starter menu offered: date / live]

| Source | Stratum | Status | Added (date, approved by, reason) | Last swept | Yield window |
|---|---|---|---|---|---|
| [employer career pages / association board / alert / aggregator sensor] | [registered employers / public-sector / associations / aggregator sensor / person-worked] | [active / parked: trigger / retired: date] | [date, person, reason] | [date / never] | [window, e.g. last 4 weeks - proposed] |

Yield per stratum (separate labeled counts, never blended):
- [stratum] - window [dates]: surfaced [n], listed [n], ruled Apply [n]
Channels the person works personally are listed as person-worked;
the system does not claim to sweep them.
```

## `plan.md` - the week's plan, trades, and variance [private]

Audience: person-facing summary over internal detail. One section per week, newest first; past weeks are kept, not overwritten, because variance is the learning record. The plan is a proposal until the person agrees it; agreed date recorded. A trade is named when reality displaces planned work: what moved, what it displaced, who ruled. Variance closes the week: planned vs done, in counts the person can follow, with displaced items explicitly re-dated or parked - never silently rolled.

```markdown
# Plan
Data class: private.
Form: [no-plan-yet - first planning pull: date / live]

## Week of [date] - [proposed / agreed: date]
- Outcomes: [the week's named outcomes, people first]
- Blocks: [named blocks with real hours; learning block if running]
- Deadline work: [postings, dates - pointers to job records]
### Trades
- [date] [what displaced what] - ruled by: [person] - displaced item now: [re-dated / parked: trigger]
### Variance (closed [date])
- Planned: [...] - Done: [...] - Displaced: [...] - Carried, re-dated: [...]
- Counts (labeled, window stated): [open Applies n; sendable n; sent n]
```

## `connections.md` - connections inventory [private]

Audience: internal. The **single home** for what is connected, at what scope, and how it is revoked. The config's `accounts_connected` line is a seed/pointer only and is removed once this inventory exists; `agreement.md` carries the rules for what a connection may send, this record carries the facts. Widening any scope is a `widening` entry in `log.md` immediately. Disconnection is recorded with its read-back, not asserted.

```markdown
# Connections Inventory
Data class: private. Updated: [date]
Form: [none connected / live]

| Surface | Account (named, personal only) | Scope granted | Can it send in my name? | Granted (date) | Duration / renewal | Revocation (how, tested date) |
|---|---|---|---|---|---|---|
| [task app / calendar / documents / email] | [named account or calendar/list] | [read-only / write, one list] | [no / yes - agreement rule cited] | [date] | [date] | [steps; tested: date, read-back] |

## Channels (named list)
| Channel | Purpose | Started | Status |
|---|---|---|---|
| [main chat / module or resume build side chat name] | [main: decisions of record, checkpoints, state, verification / side chat: person works directly there on the module or posting] | [date] | [active / archived: date; state.md build-chat index updated] |

## Forwarded material
- [thread/document forwarded in] - received: [date] - used for: [...]
  - retention: [delete after use / keep until: date, ruled by person]
```

## `events.md` - event sources and seen list [private]

Audience: internal. One file, two sections: the standing source list (the coverage claim, changed only by decision) and the seen list (every event reported, with the person's attend/skip/watch ruling). Shapes and proposed defaults are in `library/event-scan-primer.md`; this is the schema home.

```markdown
# Events
Data class: private. Updated: [date]
Form: [not set up - interview answers/deferral recorded / live]
Horizon: [proposed 4 weeks / ruled: date]. Report size: [proposed 5 per report / ruled: date - a proposed starting size the person rules, not a limit on what is recorded in Seen].

## Sources
| Source | Community | Added (date, approved by) | Last read |
|---|---|---|---|
| [calendar/listing page] | [...] | [date, person] | [date] |

## Seen
| Event | When / where | Reported | Ruling | Revisit |
|---|---|---|---|---|
| [name, link] | [date, place] | [date] | [attend / skip / watch] | [watch: date/trigger; skip: material change only] |

## Miss check
- Last miss check: [date] - sources hand-checked: [...] - misses found: [n, cumulative counter]
- Cadence: [proposed every 4 weeks / ruled: date]
```

## `registry.md` - employer registry and sweep run summaries [private]

Audience: internal. Two forms. **Ledger-only (basics):** the checked-not-added ledger starts with the first sweep - creating `registry.md` for the ledger alone is basics-legitimate, form labeled `ledger-only`, no employer rows or run summaries required. **Live (grown, `library/board-machinery.md`):** the registry of employers swept on their own career pages, plus an append-only run summary per sweep so changes are auditable; that form waits until volume earns it, and before that `sources.md` carries discovery. One home either way: the ledger never moves when the grown form arrives.

```markdown
# Employer Registry
Data class: private. Updated: [date]
Form: [ledger-only (basics: checked-not-added ledger only) / live (grown: employer rows + run summaries)]

| Employer | Careers page | Stratum | Added (date, why) | Pattern condition | Last swept | Last yield |
|---|---|---|---|---|---|---|
| [...] | [url] | [...] | [date, reason] | [none / board only for ruled patterns, ruling date] | [date] | [surfaced/listed/Apply, window] |

## Checked-not-added ledger (append-only)
- [date] - [employer, title or requisition where known] - [stated hard failure or reason; never a preference pattern alone]

## Sweep run summaries (append-only)
- [date] - sources swept: [...] - candidate records: [n] - published: [yes/no, why] - provisional Applies re-verified: [ids, outcome]
  - added: [ids] - closed: [ids, closure evidence on record] - merged: [ids]
  - failed reads: [ids, rung, failure] - counts reconciled: [open n, lead n, closed n - labeled separately]
  - candidate copy retained until: [next successful publish, then deleted]
```


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
