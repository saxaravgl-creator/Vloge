# 2ESDS Master Re-Audit — Stage 7 Critical Findings (live)
**Date:** 2026-12-12  
**Baseline SHA:** `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12

---

## Confirmed normative violation: per-entry 16 MiB cap

**Location:** `src/features/persistence/zip-container.ts`

```ts
const MAX_ARCHIVE_BYTES = 50 * 1024 * 1024;          // 50 MiB — OK
const MAX_UNCOMPRESSED_BYTES = 150 * 1024 * 1024;    // 150 MiB — OK
const MAX_ENTRY_UNCOMPRESSED_BYTES = 16 * 1024 * 1024; // 16 MiB — UNDOCUMENTED / FORBIDDEN
const MAX_NESTED_ARCHIVE_BYTES = 32 * 1024 * 1024;
```

**Normative position (from Stage 7 ZIP policy + PR #40 body):**  
- Only whole-archive 50 MiB and total decompressed tree 150 MiB are allowed.  
- A separate per-Palette / per-Background / per-entry payload limit is explicitly prohibited.  
- The 16 MiB constant rejects otherwise valid packages that stay under the official budgets.

**Status:** CONFIRMED DEFECT  
**Tracking PR:** upstream #40 (`fix/stage7-zip-object-payload-limit-2026-12-11`) — open, mergeable, 50 commits.  

**Required remediation:**
1. Remove or raise `MAX_ENTRY_UNCOMPRESSED_BYTES` so it does not create a tighter constraint than the official policy.
2. Keep the existing whole-archive and total-uncompressed guards.
3. Add / update the exact 50 MiB boundary test (the one that currently fails).
4. Verify nested archive and depth limits still protect against decompression bombs.
5. Regression: all existing `zip-*.test.ts` + `stage7-*.test.ts` must stay green.

## Other high-value open Stage 7 work

| PR | Focus | Priority | Notes |
|----|-------|----------|-------|
| #39 | Scoped ZIP replace + preserve other library + typed selection + backup integrity | P0 | 43 commits — needs careful ancestry review before merge |
| #41 | Migration backup before recovery write | P1 | Safety ordering |
| #40 | Remove 16 MiB entry cap | P0 | Normative |

## Existing test coverage (baseline)

Strong surface already present:
- `tests/unit/persistence/zip-container.test.ts`
- `tests/unit/persistence/zip-entry-name-fuzz.test.ts`
- `tests/unit/persistence/zip-interop-fixtures.test.ts`
- `tests/unit/persistence/zip-mandatory-matrix.test.ts`
- Multiple `tests/integration/stage7-*.test.ts` (import pipeline, backup, persistence faults, package actions, export selection…)

These tests are the right place to lock the corrected size contract.

## Immediate execution decision

Because the 16 MiB limit is a clear, source-proven deviation from the accepted Stage 7 contract, it is the first code change that will be prepared on an isolated branch in the working fork, with a focused regression test that exercises the 50 MiB boundary.

Next report will contain the exact patch proposal + test plan.
