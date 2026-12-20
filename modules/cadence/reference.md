# Cadence Reference: Triggers and Timing in Detail

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Module reference - in this module's stack (loading map in `overview.md`), read by section as the work reaches it. Basics procedure stays in the prompt; this file carries detail, edge cases, and grown branches. Nothing here overrides the prompt's gate, warn-and-record ranking, or template schemas. Times below are in the timezone owned by safety/pair behavior; cadence reads and reconciles against it and never sets, changes, or asks for it - a missing timezone after skipped safety goes to main for the single-field ruling at cadence entry (safety stays `not-run`, summary re-rendered, call-outs continue), and a conflicting or changed timezone after safety has run returns to safety for re-verification (see `modules/cadence/prompt.md`). Choosing any schedule below creates no job, task commitment, or account: creation needs the person's explicit go for that item.

**Scope:** cadence sets up when things fire - time, event, and condition triggers for the work the other modules built. It does not define that work's behavior; behavior lives in the owning module and, for how the assistant pushes, in the role the person chose in safety.

## The scheduled things, one at a time

### Planning pull - basics

**Trigger.** Weekly, before the work week starts (recommendation below); also fires early when a deadline or people step lands inside the week it would plan. Behavior - proposing the week people-first, named trades, unagreed-plan fallback - is in `modules/cadence/prompt.md` (shape and sequencing); this section carries timing only.

**Reads:** people list, job list, `state.md`, deadlines, last week's plan. **Produces:** the week's agreed plan, dated tasks, named trades for anything displaced - all recorded in the plan home, `plan.md` (schema in `shared/templates/operations.md`), never only in chat and never in the config. The plan, its named trades, and the week's variance classification (reality, discovery, overrun, drift) live in that one home; other records point there. Deferred-item revisit triggers are checked at every planning pull: how many triggers have fired or fallen due, and the date checked, are recorded in the plan home (`plan.md`, schema in `shared/templates/operations.md`), and a fired trigger surfaces as a decision in that pull. **Unagreed fallback:** if the person does not refine or agree the proposal, the plan stays recorded as `proposed` with its date; no reminders or task dates are set from an unagreed plan, except deadline and people-due surfacing, which never waits for agreement. The proposed plan is re-presented at the next daily pull, not silently treated as agreed.

**Recommendation:** weekly, same day and time, before the work week starts - proposed default: the person's first workday, 08:00 their timezone, struck or moved by their ruling. **Tightening** (twice weekly): catches midweek drift early; costs attention and can turn planning into the work. **Scooting out** (fortnightly): cheaper; deadlines and people go stale between pulls, and the week stops being a contract. **Manual fallback:** person names the day; assistant prepares the proposal whenever asked and records the plan.

### Daily pull - basics

**Trigger.** Weekdays at the person's real start of work. Behavior - today's slice, live-state reads with as-of times, the replies none-form (`none - no channel connected`, never "no replies") - follows the sequencing in `modules/cadence/prompt.md`; timing detail below.

**Reads:** week's plan, task list live, job list deadlines, people list, connected reply channels if any. **Produces:** today's short list, named trades if reality already broke the plan.

**Recommendation:** weekdays, at the person's real start time - proposed default 09:00 their timezone if they name no start time, struck or moved by their ruling. **Tightening** (adding midday/evening checks): replies and deadlines surface sooner; interruption cost rises and most checks report nothing. **Scooting out** (planning pull only): quieter; a Tuesday deadline discovered Thursday is the failure this prevents. **Manual fallback:** person asks "what's today" whenever they sit down; assistant answers from live records.

### People follow-ups review - basics

**Trigger.** Inside every planning pull, plus one midweek glance; parked rows also fire on their trigger or expiry. An empty list is the named **none-yet** form with a revisit trigger and passes. **Ask standard** (the one home application points to): thank before asking; one substantive ask, sized to the relationship; make declining easy; never repeat the same ask on another channel within a week. Quiet thresholds, proposed for striking: seven days without reply is a warm-nudge candidate only where a reply was reasonably expected; twenty-one days quiet is a park-or-close decision. The assistant drafts; the person edits and sends.

**Reads:** people list with last-touch and next-step dates. **Produces:** dated follow-ups, drafts for the person's edit, parked decisions recorded.

**Recommendation:** inside every planning pull, plus one midweek glance. **Tightening** (daily): nobody waits; risks nagging people and manufacturing touches with no substance. **Scooting out** (monthly): relationships cool past the point where a nudge is warm. **Manual fallback:** review whenever the planning pull runs; dates still recorded.

### Board refresh - basics

**Trigger.** Twice weekly while the list is small, every 48 hours at volume (proposed volume trigger below); crossing the trigger surfaces at the next planning pull as a cadence decision. Behavior - employer-site re-verification, closure law, stage-validate-publish, failed-read handling - lives in `modules/board/prompt.md` and `library/board-machinery.md`; browsing runs only under a named sweep go or a recorded standing go, never on proposed defaults.

**Reads:** job list, discovery sources in the config. **Produces:** verified statuses, new candidates for ruling, a run summary in `checks.md`.

