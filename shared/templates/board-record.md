# Template: Job List Record

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## The job list - one record per posting [private]

Audience: internal. Internal record names are consistent packet-wide: `state.md`, `agreement.md`, `fact-file.md` (assembly log inside it), `people.md`, `checks.md`, `log.md`, `sources.md`, `plan.md`, `connections.md`, `brand-statement.md`, `events.md`, `registry.md`, `charter-register.md`, `eval-panel-log.md`, `learning.md`, `target-spec.md`, `manifest.md`, and the job list internal records (leads included; internal form unspecified, no prescribed filename or layout).

The job-list record is internal machinery. Keep it in whatever internal form the assistant can maintain reliably, using these fields, one record per posting. Do not prescribe or impose a human-facing table/layout. If the person wants a view they can look at, ask what they want to see and render that view from the internal records; a rendered view (including any deadline queue) is never stored as a second truth.

One record per posting, leads included. A **lead** is a posting with no rung 2/3 evidence yet - aggregator-only, imported aggregator row, or no evidence at all: `status: "lead"`, `decision: null` always, `awaiting_since: null`, original source named. A lead can never be Apply, provisional or otherwise; when rung 2/3 evidence arrives it becomes `status: "open"` and can be ruled. `decision` is `apply`, `dont-apply`, or `not-yet` - shown to the person as Apply / Don't apply / not-yet - or null while awaiting the person, always with `decision_notes` giving the reason in plain sentences. A submission counts only via its dated stamp.

**Null semantics, packet-wide.** `null` means *not yet established* - unknown, unmeasured, or not yet asked - never zero, never "none," and never "not applicable" unless the field's own line below says so. Empty string is never a live value; it appears only in the blank template. `[]` means *checked, and there are none*. Where "checked, and there is none" differs from "not yet known," the field carries an explicit word (`"unknown"` vs `"none"` vs `"rolling"`) instead of overloading null. `deferred` and `not-yet-ruled` are config states with revisit triggers, distinct from null.

```json
{
  "id": "<employer-slug>-<requisition-or-title-slug>",
  "employer": "",
  "title": "",
  "requisition_id": null,
  "url": null,
  "locations": [{ "location": "", "pinned_application_location": true }],
  "workplace_pattern": "onsite | hybrid | remote | unknown",
  "degree_required": null,
  "commute_minutes": null,
  "commute_basis": null,
  "compensation": null,
  "deadline": "YYYY-MM-DD | unknown | rolling | none",
  "date_found": "YYYY-MM-DD",
  "status": "open | lead | closed",
  "closure_evidence": null,
  "decision": null,
  "decision_source": null,
  "decision_date": null,
  "awaiting_since": null,
  "source": "<channel that surfaced it to the person or the system>",
  "original_source": "employer site | alternate employer surface | recruiter | person-supplied employer evidence | aggregator | spreadsheet import | person (unverified)",
  "decision_notes": "",
  "priority": null,
  "interview_gate": null,
  "exemption": null,
  "submission": "not-started",
  "send_or_defer": null,
  "assembly_started_date": null,
  "follow_up": null,
  "verification_status": "unverified",
  "evidence_rung": null,
  "verification_evidence": null,
  "verification_gap": null,
  "last_failed_read": null,
  "import_privacy": null
}
```

Field rules (validation; a record breaking one is a defect to fix, not a state to report around):

