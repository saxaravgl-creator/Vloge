# 2ESDS source links — updated after Block 09

## Canonical product and verification
- Product repository: https://github.com/MyFajr/2esds
- Delivery branch: https://github.com/MyFajr/2esds/tree/delivery/android-installable
- Current delivery HEAD: https://github.com/MyFajr/2esds/commit/072fd389afface48af28f77cc966b8f1e59387f2
- Product version: `0.1.3` (this block did not publish a release or tag).
- PR #57 (merged): https://github.com/MyFajr/2esds/pull/57
- PR-head CI: https://github.com/MyFajr/2esds/actions/runs/49599077284
- PR-head Package: https://github.com/MyFajr/2esds/actions/runs/49599077184
- Canonical post-merge CI: https://github.com/MyFajr/2esds/actions/runs/49599442726
- Canonical post-merge Package: https://github.com/MyFajr/2esds/actions/runs/49599442634
- Canonical Browser artifact: https://github.com/MyFajr/2esds/actions/runs/49599442726/artifacts/16908667822
- Canonical Package artifact: https://github.com/MyFajr/2esds/actions/runs/49599442634/artifacts/16907884848
- Browser artifact size: 112,788 bytes; Actions digest: `sha256:f59ef03441424668ddc60c2eebb8b0179fa482737399553393fcde36811b17c8`.
- Package artifact size: 465,033 bytes; Actions digest: `sha256:ec5fdaa252d1ddaefcb5b83e0707c4a0ed1a043f1d017f7c73e8c8944ef78bc8`.

## Block 09 evidence
- Execution report: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_09_BACKGROUND_BUNDLE_IMPORT_E2E_2026-12-15.md
- Scope: Background Merge from mixed ZIP; full Bundle Merge; Background Replace; typed category ownership; cross-kind isolation; authoritative read-back.
- Only `tests/browser/e2e-entry.ts` changed (216 additions); production/runtime unchanged.
- Synthetic data + injected PackageFileIO adapter; native Obsidian modal/host E2E is NOT VERIFIED.

## Coordination and requirements
- MASTER HANDOFF: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md
- Active master task: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md
- Current live state: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/CURRENT_LIVE_STATE_2026-12-15.md
- New-chat prompt: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/PROMPT_FOR_NEW_CHAT.md
- START HERE: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/START_HERE.md

## W0 notes
- Fork PR #4 and #10 are substantially superseded by canonical code/tests; do not merge blindly.
- Fork PR #8 carries useful unintegrated fail-closed test-discovery/core-boundary work; current canonical still has `passWithNoTests: true`.
- Fork PR #9 is a separate Stage 2 semantic-policy change needing accepted-ADR/catalog reconciliation.

## Truth boundaries
- Stage 1–7: NOT CERTIFIED.
- Real Obsidian Desktop host E2E and native Obsidian modal/picker flows: NOT VERIFIED.
- Stage 8, production release/tags and Community Plugins remain out of scope.

## Binary archive
- The adjacent ZIP remains a historical pre-Block-09 snapshot. `CHECKSUMS.sha256` records the checksum of that old binary only. Do not use it as the current handoff.
