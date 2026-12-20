# Resume Template, Annotated

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Core - read with `modules/application/prompt.md` when assembling. This is the shape the assistant is aiming for, not a form to fill blindly. The person's preferences override any element here; when they do, record the choice - scope (this posting or standing) and date - in the Preferences section of the seed `fact-file.md`, the one preferences home (schema in `shared/templates.md`), so the next assembly inherits it instead of re-arguing it. Reader names below (screener, recruiter, hiring manager, auditor) are defined once in `modules/application/prompt.md`; this file names them and points there, and never redefines them. Line counts, wrapping, and page breaks are judged on the rendered PDF at final font and margins, never on source markup.

Every element below carries a **WHY** block: which reader it serves - screener, recruiter, hiring manager, auditor - and what failure it prevents. If an element's why does not hold for the person or the posting, cut or change the element and record why. A template whose reasons are understood can be adapted; a template copied without reasons just reproduces someone else's compromises.

Placeholders are marked `[like this]`. The filled example at the end is invented throughout - person, employers, figures - and shows the shape assembled. Copy the shape, never the contents. No example text may survive into a live application.

---

## The template

### Name and contact

```
[FULL NAME]
[City, State] - [email] - [phone] - [professional profile URL]
[Subtitle - directly under the contact line, see next section]
```

Line order is fixed as shown: name, then contact line, then subtitle directly under the contact line. Each contact element may be **none**: no phone, no profile URL, or no email is recorded as none in the fact file's hard facts and the element - with its separator - is simply omitted; never a placeholder, never an invented route. If email is none, the person names the reachable route that replaces it and that route is what prints; an application with no reachable route at all does not go sendable until the person rules how replies reach them. The city/state shown is the **pinned application location** - the location pinned on the job record (`locations` / `pinned_application_location`, schema in `shared/templates/board-record.md`) from the fact file's hard facts - not a home address, and not silently swapped to match the posting's city. Printing a different location for a posting is a recorded this-posting ruling; changing the pinned location is a standing write-back, confirm-then-record (`modules/application/prompt.md`).

> **WHY - recruiter, screener.** The first screen is mechanical: can they reach you, and are you plausibly located for this role. City and state answer the location question without handing over a home address nobody needs at this stage. One email, one phone, one profile link - every extra contact route is a place a reply can go stale. Prevents: the silent reject for "cannot tell where this person is," and the missed reply in an unmonitored inbox.

### Subtitle line

```
[Positioning statement: the work you do, in the posting's language - one line,
directly under the contact line]
```

> **WHY - screener, hiring manager.** The subtitle sits directly under the contact line and is read before anything else in the body; it frames everything after it. Titles lie in both directions: the same work hides under five titles, and the same title covers different jobs. The subtitle says what the person actually does, in words the posting's reader already uses, so the screener's first judgment is about fit instead of title-matching. Prevents: being screened out by a title that undersells the work, and screened in for work the person does not want.

### Summary

```
[Three to five lines: who you are professionally, the scale you have
worked at, the outcome you are known for, and what you are looking
for next. Written fresh for the reader of this posting, from
attested dataset material only.]
```

Cap: five lines rendered; if it needs more, the overflow is evidence and belongs in highlights or experience. No minimum beyond saying the three things above honestly - a thin record gets a short summary, never a padded one.

> **WHY - hiring manager, recruiter.** The summary is the only place the person speaks in their own voice about the whole record. It answers the hiring manager's actual question - "is this the shape of person I need?" - before the evidence starts. Keep it short enough to be read whole; a summary nobody finishes is decoration. Prevents: the reader assembling their own story from fragments, usually a worse one than the truth.

### Highlights

```
- [One line. The strongest proof point for this reader.]
- [One line. Second proof point, different evidence than the summary used.]
- [One line. Third.]
- [Three to five total. Each stands alone.]
```

> **WHY - screener, hiring manager.** Highlights are for the reader who gives the page thirty seconds. Cap: five; three is the floor only when three attested proof points exist - fewer attested points means fewer highlights, never invented ones to reach three. One line each in the rendered PDF, because a highlight that wraps is a paragraph wearing a bullet; if one wraps at final font and margins, shorten it or record the person's waiver (`modules/application/prompt.md`). Do not repeat the summary's claims here: repetition wastes the scarcest resource on the page, which is the reader's attention, and signals a thin record padded out. Highlights carry different evidence than the summary, so the thirty-second reader and the three-minute reader both get something new. Prevents: the skim that finds nothing concrete and moves on.

