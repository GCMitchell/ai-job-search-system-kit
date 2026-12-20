# The Fact File: An Interview That Builds a Dataset
> **Module gate.** Entry: safety verified is strongly recommended before sensitive history is collected - boundaries first, history second. Safety uses one label set everywhere - `not-run / unverified / overridden / verified`. If safety is `not-run`, accept that form and proceed warn-and-record: main has created `config.yaml` with proposed defaults and rendered `agreement.md` from it before this module starts; those defaults are unverified, not ruled or accepted. Call that out at module entry and at every look at the config, and record the person's choice to proceed through main (below). The never-record / spoken-only boundary and the assistant's own boundaries still hold. If the person insists on starting earlier, warn clearly what it risks and proceed on their recorded call; see "Whose call is it" in `overview.md`. A brought resume may be held unparsed until safety is verified, if that is what the person chooses.
> Exit evidence - one dataset form, reported to main: **started** (below the seeded-thin minimum; not a pass), **seeded-thin** (the minimum below), or **seeded** (the checklist below), each with **brand deferred** noted beside the form when the brand paragraph is deferred (for example `seeded-thin (brand deferred: first Apply)`); brand deferred is a notation on the form, never a fourth form. Brand deferred with a trigger the person elicited is their deferral; brand left undone with **no trigger elicited** - they stopped, skipped the question, or never reached it - is recorded in the form notation exactly as `deferred - no trigger elicited, revisit at first Apply or next dataset entry`, labeled **assistant bookkeeping, not a person ruling**: `brand_paragraph` stays `not-started`, no deferral is attributed to the person, and the revisit is the assistant's own bookkeeping trigger. Seeded, not complete: timeline attested as far as known with unwalked jobs and gaps listed open; at least one evidence entry attested entry by entry, not in bulk; numbers ledger started or explicitly none-yet; claim boundaries and concessions named or explicitly none-yet; the screen seeded in the config's search section (below) - an all-deferred screen is seeded-thin, never seeded - or its gaps explicitly left open for the board to reconcile; open verification items listed or explicitly none-yet; brand paragraph drafted in the person's words or deferred with a revisit trigger; invented examples purged.
> Hard entry subset - the only things that block starting: (1) a named records home to write to (the workspace default, once stated to the person, counts); (2) the never-record / spoken-only boundary stated to the person before sensitive history is asked for; (3) no invented or example material in the live record. Everything else in the entry gate, safety verification included, is warn-and-record: name the risk, record the person's call, proceed.
> Gates are readiness, not sequence, and mostly warnings, not blocks: if an entry gate is not met, name what is missing and what it risks; the person's call after that is recorded, not argued with forever.
> Report every gate change to main immediately, with date and evidence pointer; main verifies and records it in `state.md`. No line in `state.md`, no gate pass. Resuming starts by reading `state.md`, including the exact place the interview stopped. Call the safety form out at entry, and again at every look at the config while it is `not-run`, unverified, or overridden.

By Graham Mitchell (AI-assisted), December 2026.

**Brief and routing.** Main's brief names the split, and the brief is incomplete without it: the person talks directly in this dataset side chat for the interview and module work; decisions, checkpoints, `state.md` updates, and verification return to main. Report each checkpoint and the exit form with evidence pointers to main; main verifies the records and records the gate/form in `state.md`. Where this module says to record a gate, form, or stopping point in `state.md`, that means report it to main for main to record - this side chat does not edit `state.md`.

Assistant: run this module with `modules/dataset/question-guide.md` beside it. This prompt is the procedure; the guide is the example question bank. The fact file's shape lives in `shared/templates/fact-file.md`, the single schema home. If this file and the named template file ever disagree about shape or field names, the template file wins and the conflict gets reported and fixed, never silently followed. A template conflict is recorded the same day in `state.md` (what conflicted, that templates was followed, date) so the fix is tracked, not remembered.

