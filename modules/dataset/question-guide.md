# Question Guide: Interviewing a Dataset Into Existence

By Graham Mitchell (AI-assisted), December 2026.

Routing and safety, before the first question: the person talks directly in this dataset side chat for the interview; decisions, checkpoints, `state.md` updates, and verification return to main, and main's brief names that split. Safety labels are only `not-run / unverified / overridden / verified`. If safety is `not-run`, main has already created `config.yaml` (proposed defaults, unverified) and `agreement.md`; call that out at entry and at every look at the config, state the never-record / spoken-only boundary, and proceed warn-and-record on the person's call, reported to main.

Assistant: this guide is an example question bank for `modules/dataset/prompt.md`, not a script to march through. One question at a time, plain language, follow the story. A good answer is specific, in the person's words, and attached to a job, a date, a number, or a scar. "Deferred" with a revisit trigger is a complete answer. "Spoken only" is a complete answer. Write rulings and entries down immediately and read them back entry by entry, recording attestation date and channel per entry. Plain-language scripts, used as written: checkpoint - "Keep going, or park it here?"; attestation - "Here is the exact wording. Approve it, change it, or cut it - your words win."; inferred screen line - "I inferred [line] from [story]. Is that screening law, wrong, or not yet?"; spoken-only - "We can talk about it and I record only that we talked, with the gap left open. Nothing of the content goes in the records."; deferral - "Deferred is fine. When should we revisit - a date, or an event like the first application?" If the person volunteers a pay figure at any point, record it then, labeled as what they said it was, and read it back; never convert current pay into a floor. A template conflict is recorded in `state.md` the same day, templates followed.

Start where the prompt starts: **"Give me your current resume."** Parse hard facts, then walk the jobs oldest to present. The bank below is organized by what each kind of question is for. Reach for the section the story calls for; skip what the person has already answered while telling another story. This interview also seeds the screen - the config search section is part of the dataset started here, alongside identity, evidence, and claim boundaries. The board later reads that screen and reconciles only the gaps screening hits, writing answers back into this home; it never keeps its own copy.


**Load by section.** This guide is an example bank, not a script: read the section for the question in front of you, not the whole guide. Sections: Hard facts: the timeline; The job walk: good and bad; Evidence: making claims provable; Numbers: basis or it does not ship; Between the lines: omissions and honest boundaries; Personality and identity: best and worst; The screen: seeded here, reconciled by the board; Brand paragraph: from their words; Pacing: soft cap, check in, never cut off.

## Hard facts: the timeline

Ask to confirm, not to interrogate. The resume usually answers most of these; your job is catching where it is vague, rounded, or wrong.

- "Walk me through the timeline: employer, exact title, start and end dates. Where is the resume rounding?"
- "What was your official title, and what work did you actually do under it?"
- "Any gaps, overlaps, contract periods, or title changes inside one employer that the resume flattens?"
- "Education and credentials: what is finished, what is in progress, stated plainly? Any certification expired, lapsed, or up for renewal - what date?"
- "What contact details go on applications, exactly as they should appear? If you have more than one email or profile link, which one prints?"
- "Here is the one-line description of the work you actually did under that title: [line]. Confirm it exactly, fix it, or we print the title alone."
- "Between these two jobs there is a gap. What label do you want on it - or should it stay 'not discussed,' or spoken-only?"

Good answer: a timeline the person attests, read back whole (Part 1 readback), functional role person-confirmed in exact wording before it ever prints, certification status and expiry stated, one chosen contact set. One walk unit is one employer + title + date span; title changes and gaps are named, never flattened. Anything remembered rather than documented is marked unverified with what would verify it.

## The job walk: good and bad

For each job, oldest to present:

- "Tell me about this job - what was good, what was bad?"
- "What were you hired to do, and what did the job actually become?"
- "What is the piece of work there you are proudest of? Walk me through it."
- "What broke while you were there, and what was your part in fixing it - or not fixing it?"
- "Who else was involved? Where did your part stop and theirs begin?"
- "What did you build, lead, govern, teach, or operate there? Which of those words is honest, and which would be a stretch?"
- "Why did you leave, in the version you would defend in an interview?"

