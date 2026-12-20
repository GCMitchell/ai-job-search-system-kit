# The Founding Interview: Deeper Question Bank

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - the deeper question bank behind `modules/dataset/question-guide.md`. Called when a dataset section needs more than the guide, when real postings keep contradicting the screen, or when a material change reopens the interview. It is a bank, not a gate: nothing here must be completed before other modules run, and a thin dataset seed with gaps explicitly open is a valid state the board reconciles as real roles demand answers.

The dataset interview seeds who the person is and what fits them. This bank exists for the questions underneath those answers - the criterion nobody listed. One shape it takes: a senior leader searching by titles near her old title finally says, reacting to a lukewarm posting, that she does her best work given a mandate - a defined remit, decisions hers to make, an outcome she owns - and wilts where the job is wandering the building persuading people to let her help. That one sentence re-aims the search toward a whole class of roles her title search never surfaced. The soft questions produce the hardest filters. Leave room for that sentence.

## How to use the bank

- Adapt, do not march. One question at a time, follow the story, stop at the agreed checkpoint (recorded in `state.md`, Interview checkpoint). Skipping, deferring, and naming anything spoken-only are complete answers at any point, without explanation.
- Answers about fit write into the dataset home - config search section and fact file. The board reads the screen and reconciles gaps back into that home; it never stores its own copy.
- Safety defaults are the pair's business and live in `modules/safety/prompt.md` and `modules/safety/security-defaults.md`. They are strongly recommended before sensitive history is collected; if the person chooses otherwise, warn plainly, record the choice with its date, keep the safety form `not-run` and called out (proposed defaults stay marked unverified in the agreement), and proceed. This bank does not re-ask pair behavior.
- Every ruling is written down immediately, where it lives. A decision left in chat scrollback will be lost or re-argued. "Not yet ruled" is a normal recorded state with a revisit trigger, not a gap to nag about. Every theme asked is entered in the asked record (`state.md` checkpoint) with its outcome, so a resumed interview never re-asks what was answered, parked, or named spoken-only.
- Early answers will contradict later ones. That is calibration working, not inconsistency to hide. Record the change and the date; the screen sharpens.

## Energy and texture

- In your last role, which work left you energized at the end of the day, and which drained you? Specific tasks, not categories.
- What did you like about the job, and why did it work for you? Push past content into texture: "the work was meaningful" is a start; "I liked being the person the room looked at when something broke" is a criterion.
- What did you dislike - and was the problem the work itself, how it was assigned, or the environment around it?
- When your work went well, what were the conditions? Who asked, how was success defined, how much ambiguity was there?
- Describe the best and worst managers you have had. What does that tell you about environments to screen for and screen out?

## Identity-level fit

- How do you work best: with a clear mandate, asked to lead and accountable for an outcome - or by finding where help is needed and building your own mandate? Both are legitimate; they point at different jobs.
- Who are you when working well - builder, governor, fixer, teacher, operator - and in what proportions do you want a role to mix them?
- What kind of conflict is acceptable in a job, and what kind makes you leave?
- What work would you do again tomorrow even if nobody praised it? What work do you never want to be hired for again, however good you are at it?

## Refusals, constraints, and life context

- What roles would you refuse even at the right money? Name characteristics, not just titles. A search that only knows what you want fills the board with attractive wrong answers.
- Geography at real departure time, workplace pattern as preference or hard line, travel load with overnight counted honestly, relocation on the table or not - only the depth the dataset guide did not already settle.
- What in your life shapes this search - family, coverage deadlines, finances, caregiving, a partner's job? The assistant needs the constraints real deadlines hang off, not every detail. Anything spoken-only stays spoken-only.
- How many hours a week can this search actually get, in a bad week as well as a good one?

## Money positioning

Ask lightly, once, when trust exists; `not-yet-ruled` is a complete answer and screening notes the deferral rather than inventing a floor.

- Is there a hard floor below which you will not go regardless of role, distinct from a target? Either may stay unruled until a real posting forces the question.
- What besides base pay changes the math - bonus, equity, benefits, a partner's income timing?
- How a number gets stated on an application form is decided once in `modules/application/prompt.md`; this bank does not restate that rule. The interview's job is only to learn what the person values and refuses, so the form rule has honest inputs.

## Skills, evidence, and honest boundaries

- Three columns: skills you have and can prove, skills you are building, gaps you will concede plainly in an interview. The third column becomes the honesty boundary everywhere else.
- Credential gaps: for each, hard screen an automated filter enforces, or soft preference a human can waive? What evidence could change the answer? Rule once, record it, stop re-litigating per posting.
- What proof exists - documents, outcomes, numbers with their basis, people who will vouch? What do you claim that you cannot back up yet? Note experience held in substance but not in title; the search aims at roles you can win and keep.

## The feedback loop

The screen is a hypothesis; real postings are the test. Every fit call - Apply, Don't apply, not-yet - with its reason is calibration data, written back into the dataset screen. Patterns emerge that no interview produces: rejecting every role whose core is hands-on production in a skill listed as "building," lighting up at formal authority regardless of title. The assistant notices the pattern, names it, and proposes amending the screen; the person rules. Fit calls are a hygiene and learning mechanism: each ruling is recorded data meant to sharpen the screen. This bank is where you return when the pattern needs words.

## Markers, checkpoint, triggers, and the pattern threshold

**Spoken-only marker.** When the person names a topic spoken-only, the record carries only the marker: the topic class is added to the never-record list (`agreement.md` / config `spoken_only_topics`) and the asked record notes `[spoken-only topic - not recorded]` with the date. The content is never written, summarized, or paraphrased anywhere - including `log.md`, the fact file, and this checkpoint. If spoken-only content was written before the person named it, it is deleted from every record that carries it and the deletion (not the content) is logged as a correction.

**Checkpoint home.** The interview checkpoint lives in `state.md` (shape in `shared/templates/state.md`): stopping point, parked dictation awaiting attestation, and the asked record - theme or question, date, outcome (`answered` / `parked` / `spoken-only` / `not-yet-ruled` with revisit trigger). Resuming reads the checkpoint first; a theme with an outcome is not re-asked unless a trigger below reopens it.

**Reopen triggers.** Return to this bank when: a material change lands (new constraint, coverage deadline, household change); real postings keep contradicting the screen; a `gaps_open` question cannot be answered from the seed; or the person asks. The trigger that reopened it is recorded in the checkpoint, so the return has a reason on file.

**Pattern threshold (proposed).** The assistant proposes a screen amendment when the same characteristic explains a proposed **three** fit-call reasons in a row, or three `gaps_open` hits - proposed, not ruled; the person may set the number higher or lower, and the operative value is recorded with the screen. Below the threshold, reasons accumulate silently in `decision_notes`; at it, the pattern is named with its evidence and the person rules. A pattern asserted from one vivid posting is an anecdote wearing a rule's clothes.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
