# Template: `fact-file.md` Career Evidence

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `fact-file.md` - career evidence seed [private]

Audience: internal; only approved wording ships outward, into applications. **Form:** `not-run` before the dataset module starts; then exactly one of `started` (interview begun, seeded minimum not yet met - never a settled form), `seeded-thin` (minimum met: resume held or absence recorded, timeline attested as far as known, at least one attested evidence story, boundaries/open items named; an all-deferred screen is seeded-thin, never seeded), `seeded` (exit evidence in `modules/dataset/prompt.md` holds), or `deferred` (with revisit trigger in `state.md`). The form line, what is missing for the next form, and the open items that gate upgrading are recorded in the file itself (below), so upgrading is a named path, never a relabeling. Attestation is **per entry**: every evidence entry and every numbers-ledger row carries its own attested date (or `DRAFT` status) and its source named with a date. The file-level attestation line covers the hard facts as of its date; it never covers entries added later. A `DRAFT` entry carries `Status: draft`, the date drafted, and - when the person approves it - `Status: approved`, the approval date, and the channel approval was given in (chat, in person, document edit). Draft entries cannot ship; approval of one entry is never bulk approval of its neighbors.

```markdown
# Fact File - [name]
Data class: private. I attest these claims are mine and I can defend them.
Form: [started / seeded-thin / seeded / deferred: trigger] - since [date].
Updated: [date]. Hard facts attested: [date / not yet]. Evidence entries
and ledger rows are attested entry by entry, below.

## Upgrade path - what the next form needs
- Next form: [seeded-thin / seeded / grown form / none - seeded]
- Missing for it: [unwalked jobs, unattested entries, ledger, boundaries,
  screen gaps, brand paragraph - each named, or "none"]
- Open items gating upgrade: [item - owner - revisit trigger/date]
  (mirrored in Open verification items / Part 5; one home per item,
  this section points, never duplicates the detail)

## Hard facts
- Name / contact as it appears on applications: [...]
- Roles held (title, employer, dates - verified against my resume): [...]
- Education and credentials: [...]

## Evidence - what I can prove
### [Entry name] [DRAFT - remove the mark only on approval]
- Outcome: [outcome, with number and its basis: saved / avoided / earned, compared to what]
  Approved wording: "[the sentence I have approved for resumes]"
  Source: [document, person, or record that backs it - name and date read/given]
  Claim boundaries: [what this entry does not claim]
  Status: [draft / approved] - drafted: [date] - approved: [date or "not yet"] - approval channel: [chat / in person / document edit]
  Attested by me: [date, or "not yet - DRAFT"]

## Building - skills in progress
- [Skill, current state, evidence so far]

## Concede - honest boundaries
- [Gaps I will state plainly in an interview, and what I am doing about each]

## Numbers ledger
- [Figure] - measures: [...] - basis: [...] - source: [name, date] -
  approved for use: yes/no - attested: [date] - status: Active / RETIRED [reason, date]

## Preferences - how I like work done and presented
- Presentation: [length, format, what to lead with - my words, date]
- Application preferences: [what I like/disliked in past assemblies;
  decided-once form rules live in Part 4 of the grown form]
- Working preferences: [hours, push style pointers - pair behavior
  itself lives in agreement.md, not duplicated here]

## Open verification items
- [Claim] - unverified until [...] - owner: [name] - gates: [entries/assemblies]

## Assembly log
[One entry per assembly, appended as assemblies happen; shape in
`shared/templates/checks-log.md`.]
```

Upgrading `started` -> `seeded-thin` -> `seeded` fills the named missing pieces in place and updates the Form line and `state.md` (form and Date met) on the date the new form's evidence first holds; a form change never backdates. Growth path: this seed shape is the basics form. As evidence accumulates it grows into the six-part form below - same facts, more structure; the seed is never thrown away or retyped. The procedure for growing it is `modules/dataset/prompt.md`; the shape lives here.

