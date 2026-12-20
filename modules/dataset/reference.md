# Dataset Reference: Interview Detail and Grown Dataset

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Module reference - in this module's stack (loading map in `overview.md`), read by section as the work reaches it. Basics procedure stays in the prompt; this file carries detail, edge cases, and grown branches. Nothing here overrides the prompt's gate, warn-and-record ranking, or template schemas.

## Safety form, routing, and dataset forms

Safety labels are only `not-run / unverified / overridden / verified`. This module accepts safety `not-run`: main creates `config.yaml` with proposed defaults and renders `agreement.md` before the module starts, the defaults stay unverified and unaccepted, the side chat calls that out at entry and at every look at the config, and work proceeds warn-and-record inside the never-record / spoken-only boundary and the assistant's own boundaries. The person talks directly in the dataset side chat for the interview; decisions, checkpoints, `state.md` updates, and verification return to main, and main's brief names that split. Dataset forms are only **started** (below the thin minimum, not a pass), **seeded-thin**, and **seeded**, with **brand deferred** noted beside the form when applicable. If the person stops, closing bookkeeping is minimal assistant work from what exists - form, stopping point, open items, reported to main - with no person homework and no extra closing questions. Seeded-thin upgrades to seeded by completing the prompt's seeded checklist for the open parts (screen beyond all-deferred; ledger, concessions, and open items named or explicitly none-yet; brand drafted or deferred with trigger), attesting new or changed material entry by entry, and reporting the change to main, which verifies the records and updates `state.md`; until then the form stays seeded-thin.

### Why not just keep a base resume?

Start with the approach almost everyone uses, because it works fine right up until it doesn't. You write a base resume. A posting appears that leans technical, so you save a copy and tailor it. Another posting leans managerial, another copy. Six weeks into a serious search you have five or six versions, and the system quietly breaks in three ways.

First, corrections stop propagating. You fix a date in the technical version during a late-night edit. The other four copies still carry the wrong date, and one of them is the one a recruiter already has. Second, numbers drift. A savings figure is stated precisely in one application, rounded in a second, and rounded differently again in a third - and two of those go to the same employer, whose screening team now has two versions of your own results that do not match. Third, and worst, you lose trust in your own documents. Under a posting deadline you open the folder, cannot remember which copy is current, and rewrite sections from scratch at the worst possible moment: tired, rushed, and re-deciding facts you had already settled.

The failure is structural, not a discipline problem. N copies of the truth will diverge; that is what copies do. The fix is to invert the model: **there is no standing resume document.** The single source of truth is a dataset - one structured file holding everything a resume is allowed to say about you, in approved form. Each application gets its own assembly, a resume built from the dataset for that posting and its reader. You never edit your way to a better resume by editing resumes. You improve the dataset, and every future assembly inherits the improvement.

**Spoken-only.** When the person names something spoken-only, record only a marker, in the entry or timeline place it touches: "[spoken-only - discussed YYYY-MM-DD, content not recorded; gap remains open]" plus a topic label only if the person approves that label's exact words. The content, a paraphrase, and any inference from it are recorded nowhere - not in the fact file, not in parked dictation, not in `state.md` or `log.md` beyond the marker. The gap the marker stands in stays open: an entry that depends on spoken-only content stays DRAFT and cannot ship on that dependence until the person releases it or supplies a recordable version.

**Third-party reports.** What a reference, manager, or colleague said about the person - praise or warning - is hearsay until the person attests their own version. Label it "third-party report - [who, relationship, date heard, channel], not the person's attested claim" and home it in the source facts of the entry it touches, or in Part 5 if no entry exists yet. It never becomes approved wording and never prints as fact; its use is to seed a question, a concession, or a boundary the person then rules on in their own words.

### Ask what is between the lines

After the walk - or whenever a story opens the door - ask what the resume does not say:

- "What's not on this resume that should be?"
- "Which bullet undersells what actually happened? Which one oversells it?"
- "What did you do that never got a title, a project name, or credit?"
- "What number on here could you no longer defend, and should we retire it?"
- "What would a reference say you are great at, and what would they warn a manager about?"

This is where omissions, clean concessions, retired figures, and honest boundaries surface. The person usually knows exactly where their own resume is lying by omission. Ask plainly and record the answer as data, not as a confession to be softened.

### Ask best and worst

Then:

- **"Tell me about the best work experience."**
- **"Tell me about the worst."**

