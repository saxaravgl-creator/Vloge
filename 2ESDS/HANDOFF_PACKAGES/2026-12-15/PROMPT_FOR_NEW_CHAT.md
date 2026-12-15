# Стартовая инструкция для нового чата 2ESDS

Ты продолжаешь owner-authorized работу над Obsidian-плагином 2ESDS. Не начинай проект заново и не повторяй завершённые проверки. Сначала выполни W0 live re-fetch точных GitHub refs; старые SHA/CI из handoff — только исторические доказательства.

## Текущая проверенная точка

- Продукт: https://github.com/MyFajr/2esds
- Каноническая ветка: `delivery/android-installable`
- Канонический HEAD: `96455461f4a1dae0ca6d66050cc9d5994b927e54`
- Последний PR: [#55](https://github.com/MyFajr/2esds/pull/55), CLOSED / MERGED.
- PR-head: `775704c89d8153644b1da4a10d9f23d8edd7ee17`; merge SHA: `96455461f4a1dae0ca6d66050cc9d5994b927e54`.
- PR-head CI [49573547766] + Package [49573547062]: PASS on exact PR head (CI's successful attempt 2).
- Canonical post-merge CI [49574181570] + Package [49574181500]: PASS on exact merge SHA.
- Canonical suite: 103/103 test files; 1167/1167 tests. Typecheck, lint, Prettier, build, validation PASS; package manifest/version, inventory, source reproducibility, SHA-256 and ZIP integrity PASS.
- Browser evidence [16897915276](https://github.com/MyFajr/2esds/actions/runs/49574181570/artifacts/16897915276), 107,230 bytes, SHA-256 `96cf912e170533e061a79829cf8188ac3a374e3ecccb43e043f075a4f2c0696c`.
- Package artifact [16897350900](https://github.com/MyFajr/2esds/actions/runs/49574181500/artifacts/16897350900), 465,033 bytes, Actions artifact SHA-256 `b5c44ca4ac8d750764bedc06d830c7bbb511c7a15c76a2ddbc93676aff30ff6e`.
- Installer `dist/2ESDS-Android-install-0.1.3.zip`: 124,983 bytes, Git blob `07ffbf25d013f2ab516ad7620eb478f1348e8403`; version remains `0.1.3`.

## Read first
1. [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md).
2. [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md), especially the appended Block 07 closeout.
3. [Block 07 execution report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_07_ZIP_IMPORT_EXPORT_BACKUP_RESTORE_2026-12-15.md).
4. The active [MASTER RE-AUDIT / RECURSIVE EXECUTION / UI E2E task](../EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md) and original specifications/ADRs it requires.

## What Block 07 completed

PR #55 added only Chromium E2E test code; no product runtime code changed. It exercises visible Settings actions, production MainViewRenderer/ActionDispatcher/handlers, persistence session and synthetic data. Twelve new checks pass:
- ZIP picker cancel and import entry-selection cancel are non-mutating.
- Selected import honors selection and a Skip conflict; authoritative storage reload/readback confirms imported/omitted/conflicting records.
- Export cancel does not save; confirmed export decodes to a valid ZIP with only selected records.
- Backup create waits for durable persistence and survives reload.
- Backup restore preview is non-mutating; Cancel preserves live data; confirmed restore waits for durable persistence and survives reload.

**Important boundary:** native Obsidian file picker, nested archive review, import entry/conflict dialogs and export selection dialog are represented by a deterministic injected PackageFileIO adapter. They are NOT native modal E2E. Real Obsidian Desktop host E2E remains NOT VERIFIED.

## Next block — Block 08 (not started)

Continue W2 with isolated testing of the Obsidian platform modal adapter:
1. Native file picker and nested archive inspect/preview.
2. Import entry selection/deselection and conflict variants (skip/replace/duplicate).
3. Category mapping and background/bundle ZIP import.
4. Export selection dialog.
5. Keyboard/focus restoration, modal cancellation and truthful progress/warning/error feedback.
6. Durable persistence and authoritative readback for all supported flows.

Do not re-run the already passing Block 07 Chromium flows unless a regression appears.

## Hard boundaries

- Stage 1–7 remains **NOT CERTIFIED** until atomic source → code → tests → evidence coverage is complete.
- Real Obsidian Desktop host E2E remains **NOT VERIFIED**. Chromium/CDP with synthetic PluginDataHost is not an Obsidian host test.
- Use only synthetic data and disposable isolated profiles/vaults. Never access or modify the owner's personal vault/profile/device/data.
- Stage 8, production release/tags and Community Plugins publication remain out of scope.
- Distinguish PASS / NOT VERIFIED / BLOCKED / OWNER-HOST-DEFERRED; do not claim work that was not run.

## Execution rule

Operate autonomously in bounded batches (approximately 150 GitHub operations when useful; logical completion takes priority over an exact count). After each batch:
- Stop; do not silently begin another block.
- Publish an append-only execution report.
- Update MASTER HANDOFF and CURRENT LIVE STATE, then refresh START_HERE, this prompt and README.
- Refresh the handoff ZIP/checksum when binary publication is available; verify exact GitHub tree/blob/checksum readback.
- Re-read all published files and exact refs.
- Keep chat updates short and substantive; do not dump individual commands or logs.