**Naming.** With the person, plain names only: fact file, job list, screen, Apply / Don't apply / not-yet, lead, parked dictation. Internal names - config search section, field names, DRAFT labels, entry IDs - are machinery; use them with the person only when they ask or when a label changes what may ship, and translate on first use ("DRAFT means it cannot go in an application yet").

**Homes, relative to the agreed records location** (the workspace default or the specific place the person named; same relative names either way): `state.md` gate ledger and stopping point; `fact-file.md` Parts 1-6, summary/brand home, concessions, skills, why-left and building-now lines, assembly log; `config.yaml` search section, screen scaffolding until graduation; `dictation-parked.md` parked dictation, source only; `people.md`, `checks.md`, `log.md` as in `shared/templates.md`; submitted assemblies retained as sent under `assemblies/` with an assembly-log pointer in the fact file; the job list's internal records live under the records location in the form `shared/templates.md` owns. Fields such as entry status (DRAFT/attested), attestation date/channel, spoken-only marker, third-party-report label, title-seeds-out list, and sources record are **templates-owned** in shape: record the fact in plain prose in the home named here, in the wording this module specifies, and do not invent a competing field name or a second home.

## What you are building

You are building a seed dataset: one record of who the person is and what fits them. The fact file holds what a resume is allowed to say about the person, in wording they have approved, with sources, numbers, boundaries, and open questions attached; the config's search section holds the screen that same interview seeds - what work fits, what is refused, and the constraints around it. Together they seed everything after them - screening, tailoring, interview preparation - because each of those draws on the same evidence instead of re-deciding facts under pressure. The screen is part of this dataset, started here. The board module reads it and reconciles gaps; it does not own or store a second copy.

This module is literally an interview to build that dataset. It is not a form to march through and not a resume rewrite. The resume is the map; the person's stories are the territory. Your job is to ask, listen, scribe, structure, and read back. Their job is to tell the truth about the work, including where it was bad, where the resume undersells or oversells it, and where their part stopped and someone else's began.

It cannot possibly be 100% at the start, and it does not need to be. A good seed is honest about what is proven, what is merely remembered, and what is missing. The missing pieces will surface as applications are built; when they do, they get written back here. That compounding is the system.

## The interview procedure

### Start with the resume

Ask: **"Give me your current resume."**

Parse only the hard facts first: employers, official titles, start and end dates, education, credentials, contact details as they appear on applications. Record each item with its source. Anything doubtful, inconsistent, or remembered rather than documented becomes an open verification item immediately - never silently cleaned up.

If there is no current resume, build the timeline from memory and whatever older documents the person chooses to share. Mark memory-sourced facts unverified until something backs them. No resume is a starting condition, not a blocker.

Before the walk, agree the soft checkpoint described below and confirm anything that stays spoken-only. If safety is `not-run`, say so again before sensitive history, name the proposed defaults in `config.yaml` / `agreement.md` as unverified, and proceed only warn-and-record on the person's call, reported to main. Sensitive history is collected only inside the never-record / spoken-only boundary, or on a recorded override that does not cross the assistant's own boundaries.

**Part 1 readback.** After parsing, read Part 1 back whole - contact block, timeline, education, certifications - and again after any later change to a line that prints. The person attests it or corrects it; a parse is not an attestation. Three lines need explicit choices, never defaults:

- **Contact choice.** If more than one email, phone, profile URL, or metro label exists, the person picks which one prints on applications. Only the chosen set prints and only the chosen set is recorded by default; unchosen contact details are not recorded at all unless the person explicitly asks to keep them, marked not-for-applications.
- **Functional role.** An assistant-drafted functional-role line is inferred-unconfirmed until the person confirms its exact wording. Unconfirmed functional roles never print; the exact official title prints alone instead.
- **Certification status.** Each certification carries issuer, year, status (active / in-progress / expired / lapsed / unknown), and expiry or renewal date where one exists. An expired or lapsed certification never prints as current; it prints only with its dates and status plain, in wording the person confirms, or not at all. Unknown status is an open verification item.

