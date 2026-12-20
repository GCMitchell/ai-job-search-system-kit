# Evals and Persona Review: The Grown Suite

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - grown machinery, adopted when a starter check catches something real or the stakes earn it. The basics are the five proof checks in `shared/proof-checks.md`, run on the cadence rhythm; this document never restates or replaces them.

## What an eval is

An eval is a check with three parts stated in advance: an input, the expected result, and a pass/fail case drawn from real life. The third part is the one people skip and the one that matters: a check never seen to fail is assumed broken. Most evals here exist because something specific went wrong first, and each keeps the incident that created it as its test case. Anything adopted on principle before an incident is a hypothesis until it has been seen to fail on a real case, and it is labeled `hypothesis` in the eval log with an expiry review date - a hypothesis that reaches expiry unproven is retired or re-justified by ruling, never quietly promoted. Assistant failures are confident, plausible, and quiet; vigilance does not scale, checks do. Every real failure becomes a new case, so the same failure has to find a new way in next time. Every catch lands as a dataset form, a check, or a regression fixture - a seeded known-bad example the check must keep catching - because a prose-only patch is a reminder, and reminders are what failed.

## Growing past the starter five

The starter five guard decisions, aging, claim tracing, invented numbers, and sharing. Grow only where failure history points:

- **State claims.** Any report asserting a task open, a posting live, a deadline, or a count re-reads the canonical record in the same pass that sends the message - scheduled and background reports included, which is exactly where stale summaries do their damage. The incident shape: a status note listing work as outstanding days after completion, written from a summary instead of the live system. The summary was not lying; it was stale, and nothing in its tone said so.
- **System state.** Once machinery exists, check the machinery: high-priority tasks dated or explicitly undated-with-reason; scheduled jobs proving liveness rather than inferring it from data freshness - a quiet inbox and a dead checker look identical from the data alone. Hash manifests over custom files and watchdog jobs belong here, labeled grown and scar-adopted: build them when silent edits or silent deaths have actually cost something, not as starter decoration. A manifest mismatch stops the dependent run; never regenerate a manifest to make a warning go away.
- **Output-type sets.** When one output type matters enough - study audio, a recurring report - it earns its own set: full comparison against source, not sampling, with thresholds set from a passing/failing calibration pair, both kept. Scans that sample miss what full comparison catches.

Responses are tiered so the system stays honest without becoming hysterical: first occurrence reported, repeat becomes a tracked action, failure in anything headed for another person stops the shipment until a human looks. A **repeat** is a second occurrence of the same failure inside the repeat window (proposed: 90 days; the ruled value lives in the eval log) - outside the window it is a new first occurrence with history attached. The tracked action lives in `plan.md` (or the task queue pointing at it), never only in the eval log, because a log nobody plans from does not get done.

## The Panel: persona review as reference judgment

Some failures only a reader catches: a line a recruiter skims past, a claim a hiring manager probes, a sentence that leaks more than it says. The Panel is a named squad of review personas the assistant convenes for that. It is reference judgment for when stakes earn it - never a basics gate, and its triggers yield to `modules/application/prompt.md` for application work.

**Witnesses, not management.** The Panel works for the person and the assistant; seats advise and counsel, they do not dictate what happens or dictate a change. A verdict is input to the pair's judgment, never an instruction: seats never edit an artifact directly unless explicitly told to, and a seat recommending a fix creates no authority to apply it. A recommended edit is applied only when it falls under the assistant's existing authorization from the person, or after the pair reviews it and agrees. The safety exceptions stop action without dictating the fix: a security leakage veto stops the shipment, and a legal tripwire stops it for the person's call.

Eleven seats, each named by role, each with one lens:

