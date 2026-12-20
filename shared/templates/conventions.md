# Template Conventions: Audience, Empty Forms, Glossary

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## Who each record is for, and its empty form

Every record below states its audience on its own line. **Person-facing** records are written to be read by the person as they stand. **Internal** records are machinery: the person may ask for a rendered view, but the record itself is not a display layout and is never shared whole. A record can be person-facing and still private; audience and data class are different axes, and both are stated.

| Record | Audience | Data class | Empty form (a named state, never a blank) |
|---|---|---|---|
| `state.md` | Person-facing | private | Created before any module runs (by main, including on the skip-safety path); basics rows present in form `not-run`, each `Ready? no - [what is missing]`, deferrals `none`, blocker named or `none` |
| `agreement.md` | Person-facing | private | Rendered with proposed items marked `[proposed]`; if safety skipped, header `Safety: not-run - proposed defaults, unverified`, created by main with `config.yaml`, called out on every config look; recipient `none` until a name is ruled |
| Job list (internal records) | Internal | private | `no-sweep-yet` (nothing looked at) is distinct from a written **no-Apply** result (looked, nothing ruled Apply, reasons and dated people steps recorded) |
| `fact-file.md` (assembly log inside it) | Internal; approved wording ships outward | private | `not-run` before dataset starts; then `started` / `seeded-thin` / `seeded` / `deferred`, gaps and upgrade path named; `seeded-thin` is a valid labeled form, never dressed as seeded |
| `people.md` | Person-facing | private | `none-yet` with a revisit trigger |
| `checks.md` | Internal | private by default | Five canonical names with demonstrations `not yet demonstrated`; silence is broken, not healthy |
| `log.md` | Internal | private | Header plus `No entries yet - [date created]`; entries append, never rewrite |
| `dictation-parked.md` | Internal | private | `none parked` - source-only dictation awaiting attestation, never approved wording |
| `sources.md` | Internal | private | `none-chosen` with the starter menu offered; never a blank choice presented as coverage |
| `plan.md` | Person-facing summary over internal detail | private | `no-plan-yet` with the planning-pull date that will create it |
| `connections.md` | Internal | private | `none connected` stated explicitly, channels named list present |
| `brand-statement.md` | Internal; versions ship outward | private | Does not exist until the paragraph graduates; before that the paragraph (or its deferral) lives in the config |
| `events.md` | Internal | private | `not set up` with the interview answers or their deferral recorded |
| `registry.md` | Internal | private | `ledger-only` from the first sweep (checked-not-added ledger, basics); employer rows and run summaries are grown, discovery runs on `sources.md` until volume earns them |
| `charter-register.md` | Internal | private | Created when standing files are first tuned; one entry per standing file or `none yet` |
| `eval-panel-log.md` | Internal | private | `no cases yet` - the starter five in `checks.md` are the whole suite |
| `learning.md` | Person-facing summary over internal detail | private | `no thread yet` with the gap that would start one, or its deferral |
| `target-spec.md` | Person-facing | private | Does not exist until a target specification is codified; version 1 is labeled as such |
| `manifest.md` | Internal | private | `no custom code` stated, or the hash list; never an empty file read as clean |

**Empty-forms convention.** An empty record is a recorded state with a name, a date, and what would change it - never a blank file, a missing section, or silence. `none`, `none-yet`, `not yet`, and `deferred: [trigger]` are complete entries. A blank means nobody looked; a named empty form means somebody looked and this is the answer. Checks and reports treat the two differently, and so does every template below.

## Glossary - canonical terms

One term, one meaning, packet-wide. Where a module uses a synonym, this glossary wins and the synonym is fixed.

| Term | Means |
|---|---|
| The person | The job seeker the system serves. Never "User," never "the candidate" in records about them. |
| Lead | A posting with no rung 2/3 evidence yet: `status: "lead"`, `decision: null`, never Apply, exempt from decision checks. |
| Open | `status: "open"`: verified enough to rule on, not closed. Headline counts count open records only. |
| Closed | `status: "closed"` with `closure_evidence` quoted from the employer for that exact requisition. Nothing else closes a record. |
| Apply / Don't apply / not-yet | The person's fit decisions (`apply` / `dont-apply` / `not-yet`), each with reason, source, and date. |
| Awaiting | Open, `decision: null`, `awaiting_since` set: waiting on the person, resurfaced past the proposed threshold. |
| Provisional Apply | An Apply ruled on rung 2/3 partial evidence (`verification_status: "unverified"`, gap named); re-verified first on every sweep. |
| Rung 1 / 2 / 3 | Evidence ladder: employer site exact requisition / alternate employer surface / person-supplied employer evidence with provenance. |
| Sendable | An application the person has read line by line and could send as-is: `submission: "sendable:YYYY-MM-DD"`. Sendable is the measure; sending is the person's call. |
| Sent / deferred | `submission: "sent:YYYY-MM-DD"` / `"deferred:YYYY-MM-DD"`, each backed by a `send_or_defer` record. |
| Screen | The one characteristics screen (`screen_for` / `screen_out` / `gaps_open`; hard refusals are tagged `screen_out` lines) in the config search section, dataset-owned, no role buckets. |
| Dataset | What the interview seeds: screen, identity, evidence, claim boundaries, brand paragraph - config search section plus `fact-file.md`. |
| Fact file | The career-evidence record; approved wording ships, `DRAFT` entries never do. |
| Attested | The person has said this entry is theirs and provable, on a recorded date, entry by entry. |
| Brand paragraph / statement | Three sentences in the config (basics) / the grown `brand-statement.md` it graduates into. One home at a time. |


| Form (`not-run` / `started` / done forms) | A basic's `state.md` Form value, from its row's full module-form list. `not-run`: module not started (for safety, the skip-safety label everywhere). `started`: begun, exit evidence not yet held - never done. Done forms are row-specific and include `deferred` (only with revisit trigger), `provisional-defer`, and `re-decided` for application. Composite basics list constituents; Date met is when the last constituent reached a settled form, updated on any form change (see `shared/templates/state.md`). |
| Proposed / ruled / parked | Assistant-suggested and authorizing nothing / decided by the person with a date / deliberately waiting on a named trigger. |
| Deferral | A recorded decision to revisit later, with trigger or date, owner, and planning-pull check. Not a blank, not a failure. |
| Exemption | `[apply-aging-exempt]` plus its structured field and revisit date; expired exemptions exempt nothing. |
| Graduation | A config line or agreement moving to its standing home, the old line literally removed, the move logged. |
| Swept copy | A dated, recipient-labeled copy swept against Check 5's list, read through by the person, deleted after confirmed send. |
| Heartbeat | An actor-written last-run timestamp in `checks.md`; missing or stale means broken, whatever the data says. |
| Coverage failure | A read that failed or truncated, reported as failed coverage - never as "all quiet" or an empty result. |

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