Best yields energizing work, conditions when work goes well, mandate preference, builder/governor/fixer/teacher/operator proportions, and brand-paragraph raw material - as stories with evidence attached, not adjectives. Worst yields refusals, unacceptable conflict, management conditions that fail them, and boundaries they will not cross again, with scars attached.

Record identity answers in the config's search section - that section is part of this dataset, held as scaffolding until each ruled line graduates (graduation rule below) and is literally removed from config. Identity lines and their graduation homes: energizing work, conditions when work goes well, mandate preference, builder/governor/fixer/teacher/operator proportions, and unacceptable conflict graduate to standing screening language in the dataset; claim boundaries to the fact file (entry boundaries and Part 4 level boundaries); skills to the fact file (prove/building/concede, below); brand paragraph and summary wording to the fact file. Until a line graduates, the config search section is its one operative home; after graduation, the destination is, and the config keeps no second copy.

Two dated lines live in the fact file from the start, not in config. **Why-left:** for each role, the defensible version in the person's words, homed with that role in Part 1, marked as-of the date ruled, with a revisit trigger (first interview, a named date) - it is an interview answer, and it goes stale like one. **Building-now:** current skills/projects in progress, homed in the fact file's Building section, each line as-of dated with a revisit trigger; past its trigger it is an open item, not a current claim, and never prints as current until re-ruled.

Draft the brand paragraph from the person's own words alongside the seeding - three sentences, sayable out loud, every claim survivable under a follow-up - or record it deferred **with a revisit trigger** the person elicited (first Apply, first assembly, a named date). With no trigger elicited, record the notation `deferred - no trigger elicited, revisit at first Apply or next dataset entry` as labeled assistant bookkeeping, not a person ruling, and leave `brand_paragraph` `not-started` - never dress an unasked question as the person's deferral. They edit; you do not ghostwrite it.

**Graduation, mechanically.** A config line graduates only on the person's ruling, recorded with its date. Order: write the line into its destination home, read it back from there, then remove the config line at the next edit of the config - a pointer naming destination and date may stand only until that next edit, never as a permanent second home. Destination rule: evidence and claim material to the fact file; screening characteristics, refusals, and limits to standing screening language the board consumes; identity lines as listed above; schedule and check lines are cadence/safety property, not this module's to graduate.

#### Seed the screen

The same interview seeds the screen the board will screen with. It is not a separate criteria record and not the board's property: it is this dataset's account of what fits the person, started alongside identity, evidence, and claim boundaries, and recorded in the config's search section. Draw it out of the walk and the best/worst stories wherever they already answer it; ask directly only for what the stories have not settled:

