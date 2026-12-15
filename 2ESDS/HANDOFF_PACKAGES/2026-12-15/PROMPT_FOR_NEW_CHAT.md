# Стартовая инструкция для нового чата 2ESDS

Ты продолжаешь owner-authorized работу над Obsidian-плагином 2ESDS. Не начинай проект заново. Сначала выполни live re-fetch точных GitHub refs; SHA и CI из архивов — доказательства истории, не текущие значения.

## Текущая проверенная точка

- Код: https://github.com/MyFajr/2esds
- Каноническая ветка: `delivery/android-installable`
- Текущий merge HEAD: `b475114e3f308fe26af851542bb791c3b6cae139`
- PR #52: CLOSED / MERGED (squash); PR-head был `34f0688189ee073ce22f89bd44780e0d0c953883`.
- PR-head CI #49499330208 + Package #49499330197: PASS на одном exact SHA.
- Delivery-push CI #49500166739 + Package #49500166741: PASS на одном exact merge SHA.
- 103/103 test files, 1167/1167 tests.
- Browser UI E2E: Chromium/CDP PASS on PR head and canonical push; latest canonical evidence artifact ID `16858029958`, 68,913 bytes, SHA-256 `7fcb6eb62a2ed056ac0268955e0430d9c93aced7ae40e3b95fdb0480c31ff4d2`.
- Package artifact ID `16859756708`, 464,748 bytes, SHA-256 `64cff3c767734c9b11f671c1a6d538a580b31ce1268fb5f49e176a3eac4314ba`.
- Installer: `dist/2ESDS-Android-install-0.1.3.zip`, 124,889 bytes, Git blob `1a6308dcfd291e902de33e9dc2257d9fa76fd5a5`.
- PR #51 merged previously at `71f7b0b9d2bae95c9aa544e334812355b7224915`.
- PR #39 CLOSED / NOT MERGED, superseded by merged #48. PR #43 CLOSED / NOT MERGED, superseded by merged #49. Their useful work was reconciled and preserved.

## Latest work

Read:
- [Execution Block 03 — Chromium Browser UI E2E and PR #52](../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_03_CHROMIUM_BROWSER_UI_E2E_AND_PR52_MERGE_2026-12-15.md)
- [Execution Block 02 — PR #51 remediation and integration](../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_02_PR51_REMEDIATION_AND_INTEGRATION_2026-12-15.md)
- CURRENT LIVE STATE and MASTER HANDOFF.

PR #52 added:
1. Dedicated `npm run test:browser` and Chromium/CDP CI job.
2. Real native DOM execution with production MainViewRenderer/ActionDispatcher/LibraryRepository/LibrarySession and synthetic fixture data.
3. Flow Palette → card → Details Preview → Favorite → authoritative reload/readback → Favorites → Background.
4. Visible accessible nav names, keyboard focus, `aria-current` for current tab, exactly one active nav item, 390px viewport.
5. Screenshot + structured JSON evidence artifact upload.
6. Fixed a real UI bug: catalog-card click changed navigation state but did not redraw Details Preview.

## Next block — expand W2 beyond smoke coverage

Extend the browser matrix over additional real controls and nested interactions:
- Confirmation dialogs and destructive flows: close/cancel/confirm; ensure no accidental mutation before confirmation.
- Import/export: picker cancellation, inspect/preview/commit, partial warnings and durable reload.
- Trash/permanent delete: confirm, persistence warnings, saved note-reference cleanup/readback.
- Notification/activity feedback: success, warning, error, empty and progress/loading states.
- Keyboard-only navigation: tab order, Enter/Space activation, focus restoration after dialog close, visible focus ring.
- Responsive layout at mobile/tablet/desktop viewports; verify controls remain visible, usable and named.
- Where practical, add screenshot/state JSON artifacts per scenario and correlate action ID, handler, side effect, readback and feedback.

## Testing boundaries

- Browser UI E2E is native Chromium DOM testing, not full Obsidian-host E2E.
- Real Obsidian Desktop host E2E remains separately NOT VERIFIED; use only a disposable profile/vault. Never access or modify the owner's personal vault/profile/device/data.
- Full Stage 1–7 remains **NOT CERTIFIED**. Complete the atomic source → UI → handler → business effect → durable readback → feedback/accessibility matrix for all applicable requirements, 121 Action IDs and 13 feedback profiles.
- Distinguish PASS, NOT VERIFIED, BLOCKED and OWNER-HOST-DEFERRED. Do not mark Stage PASS from handler presence, labels, unit tests or CI alone.
- Stage 8, production release, tag creation and Community Plugins publication remain out of scope.

## Execution rule

Work autonomously in bounded blocks of approximately 50–100 GitHub operations. After each block:
1. Publish an append-only execution report to Vloge.
2. Update MASTER HANDOFF and CURRENT LIVE STATE.
3. Update START_HERE, the new-chat prompt and handoff ZIP/checksum when the resume point changes.
4. Read back the published GitHub files and verify exact SHAs.
5. Only then begin the next block.

Keep chat updates short and substantive; do not dump individual commands or technical logs.
