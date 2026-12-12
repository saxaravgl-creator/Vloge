# ZIP 50 MiB Boundary Test — Diagnosis
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`  
**PR under analysis:** #40 head `4a0affb34571`  
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12

---

## Observed failure

CI Quality gate on PR #40:
- Annotation on `tests/unit/persistence/zip-container.test.ts:280`
- Test name: `writes an archive at exactly 50 MiB and rejects one byte more`
- Assertion: `expect(exact.ok).toBe(true)` → received `false`

## What the test does

1. Creates a Palette with ~28 MiB of notes.
2. Encodes with a 25 MiB nested padding ZIP → records `initial.bytes.length`.
3. Computes  
   `targetNestedSize = 25 MiB + (50 MiB - initial.bytes.length)`  
   and asserts it stays ≤ 32 MiB nested budget.
4. Re-encodes with that exact nested size and expects `ok: true` + `bytes.length === 50 MiB`.
5. One extra byte must produce `ARCHIVE_TOO_LARGE`.

## Code changes in #40 (correct direction)

- `MAX_ENTRY_UNCOMPRESSED_BYTES` → `MAX_METADATA_ENTRY_UNCOMPRESSED_BYTES`.
- Removed the 16 MiB check from Palette / Background / nested archive **payloads**.
- Left the check only for pure metadata entries (manifest, recents, non-record files).
- Whole-archive 50 MiB and total-uncompressed 150 MiB guards remain.

The encode path (`encodeLibraryZip`) still correctly rejects when `required > MAX_ARCHIVE_BYTES` during the append of local headers + payloads + central directory + end record.

## Likely root causes of the remaining red test

1. **ZIP overhead arithmetic**  
   The test assumes that increasing the nested payload by exactly `(50 MiB - initial.length)` will land the final archive on 50 MiB.  
   In reality the final size also includes:
   - local file headers
   - central directory entries
   - end-of-central-directory record
   - possible DEFLATE size variation of the large notes  
   When the nested padding changes, the central directory size can also change (name lengths are fixed, but the overall layout shifts). The simple linear adjustment is therefore only approximate.

2. **Nested budget interaction**  
   Even if the outer size calculation is close, the 32 MiB nested budget may still reject the adjusted padding under the new code paths, or the test’s `expect(targetNestedSize <= 32 MiB)` may be passing while a later internal check fails.

3. **Non-determinism from compression**  
   The large notes string is generated deterministically, but if any other entry is compressed differently between the two encode calls, the delta calculation drifts.

## Recommended minimal remediation (for a focused follow-up commit)

1. Change the boundary test to a more robust strategy:
   - Binary-search the nested padding size (or a pure padding entry) until the produced archive is as close as possible to 50 MiB without exceeding it.
   - Assert `exact.bytes.length <= 50 MiB` and that `exact.bytes.length + 1` (or a one-byte larger padding) produces `ARCHIVE_TOO_LARGE`.
   - Keep a separate assertion that a payload > 16 MiB for a Palette/Background is accepted (already present and valuable).

2. Alternatively, construct the archive with a single large uncompressed entry whose size is calculated from the known overhead of headers, guaranteeing an exact 50 MiB result without relying on nested padding arithmetic.

3. After the test is green, re-run the full `zip-*.test.ts` + `stage7-*.test.ts` matrix and the package rebuild workflow.

## Status

- **Code direction of #40:** CORRECT (removes the forbidden per-record 16 MiB limit).
- **50 MiB boundary test:** still FAILING on the PR head.
- **Stage 7 ZIP gate:** remains **NOT VERIFIED / PARTIAL** until the boundary test is green on a known SHA.
- No claim of PASS will be made until reproducible green evidence exists.

This diagnosis is append-only evidence for the master re-audit. Next step can be either a minimal test-fix PR on top of #40 or an independent verification branch.
