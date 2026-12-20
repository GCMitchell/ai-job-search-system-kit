# Template: `people.md` Follow-Up List

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Shared schema - load only for the task named in `shared/templates.md`. This file is the single schema home for the record(s) below; if a module body disagrees about shape or field names, this file wins and the conflict is reported and fixed, never silently followed.

## `people.md` - follow-up list [private]

Audience: person-facing, and written to survive being read by the people named in it. An empty list is a named form, not a failure: record `none-yet` with a revisit trigger (first application sent, first event, a named date) and the cadence gate passes on that form. Minimum necessary detail. No private assessments of people; this list may be seen by accident, so write it that way - every line person-readable, facts and next steps only. Each next step carries a **Status**: `ruled` (the person decided this step and date), `proposed` (the assistant suggests it; nothing is sent on a proposed date by default), or `parked` (deliberately waiting, with the **Trigger** that un-parks it - a date, a reply, an event). A parked row without a trigger is a forgotten row wearing a label.

```markdown
# People - follow-ups
Data class: private. Updated: [date]

| Name | Role / where | Last touch | Next step | Date | Status | Trigger |
|---|---|---|---|---|---|---|
| [name] | [hiring manager, Example Co] | [date, thank-you sent] | [ask for one introduction] | [date] | [ruled / proposed / parked] | [what un-parks it, or "-"] |

Form: [not-run / started / dated follow-ups / none-yet - revisit when (trigger) / deferred - revisit when (trigger)]
```


---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
