# Template: `state.md` Gate Ledger

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `state.md` - where things stand, in plain language [private]

The gate ledger. One short record the person can read in a minute to see what is done, what is waiting, and what is blocking. Create it before any module runs. **No line in `state.md`, no gate pass:** a module's entry or exit gate counts as met only when its line here says so, with the date and the record that proves it. This is the single progress truth; progress is recorded here and nowhere else. Resuming work starts by reading `state.md`. Every gate change is recorded here immediately.

Audience: person-facing. **Skip-safety (`not-run`) is a supported form, with one label set everywhere:** if the person skips or postpones the safety module, main creates `config.yaml` and renders `agreement.md` from the proposed defaults, every proposed line marked `[proposed]` and unverified, authorizing nothing; the safety status and basic 1 safety constituent read exactly `not-run` (never relabeled `unverified` before the module starts, never `verified`), and the assistant calls out the unverified proposed defaults every time the config is looked at, at every resume, and at every module entry, until safety runs and the summary is verified. The same `not-run` label is used in `state.md`, `agreement.md`, and module entry call-outs - no second label set. **Ready** and **Done** are different claims and carry different dates. *Ready to start* means the entry conditions for that basic are met - what it needs exists - with the date it became ready, or `no` plus exactly what is missing. *Done* means the exit evidence exists **in the stated Form**, and **Date met** is the date that evidence first held, not the date somebody noticed. A basic can be ready and not done, done in a thin form (`seeded-thin`, `manual`, `no-Apply`), or done and later un-done by a material change - in which case the row is updated with the new state and date, and the change is logged; the old Date met is not silently kept. The **evidence pointer** names the record that proves the claim (file, section, date). It is a pointer, not a copy: shortening or updating the pointer never deletes the criteria the basic must meet - those live in the owning module and in the row's evidence description below - and a pointer whose target no longer exists or no longer says what the row claims means the gate is not met until re-verified.

```markdown
# Where Things Stand
Data class: private. Updated: [date]

## Safety defaults
- Status: [not-run / unverified / verified / overridden - with date]
- If not-run (safety skipped): config.yaml + agreement.md created by main
  from proposed defaults on [date]; every line [proposed], unverified,
  authorizing nothing; call out on every config look until verified
- Plain summary verified by me: [date, or "not yet - defaults are UNVERIFIED"]
- Overrides I chose: [what, date - or "none"]
- Pair behavior lives in: [config / standing files, with date graduated]
- Verification covers pair behavior only. Dataset, cadence, or other
  config changes do not invalidate it. A material pair-behavior change
  is called out for re-verification where pair behavior currently lives.
- While the status is not-run, unverified, or overridden, the assistant
  calls it out every time the config is looked at; after graduation, in
  the standing home. not-run is the only label for skipped safety.

## The six basics - form each one actually took
| Basic (module) | Ready to start? (date ready, or what is missing) | Done - Form | Date met | Evidence pointer (record that proves it) |
|---|---|---|---|---|
| 1. Interview & agreement (safety + dataset screen) | [yes/no - what is missing] | [safety: not-run / verified / unverified / overridden; screen: not-run / started / seeded-thin / seeded / deferred] | [date] | [agreement.md rendered (proposed defaults, unverified, if safety not-run); pair fields checked or not-run labeled; records stored in the assistant's workspace or in the specific place I named; screen seeded, seeded-thin, or gaps explicitly open/deferred with trigger] |
| 2. Job list (board) | [yes/no - what is missing] | [not-run / started / live / titles-only / provisional / no-Apply / deferred] | [date] | [job-list records: ruled decisions on verified or rung-2/3-provisional roles, each with reason and date; leads are lead-status, never Apply - or written no-Apply result with reasons and dated people steps] |
| 3. Fact file (dataset) | [yes/no - safety verified recommended first; override recorded if earlier] | [not-run / started / seeded-thin / seeded / deferred] | [date] | [fact-file.md attested by me, examples purged; brand paragraph drafted or explicitly deferred] |
| 4. Application | [yes/no - what is missing] | [not-run / started / sendable / sendable-deferred / provisional-defer / re-decided / no-Apply / deferred] | [date] | [sendable application read line by line; send-or-defer recorded - or provisional-defer / re-decided record with reason and trigger - or written no-Apply record with dated people steps] |
| 5. Running rhythm (cadence) | [yes/no - what is missing] | [not-run / started / running / manual / deferred] | [date] | [config cadence section: each basics item chosen, manual with named days, or deferred with revisit trigger; people.md: follow-ups dated, or none-yet with revisit trigger] |
| 6. Safety checks (cadence + safety) | [yes/no - what is missing] | [checks: not-run / started / demonstrated / manual / deferred; safety: not-run / verified / unverified / overridden] | [date] | [checks.md: five proof checks demonstrated failing once, manual with named days, or deferred with trigger; self-check heartbeat, manual fallback, or deferred; safety constituent as labeled in basic 1, not-run included] |

## Build chats
I work directly in the module (or resume) side chat for that build.
Main chat holds my decisions of record, checkpoints, this state, and
verification: side chats report checkpoints and exit evidence to main,
main reads the evidence back from the records before any gate is
presented as met, and rulings are recorded in main's records. One fresh
side chat builds each module and each resume; it is archived or cycled
at the seam. Architecture: [main-plus-side-chats / single-chat
override: date, my words / side chats unavailable: constraint + fallback]
| Module or resume build | Active build chat | Started | Archived predecessors |
|---|---|---|---|
| [safety / dataset / board / application: posting / cadence] | [chat name or link, or "none active"] | [date] | [names/links + archive dates, or "none"] |
(One row per active or most-recent build; I work in that side chat,
main holds decisions/checkpoints/state/verification. Update when a
side chat starts, reports a checkpoint or exit evidence, is
archived/cycled, or is replaced. If the platform
does not support chat names or links, write "unnamed on this platform"
with the start date. This index never changes a basic's Form label.)

Basics-complete statement (write it exactly in this shape when claiming basics done):
"Basics complete in these forms: agreement [form], job list [form], fact file [form],
application [form], rhythm [form], checks [form]." Never state basics complete
without listing the forms. Then say which claim the forms support, in the same
breath, per the operating test in `modules/validation/prompt.md` (the one
home of that test; this template points there and never restates it):
**basics operating** only when validation's test passes for all six;
anything skipped (`not-run`), deferred, manual-chosen, provisional, no-Apply,
or send-deferred makes it **settled, not operating**, said plainly in those
words. Settled is a legitimate resting state; calling it operating is not.
The latest validation verdict and date are recorded with the statement.

## Waiting on purpose (deferrals)
| Deferred | Revisit trigger or date | Owner | Last checked at planning pull |
|---|---|---|---|
| [what was deferred] | [trigger or date] | [person / assistant] | [date, or "not yet"] |
(Write "none" as the only row when nothing is deferred. An empty
section is not a state. Every deferral is checked at each planning
pull: trigger fired or date passed means it surfaces as a decision
that pull, and the checked date updates either way.)

## Interview checkpoint (dataset, when an interview is in progress)
- Stopping point: [jobs walked, current job, next question or theme, date]
- Parked dictation awaiting attestation: [what, date - or "none"]
- Asked record: [theme/question, date, outcome: answered / parked /
  spoken-only / not-yet-ruled with revisit trigger]
(Spoken-only outcomes record that the topic was named spoken-only,
never its content. See library/founding-interview.md.)

## Current blocker
- [The one thing stopping progress, or "none".]
```

