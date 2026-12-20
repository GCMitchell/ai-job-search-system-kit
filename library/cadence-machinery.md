# Cadence Machinery: Grown Rhythm and Checks

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - grown cadence machinery, called when the person chooses a grown schedule item or pain shows up. Basics and the schedule table live in `modules/cadence/prompt.md`.

### Missed-source stock-take - grown

**What it does.** Ask where roles the person liked actually came from, which employers keep appearing that nobody registered, which channels produce volume without a single Apply. Mine aggregators for candidate employers, never postings. Expand reach deliberately, with the person. Channels earn their place by distribution - different employers, not more volume. Mechanics: `modules/board/prompt.md`, self-improvement loop; grown registry/refresh detail in `library/board-machinery.md`.

**Reads:** decision reasons and sources, discovery source list. **Produces:** new sources registered, dead channels named, reach expanded on purpose.

**Recommendation:** monthly, or after a few refresh cycles once a channel is added. **Tightening** (weekly): gaps close fast; yield numbers too small to read, and churn replaces learning. **Scooting out** (quarterly): a missing distribution stays missing for a season of postings. **Manual fallback:** one question at the planning pull - "where did this week's good roles come from, and what haven't we looked at?" When rooms matter - conferences, meetups, association gatherings where people actually are - `library/event-scan-primer.md` is the grown companion to this item.

### Dataset and screen review - grown

**What it does.** Re-read the dataset against recent decisions: gaps applications keep hitting, screen characteristics the reasons have sharpened or contradicted, claim boundaries still honest, brand paragraph still sayable. Write-backs land in the dataset home; the board stores no copy.

**Reads:** fact file, config search section, recent decision reasons. **Produces:** dataset updates, open items closed or re-dated, screen sharpenings.

**Recommendation:** monthly. **Tightening** (weekly): dataset never drifts far; review becomes ritual with nothing new to decide. **Scooting out** (quarterly): stale claims and a stale screen quietly misdirect tailoring and discovery. **Manual fallback:** review whenever an application surfaces the same gap twice. When a skill gap keeps binding - postings repeatedly naming something the dataset concedes - `library/learning-thread.md` is the grown companion: a deliberate thread for closing it, not a vague intention to study.

### Owner review - grown

**What it does.** Validate the fit between the system and its owner, which decays on its own schedule. Bring counts a person can follow - postings surfaced and ruled on, applications sendable and sent, reports delivered - what it cost them in decisions and time, and what looks unused: reports never opened, scans always skipped, checks that never fired. Silence is evidence; name it. One question at a time per candidate: keep it, change it, or stop it? Stopping is a normal answer, recorded and effective immediately. Nothing asked for upfront is a contract. The assistant proposes, the person rules; the review never quietly reconfigures anything, and the review itself is subject to review.

**Reads:** run logs, decision counts, the schedule table as actually configured. **Produces:** keep/change/stop rulings recorded in the standing schedule/task home (config only until that line graduates and is removed).

**Recommendation:** monthly, or whenever a component has run long enough to judge. **Tightening** (weekly): drift caught early; the review becomes the noise it exists to remove. **Scooting out** (quarterly): unused machinery runs on week-one say-so for a season. **Manual fallback:** person can call it anytime; assistant brings the counts.

### Evening reset - grown

**What it does.** The day's closing half. Unfinished work does not quietly become overdue: **if the person has granted auto-roll in `agreement.md`** (proposed until granted; no grant, no automatic rolls - unfinished work surfaces as a decision instead), high-priority tasks due today roll to tomorrow automatically within the granted roll count, each roll commented and verified by read-back; deadline-day submissions never roll past their close - they surface that night as a decision with the close time named; calendar blocks never move on this authority; lower-priority items wait for the person's word with a recommendation attached; anything unfinished three evenings running (proposed starting count; the granted count in `agreement.md` governs) becomes a decision regardless of priority. Mechanics run on rules, judgment runs through the person, nothing ages silently.

**Reads:** today's tasks live, deadlines. **Produces:** rolls reported as fact, decisions surfaced, escalation count visible.

**Recommendation:** weekday evenings once daily volume makes mornings start with archaeology. **Tightening** (adding midday): same-day recovery; interruption cost. **Scooting out** (weekly reset at the planning pull): cheaper; overdue items age a week before anyone rules on them. **Manual fallback:** Friday reset inside the planning pull.

### Plumbing and context check - grown

