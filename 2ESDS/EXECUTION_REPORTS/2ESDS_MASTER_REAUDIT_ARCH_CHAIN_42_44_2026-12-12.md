# Architecture chain PR #42 → #43 → #44 — detailed evidence
**Date:** 2026-12-12  
**Base for chain:** `delivery/android-installable` @ `11b0c3b683ba`

---

## PR #42 — remove callout runtime import cycle
**Head:** `001f2911521b` · mergeable: true

### Change
- New leaf module `src/core/visualization/callout-families.ts`:
  - `CALLOUT_FAMILIES` (12 families)
  - `CALLOUT_ALIAS_TO_FAMILY` map (failure/error/fail/missing → danger, etc.)
  - Independent of parser/renderer/styles/preview → breaks cycle
- Call sites updated to import from the leaf
- New test: `tests/unit/architecture/runtime-import-graph.test.ts`
  - AST walk of all `src/**/*.ts`
  - Detects runtime import cycles (not type-only)

### Value
Architecture hygiene; prevents fragile circular dependency at callout core.

---

## PR #43 — route note assignment reads through adapter
**Head:** `c39069873d22` · **base = #42 head** · mergeable: true

### Change
- `loadNoteAssignmentsFromPluginData(host)` on `plugin-data-adapter.ts`
- Composition root no longer calls `Plugin.loadData()` directly for assignments
- New test: `tests/unit/architecture/plugin-data-boundary.test.ts`
  - AST scan: any `loadData`/`saveData` call outside adapter = failure
- Expanded `plugin-data-adapter` unit tests

### Value
Enforces single storage boundary — required for honest durable write/read-back and generation tracking.

---

## PR #44 — own pending resources and observe unload persistence
**Head:** `db876038d3c5` · **base = #43 head** · mergeable: true

### Change
- `onunload`: best-effort `persist()` started synchronously; owned refs nulled (session, controller, packageFileIO, pending import state)
- Does not claim async unload can await Obsidian’s sync hook
- Failed save logged after promise settles
- Skips persist if startup load marked unhealthy
- Live Preview `onLayoutReady` guarded with plugin-owned disposer
- Tests: `tests/unit/lifecycle/plugin-unload.test.ts` (+ live-preview / package-file-io lifecycle tests)

### Value
Closes lifecycle gaps (Process 2A-2b/2A-2f class findings) without lying about host unload semantics.

---

## Chain integrity

| PR | Base | Correct sequencing |
|----|------|--------------------|
| #42 | delivery/android-installable | ✓ |
| #43 | #42 head | ✓ |
| #44 | #43 head | ✓ |

Merge order must remain 42 → 43 → 44.

## Re-audit status

| Item | Status |
|------|--------|
| Design direction | CORRECT |
| Automated tests added | YES (architecture AST + lifecycle) |
| CI on heads | #44 head had successful CI historically (db876038) |
| User-scenario closure | N/A for pure architecture; enables durable correctness |
| Recommended | Merge after Gate 1–2 (ZIP + scoped replace) or in parallel if no file conflicts |

Conflicts with ZIP/import PRs expected to be low (visualization/lifecycle vs zip-container/register-actions).
