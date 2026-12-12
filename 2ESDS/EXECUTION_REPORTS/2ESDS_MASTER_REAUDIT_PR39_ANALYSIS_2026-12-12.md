# Deep Analysis — Upstream PR #39
**PR:** https://github.com/MyFajr/2esds/pull/39  
**Head:** `fix/stage7-scoped-import-replace-preserve-other-library` @ `398922eb2c33`  
**Base:** `delivery/android-installable` @ `11b0c3b683ba`  
**Stats:** 43 commits, 8 files, +1965 / −73  
**Mergeable:** True  
**Date of analysis:** 2026-12-12

---

## 1. Purpose (from PR body)

Stage 7 remediation package addressing multiple confirmed defects:

### P0 — Scoped ZIP replace was destroying the other library type
Previously `action.import.palette` / `action.import.background` built a partial snapshot and called global `importSnapshot(..., "replace")`.  
That replaced the **entire** library, so importing only Palettes silently deleted all Backgrounds (and vice versa) while reporting success.

**Fix:** Build a *scoped* replacement snapshot = current library + only the incoming target scope. Other type’s records, categories, recents and preferences are preserved.

### P2 — Typed import wizard scope
Wizard previously showed all record kinds from the ZIP and filtered only after selection.  
Now filters *before* opening the wizard so a Palette import only offers Palette records + Palette categories.

### P1 — Backup history integrity
Backups store object-version + undo/redo history. Integrity comparison previously ignored those fields.  
New backups include SHA-256 `historyIntegrity` over `objectVersions` / `undoEntries` / `redoEntries`. Restore verifies it. Legacy backups without the digest remain readable but drop unverifiable history.

### P1 — Idempotent readback after mixed duplicate import
`reloadFromHost()` could return `GENERATION_CONFLICT` after a successful mixed-bundle import that duplicated conflicting records. Fixed for authoritative readback.

### Race / concurrency hardening (UI-level)
- Import modal races: late-resolved promises from cancelled Inspect/Commit are discarded.
- Commit-pending flag prevents overlapping Commit / Cancel / Inspect.
- Backup restore is now serialized with `backupRestorePending` guard; competing Backup/Create, Restore, Inspect, Cancel are refused with warning feedback.
- Unexpected rejected promises mark session unhealthy and ask user to reload.

## 2. Files touched (focused)

| File | Δ | Role |
|------|---|------|
| `src/features/navigation/register-actions.ts` | +374 / −53 | Main action handlers for import/backup/selection |
| `src/features/persistence/backup-restore.ts` | +52 / −12 | History integrity + restore serialization |
| `src/features/persistence/library-repository.ts` | +9 / −2 | Small repository support |
| `tests/integration/stage7-import-pipeline.test.ts` | +1137 | Large new coverage of scoped replace, races, partial import |
| `tests/integration/stage7-backup.test.ts` | +170 | Backup restore races + integrity |
| `tests/integration/stage7-persistence-faults.test.ts` | +91 | Fault injection |
| `tests/unit/persistence/backup-restore.test.ts` | +102 | Unit coverage of new digest |
| `tests/unit/persistence/zip-container.test.ts` | +30 | Small additions |

## 3. Assessment against master re-audit criteria

| Criterion | Status | Evidence |
|-----------|--------|----------|
| Real product code paths (not pure mocks) | PASS | Changes in register-actions + repository + backup-restore |
| Durable write → read-back | ADDRESSED | Explicit fixes for generation conflict and history integrity |
| Scoped replace preserves other type | ADDRESSED (P0) | Core claim of the PR |
| Race / cancellation safety | ADDRESSED | Multiple new integration tests with deferred promises |
| Honest partial-import feedback | CLAIMED | Described in body |
| Test evidence volume | STRONG | >1 300 lines of new integration tests |
| Full CI green on head | UNKNOWN | No check-runs recorded for this exact SHA at time of analysis |
| Real Obsidian host / device | OWNER-HOST-DEFERRED | Correctly out of scope |

## 4. Risks / review points before recommending merge

1. **43 commits on one PR** — need to confirm the history is linear and does not contain intermediate broken states that could complicate future bisect.
2. **register-actions.ts is large** (+374 lines) — the change surface is concentrated; careful review of every import/backup code path is required.
3. **Interaction with PR #40** (ZIP size limits) — both touch Stage 7 import/export. Merge order matters; prefer #40 first (smaller, normative) then rebase #39.
4. **History integrity digest** — confirm that legacy backups without the digest still restore package data correctly and only drop history (as claimed).
5. **Session-unhealthy marking** on unexpected rejection — verify it does not leave the UI permanently blocked without a clear recovery path.

## 5. Recommended next actions for this PR

1. Trigger / re-run CI on current head if possible.
2. Independent local verification of the two key scenarios:
   - Palette-only replace leaves Backgrounds intact (and vice versa).
   - Concurrent Restore + Backup/Create is correctly serialized.
3. After #40 is green, rebase #39 onto the updated base and re-verify.
4. Once green and reviewed → merge recommendation with explicit note that Desktop Obsidian confirmation remains OWNER-HOST-DEFERRED.

## 6. Status in master re-audit

**PR #39 is high-value, correctly scoped Stage 7 remediation.**  
It directly closes several P0/P1 findings that the atomic matrix and previous audits flagged.  
It does **not** yet close the 50 MiB ZIP boundary (that is #40).  
It does **not** claim real-device verification.

Classification for the ledger: **ACTIVE — high priority, needs CI confirmation + light ancestry hygiene before merge.**
