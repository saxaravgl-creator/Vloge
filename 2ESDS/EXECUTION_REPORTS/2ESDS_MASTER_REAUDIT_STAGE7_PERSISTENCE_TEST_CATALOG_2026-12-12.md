# Stage 7 persistence — baseline test catalog
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`  
**ZIP fix head (green unit):** `e1a9e79b9aa7`

## Unit tests under `tests/unit/persistence/`

| File | Focus |
|------|-------|
| zip-container.test.ts | Encode/decode, budgets, nested, depth, tamper, large records (on fix branch) |
| zip-interop-fixtures.test.ts | Raw ZIP interop, bomb budgets, entry limits |
| zip-entry-name-fuzz.test.ts | Path safety / entry names |
| zip-mandatory-matrix.test.ts | **11 mandatory cases** (Android 0.1.2 §4): single P/B, mixed, unicode, empty, corrupt, size, integrity, re-import, export round-trip |
| library-repository.test.ts | CRUD, snapshots, conflicts |
| library-session.test.ts | Session / host boundary |
| json-library-io.test.ts | Serialize/parse |
| package-format.test.ts | Package shape |
| backup-restore.test.ts | Backup artifacts (expanded in #39) |
| migrations.test.ts | v0→current, v1→current, unknown fields, reject future |
| startup-recovery.test.ts | Interrupted import/restore recovery, missing recovery point, ambiguous multi-import |
| operation-journal.test.ts | Journal bookends |
| activity-log.test.ts | Activity events |
| plugin-data-adapter.test.ts | Envelope load/save (expanded in #43) |

## Integration tests under `tests/integration/`

| File | Focus |
|------|-------|
| stage7-import-pipeline.test.ts | Large suite; **massively expanded in #39** (scoped replace, races, partial, export UI) |
| stage7-backup.test.ts | Backup path (+ #39 races/integrity) |
| stage7-persistence-faults.test.ts | Fault injection |
| stage7-package-actions.test.ts | Package actions |
| stage7-export-selection.test.ts | Export selection |
| stage7-library.test.ts | Library flows |
| stage7-editor-save.test.ts | Editor save |
| stage7-command-pipeline.test.ts | Command pipeline |

## Mandatory ZIP matrix (baseline) — 11 cases

1. Single Palette import  
2. Single Background import  
3. Palette + Background  
4. Several of each  
5. Unicode/Cyrillic round-trip  
6. Minimal/empty deterministic  
7. Corrupted ZIP rejected  
8. Wrong declared size rejected  
9. Wrong integrity token rejected  
10. Re-import deterministic  
11. Export→import→export preserves IDs/names  

## Gaps closed by open work

| Gap | Closer |
|-----|--------|
| 16 MiB per-record rejection of valid large objects | PR #45 / fork #10 |
| Global replace wiping other library type | PR #39 |
| Backup history integrity | PR #39 |
| Import/backup modal races | PR #39 |
| Migration backup before recovery write | PR #41 |

## Status

Baseline Stage 7 **test surface is already large**. Remaining work is primarily **landing the open PRs** and linking atoms to exact SHAs — not inventing a test suite from zero.
