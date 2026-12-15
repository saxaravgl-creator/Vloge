# 2ESDS source links — updated after Block 07

## Canonical product and verification
- Product repository: https://github.com/MyFajr/2esds
- Delivery branch: https://github.com/MyFajr/2esds/tree/delivery/android-installable
- Current delivery HEAD: https://github.com/MyFajr/2esds/commit/96455461f4a1dae0ca6d66050cc9d5994b927e54
- Validated installer: https://github.com/MyFajr/2esds/raw/delivery/android-installable/dist/2ESDS-Android-install-0.1.3.zip
- PR #55 (merged): https://github.com/MyFajr/2esds/pull/55
- PR-head CI: https://github.com/MyFajr/2esds/actions/runs/49573547766
- PR-head Package: https://github.com/MyFajr/2esds/actions/runs/49573547062
- Canonical post-merge CI: https://github.com/MyFajr/2esds/actions/runs/49574181570
- Canonical post-merge Package: https://github.com/MyFajr/2esds/actions/runs/49574181500
- Canonical Browser artifact: https://github.com/MyFajr/2esds/actions/runs/49574181570/artifacts/16897915276
- Canonical Package artifact: https://github.com/MyFajr/2esds/actions/runs/49574181500/artifacts/16897350900

## Block 07 evidence
- Execution report: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_07_ZIP_IMPORT_EXPORT_BACKUP_RESTORE_2026-12-15.md
- Browser artifact size: 107,230 bytes
- Browser artifact SHA-256: `96cf912e170533e061a79829cf8188ac3a374e3ecccb43e043f075a4f2c0696c`
- Package artifact size: 465,033 bytes
- Package Actions artifact SHA-256: `b5c44ca4ac8d750764bedc06d830c7bbb511c7a15c76a2ddbc93676aff30ff6e`
- Installer ZIP size: 124,983 bytes; Git blob: `07ffbf25d013f2ab516ad7620eb478f1348e8403`.

## Coordination and requirements
- MASTER HANDOFF: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md
- Active master task: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md
- Current live state: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/CURRENT_LIVE_STATE_2026-12-15.md
- New-chat prompt: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/PROMPT_FOR_NEW_CHAT.md
- START HERE: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/HANDOFF_PACKAGES/2026-12-15/START_HERE.md

## Truth boundaries
- Stage 1–7: NOT CERTIFIED.
- Real Obsidian Desktop host E2E: NOT VERIFIED.
- Native Obsidian modal/picker flows: NOT VERIFIED; Block 07 uses an injected deterministic PackageFileIO adapter.
- Chromium/CDP evidence uses synthetic data and PluginDataHost; it is not Obsidian host testing.
- Stage 8, production release/tags and Community Plugins remain out of scope.