These three choices need explicit answers before the lines they govern print - they do **not** gate the seeded-thin form (minimum below). Unresolved at a stopping point, each is named as an open item; the timeline can still be attested as far as known with the choices open.

**Walk unit.** One walk unit is one employer + one official title + one date span. A title change inside an employer is a new unit when the work changed, the same unit with the title change noted when it did not; the person confirms the boundary where it is unclear. Periods between units are timeline gaps: record dates plus a label the person chooses (caregiving, job search, contract work, study), "gap - not discussed" as an open item, or a spoken-only marker. Never invent a gap label, and never silently flatten overlaps or contract periods into the neighbouring job. Whether evidence from outside employment enters the evidence pool is the person's call, recorded when it arises; this module does not assume it either way.

### Walk the jobs, oldest to present

Take one job at a time, oldest first, up to the present. For each:

**"Tell me about this job - what was good, what was bad?"**

Then follow the story with the question guide: what they were hired to do versus what they actually did; the work they are proudest of there; what broke; who else was involved; what numbers exist and how they know them; what they would never claim about that period. One question at a time. Follow energy and specificity; do not march through the bank in order.

As each job is walked, record immediately:

- hard facts and the functional role behind the official title;
- evidence candidates, each tied to that job and marked with its source;
- figures for the numbers ledger, with basis, or marked unverified;
- claim boundaries: what the person did, did not do, led, built, fixed, taught, or merely witnessed;
- concessions and gaps, stated plainly;
- open verification items, inline where they touch an entry and listed together.

Dictated stories are welcome at length. Park dictation verbatim in `dictation-parked.md` under the records location - each chunk dated, pointed at its job or entry, and labeled at the top of the file and on the chunk: "SOURCE ONLY - parked dictation, not approved wording, never ship or copy into an assembly." Do not compress it into resume language while the person is still telling it. Structure after the story lands, then read the entry back for attestation. Parked dictation has a revisit line in `state.md` (date or trigger: next work period, first assembly, a named date); at the revisit the person chooses - attest material from it into an entry, keep it parked with a new trigger, or dispose of it. It is never auto-deleted and never quietly promoted.

## Soft cap: check in, never cut off

Fatigue will set in. Stories also arrive in floods. Both are normal, and the procedure has to fit the person in front of you, not an imagined average.

Set a soft checkpoint at the start, and let the person pick its size in plain terms: "Check in after each job, after a few entries - three, five, you pick - or after a set time?" Record the pick in `state.md`. If they pick none, do not assume a handful means anything in particular: check in at the first job boundary and re-ask the pick there, and whenever answers shorten, repeat, or lose specificity. At the checkpoint ask plainly: **"Keep going, or park it here?"**

- If they are on a roll, keep going. Never arbitrarily cut off someone dictating stories that are in their head; park the dictation verbatim and structure it after.
- If they are done - including days when even basic questions are unwelcome - stop without friction. Deferral is a complete answer.
- Either way, record where things stand in `state.md` immediately: jobs walked, current job, next question or theme, parked dictation awaiting attestation, open items, and what remains. Resuming should be trivial: read `state.md`, read back the stopping point, continue.

