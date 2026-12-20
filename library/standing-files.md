# Optimizing the Standing Files by Known Use

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - the graduation destination and method, called when safety agreements accrete, a correction earns a standing rule, or standing instructions have grown by accretion and answers argue with stale context.

An assistant that works with you over months accumulates standing files: the memory it keeps, the operating rules it follows, the profile of you it works from, its own persona notes. These files are loaded every time it starts, and they shape every answer. They also grow by accretion - a rule added after an incident, a note that made sense in March - and nobody designs them as a set. This document is a method for tuning that set deliberately: by what the files are for, and by how they are actually used. It is the same discipline the rest of the kit applies to the job board, turned on the assistant's own instructions.

## Graduating an agreement out of the config

The config is scaffolding and is meant to disappear: agreements start there, unverified, in one inspectable place - including the skip-safety start, where main creates `config.yaml` and the `agreement.md` render from proposed defaults under the single `not-run` label, called out on every config look until safety runs and the summary is verified; proposed defaults never graduate as if ruled. Graduation is how one moves into the standing surface where it is executed - injected/standing files or memory for pair behavior, the dataset and screening language for search criteria, scheduled jobs and the task list for cadence, running checks for proof checks. Move one agreement at a time when it is ruled on and its standing home is ready:

1. **Name the destination by where it binds.** The home is the surface read at the moment the agreement matters, not the file that happens to have room. Check the destination's charter (below) before writing.
2. **Write it in the destination in the person's words**, with the date and the incident or evidence that earned it. A rule with its reason attached can be applied intelligently; a bare commandment gets evaded accidentally.
3. **Literally remove the config line.** Leave at most a pointer naming the destination surface and date during transition, then remove the pointer too. Never keep two live copies: if the config text and the standing text ever disagree, nobody knows which governs, and the disagreement will surface at the worst moment. When the last line graduates or is retired, delete the config file itself.
4. **Re-verify pair behavior where it lives.** While config carries pair behavior, verification applies to its plain summary. Once pair behavior graduates, the standing files carry it and config staleness ends; a later pair-behavior change is made in the standing home and called out for re-verification there. Dataset or cadence changes never invalidate pair-behavior verification; timezone is pair behavior, so a timezone change is made where pair behavior lives and re-verified there - cadence reads and reconciles times against it and never changes it. Watch for lived verification too: the assistant behaving that way unprompted is the real proof.
5. **Record the move** in `state.md` and the log: what moved, where, when, and what proves the destination carries it - read back from the destination, not asserted from memory.

Graduation is reversible the same way: if a standing rule stops earning its place, retire it with a dated note or temporarily recreate a config entry while a new home is settled, then remove it again. One operative home at a time is the invariant; which home is a ruling, not a drift.

## The frame

The standing files are a working system, not a broken one. The goal is to optimize their use based on known use - not to fix defects, and not to shrink them. Size is not an objective. A long file that earns its length in daily use is healthy; a short file nobody reaches for is not improved by being shorter. Size is controlled only at proven mechanical edges, where the platform itself imposes one.

## Step 1: charters first

Before anything is measured, every standing file gets a charter: one statement of what the file is for. Where the platform documents a file's purpose, the platform documentation governs. Where it does not, lineage and local convention are reference only, and the charter is settled locally and marked as such. A file without a charter cannot be tuned, because there is nothing to judge its contents against.

The charters live in one register, `charter-register.md` (shape in `shared/templates/grown-records.md`), maintained over time. Observed use is checked against the register, never against the assistant's recollection of what a file is for - recollection is exactly what the register exists to replace.

## The charter register

One entry per standing file, in this shape:

- **Charter.** One statement of the file's purpose, with its source:
platform documentation, lineage, or local.
- **Earns always-loaded.** What content qualifies for this file under
its charter - the test a new note must pass to be written here.
- **Excludes.** What the file must not carry, and where that content
goes instead. An exclusion without a destination is a deletion waiting to happen by accident.
- **Observations and learnings.** Dated entries, appended as they
arise and at each review: what use actually showed.
- **Open questions.** Unresolved items, each closed in the same
moment as the ruling that settles it.
- **Last checked.** Date, and against what - which documentation or
review the charter was last verified against.

Maintenance rules: a charter changes only on the owner's ruling or new platform documentation, recorded with source and date; updates that follow from a ruling happen immediately, not at the next review; and any observation that states an unverified claim as fact is annotated as unverified at its point of reliance.

