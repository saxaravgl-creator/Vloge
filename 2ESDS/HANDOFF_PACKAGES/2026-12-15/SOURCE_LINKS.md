# 2ESDS source links

## Canonical product and verification
- Product repository: https://github.com/MyFajr/2esds
- Delivery branch: https://github.com/MyFajr/2esds/tree/delivery/android-installable
- Current delivery HEAD: https://github.com/MyFajr/2esds/commit/b475114e3f308fe26af851542bb791c3b6cae139
- Validated installer: https://github.com/MyFajr/2esds/raw/delivery/android-installable/dist/2ESDS-Android-install-0.1.3.zip
- PR #52 (merged): https://github.com/MyFajr/2esds/pull/52
- PR-head CI: https://github.com/MyFajr/2esds/actions/runs/49499330208
- PR-head Package: https://github.com/MyFajr/2esds/actions/runs/49499330197
- Canonical push CI: https://github.com/MyFajr/2esds/actions/runs/49500166739
- Canonical push Package: https://github.com/MyFajr/2esds/actions/runs/49500166741

## Requirements and execution evidence
- Active W0–W10 task: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md
- MASTER HANDOFF: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md
- CURRENT LIVE STATE: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/CURRENT_LIVE_STATE_2026-12-15.md
- Block 01: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_01_LIVE_REVALIDATION_2026-12-15.md
- Block 02: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_02_PR51_REMEDIATION_AND_INTEGRATION_2026-12-15.md
- Block 03: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_03_CHROMIUM_BROWSER_UI_E2E_AND_PR52_MERGE_2026-12-15.md

## Reconciliation
- Merged replacement PR #48: https://github.com/MyFajr/2esds/pull/48 (supersedes stale #39)
- Merged replacement PR #49: https://github.com/MyFajr/2esds/pull/49 (supersedes stale #43)

## Boundaries
Stage 1–7 remains NOT CERTIFIED. Chromium browser UI E2E does not equal Obsidian-host E2E. Real host tests require a disposable profile/vault. Stage 8, production release, tags and Community Plugins publication are out of scope.


## Current canonical state — Block 05 / 2026-12-15
- Product HEAD: https://github.com/MyFajr/2esds/commit/38bd19f2599744002f468d75121a4b6851a29a78
- PR #53 merged: https://github.com/MyFajr/2esds/pull/53
- PR-head CI #49548325739 PASS: https://github.com/MyFajr/2esds/actions/runs/49548325739
- PR-head Package #49548325810 PASS: https://github.com/MyFajr/2esds/actions/runs/49548325810
- Canonical CI #49548640258 PASS: https://github.com/MyFajr/2esds/actions/runs/49548640258
- Canonical Package #49548640269 PASS: https://github.com/MyFajr/2esds/actions/runs/49548640269
- Browser artifact #16883442078 (41,143 bytes; SHA-256 `9ed9f6732cea1f9fc88f00bccd15b2864db9a55a2cec21f1b0f8bce6324a29d8`).
- Package artifact #16883481281 (464,748 bytes; SHA-256 `bfd22e81f0003d02451917b5de274dd34bb25549f9936972cf934da448988837`).
- Latest report: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_05_PR53_MERGE_AND_CANONICAL_VALIDATION_2026-12-15.md
- New UI test covers Trash permanent-delete confirmation/cancel/focus/feedback/readback only; complete button coverage unfinished. Obsidian host E2E NOT VERIFIED; Stage 1–7 NOT CERTIFIED.
