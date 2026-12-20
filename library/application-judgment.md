# Application Judgment: As Volume Arrives

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - grown application judgment, called when applications multiply or a specific judgment becomes live. Basics live in `modules/application/prompt.md`.

## Judgment rules in detail

None of what follows is a basics requirement. These are the judgment calls that recur once applications multiply; each is decided once, recorded, and then applied mechanically instead of re-argued per posting.

Safety labels are only `not-run / unverified / overridden / verified`; this library is used under safety `not-run` warn-and-record exactly as in the application prompt - main-created `config.yaml` proposed defaults and `agreement.md` stay unverified, called out at entry and at every look at the config. The person talks directly in the application side chat for assembly and scrub; decisions, checkpoints, `state.md` updates, and verification return to main, and main's brief names that split. Exit forms are the prompt's five - sendable, sendable-deferred, provisional-defer, re-decided, no-Apply - and judgment rules below never rename them: a deferred sendable packet is sendable-deferred, a still-provisional build is provisional-defer, and neither is dressed as the other.

### The interview gate

Some roles earn an Apply with an asterisk: the posting reads right, but fit depends on something it cannot tell you - whether the role carries a real mandate or is advisory-only, a reporting line, a travel load, a reorganization. Do not carry that as a vague feeling or a hope. At decision time, write the condition into the job-list record's structured `interview_gate` field (shape in `shared/templates/board-record.md`) naming the question the interview must answer and the pre-committed consequence. A gate mentioned only in notes prose is not a gate; the field is what checks and queues can see. It gives the interview a job to do - probing the unknown instead of performing enthusiasm - and pre-commits the consequence: if the gate fails, withdraw with a clear conscience, because the cooler-headed earlier self already decided.

### The dilution principle

Sooner or later two roles at the same employer both interest the person. Applying twice is not dishonest; tailoring is expected, and emphasis varies within one true factual spine. The real risk is dilution: a stretch application waiting in the same applicant system as a strong one colors how the strong one is read. One application is a statement; two are a pattern, and the pattern is what gets evaluated. Default to the one application they can fully defend; a second needs a reason, not just an opening. Two applications across genuinely different functions or brands under one parent can be fine. Two shots at the same team, each stretching a different direction, is not range; it is hoping.

### The deadline queue

With several Applies live, work from a queue ordered by posting deadline first, then by the person's priority: strength of fit, quality of employer, how much they want the job. The queue is a **rendered view**, regenerated from the job records whenever it is shown and never stored as its own record. Each queue item points at the board record and carries the deadline; it never holds the only copy of anything. If the pointer vanished, they would lose a pointer, not information. Take the top item; do not browse the board for something appealing. The queue order is the decision already made.

### Application-form rules, decided once

Forms ask the same questions every time; improvising answers produces inconsistency. Decide once, record in the decided-once home (fact file Part 4, shape in `shared/templates/fact-file.md`), apply mechanically: pay positioning by honest fit against any posted band, never below the person's floor; availability stated plainly in the form's own terms; multi-location postings applied at the closest location, never scattered; relocation stance fixed in advance and answered the same way every time; one consistent contact email across every application, because recruiters search their systems by it.

### Cover letters, used selectively

Do not write one by default; portal submissions are screened on the resume, and a generic letter adds nothing. Write one in two cases: an application the person fully stands behind, or a posting that explicitly asks. Three paragraphs, under 300 words; framing paragraphs kept as precedent, only the why-this-role middle written fresh. The letter says what a resume cannot: why this role fits how they actually work, and an honest framing of any title or credential gap, stated by them before a screener has to guess. When an application goes through a human contact, skip the formal letter; the conversation does its job better.

## Mechanical homes and lifecycle

**Interview gate lifecycle.** `interview_gate.status` moves `open -> passed | failed | withdrawn`, never backward. Set at decision time with `question`, `consequence`, and `set_date`. When an interview answers it, record `answered_date` and the `evidence` (what was said, by whom, when - a quote or close paraphrase, not a vibe). `passed` keeps the Apply live. `failed` executes the pre-committed consequence immediately: withdraw, or re-decide to `dont-apply`/`not-yet` with the gate evidence in `decision_notes`. `withdrawn` means the person retired the gate unanswered, with the date and reason in the log; a gate is never silently deleted to make a role look cleaner. An open gate on a role whose submission is `sent:` is normal - the interview is where it gets answered - and surfaces in interview preparation, not as a check failure.

**Decided-once home.** Form rules live in one place: fact file Part 4, "Form rules, decided once" (shape in `shared/templates/fact-file.md`), each rule with its ruling date and `ruled`/`proposed` status. Config fields that seed them (pay floor, relocation, workplace pattern) are scaffolding: once a form rule is ruled into Part 4, the config line is removed or left as a pointer during transition, never a second live copy. A proposed form rule authorizes nothing; a form field that hits a proposed or unruled rule stops and asks.

**Pay fallback.** If the pay stance is unruled - no floor, no positioning rule - and a form asks, stop, ask the person, and record the ruling in Part 4 before answering (`shared/proof-checks.md`, Check 4). "Honest fit against the band" is the proposed default rule, not a ruling; it applies only once the person keeps it. Never enter a placeholder, a zero, or a number borrowed from the posting's midpoint to get past a required field.

**Pinned location.** Multi-location postings are applied at the pinned location: exactly one `locations` entry carries `pinned_application_location: true` (`shared/templates/board-record.md`). The pin is the closest location under the person's ruled geography; a tie, or a location list that changes after pinning, is a decision for the person, re-pinned with the date in `decision_notes` - never scattered across locations, never silently re-pinned by a refresh.

**Queue sort, exactly.** Rendered from open Apply records not yet `sent:`: (1) deadline date ascending, past deadlines first; records with `deadline: "unknown"` next (they need verification, which is work), then `"rolling"`, then `"none"`; (2) `priority` ascending, nulls last; (3) `decision_date` oldest first; (4) `id`, so the order is deterministic and two renders agree. Exempt roles (`[apply-aging-exempt]`, unexpired) render below non-exempt roles within their deadline band and show their revisit date. The queue shows its sort basis; if the person reorders by ruling, that ruling changes `priority` on the records, not the rendered list.

**Cover-letter conflict order.** When signals disagree, resolve in this order, first match wins: (1) the person's ruling for this specific role; (2) the posting explicitly asks for a letter - write one, even through a human contact, and tell the contact it is attached; (3) the application goes through a human contact who will carry it - skip the formal letter; (4) the standing selective rule (fully-stood-behind roles get one); (5) default: no letter. The resolution and which rule fired are recorded in the assembly log, so the next conflict starts from precedent, not from scratch.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