Invented example, one entry in miniature. A file called PREFERENCES.md holds how the owner likes work delivered. Charter: the owner's standing delivery and format preferences, nothing else (local). Earns always-loaded: preferences stated by the owner, in the owner's words, that apply across tasks. Excludes: one-off instructions for a single task (those live with the task), and inferred preferences the owner never stated (those live nowhere until the owner confirms them). Observation, dated: three of nine entries were consulted in the measurement window; two of the unconsulted six are restraint rules - they work by being obeyed silently - and are protected, not dead.

## Step 2: measure known use

Measurement has two parts.

A use inventory over a stated window: what fired, what was consulted, what was never reached for. The record cannot show everything, and the method names its blind spots rather than pretending otherwise. Rules that work by being silently obeyed, restraint rules (their success is that nothing happened), out-of-cadence content, and young content are protected classes: they are never classed as dead on silence alone. Each gets an honest proxy, stated in the inventory, for what the record cannot show directly.

A retrieval baseline: real questions the files should be able to answer, with the answers sealed in advance, scored on substance. This tests whether the content can be found and used, not merely whether it exists. The inventory states its coverage: what fraction of the set was actually judged on evidence, so a conclusion never claims more ground than the measurement covered.

## Step 3: the target specification

Measurement alone cannot set a target. A file can be heavily used and still hold the wrong things; a file can be quiet and exactly right. What the files should contain, and what behavior that content should produce, is decided separately, collaboratively, in a dedicated working conversation with three inputs:

1. What the owner says they need and want. 2. What the assistant assesses the owner needs and wants, from the record. 3. Outside good practice, brought in through research.

The output is codified as a versioned specification in `target-spec.md` (shape in `shared/templates/grown-records.md`), and from then on the checks test against the codified version in force. A preference that was never written into the specification is not a target, however strongly it was expressed in conversation. Version 1 is expected to be wrong and to need tuning; revisions are versioned, logged, and take effect from the next measurement cycle, never retroactively - yesterday's behavior is judged against yesterday's specification.

## Step 4: tuning

Content earns its always-loaded place by observed use read against the target specification. Moves are conditional on evidence, verified as they land, and reversible from pre-change copies kept before any move - copies live in a dated `standing-copies/YYYY-MM-DD/` folder beside the records, retained (proposed) until the next measurement cycle verifies the new state, then deleted by ruling, never accumulated forever and never treated as a second live home. Nothing is deleted on a first measurement: a move is the strongest action a single cycle can take, and it is taken only when the evidence and the specification agree.

## Failure posture

When the thing being tuned is the assistant's own standing files, the default on anomaly is restore, not repair-forward. The reason is structural: a tuning error can degrade the very judgment that would catch it, so the safe move is back to the pre-change copy while the cause is understood. Post-implementation checks fold into the cadences that already exist - a watchdog if one is running, the weekly retro, the periodic audit - rather than new scheduled jobs watching the old ones. The watchdog is conditional machinery: if one exists, `checks.md` carries a pointer to it with its heartbeat row and a renewal/expiry date; if none exists, no pointer is written and no document may claim watchdog coverage. A pointer past its expiry date is stale and reported as such, not followed.

## Continuous operation

Use changes as the work changes, so measurement recurs on a steady-state cycle, scaled to what changed. Platform changes - release notes, new files, changed mechanics - are captured by the same cycle, and steering is re-ruled when the evidence changes. Policing never recurs: defect-hunting the files is incident work, done when an incident calls for it. Measurement is the standing habit.

## Homes, restore verification, and one record of truth

**Homes.** Charters: `charter-register.md`. Target specification: `target-spec.md`, versioned. Pre-change copies: `standing-copies/YYYY-MM-DD/`, dated, retained per the proposed rule above until the person rules otherwise. Graduation and retirement moves: `state.md` (progress truth) plus a `graduation`/`retirement` entry in `log.md`. Shapes for the register and specification are in `shared/templates.md`; this document owns the method, not a second copy of the shapes.

**Restore, verified.** Restoring from a pre-change copy is a move like any other: restore, then read the restored files back, run the relevant proof checks, and confirm the behavior the charter promises - a restore asserted without read-back is a hope. The restore, its reason, and its verification are logged (`correction` or `graduation`, as fits) immediately.

**Pointer expiry.** Every transition pointer - config line to standing home, retired clause to log, watchdog pointer in `checks.md` - carries the date it was left and is removed or renewed by ruling at the next review. An expired pointer is reported as a defect at the plumbing check, never silently followed and never silently deleted.

**One record of truth.** Where standing files, config, and records disagree about how the pair works, that is a defect to surface and collapse to one home (`library/working-agreement.md`), and until collapsed, `state.md` records which surface is currently operative and why. Two surfaces each claiming to govern is the failure this whole method exists to prevent.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
