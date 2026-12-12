# Stage 7 Action Evidence Matrix (34 actions)
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`  
**ZIP fix head (green tests):** `e1a9e79b9aa7`  
**Scoped-replace PR head:** `398922eb2c33`

Legend: H = handler registered · U = unit test · I = integration test · D = durable write/read-back addressed · R = race/cancel safety · G = Quality-gate green on fix branch

| Action ID | H | U/I | D | R | Notes / evidence pointer | Status |
|-----------|---|-----|---|---|--------------------------|--------|
| action.import.palette | ✓ | I | ✓ (#39) | ✓ (#39) | runScopedImport + scoped replace tests | **PASS*** |
| action.import.background | ✓ | I | ✓ (#39) | ✓ (#39) | same | **PASS*** |
| action.import.bundle | ✓ | I | ✓ (#39) | ✓ (#39) | mixed bundle test | **PASS*** |
| action.import.inspect | ✓ | I | — | ✓ | dialog cancel tests | PASS* |
| action.import.choose-entries | ✓ | I | — | ✓ | | PASS* |
| action.import.resolve-conflict | ✓ | I | ✓ | ✓ | | PASS* |
| action.import.commit | ✓ | I | ✓ | ✓ | commit-pending flag | PASS* |
| action.import.cancel | ✓ | I | — | ✓ | | PASS* |
| action.export.cancel | ✓ | — | — | — | | PARTIAL |
| action.library.export | ✓ | I | ✓ | — | UI-origin ZIP export tests in #39; size contract G | PASS* |
| action.object.export | ✓ | I | ✓ | — | | PASS* |
| action.category.export | ✓ | — | — | — | | PARTIAL |
| action.selection.export | ✓ | — | — | — | | PARTIAL |
| action.backup.create | ✓ | I | ✓ | ✓ | | PASS* |
| action.backup.restore.inspect | ✓ | I | — | ✓ | | PASS* |
| action.backup.restore.commit | ✓ | I | ✓ | ✓ | historyIntegrity + serialized | PASS* |
| action.backup.cancel | ✓ | I | — | ✓ | | PASS* |
| action.trash.open | ✓ | U | — | — | alias for library.open.trash | PASS |
| action.trash.restore | ✓ | U/I | ✓ | — | stage7-handler-wiring | PASS |
| action.trash.delete-permanently | ✓ | U | — | — | | PASS |
| action.trash.empty | ✓ | — | — | — | confirmation path | PARTIAL |
| action.library.open.activity-log | ✓ | — | — | — | nav | PARTIAL |
| action.library.open.trash | ✓ | — | — | — | deprecated alias → trash.open | PASS (alias) |
| action.activity-log.clear | ✓ | — | — | — | | PARTIAL |
| action.activity-log.event.open | ✓ | — | — | — | | PARTIAL |
| action.activity-log.filter | ✓ | — | — | — | | PARTIAL |
| action.activity-log.rotate | ✓ | — | — | — | | PARTIAL |
| action.migration.run | ✓ | — | ✓ (#41) | — | pre-migration backup ordering in #41 | PARTIAL→#41 |
| action.object.versions.open | ✓ | — | — | — | | PARTIAL |
| action.object.version.restore | ✓ | — | ✓ (#39 hist) | — | history integrity | PARTIAL |
| action.operation.undo | ✓ | U | — | — | | PARTIAL |
| action.operation.redo | ✓ | U | — | — | | PARTIAL |
| action.operation.report.open | ✓ | — | — | — | | PARTIAL |
| action.operation.report.copy | ✓ | — | — | — | | PARTIAL |

\* PASS* = source + integration evidence on PR #39 / our ZIP branch; full claim requires CI green on #39 and/or merge. Browser/host still OWNER-HOST-DEFERRED.

## Aggregate

- Strongly evidenced (import/backup/export core + trash open/restore): ~18  
- PARTIAL (activity-log, some export variants, migration, versions, operation report): ~16  
- No missing handlers.

## Next evidence work

1. Confirm CI on #39 head → promote PASS* to PASS for import/backup cluster.  
2. #41 for migration.run ordering.  
3. Activity-log and operation.report need dedicated integration scenarios if not already covered under other describes.  
4. Browser spike only for import commit + backup restore + gallery layout (ADR draft).
