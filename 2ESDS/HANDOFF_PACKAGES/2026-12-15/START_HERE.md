# 2ESDS — START HERE

**Current handoff date:** 2026-12-15  
**Canonical product HEAD:** `MyFajr/2esds:delivery/android-installable@072fd389afface48af28f77cc966b8f1e59387f2`  
**Latest completed work:** Block 09; PR [#57](https://github.com/MyFajr/2esds/pull/57) merged. Post-merge CI and Package PASS; 103/103 test files and 1167/1167 tests. Background-scoped Merge, full Bundle Merge and Background-scoped Replace Chromium UI E2E PASS. Stage 1–7 remains NOT CERTIFIED.

1. Read [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md) and this README.
2. Read the [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md), especially §34, and the active [W0–W10 master task](../EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md).
3. Read the [Block 09 report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_09_BACKGROUND_BUNDLE_IMPORT_E2E_2026-12-15.md). Block 08 and earlier reports are historical evidence.
4. Re-fetch the live product branch HEAD, PR state, workflow runs and job logs before continuing. Never infer live state from the archive alone.
5. Next recommended bounded block: rebase/review the useful test-integrity changes from fork PR #8 onto a fresh canonical branch — remove `passWithNoTests: true`, add the `src/core` import-boundary guard, and pin PR CI to the exact PR-head SHA. Keep Stage 2 fork PR #9 separate pending accepted-ADR/catalog reconciliation.

**Boundaries:** Block 09 Chromium E2E used synthetic data and an injected deterministic PackageFileIO adapter with production renderer/dispatcher/persistence. It did not test native Obsidian modal interactions or a real Obsidian Desktop host. Use only synthetic data and disposable test environments; never access the owner's personal vault/profile/device/data. Stage 1–7 remains NOT CERTIFIED. Stage 8/release/tags/Community Plugins remain out of scope.

**Archive note:** The adjacent handoff ZIP is still a pre-Block-09 snapshot (Block 07). Do not use its embedded HEAD/status as current. Use the live-state and master handoff files above. Its recorded checksum remains a checksum of that old archive only; the ZIP was not rebuilt in this block.

**Execution:** Work autonomously in bounded batches. Stop after each logical block, publish an append-only report, update MASTER HANDOFF and all relevant handoff text, verify exact SHAs, then stop. Refresh binary ZIP/checksum only when the exact binary publication and readback can be verified.