### Experience

```
[Actual job title] - [Employer], [City, State]    [Mon YYYY] - [Mon YYYY]
[Functional role line: what the job actually was, in one line.]
- [Action verb] [what you did] [for whom] [with what result, numbered
  where the number is defensible].
- [Two to three lines per bullet, rendered. Bullets within a role are
  relevance-ordered for this reader.]
```

**Order - proposed default, the person's call at first scrub.** Roles print in reverse chronology, most recent first: the dates are the factual spine and the auditor reads them that way. Relevance decides which roles get space and how many bullets, and the order of bullets **within** each role - an older, more relevant role may carry more bullets, but it does not move above a newer role. Relevance-ordered roles across the whole section is a legitimate alternative some people prefer; it is a flagged call, proposed here as reverse chronology, ruled by the person at the first scrub and recorded in Preferences with scope and date. Silence at the scrub is not adoption; unruled, the proposed default stands and is named again at the next final review.

**Dates.** Month and year (`Mon YYYY - Mon YYYY`) wherever the month is known. A current role ends `Present`; the fact file carries the date that was last verified. If a month is genuinely unknown, print the year only for that date, list the month as an open verification item in the fact file, and never invent a month to make the column tidy. **Gaps** print as what they are - the dates show them; no filler role, no stretched end date. Whether to explain a gap, and where (cover letter, interview, not at all), is the person's recorded call. **Same employer, several roles:** the employer prints once, each actual title on its own line with its own dates, most recent title first, bullets under the title that held them; a combined employer date range may head the block only if every title and its own dates still show.

**Caps.** Bullets per role: no fixed cap - relevance and the page limit in the dataset's assembly rules govern, and the most recent or most relevant role naturally carries the most. Roles listed: no fixed cap either; older roles shrink to title, employer, dates, and at most a line when space binds, and drop only by the person's recorded ruling, never silently. The caps that do bind are the rendered ones above: summary five lines, highlights five, bullets two to three lines each.

> **WHY, title and dates - auditor, recruiter.** Actual title, actual employer, actual dates, exactly as the record holds them. This is the factual spine; it must match every other application, the profile, and what a background check will find. Emphasis is free to vary per posting. Facts are not. Prevents: the inconsistency that reads as dishonesty even when it started as carelessness.
>
> **WHY, functional role line - screener, hiring manager.** The line under the title translates. Official titles are internal artifacts; "Senior Analyst II" tells an outside reader nothing about whether the person ran a team, owned a budget, or answered tickets. One line saying what the job actually was lets the reader place the evidence that follows. Prevents: strong evidence discounted because the title made it look smaller than it was - or inflated evidence believed because the title made it look bigger.
>
> **WHY, bullets - hiring manager, auditor.** Action verb first, because the reader scans for agency: what did this person do, not what happened near them. Numbers in about two-thirds of bullets, each with a basis the person can defend in the room - scale, savings, time, error rate, headcount. The denominator is the Experience bullets in this assembly (summary and highlights do not count), and the check records the count as numbered/total in the build brief. Small-n rule: with fewer than six Experience bullets the ratio is guidance, not a quota - never force or invent a number to hit two-thirds of four. The unnumbered third is honest work that resists counting; forcing a metric onto it produces invented precision an auditor will find. Two to three lines per bullet rendered: shorter is a fragment, longer is a paragraph nobody finishes. Bullets within a role run most relevant first, because readers decide early and read the rest as confirmation; roles themselves stay reverse-chronological under the proposed default above. Prevents: the duties list that describes a job instead of a person, and the metric that collapses under one probing question.

### Skills and competencies

```
[Skill] - [Skill] - [Skill] - [Tool or method] - [Certification-level claim]
```

> **WHY - screener, auditor.** This section exists for keyword matching and quick verification, and it is where resumes most often overclaim. List only what the evidence above demonstrates or the dataset attests at that level. No fixed cap on count; the binding limit is demonstration. In the build brief - never on the printed page - each listed skill carries its marker: demonstrated by a named bullet above, or attested-only in the dataset at a stated level. Attested-only skills are named to the person at the scrub; unconfirmed, they come off. A skill listed here that no bullet supports and no attestation backs is an invitation to probe, and the probe will come. Draw the list from the posting's language where the truth allows it - same skill, their words - never from the posting's wish list. Prevents: passing the keyword screen and failing the first interview question.

### Education and certifications

