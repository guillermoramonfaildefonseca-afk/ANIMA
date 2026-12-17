# Decision log

Initial planning review · 2026-12-16

## Accepted constraints

| Decision | Alternative considered | Reason and cost |
| --- | --- | --- |
| Modular monolith approved on 2026-12-16 | Distribute tools as separate extensions | One installation and shared UI. Keep internal boundaries explicit |
| Target Blender 5.2 with Python and bpy first | Support several hosts immediately | Faster feedback from one host. Portability will need later validation |
| Separate pure rules from Blender integration | Put rules directly in panel or operator methods | Enables isolated tests at the cost of translating scene data |
| Keep QA read-only | Repair during inspection | Predictable inspection. Fixes require separate actions |

## Proposed for review

| Proposal | Alternative considered | Revisit when |
| --- | --- | --- |
| Explicit startup list within the approved extension | Dynamic discovery | Frequent activation changes become necessary |
| Operation-scoped snapshots and typed-by-purpose results | Shared mutable global context | A validated workflow needs state across operations |
| Use Blender selection as the first handoff | Build a workflow engine upfront | Users need to preserve selection or automate repeated chains |

## Open decisions

- **Before implementation** — Validate the first problem and agree on scope, ordering, naming rules, conflict behavior and expected outcomes.
- **Before scene writes** — Prototype target identity checks, preview lifetime, undo and recovery from partial edits in Blender. Confirm behavior for linked and non-editable data.
- **Internationalization** — English is primary and Spanish is planned. Verify the proposed `bpy.app.translations` lifecycle in Blender 5.2 and decide how to handle Spanish locales, dynamic messages and translation coverage.
- **Blender compatibility** — Start with 5.2. Decide which additional versions to support, which API differences warrant adaptations and which versions to test before each release.
- **Before distribution** — Choose the final name, license, packaging and release checks.
- **Later** — Evaluate runtime preferences, persistent profiles, report formats, workflow coordination, Maya and commercial options only as evidence warrants.

When a proposal changes, record the date, evidence and replacement decision. Preserve the reason for the earlier choice.
