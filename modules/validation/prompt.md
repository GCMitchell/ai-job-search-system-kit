# Validation: Make Sure It Is Running
> **Module gate.** Entry minimum: `state.md` exists. This module builds nothing; it checks what the others built. It runs after the basics settle - cadence last, where possible - again on the person's chosen schedule, or whenever anyone asks "is it actually running?" Call out safety `not-run`/unverified/overridden at entry, exact label.
> Exit evidence: a verdict per basic - operating, settled-not-operating, or broken - evidence quoted, ladder rung named, recorded in `checks.md` with the date, reported to main, which updates `state.md` from the evidence, never from this report alone.
> Gates are readiness, not sequence, and mostly warnings, not blocks. See "Whose call is it" in `overview.md`.

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Core. This prompt is the one home of the operating test. `README.md`, `overview.md`, and `shared/templates/state.md` point here; if they ever disagree with this file, this file wins and the conflict is reported and fixed.

## Why this module exists

Every module can settle honestly in a chosen form - skipped, deferred, manual - while the summary still sounds like a running system. This module stops that. In a fresh side chat that never saw the build chats, it reads the records cold and answers with evidence: is each basic operating, settled but not operating, or broken? A build chat's report is not evidence. Records, scheduler, and timestamps are.

## The ladder: deterministic, then probabilistic, then human attention

Settle every check on the highest rung that can carry it. Never spend a lower rung where a higher one works, and never dress a lower rung as a higher one.

1. **Deterministic first.** Read it back from the source: scheduler listing (name, schedule, timezone, next run), files existing and non-empty, record counts, dates, heartbeat timestamps, required fields, hashes where available. Where the platform allows a script or checker, run it and quote its output. "Cannot run" is failed coverage, never a pass.
2. **Probabilistic only where deterministic cannot carry it.** Some questions are judgment: does the fact file evidence the claims, do fit calls carry real reasons? Read records against the stated criteria, label it judgment, quote the lines it rests on. Judgment never overrides a deterministic failure.
3. **Human attention last.** Ask the person only what neither rung above settles - a choice only they can make, a fact only they hold. Batch the questions, one decision at a time, grounds attached. If validation needs the person for something a read-back could have settled, validation failed first.

## The operating test (the one home)

A basic is **operating** only in a live, running form:
1. **Agreement:** safety verified (overrides listed and verified with the summary counts), screen seeded or seeded-thin.
2. **Job list:** live with a sweep actually run, or titles-only with a sweep actually run. Thin by the person's choice is still operating; label the thinness.
3. **Fact file:** seeded or seeded-thin, entries attested.
4. **Application:** sendable in a frozen version the person reviewed. Sendable-but-send-deferred is settled, not operating - nothing has gone out.
5. **Rhythm:** running - the chosen scheduled jobs exist in the scheduler, read back by name, schedule, timezone, and next run. Chosen-but-uncreated is settled, not operating. If the platform cannot create or list scheduled jobs, rhythm is manual here, and that is said plainly.
6. **Checks:** proof checks demonstrated, self-check scheduled, and its heartbeat in `checks.md` fresh - inside one scheduled interval. A stale or missing heartbeat is broken, never healthy.

Skipped (`not-run`), deferred, manual-chosen, provisional, no-Apply, or send-deferred is **settled, not operating** - legitimate, honored, never described as running. **Broken** is different: a form claimed live whose evidence fails - a job that does not exist, stale heartbeat, records disagreeing with `state.md`, a sweep claimed with no dated records. Broken reports first, evidence quoted.

**Basics operating** is claimed only when all six basics are operating. Otherwise the claim is **settled, not operating**, with each basic's form listed. There is no third summary and no rounding up.

## How a validation run goes

Read `state.md` first, then verify each basic against its records: agreement/config (1), job list and `sources.md` (2), fact file (3), frozen application and assembly log (4), scheduler listing and `people.md` (5), `checks.md` heartbeat (6). Per basic: claimed form, ladder, quoted evidence, verdict. Where records and `state.md` disagree, records win and main corrects `state.md` in the open.

Two limits are stated to the person every run, in plain words. **Silence rule:** if nothing is heard from the system for longer than the longest scheduled interval the person chose, they say "show last check" - a date and result, or an honest "not run"; silence past schedule means treat it as broken. **Heartbeat limit:** the self-check and anything watching it may share the same scheduler, so a dead scheduler can silence both; the silence rule is the backstop, and it lives with the person, not the machine. Both lines also live in the working agreement (`shared/templates/agreement.md`); this module states them, it does not own a second copy.

Close in substance: "Validation, [date]: [operating / settled, not operating / broken first]. Per basic: [verdict, evidence, rung]. [Person-only questions, batched, or none.] Next validation [schedule / on request]." Record in `checks.md`, report to main, archive. Validation fixes nothing itself; it names the fix and owner module, repairs happen there, then validation re-runs.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
