# Architecture

ANIMA will use a modular monolith, with independent tools shipped in one Blender extension. This approach is approved. The boundaries below are proposed. Registry, Shared Data and Blender Adapter describe responsibilities. None requires a dedicated class or file in the first implementation.

## Boundaries

| Component | Owns | Boundary |
| --- | --- | --- |
| Extension entry point (Registry) | Explicit ordered list of enabled tools and their lifecycle | No scene processing or automatic discovery |
| Shared Blender UI | One panel, consistent scope, preview, action and feedback patterns | Draw reads state only. Buttons invoke operators |
| Tool operator | Capture input, call logic, present results and coordinate execution | May use bpy. Never imports another tool |
| Blender adapter | Read scene data, resolve targets, validate editability and apply approved changes | Keeps live bpy references inside Blender integration |
| Tool logic | Rules, proposed changes or findings | Plain Python with explicit inputs and outputs |
| Shared Data | Only data consumed by multiple tools | No global session, host objects or tool-specific rules |

Each tool can keep its own logic, operator and UI together in separate files. Extract shared adapter functions only when reuse becomes clear. Keeping rules independent of bpy leaves room for another host.

## Lifecycle

Register shared prerequisites first, enabled tools in declared order and the panel last. Each tool provides register and unregister functions and owns its classes and properties. The panel draws contributions from successfully registered tools only. Unregister in reverse order. On failure, clean up partial registrations within the failing tool and unwind completed steps. Start with activation at extension startup. Defer live toggles.

Adding a tool means adding its files, tests and one entry in the list. Existing tools stay unchanged.

## Interface languages

Use English source strings and follow Blender's language preferences for Spanish. Plan to register a single Spanish dictionary with `bpy.app.translations.register` when the extension loads and remove it with `bpy.app.translations.unregister` on unload. Group translations by locale and key each entry by context and English text. Keep translation in the Blender UI layer so tool rules, identifiers and artist-provided names remain language-independent.

The [Blender 5.1 translation API](https://docs.blender.org/api/5.1/bpy.app.translations.html) documents this lifecycle. Before adopting it in Blender 5.2, test labels, tooltips, operator messages and English fallback for missing translations in both language settings.

## Data flow

1. An operator asks the adapter for a fresh snapshot of an explicit scope, such as selected objects in the current view layer. Record the mode and scope plus an ordered sequence of plain object records. Start with a temporary key and name. Add fields only when a rule needs them.
2. The adapter retains the key-to-object mapping for this operation. Names and list positions are unsuitable as persistent identities. Logic returns ordered target keys, proposed edits or findings tied to those keys. Keep each result specific to its task.
3. Before a write, verify the scope, target identities, relevant values and constraints again. Discard stale previews and request a new one. Never resolve a missing target by name. Release mappings on completion or cancellation. Rebuild after undo or file changes.
4. Report changes, skips and failures. QA never writes scene data. For edits, aim for one undoable operator per confirmed batch. Verify actual undo and partial failure behavior in Blender before release. Cancellation alone must never be treated as rollback.

## Example sequence

**Smart Rename** could read the current selection, calculate old and proposed names in pure Python and show conflicts before confirmation. The adapter checks names outside the selection too. Block unresolved conflicts in the first experiment. Recheck final names after applying.

**Smart Selection** could filter a wider snapshot by object type and return matching keys. Show the count and change Blender selection only on explicit action. Rename then reads the current selection exactly as it would after manual selection. Neither tool needs the other installed or enabled.

If a later workflow must preserve the user's selection, a coordinator could pass a subset of the same snapshot to rename logic without changing Blender selection. Never pass keys between unrelated snapshots. Wait for a demonstrated need before building that coordinator.

## Verification

- Use standard library unit tests outside Blender for rules, including empty inputs, deterministic ordering, duplicate proposals and unchanged names.
- In Blender 5.2, check enable, disable, re-enable, disabled tools and registration failure cleanup. Exercise cancellation, stale previews, linked data, conflicts, partial failures and undo on disposable scenes.
- Compare manual selection followed by rename with filtered selection followed by rename. Verify identical proposals for identical ordered inputs. Check that QA leaves scene and selection untouched.