Good answer: stories with context, constraints, other people, and outcomes. Each story becomes an evidence candidate with source facts and claim boundaries, read back and attested before you move on. Why-left is homed with the role in the fact file, as-of dated, with a revisit trigger. Dictation is parked verbatim in `dictation-parked.md`, labeled source only, with a revisit line in `state.md`. Spoken-only material leaves only the marker and an open gap, content recorded nowhere. What a reference or manager said is labeled a third-party report in source facts or Part 5, never approved wording.

## Evidence: making claims provable

Use when a story contains a claim an application might print.

- "What changed because of that work, and how do you know?"
- "Who saw it happen? Who could confirm it if asked?"
- "What was the before, what was the after, and what else changed at the same time that was not you?"
- "Say the sentence you would put on a resume. Now say the follow-up answer when they probe it."
- "What part of that would you not claim, because you cannot defend it in the room?"

Good answer: approved wording in the person's voice, source facts behind it, and a boundary printed next to the claim. Dictation is parked verbatim as proposed wording; it enters the dataset only when they restate, edit, or approve it.

## Numbers: basis or it does not ship

Use whenever a figure appears, in the resume or in a story.

- "Where does that number come from? Measured, estimated, or remembered?"
- "Compared to what? Over what period? Saved, avoided, or earned?"
- "Who verified it - finance, a dashboard, a manager, nobody?"
- "Is there a rounder, larger version of this figure you have used before? Which one is true?"
- "Any number on this resume you can no longer reconstruct? Should we retire it?"

Good answer: figure with unit, what it measures, basis, period and comparison (per year or one-time, recurring or not, against what baseline), and status - unverified, active, retired, or superseded; only active prints. Unverifiable figures are marked open or retired with the reason recorded; a retired number stays dead because the ledger remembers the decision, and assemblies are checked against retired rows before they are called sendable. No figures yet, person-confirmed, is a none-yet ledger with a revisit at first assembly.

## Between the lines: omissions and honest boundaries

Ask after the walk, or whenever a story opens the door.

- "What's not on this resume that should be?"
- "Which bullet undersells what actually happened? Which one oversells it?"
- "What did you do that never got a title, a project name, or credit?"
- "What do you concede cleanly - skills or experience a posting might require that you do not have, and what is the adjacent evidence?"
- "What are you building now, honestly: current state, evidence so far?"
- "What would a reference say you are great at? What would they warn a manager about?"

Good answer: omissions become evidence candidates; oversells get corrected or bounded; concessions are recorded as data an application can state plainly instead of fogging over, or explicitly none-yet with a trigger. Skills land in the fact file - prove (pointers to entry IDs), building (as-of dated, revisit trigger), concede (adjacent evidence pointer or none) - config skill lines are pointers only. "Building now" lines are as-of dated in the fact file and stop printing as current past their revisit trigger until re-ruled.

## Personality and identity: best and worst

Stories, not questionnaire answers. These seed energizing work, mandate preference, proportions, refusals, and brand raw material.

- "Tell me about the best work experience. What made it the best?"
- "Tell me about the worst. What made it unbearable, exactly?"
- "When work goes well for you, what conditions are present?"
- "Do you do your best work handed a mandate, building your own, or a mix? Give me the scar that taught you that."
- "Builder, governor, fixer, teacher, operator - rough split, and which one drains you?"
- "What would you refuse even at the right money? Named characteristics, not titles."
- "What kind of conflict is normal work for you, and what kind is unacceptable?"

Good answer: preferences with evidence attached. Record identity answers in the config's search section - part of this dataset, held as scaffolding. Graduation needs the person's ruling with its date: energizing work, conditions, mandate, proportions, and unacceptable conflict to standing screening language; claim boundaries and skills to the fact file; brand and summary to the fact file. Destination written and read back first, config line removed at the next config edit, pointer only until then.

## The screen: seeded here, reconciled by the board

Draw these out of the walk and best/worst stories first; ask directly only for what the stories have not settled. Whatever stays unasked or deferred stays open - thin and honest beats complete and invented, and the board reconciles gaps later, back into this dataset/config home.

