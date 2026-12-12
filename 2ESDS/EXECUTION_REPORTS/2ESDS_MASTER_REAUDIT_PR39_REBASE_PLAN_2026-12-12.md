# PR #39 rebase plan onto ZIP-fixed base
**Date:** 2026-12-12

## File overlap with PR #46 (ZIP)

| Only overlap | `tests/unit/persistence/zip-container.test.ts` |
|--------------|-----------------------------------------------|

All other #39 files are disjoint (register-actions, backup-restore, library-repository, integration tests).

**Expected conflict risk:** low — possible test-file merge noise only.

## Recommended sequence

1. Merge #46 when Quality gate green.
2. Rebase #39 onto new `delivery/android-installable` head:
   ```text
   git fetch origin
   git checkout fix/stage7-scoped-import-replace-preserve-other-library
   git rebase origin/delivery/android-installable
   ```
3. Resolve zip-container.test.ts if both sides touched it (keep #46 boundary test + any #39 additions).
4. `npm run check` / CI full.
5. Merge #39.

## Why #39 still matters after #46

#46 only fixes size policy. #39 fixes:
- scoped replace (data-loss P0)
- typed wizard scope
- backup historyIntegrity
- import/backup races

Both are required for Stage 7 data gate.