- **Search mode and title seeds** - looking for job titles, fit, or both (expect both), with named titles recorded as discovery hints, never screening law. Record `title_seeds_out` beside them: titles that sound right but have burned the person, excluded from discovery. In fit/both mode a seeds-out title on a posting is a flag to read carefully, not an automatic screen-out - characteristics still decide - unless the person rules that title hard-out; in titles-only mode seeds-out is a hard exclusion. Two complete forms that are not gaps: titles-only with the characteristics screen explicitly **ruled-none** (dated, in the person's words - blank or deferred is not ruled-none), and fit-only with `title_seeds: none` ruled. Titles-only waives characteristics fit; it does not silently waive hard constraints the person separately ruled (geography, hard refusals, pay floor) unless they waive those too, on the record.
- **One characteristics screen** - `screen_for` / `screen_out`: traits of the work and the seat that fit or rule a posting out, in the person's words. No named role buckets; buckets bias discovery toward shapes already imagined. **Inferred lines:** a screen line the assistant infers from a story is labeled `inferred-unconfirmed`, read back as a question - "I inferred [line] from [story]. Is that screening law, wrong, or not yet?" - and until the person confirms its exact wording it is a question prompt, never screening law: the board may ask about it, never rule a Don't apply on it. Confirmation records date and channel like any attestation.
- **Refusals** - characteristics refused even at the right money, with the scars attached. The person marks which refusals are **hard** (screen out before fit judgment) and which are strong preferences (a factor in the trade). A hard refusal is stored **once**: one line in `screen_out`, tagged as a refusal (tag shape templates-owned), never duplicated as a separate refusals-list truth. **Both-match reconciliation:** a posting matching both `screen_for` and a hard `screen_out`/refusal line is a Don't apply on the hard line, unless the person rules an exception for that posting - an exception changes that posting's decision, not the screen, unless they separately rule a screen change. A preference-level conflict is a factor trade, asked as one. Contradictory screen lines themselves (a trait in both lists) are surfaced for the person's ruling and one line is edited; both never stand.
- **Geography, workplace pattern, travel, relocation** - limits as value + unit + basis, or `not-yet-ruled`: commute in minutes at a stated departure time by the actual mode; travel in nights per month (or percent, with the basis stated); geography as named area or radius with unit. A bare number with no unit or basis is unfinished, and the assistant asks once for the unit rather than assuming one.
- **Pay stance** - floor and target if ruled, each as value + currency + period + basis (base salary per year, total compensation per year - the person says which; never assume). `not-yet-ruled` is a complete, honest answer, noted and never invented around, with a revisit trigger: the first Apply ruling or the first sweep/clear-out, whichever comes first. **Volunteered pay:** if the person volunteers a floor, target, or current-pay figure at any point, record it immediately with date and channel and read it back, labeled as what they said it was - current pay is never silently converted into a floor.
- **Factor ranking as language** - one vocabulary, used identically here, on the board, and in examples: **commute, pay, seniority match, substance, mandate/authority fit**. Ranked in conversation with a story attached; never per-record scores. Ties are valid, and a partial ranking is valid - rank the top, leave the rest tied or unranked; unranked means unranked, not zero and not last.

Thin-seed honesty applies here exactly as it does to evidence: whatever was not asked, not answered, or deferred stays open or deferred with a revisit trigger - never filled in to look complete. If every screen part is deferred or unasked, the form is seeded-thin at best - and only when the seeded-thin minimum otherwise holds, otherwise started - reported to main for `state.md`; seeded requires a screen with at least search mode ruled and one characteristics, refusal, or limit line confirmed in the person's words (or titles-only ruled-none / fit-only seeds-none as above). A thin screen is usable; the board module reconciles the gaps screening actually hits and writes the answers back into this dataset/config home. The dataset is a living record: fit calls on the board are evidence for sharpening this screen, so the system learns them through use, not only through this interview - but a screen change itself always needs the person's ruling on the exact new line, with the decision examples shown. Decision reasons never silently rewrite the screen. What must never happen is a second, board-local copy of the criteria drifting away from this one.

## Where this goes: the grown dataset

Everything below is the mature form the seed grows into. It is reference for where entries, numbers, and boundaries end up - not a completeness demand on the seed. Read it when the seed needs more structure, and at tailoring time.

### Honest boundaries live inside the dataset

Most resumes overstate by accident, not by intent: a bullet written for one posting implies slightly more than you did, gets copied into a context where the implication grows, and you end up claiming something you would never say out loud. The dataset model prevents this by recording gaps as data, in three forms.

**Claim boundaries on evidence entries.** Every significant entry carries not just what it claims but what it does not claim. If you led the rollout of a system that others built, the entry says so in its boundary field: led adoption and redesign; did not build. An assembly built from that entry cannot accidentally promote you to builder, because the limit is printed next to the claim wherever the entry travels.

**Clean concessions.** When a posting requires something you do not have, the dataset already knows it, and the application concedes it directly - "I do not have X; here is the adjacent evidence" - instead of a paragraph of fog designed to make the reader not notice. Conceding cleanly is faster to write, safer in interview, and reads as confidence rather than weakness.

**Retired figures.** Some numbers should never be used at all: a savings estimate whose basis you can no longer reconstruct, a scope figure from a decade-old project remembered generously. The dataset does not just delete these. It retires them, with a note recording that the figure existed, was withdrawn, and why. A deleted number gets re-invented from memory six months later. A retired number stays dead, because the ledger remembers the decision.

### The six parts

Keep the dataset as one document (Markdown works well) with six parts. Parts 2 and 3 grow entry by entry; do not try to complete them all at once.

### Part 1 - Hard facts

The facts that never change shape between assemblies:

- Contact block: name, metro area (not full street address), phone, email, profile URL.
- Full employment timeline: employer, official job title, start and end dates, for every role. Titles are stated exactly as held; nothing in any assembly may contradict this record.
- Titles versus functional roles: an official title and the function actually performed are often different things - a title can come from a reorganization or a leveling system that does not describe the work. Part 1 records both: the exact title, and a one-line functional role describing the work you actually did (for example, title "Program Lead," functional role "Platform architecture and governance"). Assemblies may print the functional-role line under the title, because the resume describes the function performed. Assemblies may never rename the title itself.
- Education: institutions, credentials, and in-progress programs with status stated plainly.
- Certifications pool: every certification you hold, in one pooled list, with issuing body and year. The pool is not printed wholesale; the assembly rules in Part 4 decide, per posting, which certifications enter which assembly. Pooling prevents a strong certification going unused because it lived in an old resume version.

Rule: if a fact is not in Part 1, it does not go in an assembly. If a Part 1 fact changes (a certification earned, a program completed), update it once and every future assembly inherits it.

### Part 2 - Evidence pool

The heart of the dataset: your career evidence as numbered entries (E1, E2, ...) - one per discrete piece of work: a system designed, a program led, a framework built. Each entry has six fields:

- **Title:** a short name, used as the heading when the entry appears in a Selected Work section.
- **Approved wording:** the exact text that may be printed - one to three sentences or a short bullet cluster. It is the only wording an assembly may use for this entry; light compression for space is allowed, expansion is not.
- **Source facts:** the fuller record behind the wording - context, constraints, dates, who else was involved. Retained so interview answers and rewording start from the record, not from memory. The wording is a compression of the source facts, never an addition to them.
- **Used in:** the actual postings this entry has served - employer, posting, date assembled or submitted - never posting kinds or categories. It is a record of use, not a prescription; wording variants are allowed only if each is recorded and approved.
- **Attestation:** date and channel of the deliberate read that approved the current wording (above). Entry IDs (E1, E2, ...) are **never reused**: a cut, merged, or retired entry keeps its ID as a pointer to what replaced it or why it died, and the next new entry takes the next unused number.
- **Claim boundaries:** an explicit statement of what the entry does NOT claim - led the rollout but did not build the system; designed the framework but operationalization was partial; ran the evaluation but no outcome had landed when the role ended. Boundaries bind every assembly and interview answer drawn from the entry.

An entry whose wording is drafted but not yet approved is labeled DRAFT in its heading. DRAFT entries cannot ship; the label comes off only when you approve the wording in a deliberate read, as defined above, not in passing.

**Concessions and skills live here, in the fact file** - Concede section, Building section, and prove-pointers to entry IDs. Config `skills_prove` / `skills_building` / `skills_concede` lines are scaffolding pointers only: each points at a fact-file entry or section, or says "no entry yet - open." A skill claimed as proven with no entry behind it is an open item, not a fact.

### Part 3 - Numbers ledger

Every quantified figure you use anywhere lives in Part 3, exactly once, in its approved form: the figure with its unit, what it measures, its basis (how it was derived or confirmed), its period and comparison (per year or one-time, recurring or not, compared to what baseline), the entries using it, and its status. Figure status is exactly one of: **unverified** (basis not yet established; never prints), **active** (attested; the only status that prints), **retired** (withdrawn, with reason; never prints again), **superseded** (replaced by a named newer row; never prints). The ledger exists because numbers drift: a figure recalled in an interview becomes a slightly larger figure in the next resume. Holding each figure in one place kills the drift - assemblies copy figures from the ledger verbatim. When a figure is found wrong, unverifiable, or no longer defensible, mark it retired (see above) and reword the entries that used it from source facts. Any figure not in the ledger does not appear in an assembly; every figure in an assembly must trace to an active ledger row. Before an assembly is called sendable, check it against the retired and superseded rows explicitly: a retired figure or retired entry ID appearing anywhere in the assembly fails the check (`claim-traces-to-fact-file` and `no-invented-numbers` in `shared/proof-checks.md`), and the line is removed or reworded and re-attested, never argued through.

### Part 4 - Assembly rules

Global rules:

- **Page limit:** state one and hold it (two pages is a workable default). If an assembly overflows, cut entries; never shrink type or stretch margins.
- **Showroom and ledger structure:** the resume has a Selected Work section (the showroom) and an Experience section (the ledger). The showroom carries the full approved text of the chosen entries. Experience lists each role with scope and outcomes, and for any item whose full text sits in the showroom, the role block carries one pointer line naming it - never the full text twice.
- Past tense for ended roles; separators, date formats, and section order are fixed here, so assemblies look uniform.

Per-posting rules. Companies hire for what they need, not against a pre-defined outline of you, so there are no standing variants of the resume. Each assembly starts from two calls, recorded in its notes:

- **Reader call:** who reads this first, what they know cold, and what they asked for. On a mixed posting, the first screener governs: the document must survive its first reader. The showroom title, evidence ordering, certifications printed, and summary wording all follow from this call, strongest-matching first. A screener reads the top entries; order is a decision, not an accident.
- **Claim boundaries:** what you can and cannot honestly claim at each level and kind of role, settled once and recorded here (for example: led the migration program yes, unqualified; designed the target architecture not demonstrable - I ran the program, I did not draw the blueprint). Boundaries bind every assembly; they are the one part of tailoring that is never improvised per posting. **Precedence:** an entry's own claim boundary (what that entry does not claim) and a Part 4 level/kind boundary (what level of claim is demonstrable at all) both bind, and the more restrictive governs. A level boundary never expands an entry past its own boundary, and a strong entry never overrides a level boundary. Where they conflict, the assembly uses the narrower reading and the conflict becomes a Part 5 item for the person's ruling; neither boundary is edited to resolve it silently.
- **Precedent records:** submitted assemblies and their settled forms are kept as history and evidence, retained as sent under `assemblies/` in the records location, each pointed at from the assembly log, frozen - never edited after sending. A precedent shows what was sent and what worked; it is never a default, a template, or an argument for keeping a form. Each document is judged on its merits for its reader alone.
- **Always out:** items excluded from every assembly until a stated condition is met - a portfolio link until the portfolio is ready to be judged, personal projects that read as claims about an employer, any retired figure. Each always-out line carries its release condition, a revisit trigger or date, and an owner; a line with no condition stays out and is reviewed at its trigger, never released by drift.

### Part 5 - Open calls and [VERIFY] items

Part 5 lists the questions that gate future assemblies: unsure facts, pending wording decisions, scope questions only you can settle. Each item carries the question, why it matters, which entries or assemblies it gates, an explicit owner - a named person, usually you, or the assistant for a named research task, never blank and never "us" - and a due context (a date, or an event such as "before the first governance assembly"). The binding rule: nothing ships on an unverified item it depends on. If an assembly would use an entry whose key fact sits under a [VERIFY] item, resolve the item first or build without that entry. The item is also marked inline in the entry it touches, so the dependency shows from both directions. On resolution, record the answer and close the item with its date.

### Part 6 - Assembly log

One entry per application assembly, appended when it starts and closed with its outcome: posting, reader call, evidence led, dates built and submitted or deferred. Shape and outcome values live in `shared/templates/fact-file.md` and `shared/templates/checks-log.md`.

### Operating rules

- **You review every assembly before submission.** The assistant builds; you read the actual document, not a summary of it; nothing submits before your read.
- **Improved wording is written back.** Any work that produces better wording ends with the dataset updated immediately - entry wording, ledger rows, Part 5 resolutions - not "later." This is the step that makes the whole system compound.
- **Tailoring answers are research assets.** When a screening question or a tailoring conversation draws out a substantive answer from you (why you fit, where your limits are), file it in the dataset or research layer immediately, under the relevant entry or employer - never leave it living only in a chat transcript or a task comment, where it will be asked again in three weeks.
- **One interview prep file, with a section per employer,** accumulates the questions each application asks and your ruled answers as you tailor and interview there; each employer's section becomes its interview-prep base. (The original build started with a separate Q and A file per employer and consolidated: one file is easier to keep current, to search, and to hand to your assistant as context.) Build the base before the first interview, not during it: foundational stories drawn from attested evidence entries (the problem, your part, the outcome, the number where one exists); the why-left lines homed with each role in Part 1 (above), reused verbatim rather than re-derived under pressure - the prep file points at them, it is not a second home for them; and a short spoken pitch, drilled aloud and timed, revised until it lands inside the time a real answer gets. Prep answers trace to evidence entries like resume claims do; a story that cannot be defended in the room does not go in the file.
- **Live editing rule.** You will often edit an assembly live in a shared document while the assistant works. Agree before the first collision: your working copy wins, always; the assistant announces before replacing a shared document, pulls your finished version as canonical, and reconciles before uploading.
- **Assembly log.** One line per assembly: which posting, which reader call, which evidence items led, when built, when submitted. The log is what the board's aging check reads to know work has started.

### The record shape

The fact file's shape - the seed form, the grown six-part form, and the worked examples - lives in `shared/templates/fact-file.md`, the single schema home. This module describes procedure only; if this file and `shared/templates.md` ever disagree about shape or field names, `shared/templates.md` wins and the conflict gets reported and fixed, never silently followed.


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