**Recommendation:** twice weekly while the list is small; every 48 hours at volume - proposed volume trigger: more than twenty open Apply plus not-yet postings, struck or moved by the person's ruling. One cadence at a time, never a range: the ruled cadence and its trigger are recorded, and crossing the trigger surfaces at the next planning pull as a cadence decision. **Tightening** (daily): deadlines and closures surface fast; verification effort eats ruling attention, which is the scarce resource. **Scooting out** (weekly): cheaper; postings close and deadlines pass inside the gap. **Manual fallback:** person names refresh days; assistant runs it when asked and records the date, so staleness is at least dated.

### Apply aging check - basics

**Trigger.** Inside every board refresh, no separate schedule; thresholds are the proof-check thresholds elicited at setup (below). Behavior is `aging-past-deadline` in `shared/proof-checks.md` - that file is the full statement; sending is always the person's call, the check demands a decision, never a send.

**Reads:** job list decision dates, deadlines, submission stamps. **Produces:** aging Applies surfaced as decisions that day.

**Recommendation:** runs inside every board refresh, no separate schedule. **Tightening** (daily standalone): nothing ages unseen; mostly re-reports yesterday's list. **Scooting out** (weekly): a ten-day deadline can arrive and pass between checks. **Manual fallback:** assistant eyeballs Apply ages at every planning pull and says the ages out loud.

### Clear-out - basics

**Trigger.** When the not-yet stack crosses the ruled threshold (proposed default below), roughly monthly at volume. Behavior - batch ruling, leads excluded, reasons quoted into `decision_notes`, screen sharpenings proposed not blurred - lives in `modules/board/prompt.md`; this section carries the trigger and timing trade-offs.

**Reads:** open not-yet postings with full descriptions. **Produces:** decisions with quoted reasons, a clean open list, confirmed screen sharpenings.

**Recommendation:** when the not-yet stack crosses the ruled threshold - proposed default: more than fifteen not-yets, or any not-yet older than fourteen days, whichever comes first; roughly monthly at volume. The person strikes or edits the threshold at elicitation and the ruled value is recorded. **Tightening** (weekly): list never rots; ruling fatigue makes reasons thin, and thin reasons teach the screen nothing. **Scooting out** (quarterly): undecided postings consume attention on every scan and expire unruled. **Manual fallback:** clear ten at a planning pull until the stack is gone.

### Proof-check self-check - basics

**Trigger.** Weekdays once machinery exists, twice weekly at the start; a due run with no `checks.md` entry past one scheduled interval is broken, not healthy, and surfaces first at the next pull. Behavior - the five checks, demonstration, heartbeat, renewal - lives in `shared/proof-checks.md` and `shared/templates/checks-log.md`; read-only, writes only its run-log entry, repairs nothing, sends nothing externally.

**Reads:** job list, fact file, `checks.md`, config. **Produces:** pass/fail run log, failure reports as decisions.

**Recommendation:** weekdays once machinery exists, twice weekly at the start. **Tightening** (daily plus nightly watchdog): failures surface within hours; more machinery to maintain, and a check suite nobody reads is decoration. **Scooting out** (weekly): a broken record can mislead a week of decisions. **Manual fallback:** person names days; assistant runs the five checks in the open and logs the result.

Outreach at submission lives in `modules/application/reference.md` ("People motion: outreach at submission"); how the assistant's role is implemented lives in `modules/safety/question-guide.md` ("The assistant's role, implemented"). Cadence sets the triggers for both and defines neither.


## Grown schedule items, in the library

Missed-source stock-take, dataset and screen review, owner review, evening reset, and plumbing/context check stay in the schedule table above so the person can choose or defer them knowingly. Every grown item ends basics elicitation in exactly one recorded form - chosen, manual with named days, deferred with a revisit trigger, or **not-presented** - and the exit gate counts grown items only when each carries one of those forms. Not-presented is legitimate only when basics elicitation ended before the item was offered; it is recorded with a revisit trigger (the next planning pull, or a named monthly owner-review date) at which the item is presented, so not-presented never becomes never-mentioned. Each grown item deferred at basics time gets its revisit trigger recorded in config, stated here so deferral is never a blank:
- **Missed-source stock-take** - revisit after a few refresh cycles, or when a liked role arrives from an unswept source.
- **Dataset and screen review** - revisit monthly, or when an application hits an unseeded entry.
- **Owner review** - revisit monthly, or when any component feels like decoration.
- **Evening reset** - revisit when unfinished work starts rolling invisibly between days.
- **Plumbing and context check** - revisit monthly and at every module seam, or when chats/references feel bloated. It checks active build chats against `state.md` for age, length, and token bloat; any build chat crossing a module or resume seam, or running long, gets a cycle recommendation to main before more work is loaded into it. Their detailed build descriptions - plus task discipline, the five scars, the schematic, the coverage rule, and change control - live in `library/cadence-machinery.md`. Call that file when the person chooses a grown item or pain shows up; do not build grown machinery merely because it is described there.


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