```markdown
# Fact File (grown form)
Data class: private. I attest these claims are mine and I can defend
them; evidence entries and ledger rows are attested entry by entry.
Last updated: [date]. Hard facts attested: [date].

## Part 1 - Hard facts
Name: [full name]
Location: [metro area]
Contact as it appears on applications: [...]
Timeline:
- [Employer] | [Exact title] | [Start] - [End]
  Functional role: [the work actually performed, one line]
Education:
- [Institution] | [Credential] | [Year or status]
Certifications pool:
- [Certification] | [Issuer] | [Year]

## Part 2 - Evidence pool
### [Entry name] [DRAFT - remove the mark only on approval]
Wording: [approved text]
Source facts: [fuller record]
Source: [document, person, or record - name and date read/given]
Used in: [actual postings served - employer, posting, date; never posting kinds]
Claim boundaries: [what this does not claim]
Status: [draft / approved] - drafted: [date] - approved: [date or
"not yet"] - approval channel: [chat / in person / document edit]
Attested by me: [date, or "not yet - DRAFT"]

## Part 3 - Numbers ledger
| Figure | Measures | Basis | Source (name, date) | Used in | Attested | Status |
|---|---|---|---|---|---|---|
| [figure] | [what] | [basis] | [name, date] | [entries] | [date] | Active / RETIRED [reason, date] |

## Part 4 - Assembly rules
Global: [page limit] pages. No duplication.
Claim boundaries: [what you will and will not claim, standing]
Preferences: [presentation preferences carried from the seed, dated]
Form rules, decided once (each: ruling, date ruled, status ruled/proposed):
- Pay positioning: [rule, or "not-yet-ruled - stop, ask, record before answering a form"]
- Availability: [stated plainly, in the form's own terms]
- Application location: [pinned location rule; exactly one per record]
- Relocation stance: [...]
- Contact email: [the one consistent address]
- Cover letters: [selective rule and conflict order - library/application-judgment.md]
Precedent records: [past assemblies and what they settled]
Always out: [items and their release conditions]

## Part 5 - Open calls and [VERIFY] items
- [ ] [Question] | Gates: [entries/assemblies] | Owner: [name] | Due: [context]

## Part 6 - Assembly log
[One entry per assembly; shape in `shared/templates/checks-log.md`. The log
lives here, inside the fact file, in both seed and grown forms.]
```

**Seed-to-grown mapping** (growth is a re-shape, never a retype; every seed line lands somewhere named):

| Seed section | Grown home |
|---|---|
| Hard facts | Part 1 - Hard facts |
| Evidence - what I can prove | Part 2 - Evidence pool (entry name, status, attestation, and source carry over unchanged) |
| Building / Concede | Part 1 skills lines plus Part 5 open calls for gaps still binding |
| Numbers ledger line: figure - measures - basis - source - approved - attested - status | Part 3 row, same columns in the same order; a retired figure keeps its obituary |
| Preferences | Part 4 - Assembly rules (preferences and decided-once form rules) |
| Open verification items | Part 5 - Open calls and [VERIFY] items |
| Assembly log (appended during the seed phase) | Part 6 - Assembly log, entries carried over verbatim |

Worked example, one evidence entry (invented): "Carlos Mendez (invented), journeyman plumber and crew lead at a fictional Phoenix plumbing firm: diagnosed and repaired systems in more than 3,200 homes over eleven years, led a four-person crew on 68 remodel rough-ins, and held a 1.8% callback rate against a company average of 4.6%." Source facts name where the figures came from; claim boundaries say what the entry does not claim (residential service and remodel work, not commercial high-rise or medical-gas, which he is not certified for). Worked example, one numbers-ledger row (invented): callback rate 1.8%, basis his completed jobs over the last twelve months from the dispatch log; an earlier 1.2% figure is RETIRED because it counted only jobs he closed personally, not crew jobs he led. The boundary and the retirement mean whoever writes the application never guesses where the claim ends, and the inflated number cannot come back - its obituary is on file.

## Brand paragraph [lives in the config]

Audience: internal until a version ships outward. Three sentences, your words: what you do, the strength people hire you for, one proof point. Test: you can say it out loud without flinching, and every claim survives a follow-up question. Invented example, shape only: "I lead customer service teams that solve problems on the first call. My strength is calm coaching that cuts turnover and repeat complaints at the same time. At my last role that meant first-call resolution up from 61% to 78% while team turnover fell from 44% to 23%." The full build is `library/brand-statement.md`, called when the paragraph needs to grow up; when it does, the statement graduates to `brand-statement.md` (shape below) and the config line is removed - one home at a time. A deferred paragraph is recorded in `state.md` deferrals with its revisit trigger, not left as a blank config value.


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