- **`id` and dedupe.** `id` is immutable once created, even if the title changes. The dedupe key is (normalized employer, `requisition_id`) when a requisition id exists, else (normalized employer, normalized title, pinned location, url host-and-path). A second sighting matching the key merges into the existing record - earliest `date_found` kept, new evidence appended, merge logged in `log.md` - never a second record. Two genuinely different requisitions at one employer are two records even with the same title.
- **`requisition_id`** is null only when the employer publishes none; `"unknown"` is not used here - if it has not been looked for, the record is a lead or carries the gap in `verification_gap`.
- **`url`** is the employer careers page URL, verified live, or null when none has been verified yet (leads, person-supplied evidence). An aggregator URL never sits in `url` as if it were the employer's; it belongs in `verification_evidence` provenance.
- **`locations` / pinned location.** If `locations` is non-empty, **exactly one** entry has `pinned_application_location: true` - the location an application would be filed under. Zero or two pinned entries fails validation. `locations: []` means locations not yet established (gap named), and then nothing is pinned.
- **`workplace_pattern`** is `onsite`, `hybrid`, `remote`, or `unknown` - `unknown` is explicit and screenable as a gap; null is never used, so "not asked" and "asked, not stated" cannot hide as a blank.
- **`degree_required`** is null until read in the full posting text, then always an object: `{ "level": "<degree or credential as stated>", "escape": "<experience-or-equivalent wording as stated, or null>", "quote": "<the posting's exact line>", "read_date": "YYYY-MM-DD" }`. When the full text was read and states no degree requirement, the object form carries that too: `{ "level": "none", "escape": null, "quote": "<requirements section as read - no degree line stated>", "read_date": "YYYY-MM-DD" }` - never a bare `"none"` string, which cannot carry its evidence. Capture only from the full description, never from a summary, snippet, or aggregator copy - summaries drop and invent bars in both directions, and summary silence is unknown, never none. No backfill from memory: a record without the field read stays null, a named gap, until the full text is read. Writers set it only on that evidence; validators reject any non-null value that is not an object with quote and read date.
- **`commute_minutes` / `commute_basis`.** Minutes null means not measured. Basis (departure time and day type, e.g. `"Mon 06:00"`) is required whenever minutes is present and null whenever minutes is null.
- **`compensation`** is null when no band is published or none has been read yet - never zero, never an estimate. When present it is an object: `{ "min": null, "max": null, "currency": "USD", "period": "year | hour | month", "source": "<where read, date>" }`. Currency (ISO code) and period are always stated; a bare number is not a band. At most one of `min`/`max` may be null (a one-sided band); both null means the object should not exist.
- **`deadline`** is a date, or exactly one of: `"unknown"` (not yet found - a gap, chased by `aging-past-deadline`), `"rolling"` (employer reviews on a rolling basis, no fixed close), `"none"` (checked: the employer states no deadline). `unknown` and `none` are never interchanged to make a check pass.
- **`status` / `closure_evidence`.** `closure_evidence` is non-null **if and only if** `status: "closed"`, and then it is an object: `{ "quote": "<employer's explicit closed/filled/expired words>", "surface": "<where read>", "requisition_id": "<exact requisition the quote was about>", "read_date": "YYYY-MM-DD", "evidence_rung": 1 }`. A 404, a missing page, or absence from search is a failed read (`last_failed_read`), never closure evidence. Reopening a closed record clears `closure_evidence` to null and logs the change with its evidence.
- **`decision` / `decision_source` / `decision_date` / `awaiting_since`.** A non-null decision requires all of: reason in `decision_notes`, `decision_source` in the form `"Person, YYYY-MM-DD, in chat"` (the person, never "User"; channel named), and `decision_date`. An open record with `decision: null` requires `awaiting_since` (date it started waiting on the person) and `decision_notes` naming what is awaited; `decision_source` and `decision_date` are then null. Leads: `decision`, `decision_source`, `decision_date`, and `awaiting_since` are all null. A `not-yet` decision requires a revisit trigger in `follow_up` or named in `decision_notes`.
- **`source` vs `original_source`.** `source` is the channel that surfaced the posting to the person or the system (alert, referral, sweep, person brought it) and never changes. `original_source` is the origin of the evidence the record currently rests on, and it is what the ladder judges: an aggregator alert (`source: "aggregator alert"`, `original_source: "aggregator"`, lead) verified on the employer site becomes `original_source: "employer site"` while `source` stays `"aggregator alert"`. Channel never upgrades source: pasted aggregator copy is `original_source: "aggregator"` however it arrived.
- **`priority`** is null until the person ranks the role; then a positive integer, 1 highest, set only by the person's ruling. It exists for queue ordering (`library/application-judgment.md`); the assistant proposes, never assigns.
- **`interview_gate`** is null or `{ "question": "...", "consequence": "...", "set_date": "YYYY-MM-DD", "status": "open | passed | failed | withdrawn", "answered_date": null, "evidence": null }`. Lifecycle in `library/application-judgment.md`; a failed gate withdraws or re-decides the role, it does not linger as a note.
- **`exemption`** is null or `{ "marker": "[apply-aging-exempt]", "reason": "...", "granted_date": "YYYY-MM-DD", "revisit_date": "YYYY-MM-DD" }`, and the canonical marker `[apply-aging-exempt]` also appears verbatim in `decision_notes`. Marker without object, or object without marker, fails validation. Past `revisit_date` the exemption is expired and no longer exempts anything.
- **`submission`** is exactly one of `"not-started"`, `"sendable:YYYY-MM-DD"` (date it became sendable), `"sent:YYYY-MM-DD"`, `"deferred:YYYY-MM-DD"` (date the deferral was recorded). No other string, no undated "sent" in notes prose. `assembly_started_date` is set the first day assembly begins, never reset, and is required before `sendable`.
- **`send_or_defer`** is null until the choice is made, then `{ "decision": "send | defer", "date": "YYYY-MM-DD", "trigger": "<date or event that revisits a deferral; null only for send>", "reason": "..." }`. A `deferred:` submission requires a `defer` here with a trigger; a `sent:` submission requires a `send` here dated on or before the sent date (recorded after the fact if the person sent spontaneously, and labeled as such in `reason`).
- **`follow_up`** is null or `{ "date": "YYYY-MM-DD", "purpose": "<what this follow-up is for, in plain words>" }`. A date without a purpose is not a follow-up; it is a future confusion. People follow-ups live in `people.md`; this field is for the posting itself (deadline re-check, not-yet revisit, recruiter reply window).
- **`import_privacy`** is null for records not created from a spreadsheet (or other bulk) import. For an imported record it is `{ "stripped": true | false, "stripped_date": "YYYY-MM-DD | null", "stripped_categories": [] }`: the privacy scrub on import removes never-record and unneeded private material (contact details, pay/severance/finance detail, government IDs, exact birth date/home address, medical detail, private third-party notes, spoken-only topics) **before** transcription, and the record keeps only the stripped-flag, the date, and generic category labels - **never the stripped content or values**, in this field, in `decision_notes`, or anywhere else in the record. `stripped: false` with `stripped_categories: []` means the import was checked and nothing needed stripping; null means not an import (or not yet scrub-checked, in which case the record stays a lead until checked). A category label names the class only (for example `"contact details"`), never what was removed. The source sheet itself is governed separately: the person's retention choice - delete assistant copy after import, return it, or dated retention, defaulting to delete the assistant copy when the import queue empties - is recorded in `state.md` with choice date, retention date if any, and execution date; this field never holds sheet content, and a retained copy is unscrubbed source material, never shared or transcribed beyond scrubbed batches.
- **`last_failed_read`** is null or `{ "date": "YYYY-MM-DD", "rung_attempted": 1, "failure": "<what failed: 404, JS fallback, block, timeout>" }`. A failed read changes no other field; the record keeps its last verified state (see `library/board-machinery.md`).

