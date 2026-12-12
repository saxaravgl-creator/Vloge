# Stage 2 Semantic — unit evidence snapshot
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Test files present

| File | Role |
|------|------|
| `tests/unit/semantic-classes/catalog.test.ts` | Catalog / 30 IDs |
| `tests/unit/semantic-classes/validation.test.ts` | Validators |
| `tests/unit/semantic-classes/api.test.ts` | Public API |
| `tests/unit/semantic-classes/combination-rules.test.ts` | **435 pairs** + explicit rules |
| `tests/unit/semantic-classes/all-ids-visual-contract.test.ts` | Visual contract all IDs |
| `tests/unit/semantic-markup/parser.test.ts` | Parser |
| `tests/unit/semantic-markup/parser-scope.test.ts` | Scope / exclusions |
| `tests/unit/reading-view/semantic-dom.test.ts` | Reading View DOM |
| `tests/unit/live-preview/semantic-decoration.test.ts` | Live Preview decorations |
| Fixtures under `tests/fixtures/semantic-markup/` | Adversarial / edge cases |

## Combination matrix claims exercised in code

From `combination-rules.test.ts`:
- Explicit classified rules length 83, unique unordered keys
- Contextual rules require condition; disallowed require reason
- **All 435 unordered pairs** classified; distribution asserted
- Unclassified remain undecided (not silently allowed)
- Documented foreign-term overlap allowed
- Contradictory/mutually exclusive roles rejected
- Symmetric status for (a,b) and (b,a)

## Relation to W1-B Stage 2 matrix

W1-B Stage 2 shard is largely NOT VERIFIED at product-row level by design (atomization ≠ conformance).  
This snapshot records that **unit-level machinery for the 30 IDs and 435-pair matrix exists and is non-trivial**.  

Converting individual W1-B atoms to PASS still requires row-level linkage (exact source line → exact test ID → exact SHA output). Recommended: append evidence pointers to existing Stage 2 shard rather than a new matrix.

## Fork PR #9

Source/docs reconciliation with ADR-002/004 — supports honesty of catalog status labels; does not by itself create implementation PASS.

## Gaps

- Full adversarial corpus vs every parser exclusion (code/fence/link) — partially covered by fixtures; exhaustive claim NOT VERIFIED
- Reading View + Live Preview + diagnostics survive pipeline — unit tests exist; host E2E OWNER-HOST-DEFERRED
- Performance of combination lookup — NOT MEASURED

## Status summary

| Concern | Status |
|---------|--------|
| 30 semantic IDs in catalog tests | PASS (unit surface exists) |
| 435-pair classification test | PASS (unit) |
| Parser + scope unit tests | PASS (surface exists) |
| W1-B atom-by-atom PASS | NOT VERIFIED (needs append linkage) |
| Real Obsidian render | OWNER-HOST-DEFERRED |
