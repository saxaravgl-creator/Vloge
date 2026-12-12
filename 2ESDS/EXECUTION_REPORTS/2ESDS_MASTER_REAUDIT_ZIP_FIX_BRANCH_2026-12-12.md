# Code deliverable — ZIP 16 MiB removal + robust 50 MiB boundary test
**Date:** 2026-12-12  
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12

---

## Delivered

| Item | Value |
|------|-------|
| Fork branch | `fix/stage7-zip-50mib-boundary-robust-2026-12-12` |
| Head SHA | `9e95d67baa89` |
| Base | `11b0c3b683ba` (upstream baseline) |
| Fork PR | https://github.com/saxaravgl-creator/2esds/pull/10 |

## Commits on the branch

1. `0590b35345ec` — `fix(stage7): remove undocumented 16 MiB per-record ZIP limit (metadata only)`  
   (identical direction to upstream PR #40)
2. `9e95d67baa89` — `test(stage7): replace fragile exact-50MiB ZIP test with robust binary-search boundary`

## What changed

- `src/features/persistence/zip-container.ts` — 16 MiB limit now applies only to metadata entries; Palette/Background records use the shared 150 MiB package budget.
- `tests/unit/persistence/zip-container.test.ts` — fragile exact-size test replaced by binary-search that:
  - finds the largest nested size still ≤ 50 MiB,
  - asserts the resulting archive is within 256 KiB of the limit,
  - asserts `+1` byte yields `ARCHIVE_TOO_LARGE`.

All other valuable tests from PR #40 (large records >16 MiB, nested 32 MiB exact/over, etc.) are preserved.

## Next verification steps

1. Run on the branch:
   ```bash
   npx vitest run tests/unit/persistence/zip-container.test.ts
   npx vitest run tests/integration/stage7-*.test.ts
   npm run check
   ```
2. If green → this branch is the clean candidate to supersede/refresh upstream PR #40.
3. Then rebase #39 on top of it.

## Status

**Code + test fix delivered and opened as PR #10 in the working fork.**  
Waiting for CI / local green to move the Stage 7 ZIP size gate from PARTIAL toward PASS.