**Evidence rung matrix.** `evidence_rung`, `verification_status`, `status`, and what decision is allowed move together:

| Rung | Evidence | `verification_status` | `status` | Decision allowed |
|---|---|---|---|---|
| 1 | Employer site, exact requisition, read live | `"verified on employer site, YYYY-MM-DD"` | open | Any |
| 2 | Alternate employer surface (employer-owned board, official PDF, employer social post), complete | `"verified via alternate employer surface: [surface], YYYY-MM-DD"` | open | Any |
| 2 or 3, partial | Alternate surface or person-supplied evidence confirms the role but leaves a named gap (deadline, location, band) | `"unverified"` with `verification_gap` naming what is unknown | open | Any; an Apply is **provisional** until the gap closes |
| 3 | Person-supplied employer/recruiter evidence with provenance in `verification_evidence`, complete | `"person-supplied evidence: [employer/recruiter source], YYYY-MM-DD"` | open | Any |
| null | Aggregator-only, spreadsheet import not yet ladder-checked, or no evidence | `"lead - aggregator-only, unverified"` or `"imported-unverified"` | lead | None - `decision: null` always |

`verification_gap` is null once verified at rung 1, 2-complete, or 3-complete. `original_source` must agree with the rung: rung 1 <-> `employer site`; rung 2 <-> `alternate employer surface`; rung 3 <-> `recruiter` or `person-supplied employer evidence`; rung null <-> `aggregator`, `spreadsheet import`, or `person (unverified)`. A mismatch is a validation failure, not a judgment call.

