# Templates: Index - Load by Task

By Graham Mitchell (AI-assisted), December 2026.

Assistant: record schemas are split by task so a module side chat loads only the shapes it touches. This index is the map, not a schema. Each file below is the single schema home for its record(s): if a module body and the named template file disagree about shape or field names, the template file wins and the conflict gets reported and fixed - never silently followed. Schema changes move writer, validator, and declaration together; undeclared fields are declared when found or removed by ruling. Modules describe procedure; shapes live in these files and nowhere else. Instantiate exactly; fill from the person's words and verified sources only; leave fields null, `unknown`, or marked unverified per field rules rather than inventing; never leave a live field as an empty string or blank section. Delete bracketed guidance when creating a live record. Filled examples are invented - no example text may survive into a live record.

Schemas are internal machinery, not a prescribed person-facing layout. If the person wants a view, ask what they want to see and render it from internal records. The config is scaffolding around these records and disappears line by line as choices graduate. Search criteria and the brand paragraph live in the config search section as part of the dataset; the board keeps no standalone criteria copy.

| Load this file | When the task touches |
|---|---|
| `shared/templates/conventions.md` | First record creation in a module; audience, empty-form, or glossary questions |
| `shared/templates/state.md` | Gate ledger, forms, deferrals, build-chat index, blockers - every module |
| `shared/templates/agreement.md` | Rendering or verifying the working agreement (safety) |
| `shared/templates/board-record.md` | Job-list records, leads, decisions, verification fields (board, application entry) |
| `shared/templates/fact-file.md` | Fact file seed/grown form, brand paragraph, assembly log shape (dataset, application) |
| `shared/templates/people.md` | People follow-up list (cadence, no-Apply people steps) |
| `shared/templates/checks-log.md` | Proof-check demonstrations, heartbeat, decision/correction log, assembly log |
| `shared/templates/operations.md` | Sources, plan/trades, connections, events, employer registry |
| `shared/templates/grown-records.md` | Brand statement, charters, eval/Panel log, learning thread, target spec, manifest, export |

Routing note: the person works directly in the module (or resume) side chat; main holds decisions of record, checkpoints, `state.md`, and verification, and reads exit evidence back from the records before presenting a gate as met. The build-chat index in `shared/templates/state.md` is the record of that routing.

Empty-form rule, brief: an empty record is a named state with a date and what would change it - never a blank file or silence. Full audience table and glossary: `shared/templates/conventions.md`, loaded at first record creation or when a term is disputed.

---
Part of the job search system kit by Graham Mitchell (AI-assisted), December 2026. Covered under CC BY-NC 4.0.