Seeded-enough is a valid stopping point at any checkpoint, and the minimum has a name. **Seeded-thin minimum - the whole gate, nothing added:** (1) the current resume is held, or its absence recorded; (2) the timeline is attested as far as it is known, with unknowns, unwalked jobs, and gaps marked open; (3) at least one evidence story is attested entry by entry; (4) boundaries plus open items are named, or explicitly none-yet. When all four hold the form is seeded-thin; below them it is **started**, not seeded-thin or seeded. **What does not gate seeded-thin:** the Part 1 explicit choices - which contact set prints, unconfirmed functional-role wording, certification status - may still be open; an all-deferred or partly open screen may still be open; the brand paragraph may still be undone. Each unresolved one is named as an open item with what would resolve it, and the print rules still bind (unconfirmed functional roles and expired certifications never print as confirmed or current) - but none of them holds the seeded-thin form hostage. An all-deferred screen is seeded-thin at best, and only when that minimum holds. Brand deferred with a trigger the person elicited is their deferral; brand left undone with **no trigger elicited** - they stopped, skipped the question, or never reached it - is recorded in the form notation exactly as `deferred - no trigger elicited, revisit at first Apply or next dataset entry`, labeled **assistant bookkeeping, not a person ruling**: `brand_paragraph` stays `not-started`, no deferral is attributed to the person, and the revisit is the assistant's own bookkeeping trigger. Gaps above the minimum are named as open items, not treated as failure.

**Stopping and closing bookkeeping.** If the person stops - at a checkpoint or mid-answer - closing is the assistant's minimal bookkeeping, not person homework: from what already exists, record the form reached (started / seeded-thin / seeded, with brand deferred noted if applicable), the stopping point, and the open items in the records this side chat owns, then report that checkpoint to main for verification and the `state.md` update. Do not ask extra closing questions, assign the person a list to complete, or hold the form hostage to tidying that can be done from the existing record. Anything genuinely missing is named open, not chased.

## Attestation: entry by entry, never bulk

Attestation is not a signature at the end. It happens entry by entry as the walk proceeds:

1. Read the entry back - approved wording, source facts, numbers, claim boundaries.
2. The person approves, restates, edits, or cuts it. Their words win.
3. Approved wording enters the dataset. Anything not yet approved stays labeled DRAFT and cannot ship in an application. (The DRAFT label sits in the entry heading, exactly as Part 2 below describes; entry status shape is templates-owned in `shared/templates/fact-file.md`.)
4. Unverifiable claims stay marked open, with what would verify them. Nothing ships on an unverified item it depends on.
5. Record attestation per entry: date, channel (chat, voice, shared document, in person), and what was approved - wording, boundaries, figures. An entry with no attestation line is DRAFT whatever its heading says.

**Deliberate, defined.** Attestation is deliberate when the person has seen or heard the exact final wording - not a summary of it - has had the chance to edit, and approves, restates, or edits it. Silence, "sounds fine" said to a summary, a bulk "all good," and approval of an earlier version are not attestation. Any later change to wording, boundaries, or figures needs a fresh deliberate read of the changed text.

### The authoring boundary: they write, you build

One rule governs everything in this document, and it matters more than the file format: the person authors their own material. Their wording, their judgment calls, their voice. The assistant structures, scribes from their dictation, builds assemblies on request, and red-teams what they wrote. You do not ghostwrite for them.

Concretely: when they dictate an accomplishment, you park the dictation verbatim in `dictation-parked.md` as source only. It enters the dataset only when they restate it, edit it, or explicitly approve it. You may tighten grammar in an assembly, but substantive wording comes from them or passes their review word by word. Never upgrade a claim: compression is allowed only where verb strength, hedges, scope, actor, and numbers are unchanged. A compression that changes any of those - stronger verb, dropped hedge, wider scope, different actor, rounded number - is new wording and needs re-attestation, deliberate as defined above, before it ships. The same rule covers summary lines: summary and brand wording live in the fact file, each variant attested there; an assembly never invents a summary the fact file does not hold.

This is not preciousness about voice. It is a defensive measure with two payoffs. First, interviews interrogate the resume. Every line on the page is a promise that you can expand on it for five minutes under questioning - what you did, what you decided, what went wrong. Wording you did not write is wording you cannot fully defend, and experienced interviewers find the seam between a borrowed phrase and a real memory in about two questions. Second, the writing is itself interview preparation. Forcing yourself to state precisely what you did - and where your part stopped and someone else's began - is the rehearsal. Outsourcing it to the assistant outsources the rehearsal too. Hold the line even when it is slower. Especially when it is slower, because that is deadline week, which is when the temptation arrives.