```
[Credential] - [Institution], [Year]
```

> **WHY - screener, auditor.** Hard bars live here: degrees and certifications some postings require outright. State what is held, exactly as held, with the year. In-progress credentials say so, with expected completion; planned ones do not appear. **Revisit at every assembly:** if an expected-completion date has passed, verify completion before printing anything - completed prints as held with its year, not-completed prints as still in progress with a revised date or comes off, never silently upgraded. An expired certification prints only if the posting asks for it or the person rules it in, with its expiry year stated honestly. Prevents: the late-stage disqualification when a claimed credential turns out to be aspirational.

### What is not in the template

No objective statement (the subtitle and summary do that work), no references block ("available on request" spends a line to say nothing), no hobbies unless one is genuinely evidence for this posting, no photograph, no full home address. Each absence is deliberate: every line on the page competes with the evidence, and lines that serve no reader lose. **Defaults with overrides:** no-photo and no-full-address are defaults, not law. Where a posting, a country's norm, or the person's own ruling calls for a photo, that override is recorded in Preferences with scope and date before it prints, warn-and-record like any preference. An address override prints city, state, and postal code at most on the resume; a full home address belongs only in a form field that requires it, and a form requirement never migrates onto the resume line.

> **WHY - all four readers.** Length is a tax on attention. A resume that ends where the evidence ends tells the hiring manager the person knows what matters. Padding tells them the opposite before they reach the good parts.

---

## Filled example - invented throughout

The person, employers, and figures below are invented, and every invented element is tagged `(invented)` where it appears. They show the shape assembled, nothing more. Wrap note: lines below may wrap in this file's rendering; the one-line rules (subtitle, highlights) are measured on the rendered PDF at final font and margins, so a wrap here is not the measure - and a highlight that wraps in the person's own rendered PDF is shortened or waived on record, per the highlights section.

---

**JAMES OKAFOR** (invented)
Atlanta, GA - james.okafor@example.com - 555-0100 - example.com/in/jamesokafor (invented contact line)
Customer service manager who raises first-call resolution by coaching, not quotas (invented subtitle, directly under the contact line)

Customer service manager with fourteen years leading high-volume phone teams in home services and utilities. Known for calm coaching that cuts turnover and repeat complaints at the same time. Looking for a service operations role with authority over hiring, coaching, and scheduling. (invented)

- Increased first-call resolution from 61% to 78% in 14 months (invented figure).
- Cut team turnover from 44% annually to 23% in two years (invented figure).
- Reduced escalations to senior management by 37% through revised authority guidelines (invented figure).

**Customer Service Manager - Peachtree Home Warranty, Atlanta, GA** - Mar 2019 - Present (invented)
Managed 38 representatives handling approximately 52,000 calls per month across two shifts (invented).
- Reduced average handle time from 9.8 minutes to 7.6 minutes while raising satisfaction scores 11 points (invented figure).
- Created a coaching program adopted by five other departments (invented).
- Trained 64 new hires, with 89% still employed after 12 months (invented figure).

**Call Center Team Lead - Southern Utility Services, Atlanta, GA** - Jun 2014 - Feb 2019 (invented)
Led a team of 16 representatives on billing and outage calls (invented).
- Built the quality-review rotation that cut repeat complaints 28% in a year (invented figure).
- Wrote the escalation guide still used to train new team leads (invented).

**Skills** - Team coaching - Quality assurance - Scheduling and staffing - Escalation handling - Hiring and onboarding - Service reporting (invented list)

**Education** - B.A. Communications, State University, 2006 (invented)
---

## Using the template

- Assemble from the dataset into this shape; never edit a previous application into the next one. The template is the starting shape, the dataset is the content, the posting decides emphasis. Entries carrying `Status: draft` (DRAFT) in the fact file (status field in `shared/templates/fact-file.md`) do not assemble into anything until the person approves the wording in a deliberate read.
- Bulking a line to fix a hang or fill the shape uses attested material only - substance the dataset already holds, or new substance the person attests entry by entry in a deliberate read. There is no bulk attestation and no bulk approval of DRAFT entries; approval is per entry, or it did not happen.
- When the person changes, cuts, or reorders an element, that is a preference ruling. Record it in the Preferences section of the seed `fact-file.md` with scope - this posting only or standing, confirm-then-record for standing - and date, so it persists instead of being re-argued.
- Companion file: `modules/application/recommended-practices.txt` - the practices behind this shape, adopt-or-throw-away.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