- **Editor** - wording, clarity, register.
- **Recruiter** - screen survival in seconds.
- **Hiring manager** - substance; what gets probed in the room.
- **Security** - leakage of names, figures, fingerprints. Holds an absolute veto: a security failure stops the shipment. Findings cite location and data class, never the sensitive content.
- **Reputation/network** - credit, criticism, positioning, consistency with the brand statement.
- **Clean room** - spec versus artifact, given only what the thing was supposed to be.
- **Challenger** - the bet itself; steelmans first, then attacks what survives.
- **CFO** - payback math and whether the arithmetic is honest.
- **Adopter** - could a non-expert get value unaided, without calling for help.
- **Competitor** - motivated discrediting of public material only, never aimed at recipients or peers; every finding still carries the improvement.
- **Legal tripwire** - answers CLEAR or TRIPWIRE, never "legally clear"; flags where real advice is needed.

The architect is an ad-hoc lens on system work, not a seat. Mechanics that keep it honest: seats chosen by artifact type and irreversibility, capped by default (proposed cap: five seats for routine artifacts, the full roster only for public or irreversible material; which seats sit for which artifact type is the person's call, recorded in the log as precedent, not settled here), with a not-seated line naming every unseated seat and why, so silence is never mistaken for assent; one consolidated report, blocks separated from betterments, closed verdicts (PASS / PASS WITH FIXES / FAIL per seat; SHIP / SHIP AFTER FIXES / PAUSE / DO NOT SHIP overall); findings cite exact locations, and a PASS states what was actually checked; disagreements resolve only among defensible options, defensibility as the floor. Seats write verdicts before consolidation, independence is never claimed beyond the evidence, and a Panel log records seats, blocks caught, and the person's attention minutes - so its value is measured, not asserted. Adopt in stages: editor, recruiter, hiring manager, challenger, plus security whenever third-party material may be present; add seats as sends and stakes grow. The grown form, named so the choice is informed: all eleven seats on every resume build, third-party send, and public artifact, before the person reads it - that is what the original build runs, and its cost is real attention and turnaround on every artifact. Staged adoption is the starting form; mandatory-full is a ruling the person makes when a miss costs more than the tax, recorded like any other threshold. Review the Panel itself at the owner review: persona collapse, review tax, trigger creep, and a stale roster are its named failure modes.

## Homes, aggregation, and the veto log

**Cases and runs live in `eval-panel-log.md`** (shape in `shared/templates/grown-records.md`): eval cases with status (`hypothesis`/`proven`), incident case, hypothesis expiry, last-seen-to-fail date, repeat window, occurrence dates, and the tracked-action pointer; Panel runs with trigger, seats seated, the not-seated line, per-seat verdicts, overall verdict, blocks, betterments, security-veto record, and the person's attention minutes. A one-line `panel` entry in `log.md` points at each run. The starter five stay in `checks.md`; a starter check that catches something real is recorded there first, and becomes an eval case here only when it earns the grown form.

**Aggregation, mechanically.** Any seat `FAIL` on a block makes the overall verdict at best `PAUSE`. `SHIP AFTER FIXES` requires every block fix verified by re-reading the fixed artifact, recorded with its date; unverified fixes keep the verdict at `PAUSE`. `PASS WITH FIXES` from every seated seat, with no blocks, aggregates to `SHIP AFTER FIXES`, not `SHIP`. Disagreements resolve only among defensible options; a seat's block on defensibility cannot be outvoted by other seats' passes.

**Security veto.** The security seat's veto is absolute and is logged in the run record as: exercised or not, the location cited, and the data class involved - never the sensitive content itself. A vetoed artifact does not ship in that form; the fix is a new swept copy (Check 5) and a fresh security read, recorded as a new run or a dated addendum to the same run, never an edit that erases the veto.

**Triggers, restated mechanically.** The grown suite and the Panel trigger on: a starter check catching something real, a repeat inside the window, or stakes (public, irreversible, sensitive third-party material). They do not trigger on every send in the staged form; routine sends run the five proof checks (`shared/proof-checks.md`) and go - unless the person has ruled the mandatory-full grown form above, in which case that ruling governs.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
