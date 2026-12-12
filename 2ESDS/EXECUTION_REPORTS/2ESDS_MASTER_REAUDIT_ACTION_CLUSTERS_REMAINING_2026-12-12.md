# Action ID Clusters — Object / Category / Search / Settings / Trash
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`  
**Handler coverage:** 121/121 (confirmed earlier)

---

## Object lifecycle

| Action ID | Handler | Evidence notes |
|-----------|---------|----------------|
| action.object.copy-id | Yes | |
| action.object.create | Yes | library.createPalette/Background when stage≥7 |
| action.object.create-from | Yes | |
| action.object.duplicate | Yes | |
| action.object.edit | Yes | |
| action.object.export | Yes | ZIP path; interacts with size contract |
| action.object.favorite.add/remove | Yes | |
| action.object.inspect-json | Yes | |
| action.object.move-category | Yes | |
| action.object.open / open-details / preview | Yes | navigation |
| action.object.rename | Yes | |
| action.object.trash | Yes | |
| action.object.update-metadata | Yes | |
| action.object.version.restore / versions.open | Yes | history integrity in #39 |

Gaps: durable create→reload identity, version restore after backup — partially covered by stage7 tests; full UI path OWNER-HOST-DEFERRED.

## Category

| Action ID | Handler |
|-----------|---------|
| action.category.cover.remove/set | Yes |
| action.category.create.background/palette | Yes |
| action.category.export | Yes |
| action.category.hide/show/pin | Yes |
| action.category.merge | Yes |
| action.category.move-items | Yes |
| action.category.open | Yes |
| action.category.rename/reorder/sort | Yes |
| action.category.trash | Yes |
| action.category.update-metadata | Yes |

Owner-kind separation (Palette vs Background categories) is explicitly tested in PR #39 import conflict preview.

## Search / Filter / Sort

| Action ID | Handler |
|-----------|---------|
| action.search.clear/open/query/history.clear | Yes |
| action.filter.open/reset/set | Yes |
| action.sort.set | Yes |

Search debounce unit tests exist. UI entry points present in gallery renderer.

## Trash

| Action ID | Handler | Notes |
|-----------|---------|-------|
| action.trash.open | Yes | also serves deprecated alias library.open.trash |
| action.trash.restore | Yes | |
| action.trash.delete-permanently | Yes | |
| action.trash.empty | Yes | confirmation path |

## Settings / Diagnostics / Ops

| Action ID | Handler |
|-----------|---------|
| action.settings.hotkey.configure | Yes |
| action.settings.preference.set | Yes |
| action.settings.reset | Yes |
| action.diagnostics.copy-report | Yes |
| action.command.availability.explain | Yes |
| action.operation.undo/redo/report.open/report.copy | Yes |
| action.activity-log.* | Yes |
| action.migration.run | Yes |
| action.preview.* | Yes |

## Summary across all clusters

- **Registry → handler:** complete (121/121).
- **Unit/integration evidence:** strong for import/backup/ZIP/selection/editor; present but thinner for some settings/hotkey paths.
- **Durable write → read-back → UI feedback:** best covered for Stage 7 import/backup (especially after #39); Gallery layout still needs #38.
- **Real browser E2E + real Obsidian host:** still missing / OWNER-HOST-DEFERRED.

No additional missing handlers found. Remaining work is evidence depth and open PR integration, not registration gaps.
