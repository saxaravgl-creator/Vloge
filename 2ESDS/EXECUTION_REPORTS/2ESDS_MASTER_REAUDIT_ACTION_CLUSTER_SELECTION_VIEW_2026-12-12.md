# Action ID Clusters — Selection + View/Gallery
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

---

## 1. Full handler coverage check (all 121)

- Canonical Action IDs: **121**
- Registered via `reg()`: **120**
- Missing: `action.library.open.trash` — **intentionally** a deprecated alias of `action.trash.open` (comment in register-actions.ts: "G-09: action.library.open.trash is deprecatedAliasOf action.trash.open — single handler below.")
- **Result: 121/121 covered** (via alias). No missing handlers.

## 2. Selection cluster

| Action ID | Handler | Notes |
|-----------|---------|-------|
| action.selection.clear | Yes | |
| action.selection.duplicate | Yes | |
| action.selection.enter | Yes | |
| action.selection.exit | Yes | |
| action.selection.export | Yes | |
| action.selection.favorite.add | Yes | |
| action.selection.favorite.remove | Yes | |
| action.selection.invert | Yes | |
| action.selection.move-category | Yes | |
| action.selection.select-all-results | Yes | |
| action.selection.tags.add | Yes | |
| action.selection.tags.remove | Yes | |
| action.selection.toggle-item | Yes | |
| action.selection.trash | Yes | bulkTrashSession |

Existing tests: `tests/unit/selection-model.test.ts` and integration coverage under stage7 / gallery.

**Gap:** durable multi-select → export/import round-trip + reload still needs explicit browser-level proof (happy-dom covers logic, not real click sequences).

## 3. View / Gallery / Layout cluster

| Action ID | Handler | Persistence? |
|-----------|---------|--------------|
| action.view.set-density | Yes (toggles comfortable ↔ compact) | Needs durable prefs |
| action.view.set-grid | Yes → navigation.setLayout("grid") | Needs durable prefs |
| action.view.set-list | Yes → navigation.setLayout("list") | Needs durable prefs |
| action.view.toggle-metadata | Yes | |

**Related upstream work:** PR #38 (and fork PR #4) exists precisely to make Gallery layout + density **durable** across reloads and to refresh Android installer assets. Currently `mergeable=false` against the moving base.

**Evidence today:**
- Handlers present and wired.
- Unit tests under `tests/unit/gallery/*` and `tests/unit/aud007-view-renderer.test.ts` (the latter expanded in #38).
- Preferences schema changes appear in #38 (`schemas/library-preferences.schema.json`).

**Status:** PARTIAL — logic works in session; durable persistence is the open item tracked by #38.

## 4. Next clusters still to matrix

- Editor (save/undo/redo/validate/preview/discard…)
- Object lifecycle (create/edit/duplicate/trash/versions…)
- Category operations
- Search / Filter / Sort
- Settings / Hotkeys
- Diagnostics / Activity log / Operation report

Each will follow the same template: handler presence → unit/integration evidence → durable write/read-back → UI entry point → known gaps.

## 5. Immediate implication for the re-audit

The Action Registry → handler layer is in good shape (121/121).  
The remaining acceptance work is:

1. Prove durable effects (especially Gallery layout, import scoped replace, backup history).
2. Raise UI E2E confidence (browser mode / Playwright spike).
3. Close the open PRs in the recommended order after green CI.
