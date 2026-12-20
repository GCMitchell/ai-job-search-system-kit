# Templates: Grown Records and Export

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `brand-statement.md` - the grown brand statement [private]

Audience: internal; its versions ship outward. Exists only after the brand paragraph graduates from the config (`library/brand-statement.md`); before that, this file does not exist and the paragraph or its deferral lives in the config and `state.md`. Minimum live form: profession line, lead strength, three proof points each traceable to a fact-file entry, differentiator, and the surface versions - or the missing pieces named as deferrals with triggers. Every proof point names its fact-file entry; a proof point with no entry is a claim looking for evidence and comes out.

```markdown
# Brand Statement - [name]
Data class: private. Settled: [date]. Last test pass: [date]
Profession line: [...]
Lead strength: [...]
Proof points: [three, each - fact-file entry: [entry name]]
Differentiator: [...]
Skills 3/2/1: [perform well / target postings ask / enjoy most;
provisional marks where postings have not yet taught the middle two]
## Versions
- Networking (two sentences): [...]
- Resume summary (about 65-70 words, no pronouns): [...]
- Profile (first person): [...]
- Interview (sayable out loud): [...]
## Deferrals
- [step deferred] - resolves when: [trigger] - owner: [person/assistant]
```

## `charter-register.md` - standing-file charters [private]

Audience: internal. One entry per standing file (`library/standing-files.md`); observed use is checked against this register, never against recollection.

```markdown
# Charter Register
Data class: private. Updated: [date]
Form: [none yet - created when standing files are first tuned / live]

## [file name]
- Charter: [one statement of purpose] - source: [platform documentation / lineage / local]
- Earns always-loaded: [the test new content must pass]
- Excludes: [what it must not carry, and where that goes instead]
- Observations and learnings: [dated entries]
- Open questions: [each closed in the moment of the ruling that settles it]
- Last checked: [date, against what]
```

## `eval-panel-log.md` - eval cases and Panel runs [private]

Audience: internal. The home for grown eval cases and Panel run records (`library/evals.md`). The starter five stay in `checks.md`; this log starts empty and grows from real failures. Security findings cite location and data class only, never the sensitive content.

```markdown
# Eval and Panel Log
Data class: private. Updated: [date]
Form: [no cases yet / live]

## Eval cases
- [case name] - status: [hypothesis / proven] - adopted: [date]
  Input: [...] - Expected: [...] - Incident case: [the real failure, dated]
  Hypothesis expiry: [review date, for hypothesis cases] -
  Last seen to fail: [date / never] - Repeat window: [proposed 90 days / ruled]
  Occurrences: [dates] - Tracked action: [plan.md / task pointer, or "none yet"]

## Panel runs
- [date] - artifact: [what, for whom] - trigger: [check catch / repeat / stakes]
  Seats seated: [...] - Not seated: [seat - reason, every unseated seat named]
  Verdicts: [seat: PASS / PASS WITH FIXES / FAIL] - Overall: [SHIP / SHIP AFTER FIXES / PAUSE / DO NOT SHIP]
  Blocks: [location-cited] - Betterments: [...] - Security veto: [none / exercised: location, data class]
  Person's attention: [minutes] - Fixes verified: [date / pending]
```

## `learning.md` - the parallel learning thread [private]

Audience: person-facing summary over internal detail. Exists when a learning thread is running (`library/learning-thread.md`); before that, the gap and its deferral are recorded in `state.md`.

```markdown
# Learning Thread
Data class: private. Updated: [date]
Form: [no thread yet - gap: [...], revisit: [trigger] / live]
Gap: [the mechanics layer being closed, in plain words]
Vehicle: [the one integrated build, where it lives]
Slices: [slice, mechanic it forces, status, date done]
Drills: [set, date, pattern in misses]
Counters: slices done [n]; drill sets [n]; displaced [n, dates];
interview gaps filed [n]
Quality checks for generated material: [criteria checklist per format]
Hours: [any hour figures are illustrative planning aids, labeled as
such, never reported as measured fact]
```

## `target-spec.md` and `manifest.md` [private]

`target-spec.md` - audience: person-facing. The versioned target specification for standing files (`library/standing-files.md`): version number, date codified, the three inputs it was decided from, what the files should contain and what behavior that should produce. Revisions are new versions, logged, effective from the next measurement cycle, never retroactive. Does not exist until codified; version 1 is labeled expected-to-be-wrong.

`manifest.md` - audience: internal. The hash manifest over custom code and files, when any exists: one line per file (path, hash, date hashed), regenerated immediately after any intentional edit, mismatch stops the dependent run. Empty form is the explicit statement `no custom code - [date]`, never an empty file. Repair authority, if granted, lives in `agreement.md`; repairs are `repair` entries in `log.md`. This record manifest is distinct from the packet manifest: the packet's file list, count, and version have one home in `overview.md` (current packet: version 1, December 2026, loading-split revision - 45 files, verified against disk); do not duplicate that list here, point to it. An export manifest (below) likewise records its own bundle's contents and date, never the packet list.

## Recovery and export [for the person]

Audience: person-facing. An export is a dated bundle the person can open without the assistant: a folder or archive named `export-YYYY-MM-DD`, in the location the person names (default: beside the records), containing copies - never the only copy moved - of every live record, plus `export-manifest.md` inside the bundle:

```markdown
# Export Manifest - [date]
Records included: [each record, its home, date copied]
Records excluded: [each, and why - swept copies, transient examples]
Config status: [present with lines remaining / fully graduated and deleted]
Scheduled checks: [each actor from checks.md heartbeat table, off state confirmed by read-back]
Connections: [each from connections.md, revocation state confirmed by read-back]
Opened and verified by the person: [date / not yet]
```

The manifest is a snapshot of the export moment, not a live truth; the live inventories stay in `connections.md` (connections and channels) and `checks.md` (scheduled actors and heartbeat). Export is tested, not asserted: it counts only once the person has opened the bundle themselves.

Recovery pastes:

- Lost thread: "Read state.md first, then my job-search records, and tell me where we left off, with evidence from the records, not your memory."
- Invented fact: "Show me where that came from in my fact file. If it isn't there, remove it and record the correction in the log."
- Stale state: "Re-read the source now and show me the evidence."
- Silence check: "Show last check - date and result from checks.md."
- Stop safely: "Export my records with an export manifest, list every scheduled check and connection from checks.md and connections.md, and turn them off. Confirm each by read-back."


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