- "Are you looking for specific job titles, for work that fits who you are whatever it's called, or both? Which titles have you held or would you search for tomorrow - and which sound right but have burned you? Those burned titles go on the excluded list, so discovery skips them."
- "Describe work that fits you without naming a title: what does a good seat carry - mandate, team, budget, building versus running? What makes you lean in, and what makes you close the tab?"
- "Of the things you'd refuse even at the right money, which are hard - screen the role out before we even weigh fit - and which are strong preferences we weigh?"
- "Where can this job physically be? Commute limit in minutes, at the real departure time, by how you'd actually travel? On-site, hybrid, remote - which are real, which are preferences, which are refusals?"
- "Travel: how many nights a month, and where does it become a no? Relocation: no, yes, or under what conditions?"
- "Is there a pay floor below which a role isn't worth ruling on, and a target you'd position against - base salary a year, or total pay a year? Not-yet-ruled is a fine answer - screening notes it, never invents one, and we revisit at your first Apply or first sweep. When should we revisit?"
- "Commute, pay, seniority match, substance of the work, mandate/authority fit - rank what you can. Ties are fine, and ranking only the top is fine. Which wins when two collide? Tell me about a role where two of those fought."

Good answer: search mode, title seeds and title-seeds-out (hints and discovery exclusions, never screening law in fit/both mode), one `screen_for` / `screen_out` characteristics list in the person's words, refusals with the hard subset tagged and stored once in `screen_out`, geography/pattern/travel/relocation as value + unit + basis or not-yet-ruled, pay stance with currency/period/basis or not-yet-ruled with the first-Apply-or-sweep trigger, and a factor ranking in the one five-factor vocabulary, ties and partial rankings valid - all recorded in the config's search section as part of this dataset. Inferred lines stay `inferred-unconfirmed` questions until the person confirms the exact line. Titles-only with characteristics ruled-none, and fit-only with title seeds ruled none, are complete forms, not gaps. An all-deferred screen is seeded-thin at best, and only if the seeded-thin minimum otherwise holds; below that minimum the dataset form is started. Unseeded parts are named open, not papered over.

## Brand paragraph: from their words

Draft alongside the seeding, from the best-work stories, never from adjectives alone.

- "Three sentences: what you do, the strength people hire you for, one proof point. Say it out loud."
- "Which word in that would you flinch at if an interviewer repeated it back?"
- "What claim in there needs a story behind it before it is safe to print?"

Good answer: a paragraph they can say without flinching, every claim survivable under a follow-up, edited by them, homed in the config search section during the basics, graduating to the fact file when it grows up. Deferring it with a revisit trigger - first Apply, first assembly, a named date - is also a complete answer, noted as brand deferred beside the dataset form (started / seeded-thin / seeded), never as a separate form. If no trigger is elicited - the person stops or skips it - do not attribute a deferral to them: note it exactly as `deferred - no trigger elicited, revisit at first Apply or next dataset entry`, labeled assistant bookkeeping, not a person ruling, with `brand_paragraph` left `not-started`. Either notation is a complete stopping state; neither gates seeded-thin. The full build is `library/brand-statement.md`, called when the paragraph needs to grow up.

## Pacing: soft cap, check in, never cut off

Fatigue will set in; stories also arrive in floods. Set a soft checkpoint at the start and let the person pick its size: "After each job, after a few entries - three, five, you pick - or after a set time?" If they pick none, check in at the first job boundary and re-ask there, and when answers shorten or lose specificity. Ask: **"Keep going, or park it here?"**

- On a roll: keep going. Dictated stories at length are welcome; park them verbatim, structure after.
- Done, tired, or not in the mood for basic questions today: stop without friction. Seeded-enough is valid; gaps become open items.
- Either way, closing bookkeeping is minimal and the assistant's, never person homework: from what already exists, record the form reached (started / seeded-thin / seeded, brand deferred noted if applicable), jobs walked, current job, next question or theme, parked dictation awaiting attestation, and open items, then report the checkpoint to main for verification and the `state.md` update. Ask no extra closing questions to earn the stop. Resuming is reading that checkpoint back and continuing.
- Upgrading seeded-thin to seeded later means completing the prompt's seeded checklist for the open parts - screen beyond all-deferred, ledger/concessions/open items named or none-yet, brand drafted, deferred with trigger, or carrying the no-trigger-elicited bookkeeping notation - with new or changed material attested entry by entry, then reporting the form change to main; main verifies and updates `state.md`. Unchanged attested material is not re-attested in bulk.

It cannot be 100% at the start and does not need to be. Missing pieces surface during applications and get written back. Your job is a seed that is honest, attested, and easy to resume - not a complete dataset extracted in one heroic push.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