Filled example (invented employer, invented person - shape only; no example text may survive into a live record):

```json
{
  "id": "magnolia-home-services-customer-experience-manager-4821",
  "employer": "Magnolia Home Services (invented)",
  "title": "Customer Experience Manager (invented)",
  "requisition_id": "4821",
  "url": "https://careers.example-magnolia-home-services.com/jobs/4821",
  "locations": [{ "location": "Atlanta", "pinned_application_location": true }],
  "workplace_pattern": "hybrid",
  "degree_required": { "level": "none", "escape": null, "quote": "Requirements read in full; no degree line stated (invented)", "read_date": "2026-09-14" },
  "commute_minutes": 48,
  "commute_basis": "Mon 06:00",
  "compensation": { "min": 85000, "max": 105000, "currency": "USD", "period": "year", "source": "employer careers page, read 2026-09-14 (invented)" },
  "deadline": "2026-10-02",
  "date_found": "2026-09-10",
  "status": "open",
  "closure_evidence": null,
  "decision": "apply",
  "decision_source": "Person, 2026-09-14, in chat",
  "decision_date": "2026-09-14",
  "awaiting_since": null,
  "source": "employer careers page sweep",
  "original_source": "employer site",
  "decision_notes": "Team of 40 named, hiring and coaching authority in the seat, band overlaps target. Probe overnight coverage at interview. (invented)",
  "priority": null,
  "interview_gate": null,
  "exemption": null,
  "submission": "not-started",
  "send_or_defer": null,
  "assembly_started_date": null,
  "follow_up": null,
  "verification_status": "verified on employer site, 2026-09-14",
  "evidence_rung": 1,
  "verification_evidence": "Employer careers page, requisition 4821, read live 2026-09-14 (invented)",
  "verification_gap": null,
  "last_failed_read": null,
  "import_privacy": null
}
```

A Don't apply record carries the same shape; its `decision_notes` might read: "Band tops out below my floor. Substance was a strong match; at a higher band this would be an Apply." That one sentence is the point of the list: months from now, you will know exactly what you decided and why.



Screening characteristics live in the config's search section as one screen - part of the dataset, seeded in the dataset interview; the board reads it and reconciles gaps back into it, never storing its own copy. The config file's own schema is `modules/safety/config-template.yaml` (search section); this file is the schema home for the screen's shape within it. The full screen shape:

```yaml
# inside config.yaml search: - shape only, values invented
screen_for: ["service-team substance", "decisions sit in the seat"]  # ONE characteristics screen; no named role buckets
screen_out: ["metrics-monitoring only", "influence-by-persuasion only"]
# hard refusals are tagged screen_out lines ("[refusal, hard] ..."), stored once
gaps_open:              # questions screening hit that the seed does not settle
  - question: "Does advisory-only count as a refusal or a not-yet?"
    hit_by: "magnolia-home-services-customer-experience-manager-4821, 2026-09-14"
    status: open        # open | ruled
    ruling: null        # the person's ruling, in their words, when ruled
    ruling_date: null
```

`gaps_open` is where reconciliation lives: when screening a real posting hits something the seed does not settle, the question is written here immediately with the record that hit it, asked of the person, and closed only by their ruling - which then amends `screen_for`/`screen_out` in this same home and sets `status: ruled` with the ruling and date. A ruled gap stays in the list as the audit trail of why the screen says what it says; it is never deleted to make the screen look clean. An empty `gaps_open: []` means screening has hit nothing unsettled yet, which is a claim the board re-tests on every sweep. The surrounding search fields (geography, pay stance, claim boundaries, brand paragraph, discovery sources seed) keep the shapes in the config template; when a line graduates out of the config, its shape here or in its standing home governs, and the config line is removed.


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
