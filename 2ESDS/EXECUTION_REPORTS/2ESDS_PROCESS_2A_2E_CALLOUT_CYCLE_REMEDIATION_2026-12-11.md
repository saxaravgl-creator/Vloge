# 2ESDS — Process 2A-2e: Callout runtime import-cycle remediation

**Date:** 2026-12-11  
**Status:** DONE — focused remediation is implemented, committed and validated on an OPEN / DRAFT product PR. Not merged.  
**Canonical product repository:** `MyFajr/2esds`  
**Base:** `delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Product branch:** `delivery/stage1-callout-import-cycle-2026-12-11`  
**Final product HEAD:** `001f2911521b7df961310ae5dbdef5fb31fc63fc`  
**Product PR:** [#42 — fix(architecture): remove callout runtime import cycle](https://github.com/MyFajr/2esds/pull/42)  
**Evidence branch:** `saxaravgl-creator/Vloge:coordination/2esds-stage1-7-30pct-2026-12-11`

> This checkpoint closes the specific source-level Callout import-cycle finding on the unmerged proposal branch. It does not close the separate storage-adapter bypass, unload-persistence limitation, missing original Stage 1 source, or any broader Stage 1–7 certification.

## 1. Starting finding

Process 2A-2b identified a runtime import cycle among:
- `src/core/visualization/callout-styles.ts`;
- `src/core/visualization/callout-contract.ts`;
- `src/core/visualization/callout-render.ts`.

The cycle came from the contract parser and renderer importing the family constants/type from the styles module while the styles module itself imported both the parser and renderer. It was a confirmed source-level runtime cycle; no runtime rendering crash had been reproduced.

## 2. Implementation committed

A focused product branch was created directly from the exact canonical baseline `11b0c3b683bafc0e26bb9038f0539a0cc0334743`; the divergent owner fork branch was not used.

### 2.1 Leaf module and dependency direction

Added `src/core/visualization/callout-families.ts` as a dependency-free leaf module. It owns:
- canonical `CALLOUT_FAMILIES`;
- derived `CalloutFamily` union type;
- canonical `CALLOUT_ALIAS_TO_FAMILY` alias map.

Changed:
- `callout-contract.ts` to import the family contract from `callout-families.ts`;
- `callout-render.ts` to import the family contract from `callout-families.ts`;
- `callout-preview.ts` to import family/type directly from `callout-families.ts`.

`callout-styles.ts` imports the leaf contract and explicitly re-exports `CALLOUT_ALIAS_TO_FAMILY`, `CALLOUT_FAMILIES`, and `CalloutFamily`. This preserves existing import paths for other product consumers while removing the cycle-causing reverse edges.

### 2.2 Automated regression guard

Added `tests/unit/architecture/runtime-import-graph.test.ts`.

The AST-based test:
- walks production `src/**/*.ts(x)`;
- reads static imports and re-exports and literal dynamic imports;
- distinguishes runtime edges from type-only imports/re-exports;
- resolves internal relative TypeScript module paths;
- fails when a runtime cycle exists.

The first test run correctly found no cycle after the refactor; a test assertion initially compared an empty `undefined` result to `null`. That assertion was corrected, then the final PR-head run passed. The test now protects the entire production relative-import graph, not just the three Callout modules.

### 2.3 Package workflow authorization

Added the exact product branch name to the existing Package workflow allowlist for its generated-output refresh step. This did not broaden the rule to all branches. It allowed the existing deterministic packaging step to update `main.js`, `dist/2esds/main.js`, `dist/SHA256SUMS.txt`, and the versioned install ZIP.

GitHub Actions created the generated-output commit:
- `001f2911521b7df961310ae5dbdef5fb31fc63fc`;
- message: `build: refresh reproducible installable package`;
- parent: `e90dbf12544c143b1f3e401815f578add45a64bf`.

The final branch compare against the original base showed **11 changed files**: source/test refactor, the narrow Package workflow allowlist, and the reproducible generated deliverables. No manifest version change was introduced.

## 3. Final exact-PR-head verification

Both required workflows were re-run via the product PR event on the **final PR head** `001f2911521b7df961310ae5dbdef5fb31fc63fc`, not merely on an intermediate source commit.

| Gate | Run | Final conclusion | Evidence |
|---|---:|---|---|
| CI | [48829981115](https://github.com/MyFajr/2esds/actions/runs/48829981115) | **SUCCESS** | Typecheck, lint, Prettier, tests, production build and package validation all passed |
| Package | [48829981090](https://github.com/MyFajr/2esds/actions/runs/48829981090) | **SUCCESS** | Quality gate, version consistency, exact dist inventory, source/build reproducibility, SHA-256 verification and ZIP entry/integrity checks all passed |

CI test summary at the exact final PR head:
- **99 test files passed**;
- **1,104 tests passed**;
- 0 failed.

Package verification explicitly logged:
`Package verified: inventory, SHA-256 and ZIP structure OK`.

The current product PR snapshot after the final checks:
- PR #42: **OPEN / DRAFT / NOT MERGED**;
- base: `delivery/android-installable` at `11b0c3b...`;
- head: `delivery/stage1-callout-import-cycle-2026-12-11` at `001f291...`;
- GitHub reports `mergeable=true`.

Earlier intermediate commits in the same branch had transient typecheck/format/assertion failures while the new guard was being brought into compliance. Those were corrected before the final two workflows above; do not carry the earlier failed run statuses forward as the final result.

## 4. Finding closure and Stage 1 atom status

| Item | Result after Process 2A-2e |
|---|---|
| ARCH-2A-2B-01 — three-module Callout runtime import cycle | **REMEDIATED ON OPEN / DRAFT PR #42**; final PR-head AST regression test passes |
| S1-C05 — inward dependency direction | **PARTIAL / VERIFIED ON PR HEAD** for the focused internal relative-import graph; PR not merged and broad architecture certification remains separate |
| S1-C07 — no runtime cycles | **REMEDIATED ON OPEN / DRAFT PR #42**; no-cycle test passes on exact final PR head; do not mark as merged/base-branch state |
| ARCH-2A-2B-02 — direct note-assignment `this.loadData()` in `plugin.ts:251` | **OPEN** |
| ARCH-2A-2B-03 — fire-and-forget `librarySession.persist()` in `onunload()` | **OPEN**; durable data loss was not reproduced, and host unload/reload is not verified |
| ARCH-2A-2B-04 — missing real plugin-hook final-persistence regression test | **OPEN** |
| Original standalone Stage 1 primary specification | **NOT LOCATED** in the checked-in TZ archive; provenance gap remains open |

Stage 1 atoms S1-C01…C24 remain derived audit IDs from the currently accepted `AGENTS.md`, ADR-001, ADR-022 and Architecture Overview. The missing original Stage 1 specification has not been recovered.

## 5. Scope and release status

- Process 2A-2e: **DONE** for the focused Callout cycle remediation and final exact-PR-head CI/Package verification.
- Product PR #42: **OPEN / DRAFT / NOT MERGED**.
- No merge, release or tag was performed.
- No change was made to the canonical product base branch.
- The storage-adapter bypass and unload-persistence findings remain separate work.
- Stage 1: **PARTIAL / NOT CERTIFIED**.
- Stage 1–7: **NOT CERTIFIED**.

## 6. Next bounded block — Process 2A-2f

1. Route the remaining note-assignment startup read through a typed persistence adapter API or validated startup snapshot; add a regression test that prevents composition-root direct host reads.
2. Complete the lifecycle event/resource ownership inventory and test the actual plugin `onunload()` hook's final pending-persistence behavior.
3. Define the real unload guarantee accurately: the Obsidian lifecycle hook is synchronous; do not claim a best-effort final write is durable without a host-level reproduction.
4. Continue remaining S1-C10/C13/C15/C22 traceability (event registration, Android API inventory, suppression inventory, keyboard/focus/accessibility).
5. Preserve PR #42 as a reviewable, unmerged focused proposal; do not merge it as part of this checkpoint.

**Resume invariant:** begin from live product PR #42 and its exact head, confirm whether it has changed, and keep the original Stage 1 source gap visible. Never carry CI/Package PASS to a new SHA without checking it again.