**What it does.** Verify the machinery's own hygiene under the build architecture in `overview.md`: the person working directly in each module/resume side chat, main holding decisions of record, checkpoints, state, and verification rather than carrying build detail, one fresh side chat per module and per resume build, active build chats named in `state.md`, no build chat crossing its seam or bloating with tens of thousands of tokens of stale context, archived predecessors harvested before archiving, references pointing at current files, one operative home per rule with no duplicated copies drifting apart, scheduled jobs carrying their full rules in their own bodies. Application builds are the usual bloat source; `modules/application/prompt.md` carries the local safeguards.

**Reads:** `state.md` build-chat index, chat list with ages/lengths where the platform exposes them, scheduled job definitions, module files. **Produces:** cycle recommendations to main, archives after harvest, reference fixes, duplication named and collapsed to one home. A build chat that is old, long, token-bloated, or past its seam is flagged before new work is briefed into it; continuing anyway is a recorded person override, not silent drift.

**Recommendation:** monthly, and at every module seam. **Tightening** (weekly): bloat never compounds; mostly reports nothing changed. **Scooting out** (quarterly): stale references and duplicated rules misdirect work for months. **Manual fallback:** check whenever a chat feels slow or an answer cites a rule nobody can find.

## Task discipline, scars, schematic, coverage, and change control

None of what follows is a basics requirement. It is how the rhythm scales once volume arrives, retained so the shape is known before it is needed. Adopt each piece when its absence starts costing decisions - the scar rule - not before.

### Task discipline

Three rules keep a task list honest at scale. **Every task explains itself:** a few sentences of context - what it is, why it exists, what done looks like - plus a link to the record it serves. Bare titles rot within a week. Canonical records never attach whole to a task app; a task holds a pointer and a redacted excerpt, not the record itself. **The task app is a queue, never the record:** decisions and facts live in the canonical stores - role facts in the job list, evidence in the fact file, pair behavior in the agreement. A decision made anywhere is written into its canonical store immediately; the task merely points at it. **Backlog stays undated on purpose:** artificial deadlines train people to ignore due dates. Real external deadlines carry their true date; everything else surfaces in the planning pull, marked [undated-by-decision] with a one-line reason so deliberate and forgotten stay apart. And whenever a due date is set or changed, verify it by reading the task back through a different query than the one that set it - task APIs report success loosely.

### The five scars

**Scar 1: Status drift.** The person closes tasks in their app; the assistant works from notes and memory; within a week the two disagree and finished work gets reported as overdue. The cost is trust: a list you do not believe is worse than no list. Fix: before presenting any task as open or overdue, read live state in that same turn; batched check-ins combine inbox triage with task state so one pass answers "what arrived" and "what is due" together.

**Scar 2: The undated deadline task.** A high-priority task whose description says "posting closes Friday" but carries no due date is invisible to every due-date view, and the deadline passes in silence. Fix: a deterministic scan flags open, undated, high-priority tasks containing deadline language, exempting only [undated-by-decision] markers. Test it both ways - clean list passes silently, one planted violation gets caught. A check never seen to fail is assumed broken.

**Scar 3: The false ALL OK.** A watchdog checked mail freshness and reported ALL OK while the poller fetching mail had not run in ten hours; the inbox was quiet because it was dead. Fix: the actor writes its own heartbeat every cycle, and the health check fails if the heartbeat is missing or stale, regardless of downstream data. A health check must test the actor's proof of life, not the freshness of what it last touched.

**Scar 4: Decided but not submitted.** Apply decisions sat while posting windows closed, because nothing watched the gap between "decided yes" and "sendable, with a send-or-defer decision recorded." Two good roles expired that way. Fix: the Apply aging check (`library/board-machinery.md`), exemptions as explicit markers, submission counting only via its dated stamp. Decisions feel like progress and are not.

**Scar 5: Process drift.** Machinery built from early scars ossifies as the search changes shape; jobs run, reports arrive, nobody asks whether they still earn their place. Fix: the owner review and missed-source stock-take above - scheduled self-skepticism with no teeth. The system changes only by the person's decision.

### The schematic

The original build's full inventory, one line each. **Reference only, not authorization - every row is proposed machinery** until the person adopts that component by ruling, recorded with its schedule choice; an unadopted row authorizes nothing and its absence is not a gap. Every component requires its own explicit go and, where it touches an account, the connection gate in `modules/safety/security-defaults.md`. Email stays disconnected by default and outside the basics; the starter self-check is read-only and repairs nothing. Any fuller watchdog repair authority is enumerated narrowly in writing - never record content, decisions, submissions, connections, manifests, or external sends - and every repair is logged and reported.