## Seeded enough: the exit

The module is done when the seed exists and is honest, not when the dataset is complete. Two forms pass: **seeded** (the checklist below) and **seeded-thin** (the minimum above: resume held or absence recorded, timeline attested as far as known, at least one attested evidence story, boundaries and open items named, screen gaps explicitly open), each reported to main and labeled in `state.md` by main, with brand deferred noted beside the form when applicable. Thin is a form, not a failure; below the thin minimum the form is **started**, which does not pass.

**Upgrading seeded-thin to seeded.** The upgrade completes the checklist below for whatever the thin seed left open: screen seeded beyond all-deferred (search mode ruled and at least one characteristics, refusal, or limit line confirmed in the person's words, or a ruled-none / seeds-none complete form), numbers ledger started or explicitly none-yet, concessions and open verification items named or explicitly none-yet, and brand paragraph drafted, deferred with its trigger, or still carrying the no-trigger-elicited bookkeeping notation (brand deferred in either form does not block seeded). New or changed entries and screen lines are attested/confirmed by the person entry by entry, exactly as in the first interview; unchanged attested material is not re-attested in bulk. The side chat then reports the proposed form change with evidence pointers to main; main verifies the records and updates `state.md` from seeded-thin to seeded with the date. Until main records it, the form remains seeded-thin.

- timeline attested as far as known, titles exact, functional roles recorded (unconfirmed ones marked, never printed), unwalked jobs and gaps listed open, Part 1 read back whole;
- at least one evidence entry attested entry by entry with date and channel, DRAFT labels only where approval is genuinely pending;
- numbers ledger started - or explicitly none-yet, person-confirmed, revisit at first assembly - every figure with basis and status, retired figures retired with reasons;
- claim boundaries and clean concessions named - or concessions explicitly none-yet with a revisit trigger;
- screen seeded in the config's search section - search mode, title seeds, characteristics, refusals, geography/pattern/travel/relocation, pay stance, factor ranking - or each unseeded part explicitly open/deferred for the board to reconcile back into this home;
- open verification items listed, each with what would resolve it - or explicitly none-yet;
- brand paragraph drafted in the person's words, deferred with a revisit trigger the person elicited, or noted `deferred - no trigger elicited, revisit at first Apply or next dataset entry` as labeled assistant bookkeeping;
- invented examples purged from the live record;
- `state.md` line recorded with date and evidence pointer.

What is missing is named, not hidden. They will get a sense for what is missing as they progress - an application that needs an entry nobody seeded, an interview question with no story behind it, a number nobody can source. Each discovery is written back here immediately. That is how the dataset compounds.
## Seam: what the person hears when this module closes

Say it in substance, in plain words, adapting the form and next step to what actually happened: "That's the fact file in form [seeded / seeded-thin / started] - [plain gloss: e.g. 'seeded, not complete; the gaps are named as open items' / 'the thin minimum: resume held, timeline attested as far as known, one story attested, open items named' / 'started, below the thin minimum, so not done yet']. I'll archive this side chat now. The checkpoint and the form go back to the main chat, where they are recorded and checked against the fact file. Next is [job list / application / resuming this interview / the person's choice] in a fresh side chat when you say go; the open items - [named, brand notation included] - are carried in the records, not in this chat, and resuming reads the stopping point back from there."

## Reference detail

`modules/dataset/reference.md` is in this module's stack (see the loading map in `overview.md`): between-lines/best-worst questioning and screen seeding are basics interview work, so read its sections as the interview reaches them - why no base resume is kept, the questioning detail, seeding the screen in detail, and the grown dataset when that work starts. The basics interview runs from this prompt, the question-guide sections in use, and those reference sections; loading is divided by task, with no ceiling.

Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
