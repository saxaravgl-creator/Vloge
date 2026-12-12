# Stage 7 Evidence Update — ZIP size + Scoped Replace
**Date:** 2026-12-12  
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12  
**Append-only evidence for existing W1-B Stage 7 matrix**

---

## 1. ZIP size contract (normative)

| Atom / requirement | Previous status | New evidence | Updated status |
|--------------------|-----------------|--------------|----------------|
| No per-Palette/Background 16 MiB payload cap; only 50 MiB archive + 150 MiB decompressed tree | NOT VERIFIED / defect confirmed in baseline | Fork branch `fix/stage7-zip-50mib-boundary-robust-2026-12-12` @ `e1a9e79b9aa7`; Quality gate **SUCCESS**; code removes per-record 16 MiB; robust boundary + interop fixtures green | **PASS (source + unit)** |
| Exact 50 MiB hard limit enforced | PARTIAL (fragile test red on upstream #40) | Binary-search test accepts under limit, rejects over; nested budget interaction handled | **PASS (unit)** |
| Large Palette/Background records > 16 MiB accepted | NOT VERIFIED | Explicit test “round-trips Palette and Background records larger than 16 MiB” green on same head | **PASS (unit)** |

**Limitations still open:** OWNER-HOST-DEFERRED (real Obsidian host), package artifact rebuild (dist/ not regenerated on source-only branch).

**Pointers:**
- Code: `src/features/persistence/zip-container.ts` (MAX_METADATA_ENTRY_UNCOMPRESSED_BYTES)
- Tests: `tests/unit/persistence/zip-container.test.ts`, `tests/unit/persistence/zip-interop-fixtures.test.ts`
- PR: https://github.com/saxaravgl-creator/2esds/pull/10
- Upstream equivalent intent: PR #40

## 2. Scoped ZIP replace (data preservation P0)

| Atom / requirement | Previous status | New evidence | Updated status |
|--------------------|-----------------|--------------|----------------|
| Palette-only replace must not delete Background records/categories/recents/preferences | Defect in baseline (global replace) | PR #39 `buildScopedReplacementSnapshot` + tests “replaces Background without deleting Palette…” and “replaces Palette without deleting Background…” | **PASS (source + integration)** pending CI green on #39 head |
| Background-only replace must not delete Palette… | same | same | same |
| Typed import wizard shows only requested type + its categories | NOT VERIFIED | Test “shows only the requested library type and its categories in the selection wizard” | **PASS (integration)** pending CI |
| Import modal race / cancel safety | PARTIAL | Multiple tests under “discrete import dialog failures and cancellation” + commit-pending flag | **PASS (integration)** pending CI |
| Backup history integrity digest | NOT VERIFIED | `historyIntegrity` SHA-256 + restore verification in #39 | **PASS (source + unit/integration)** pending CI |
| Backup restore serialization (no concurrent restore/create) | NOT VERIFIED | `backupRestorePending` guard + deferred-save race test | **PASS (integration)** pending CI |

**Pointers:**
- Code: `src/features/navigation/register-actions.ts` (`buildScopedReplacementSnapshot`, `runScopedImport`, backup guards)
- Code: `src/features/persistence/backup-restore.ts`
- Tests: `tests/integration/stage7-import-pipeline.test.ts` (large addition), `tests/integration/stage7-backup.test.ts`
- PR: https://github.com/MyFajr/2esds/pull/39

## 3. Recommended matrix note (append to W1-B Stage 7 shard)

When updating the existing Stage 7 atomic matrix, link the atoms above to:
- exact SHAs (`e1a9e79b9aa7` for ZIP; `398922eb2c33` for scoped replace once CI confirmed)
- test IDs / describe blocks listed
- status values: PASS only where green evidence exists; keep PARTIAL/NOT VERIFIED otherwise
- residual: OWNER-HOST-DEFERRED for real device/host

Do **not** create a parallel matrix. Append evidence rows / status history only.

## 4. Merge readiness

1. ZIP fix (our PR #10) — tests green → ready as base.
2. After #10 (or equivalent upstream #40 refresh) lands → rebase #39 → re-run import/backup suite.
3. Then #41, #42→#43→#44, finally #38.