| Component | Cadence | What it does |
|---|---|---|
| Board refresh | Every 48 hours | Re-verifies Apply and not-yet postings against employer sites; stages, validates, publishes atomically; closes only on explicit statement for that exact requisition |
| Morning check-in | Weekdays, early | Inbox triage, today's tasks read live, deterministic checks, anything needing the person before the day starts |
| Midday and evening checks | Weekdays | Inbox since last check, overdue items, tomorrow's hard deadlines; silent only when coverage is complete |
| Weekly planning pull | Weekly | Assistant proposes the week from records; person refines; reminders set only after agreement |
| Events scan | Weekly | Newly announced events in field and area, deduped against recorded attend/pass decisions, ranked; never registers or buys |
| Workflow review | Weekly | Proposes process changes with reasons; never applies its own suggestions |
| Nightly watchdog | Nightly | Full deterministic check suite, pass or fail reported either way; repair authority only as enumerated above |
| Monthly maintenance check | Monthly | Verifies custom-code hash manifest and dependency drift; read-only, reports, never updates |
| Undated-deadline scan | Inside morning check | Flags undated high-priority tasks with deadline language and no [undated-by-decision] marker |
| Apply aging check | Inside refresh | Flags Applies near deadline without sendable application plus send-or-defer decision, or waiting a week without assembly |
| Heartbeat health check | Inside checks | Fails if any scheduled actor's heartbeat is missing or stale; quiet output and a dead actor look identical otherwise |

Two properties worth copying exactly: checks are layered - small scans inside the morning check, the suite again nightly, a monthly job watching the layer that watches everything else - and several components exist purely to verify other components.

### The coverage rule

Every check follows one reporting law: **a check asserts its own coverage, and a failed read is reported as failed coverage, never as "all quiet."** If a search truncates, an API read fails, or a page will not load, the report says which source failed and what window is uncovered. Silence is a specific claim - "I read the whole window and nothing in it needs you" - and must never mean "I could not read the window." A system that reports quiet when it is blind spends trust exactly where it can least be afforded. The same law applies to writes: after any consequential change, read the resulting state back through an independent route before calling it done.

### Change control, briefly

If the assistant writes code - helper scripts, connectors, check tools - that code gets the same anti-drift treatment as data. Keep a hash manifest over every custom file; any mismatch stops the run that depends on those files. Regenerate the manifest immediately after any intentional edit; an edit without one reads exactly like corruption, which is the point. Scheduled jobs carry their full rules in their own bodies, not in memory or a chat nobody can find later - when context resets, the job still says what it is for, what it may touch, and what it must never do. Repair authority, if granted, is written with edges: enumerated mechanical repairs only, never record content, decisions, submissions, connections, or external sends; unclear intent escalates; every repair logged and reported; never regenerate a manifest to make a drift warning go away. Hiding drift is the one failure this layer exists to prevent.

## Grants, priority, deadline words, and machinery homes

**Auto-roll authority is the person's grant, left to them.** The evening reset rolls nothing automatically until `agreement.md` carries an auto-roll grant: granted date, which tasks it covers, and a roll count (proposed starting point: a task rolls three evenings, then becomes a decision; proposed until ruled - a pacing default the person rules, not a limit on recording unfinished work). Whether to grant it at all, and at what count, is the person's call - this document proposes the shape, never the authority. Rolls past the granted count, deadline-day submissions, and calendar blocks never roll on this grant.

**Priority, defined.** "High-priority" means the person marked it so - a priority field or label they set, or an outcome named in the week's agreed plan (`plan.md`). The assistant may propose priorities; it never assigns the priority that then authorizes its own automatic actions. A task with no person-set priority is ordinary priority, however urgent its title sounds.

**Deadline lexicon.** The undated-deadline scan flags open, undated, high-priority tasks containing deadline language from a stated list - proposed starting list: *deadline, closes, closing, due, expires, expiry, last day, by [weekday], submit by, apply by* - recorded with the check in `checks.md` so the scan's coverage is inspectable, and extended only by ruling or a missed-deadline incident, logged. `[undated-by-decision]` with its one-line reason remains the only exemption marker.

**Homes.** Heartbeat and last-run for every scheduled actor: `checks.md`, one row per actor, and nowhere else (config carries no `last_run` copy). Hash manifest over custom files: `manifest.md` (shape in `shared/templates/grown-records.md`); `no custom code` is its explicit empty form. Repair authority: enumerated in `agreement.md` (none until granted); every repair a `repair` entry in `log.md` with read-back. Schedule choices: config cadence section until each graduates to its scheduled job or task home, pointer updated in `checks.md`. The schematic table above is a proposed inventory, not a schedule: adopted components are the ones with a recorded schedule choice plus the person's explicit go to create that job, task commitment, or account (choosing a schedule alone creates nothing), and reports name coverage from that record, never from the table.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
