# The Event Scan (Primer)

By Graham Mitchell (AI-assisted), December 2026.

> **Layer:** Reference library - called when rooms matter to the strategy.

## What this is

A lightweight weekly scan for professional events worth your time: meetups, panels, association meetings, conferences in your field and geography. It exists because the rooms where hiring managers and peers gather are a discovery channel for people, the same way employer career pages are a discovery channel for postings, and an unscanned room is an absence nothing downstream corrects. This primer sets up the smallest version that works. Grow it only when it earns growth.

## Assistant: interview first, then ask

Do not set this up unasked. Interview the owner, one question at a time:

1. Which communities and associations already matter to you, and which rooms have you been meaning to get into?
2. What geography is realistic on a weekday, and what travel is worth it for the right room?
3. What makes an event worth attending: hiring-side people, peers in your field, learning, visibility? What makes one a waste?
4. How much time a week should events and follow-ups get, honestly?
5. What is already on your calendar that a scan should know about?

Then ask plainly: do you want a weekly scan set up on those answers? If yes, build the smallest version below. If no, record the answers anyway; they are networking criteria the search will use elsewhere.

## The smallest version that works

- **A standing source list.** The calendars and listing pages of the communities named in the interview, written down in `events.md` (shape in `shared/templates/operations.md`), Sources section. New sources are proposed to the owner and added on approval, never silently; the list is the coverage claim, so it changes by decision.
- **Within bounds.** Sources are public pages read at a human pace within each site's terms; no credentialed scraping, no circumventing controls, and a block stops the pass and gets reported.
- **A weekly pass.** Once a week, the assistant reads every source on the list, collects events inside the horizon (proposed: the next four weeks; the person's ruling replaces it), and reports a short ranked list, capped (proposed cap: five events; more than that is a decision queue nobody works): what it is, when, where, why it fits the owner's stated criteria, and the registration link. One decision at a time: attend, skip, or watch.
- **A seen list.** Every event reported is recorded in `events.md`, Seen section, with the person's ruling - attend, skip, or watch - so next week's pass reports what is new or changed, not the same list again. A **watch** ruling carries a revisit date or trigger (registration opens, speaker announced, a named date); a watch without one is a skip that has not admitted it. An event that resurfaces after a skip stays skipped unless something material changed, and the material change is named when it resurfaces.
- **A miss check.** On a recorded cadence (proposed: every four weeks; ruled value lives in `events.md`), ask the reverse question: what happened in these communities that the scan never surfaced? Check one or two sources by hand against the seen list. A scan that only reports what it found cannot see its own blind spots; the miss check is how sources get added.
- **Follow-up is part of the scan.** An event attended produces names; names produce follow-ups within a day or two, while the conversation is warm. The scan's job ends at the report; the system's job includes the thank-you.

## What this primer deliberately leaves out

Scoring models, calibration registers, automated judges, and coverage machinery all exist in mature versions of this scan. None of them belong in the basics. The primer's test is simpler: does the owner hear about the right rooms in time to decide, and does anything they wanted slip past unseen? When the answer to the second half is yes twice, grow the scan then, at the point of failure.

## Homes, counters, and proposed defaults

Everything this primer creates lives in `events.md` (shape in `shared/templates/operations.md`): Sources, Seen with attend/skip/watch rulings and watch revisit dates, and the miss-check record. The interview answers that seed it are recorded there too, or in `state.md` deferrals if the person declines the scan - declined is a recorded state with a revisit trigger, not a missing file read as "no events matter."

The horizon, the report cap, and the miss-check cadence above are **proposed defaults, not ruled values**; the operative values are recorded in `events.md` marked proposed until the person rules. The miss check keeps a **cumulative miss counter**: each miss check records its date, the sources hand-checked, and how many wanted events the scan had missed, added to the counter. The counter is what makes "grow the scan when it slips twice" mechanical instead of remembered: at two cumulative misses the assistant proposes the specific growth (new source, wider horizon, shorter cadence) and the person rules; the counter resets only by that ruling, recorded with its date.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
