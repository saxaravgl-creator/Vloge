# Стартовая инструкция для нового чата 2ESDS

Ты продолжаешь owner-authorized работу над Obsidian-плагином 2ESDS. Не начинай проект заново и не повторяй завершённые проверки. Сначала выполни W0 live re-fetch точных GitHub refs; старые SHA/CI из handoff — только исторические доказательства.

## Текущая проверенная точка

- Продукт: https://github.com/MyFajr/2esds
- Каноническая ветка: `delivery/android-installable`
- Канонический HEAD: `072fd389afface48af28f77cc966b8f1e59387f2`
- Последний PR: [#57](https://github.com/MyFajr/2esds/pull/57), CLOSED / MERGED (squash).
- PR base: `5c518b096899ccc5c9c631e8a736d369e293af47`; final PR head: `f5b3f8a4d71d43c0eddb3590fa6e30c7da7b36e7`; merge SHA: `072fd389afface48af28f77cc966b8f1e59387f2`.
- PR-head CI [49599077284](https://github.com/MyFajr/2esds/actions/runs/49599077284) + Package [49599077184](https://github.com/MyFajr/2esds/actions/runs/49599077184): PASS.
- Canonical post-merge CI [49599442726](https://github.com/MyFajr/2esds/actions/runs/49599442726) + Package [49599442634](https://github.com/MyFajr/2esds/actions/runs/49599442634): PASS on exact merge SHA.
- Canonical suite: 103/103 test files; 1167/1167 tests. Chromium E2E, TypeScript, lint, formatting, build, validation PASS; package manifest/version, exact inventory, reproducibility, SHA-256 and ZIP integrity PASS.
- Browser artifact [16908667822](https://github.com/MyFajr/2esds/actions/runs/49599442726/artifacts/16908667822), 112,788 bytes.
- Package artifact [16907884848](https://github.com/MyFajr/2esds/actions/runs/49599442634/artifacts/16907884848), 465,033 bytes.
- Manifest version remains `0.1.3`. These are CI artifacts, not a release/tag or Community Plugins publication.

## Read first

1. [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md).
2. [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md), especially §34.
3. [Block 09 execution report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_09_BACKGROUND_BUNDLE_IMPORT_E2E_2026-12-15.md).
4. The active [MASTER RE-AUDIT / RECURSIVE EXECUTION / UI E2E task](../EXECUTION_TASKS/2ESDS_MASTER_REAUDIT_RECURSIVE_EXECUTION_UI_E2E_2026-12-12.md) and original specifications/ADRs it requires.

## What Block 09 completed

PR #57 modified only `tests/browser/e2e-entry.ts` (216 additions, no deletions); no product runtime code changed. It exercises visible Settings actions, production MainViewRenderer/ActionDispatcher/scoped import handlers, persistence session and synthetic ZIP records:

- Background-scoped Merge from a deliberately mixed Palette+Background ZIP imports only Background and Background-owned category; Palette inventory is unchanged.
- Full Bundle Merge imports both Palette and Background records with independently typed categories.
- Background-scoped Replace removes/replaces only Background records and preserves all Palette records.
- All scenarios verify authoritative reload/read-back.

**Important boundary:** these tests use an injected deterministic PackageFileIO adapter. They are NOT native Obsidian file picker/modal E2E. Real Obsidian Desktop host E2E remains NOT VERIFIED.

## W0 — old fork PR decisions

- Fork PR #4: its main Grid/List, independent density, sort persistence, callout preview and view-leaf reveal behavior is already present in canonical code/tests. Do not merge the stale branch wholesale.
- Fork PR #8: useful test-integrity work remains unintegrated. Current canonical `vitest.config.ts` still has `passWithNoTests: true`; add fail-closed test discovery, the `src/core` AST import-boundary guard and explicit exact-head checkout in a fresh canonical branch/PR.
- Fork PR #9: separate Stage 2 semantic-policy change; reconcile with accepted ADRs and normative catalog/matrix before any integration.
- Fork PR #10: the 16 MiB per-record ZIP limit has already been removed in canonical code; 16 MiB is metadata-only. Current tests cover 32 MiB nested budget and 50 MiB/+1 archive limit. Do not cherry-pick blindly.
- Fork delivery branch is diverged (37 canonical-only commits, one fork-only commit); never use it as a new base.

## Next bounded block — recommended, not started

Start from a fresh W0 re-fetch and canonical HEAD. Rebase/review only the useful PR #8 test-integrity changes in an isolated branch:
1. Remove `passWithNoTests: true` so zero discovered tests fail.
2. Add/verify an AST regression guard for imports and forbidden host/UI/storage/Node APIs under `src/core`.
3. Ensure CI checks out the exact PR head SHA, and evidence is tied to that source SHA.
4. Run PR-head CI + Package, inspect actual logs/artifacts, merge only if gates pass, then run canonical post-merge CI + Package.
5. Publish the next append-only report, update MASTER HANDOFF/live-state and stop.

## Hard boundaries

- Stage 1–7 remains **NOT CERTIFIED** until atomic source → code → tests → evidence coverage is complete.
- Real Obsidian Desktop host E2E and native Obsidian modal/picker flows remain **NOT VERIFIED**. Chromium/CDP with synthetic PackageFileIO is not an Obsidian host test.
- Use only synthetic data and disposable isolated profiles/vaults. Never access or modify the owner's personal vault/profile/device/data.
- Stage 8, production release/tags and Community Plugins publication remain out of scope.
- Distinguish PASS / NOT VERIFIED / BLOCKED / OWNER-HOST-DEFERRED; do not claim work that was not run.

## Execution rule

Operate autonomously in bounded batches (approximately 150 GitHub operations when useful; logical completion takes priority over an exact count). After each block:
- Stop; do not silently begin another block.
- Publish an append-only execution report.
- Update MASTER HANDOFF and CURRENT LIVE STATE, then refresh START_HERE, this prompt and README.
- Refresh the handoff ZIP/checksum only when binary publication/readback is available; verify exact GitHub tree/blob/checksum.
- Re-read all published files and exact refs.
- Keep chat updates short and substantive; do not dump individual commands or logs.

**Archive warning:** the existing binary handoff ZIP is a historical pre-Block-09 snapshot. Its adjacent checksum refers only to that old ZIP; do not use its embedded product SHA/status as current. The live-state and MASTER HANDOFF above are authoritative.