Keep the words plain: "ready to start" and "done," not gate jargon. The Form column is mandatory, not prose decoration: every basic carries its form value from the row's list, and each row's list includes every form its module(s) can take - basic 1: safety not-run/verified/unverified/overridden plus screen not-run/started/seeded-thin/seeded/deferred; basic 2: not-run/started/live/titles-only/provisional/no-Apply/deferred; basic 3: not-run/started/seeded-thin/seeded/deferred; basic 4: not-run/started/sendable/sendable-deferred/provisional-defer/re-decided/no-Apply/deferred; basic 5: not-run/started/running/manual/deferred; basic 6: checks not-run/started/demonstrated/manual/deferred plus safety not-run/verified/unverified/overridden - never dressed as more, and never left as a bare yes. `started` means the module has begun but its exit evidence does not yet hold; it is never a settled form. `deferred` is a settled form only with its revisit trigger recorded in the deferrals table - settled, not operating, and never counted toward basics operating; the same holds for `not-run`, `manual`, `provisional`, and `no-Apply` forms: each is an honest resting form, none is a running one; `provisional-defer` and `re-decided` are application exit forms with reason (and trigger, for provisional-defer) on the job record.

**Basic 2 form precedence:** when several forms could describe the job list at once, the Form cell takes exactly one, in this order: **titles-only > provisional > live** - titles-only mode ruled by the person outranks a provisional exit Apply, which outranks plain live. `no-Apply` is the form only when the written no-Apply result is the exit; `not-run` / `started` / `deferred` describe the list before or instead of an exit and never combine with the three. When the evidence changes - a provisional Apply re-verified, titles-only mode struck by the person - main re-derives the form by the same precedence and updates the row with the date the new form first held.

**Import source retention:** when a spreadsheet is imported, `state.md` records the import-queue count and the person's source-sheet choice - delete assistant copy after import, return it, or keep until a named retention date (default: delete assistant copy when the queue empties) - with choice date and, when executed, deletion/return date. A retained copy may contain never-record material in unscrubbed form; it is never shared or copied into records, and deletion is re-offered at the retention date.

**Basic 1 screen constituent updates on board evidence:** the screen constituent is not frozen at whatever the dataset interview reached. When board reconciliation seeds the screen - answers written back into the dataset/config home and confirmed by the person in the readback - the board side chat reports the evidence and **main updates the screen constituent from the records**: `seeded-thin` when the screen is partly seeded with its remaining gaps explicitly open or deferred with triggers; `seeded` when search mode is ruled and at least one characteristics, refusal, or limit line is confirmed in the person's words, or a ruled-none / seeds-none complete form holds; `deferred` only on the person's explicit deferral of the screen with a trigger. Board-seeded or inferred-unconfirmed lines do not move the constituent until the person confirms them. The update carries the date the evidence first held, basic 1's Date met follows the composite rule below, and the basic 3 fact-file form is unchanged by screen seeding alone.

**Composite basics (1 and 6) list their constituents** in the Form cell (for example `safety: not-run; screen: seeded-thin`), never a single blended label. A composite basic is settled when every constituent is in a settled form for that constituent - basic 1: safety verified/unverified/overridden, or explicitly `not-run` on the skip-safety path, and screen seeded/seeded-thin/deferred-with-trigger; basic 6: checks demonstrated/manual/deferred-with-trigger and safety verified/unverified/overridden or explicitly `not-run`. Settled is not operating: whether a composite counts toward basics operating is decided by the operating test in `modules/validation/prompt.md`, not restated here. **Date met for a composite basic is the date the last constituent reached a settled form** (the latest constituent settled date). Changing any constituent's form updates the row at once: if the basic is still settled, Date met becomes the date of that change; if it is no longer settled, Date met is cleared to the new not-done state and the change is logged - the old date is never silently kept. The same update-on-change rule applies to single-module basics. The evidence column names the record that proves it, so anyone - the person, a fresh assistant - can check the claim instead of trusting it.


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
