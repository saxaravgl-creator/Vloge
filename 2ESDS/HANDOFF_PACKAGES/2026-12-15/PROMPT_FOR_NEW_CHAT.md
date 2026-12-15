# Стартовая инструкция для нового чата 2ESDS

Ты продолжаешь owner-authorized работу над Obsidian-плагином 2ESDS. Не начинай проект заново и не повторяй завершённые проверки. Сначала выполни W0 live re-fetch точных GitHub refs; старые SHA/CI из handoff — только исторические доказательства.

## Текущая проверенная точка

- Продукт: https://github.com/MyFajr/2esds
- Каноническая ветка: `delivery/android-installable`
- Канонический HEAD: `2e24d8012e39107861878b40886dfc0c3b6f6951`
- Последний PR: [#54](https://github.com/MyFajr/2esds/pull/54), CLOSED / MERGED.
- PR-head: `dacfa78a2df970c466c57426e680ad1f09a77324`; merge SHA: `2e24d8012e39107861878b40886dfc0c3b6f6951`.
- PR-head CI [49569187522] + Package [49569187530]: PASS; 103/103 test files; 1167/1167 tests; Chromium UI E2E PASS.
- Canonical post-merge CI [49569608034] + Package [49569608078]: PASS on exact merge SHA. Package manifest/version, dist inventory, source reproducibility, SHA-256 and ZIP integrity all PASS.
- Canonical package artifact [16894803019](https://github.com/MyFajr/2esds/actions/runs/49569608078/artifacts/16894803019), 465,033 bytes, SHA-256 `0357871ae3935db238cfcefe17061d77e0c630103033f7bbf4cdaf52b35115a3`.
- Version remains `0.1.3`.

## Read first
1. [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md).
2. [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md), especially the appended Block 06 closeout.
3. [Block 06 execution report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_06_TRASH_EMPTY_RESTORE_2026-12-15.md).
4. The active [MASTER RE-AUDIT / RECURSIVE EXECUTION / UI E2E task](../EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md) and original specifications/ADRs it requires.

## What Block 06 completed

Fixed `action.trash.empty` and `action.trash.restore` so they await persistent storage and do not claim success when a durable commit is unconfirmed. Chromium/CDP UI E2E covers:
- Restore through the visible UI control, delayed save, no premature success feedback, announcement and authoritative reload/readback.
- Empty Trash confirmation and non-mutating Cancel, focus restoration, mixed Palette/Background fixtures, delayed-save gate, success only after commit and authoritative reload/readback.

Do not re-run Block 03–06 scenarios unless a new regression makes it necessary.

## Next block — Block 07

Continue W2 with ZIP Import browser UI E2E:
1. Picker cancellation without mutation.
2. Inspect/preview of a selected ZIP.
3. Entry selection and deselection.
4. Conflict resolution (skip/replace/duplicate) and category mapping as applicable.
5. Commit through visible UI controls, truthful progress/warning/error feedback.
6. Authoritative durable reload/readback and activity evidence.

Then cover Export cancel/save and Backup Restore confirmation. Trace each UI action to handler, business effect, persistent storage readback, feedback and accessibility.

## Hard boundaries

- Stage 1–7 remains **NOT CERTIFIED** until atomic source → code → tests → evidence coverage is complete.
- Real Obsidian Desktop host E2E remains **NOT VERIFIED**. Chromium/CDP with synthetic PluginDataHost is not an Obsidian host test.
- Use only synthetic data and disposable isolated profiles/vaults. Never access or modify the owner's personal vault/profile/device/data.
- Stage 8, production release/tags and Community Plugins publication remain out of scope.
- Distinguish PASS / NOT VERIFIED / BLOCKED / OWNER-HOST-DEFERRED; do not claim work that was not run.

## Execution rule

Operate autonomously in bounded batches of approximately 50–100 GitHub operations. After each batch:
- Stop; do not silently begin another block.
- Publish an append-only execution report.
- Update MASTER HANDOFF and CURRENT LIVE STATE, then refresh START_HERE, this prompt and README.
- Refresh the handoff ZIP/checksum when binary publication is available; verify exact GitHub tree/blob/checksum readback.
- Re-read all published files and exact refs.
- Keep chat updates short and substantive; do not dump individual commands or logs.
