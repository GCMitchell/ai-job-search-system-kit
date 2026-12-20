# Templates: `checks.md`, `log.md`, Assembly Log

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `checks.md` - proof-check demonstrations and run log [private by default; share only a swept, redacted copy]

Audience: internal. Choosing a schedule here or in cadence elicitation creates nothing: a scheduled job, task-list entry, or account connection is a standing commitment and needs the person's explicit go for that creation, recorded before it is made. Schedule choices live in the config's cadence section - one field per schedule-table item, except the proof-check self-check, whose field is `checks.self_check` - each a chosen cadence, manual with named days, or deferred with a revisit trigger - until each line graduates into its scheduled job or task-list home, at which point the config line is removed and this file's schedule pointer is updated to the new home. That pointer is the only schedule information here; do not copy the schedule itself. `checks.md` records only the five canonical check **names**, their demonstrations, run results, failures, thresholds as ruled or proposed, and each scheduled actor's heartbeat / last-run evidence. Check definitions live in `shared/proof-checks.md` and are never copied here - a copied definition drifts from the operative one. **Heartbeat and last-run live here and nowhere else**: any `last_run` line in the config is scaffolding to be removed once `checks.md` exists, at most a pointer during transition, then removed like every graduated line. A shared copy is swept and redacted first (Check 5): check names, dates, pass/fail, and counts may travel; names, employers, deadlines, and figures do not.

```markdown
# Proof Checks - Demonstrations and Run Log
Data class: private by default. Run-log evidence stays minimal - no people or employer names. Set up: [date]
Definitions: shared/proof-checks.md (pointer only, never copied here).
Schedule choices: [config cadence section / graduated home, with date] (pointer only).
Thresholds: deadline window [10 days - proposed / ruled: date];
assembly window [7 days - proposed / ruled: date];
awaiting resurface [7 days - proposed / ruled: date].

## The five starter checks (canonical names only)
- decision-or-reason - demonstrated failing: [date, result / not yet]
- aging-past-deadline - demonstrated failing: [date, result / not yet]
- claim-traces-to-fact-file - demonstrated failing: [date, result / not yet]
- no-invented-numbers - demonstrated failing: [date, result / not yet]
- swept-before-sharing - demonstrated failing: [date, result / not yet]

## Run log
- [date] - [which checks / self-check / hand run] - [pass, or failure in plain terms] - [evidence: counts and record ids only]
- Silence with no log entry means broken, not healthy. "Show last check" reads from here.

## Heartbeat / last run (the single home)
| Scheduled actor | Schedule pointer | Last run (date, result) | Heartbeat evidence | Off switch | Renewal date |
|---|---|---|---|---|---|
| [self-check] | [config cadence / job home] | [date - pass/fail] | [actor-written timestamp] | [how the person turns it off] | [date to re-confirm] |
- Reduced-time and restart forms live with the schedule choices.
- A missing or stale heartbeat fails the health check regardless of
  downstream data. Config carries no last_run copy.
```

## `log.md` - decisions and corrections [private]

Audience: internal. Append-only: entries are never edited or deleted; a wrong entry is corrected by a later `correction` entry pointing at it. Every entry carries a date and exactly one type from the canonical list:

| Type | Records |
|---|---|
| `decision` | A ruling by the person (fit calls live on the job record; this is for rulings about the system, thresholds, grants, sends) |
| `correction` | What was wrong, what it is now, every record touched |
| `override` | A check failure the person overrode: check, exact scope, reason in their words, expiry/revisit date |
| `graduation` | A config line or agreement moving to its standing home: what, from where, to where, read-back evidence |
| `retirement` | A clause, check, source, or rule retired, with the pointer left where it lived |
| `widening` | Access widened: connection scope, sharing, may-do grant - what, to whom/what, date, revocation path |
| `panel` | A Panel run summary pointer (seats, verdict, blocks) - detail in `eval-panel-log.md` |
| `repair` | An enumerated mechanical repair under granted repair authority: what, authority cited, read-back |

```markdown
# Log
Data class: private.
- [YYYY-MM-DD] decision: [...] - source: [person, in chat] - records touched: [...]
- [YYYY-MM-DD] correction: [what was wrong] -> [what it is now]; records touched: [...]
- [YYYY-MM-DD] override: [check] - scope: [one record/document/send] - reason: [person's words] - expires/revisit: [date]
(No entries yet - [date created], when the log is new.)
```

## Assembly log [private, inside the fact file]

Audience: internal. One entry per application assembly, appended immediately (`modules/application/prompt.md`), in Part 6 of the grown fact file (same section name in the seed). Outcome is exactly one of: `in-progress`, `sendable` (send decision recorded, not yet sent), `sendable-sent` (with sent date), `sendable-deferred` (with trigger), `provisional-defer` (provisional Apply stopped at a recorded defer pending re-verification, trigger on the job record; never sendable), or `re-decided` (decision changed to dont-apply or not-yet, reason on the job record). These match the application forms in `shared/templates/state.md` (`started` while in-progress; `sendable` / `sendable-deferred` / `provisional-defer` / `re-decided` / `no-Apply` / `deferred` at exit). An assembly that stalls stays `in-progress` with its last-touched date visible; it is never quietly dropped from the log.

```markdown
## Assembly log
- [date started] - [employer, title, requisition] - reader call: [who screens first and what they need]
  Evidence led with: [entry names] - frozen version: [label] - outcome: [in-progress / sendable: date / sendable-sent: date / sendable-deferred: trigger / provisional-defer: trigger / re-decided: new decision, date]
  Taught the packager: [preference, deletion, or dataset gap written back, and where]
```


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
