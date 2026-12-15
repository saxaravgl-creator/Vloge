# Стартовая инструкция для нового чата 2ESDS

Ты продолжаешь owner-authorized работу над Obsidian-плагином 2ESDS. Не начинай проект заново. Сначала выполни live re-fetch точных GitHub refs; исторические SHA/CI из архивов не считать текущими.

## Текущая проверенная точка

- Код: https://github.com/MyFajr/2esds
- Каноническая ветка: `delivery/android-installable`
- Текущий merge HEAD: `71f7b0b9d2bae95c9aa544e334812355b7224915`
- PR #51: CLOSED / MERGED (squash); PR-head был `e61dbdb71c21089d6c66edd8394122d3c37c1320`.
- PR-head CI #49479537542 + Package #49479537527: PASS на одном exact SHA.
- Delivery-push CI #49480187115 + Package #49480187259: PASS на одном exact merge SHA.
- 103/103 test files, 1167/1167 tests.
- Actions artifact: ID `16850243634`, 464,745 bytes, SHA-256 `b56a77a0607ecde957865ae655c4b35af3ee767ae169a499b4347a9ad9014357`.
- Проверенный installer: `dist/2ESDS-Android-install-0.1.3.zip`, 124,888 bytes, Git blob `e19f33463cad43397bcb72d12e87f7674ddb0033`.
- PR #39 CLOSED / NOT MERGED, superseded by merged #48. PR #43 CLOSED / NOT MERGED, superseded by merged #49. Их полезная реализация/тесты сохранены.

## Последняя выполненная работа

См. полный [Execution Report — Block 02](../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_02_PR51_REMEDIATION_AND_INTEGRATION_2026-12-15.md) и актуальные CURRENT LIVE STATE / MASTER HANDOFF.

В PR #51 закрыты:
1. Discrete import replace теперь уважает selected keys и required category dependencies.
2. Permanent delete ждёт library persistence и note-assignment cleanup; на сбоях возвращает честное warning сообщение и activity code.
3. Import/export transient flags сбрасываются после durable commit attempt и plugin unload.
4. ADR-009 device effect budget подключён через `Platform.isAndroidApp`, public `budgetForDevice`, max layers/cost/minimum priority; даже последний over-budget слой удаляется, остаётся base-color fallback.
5. Package workflow форматирует новые owner-controlled delivery PR ветки и сохраняет generated artifacts, не отключая Prettier/quality checks.

## Следующий блок — W2 browser E2E spike

Текущее ограничение:
- Vitest конфигурирован как `environment: "node"`.
- `tests/helpers/ui-harness.ts` использует custom `FakeEl`; это не настоящий browser DOM.
- `happy-dom` dependency присутствует, но не включена как test environment.
- Playwright/Puppeteer dependency сейчас нет.
- `MainViewRenderer` принимает реальный `Document`, `UiLifecycleOwner` и typed services; esbuild доступен. Создай отдельный Chromium browser test harness на синтетических данных, реальных DOM clicks/input/focus, настоящем ActionDispatcher и repository. Предпочтителен pin browser runner + minimal CDP harness; не выдавай browser UI E2E за Obsidian-host E2E.
- Отдельно проверяй доступность: роли/имена кнопок, focus order, keyboard activation, live feedback, ошибки/empty/progress, responsive viewport. Фиксируй browser screenshot или CDP evidence.
- Реальный Obsidian Desktop host E2E выполнять только в disposable profile/vault. Личные vault/profile/device/data владельца не использовать.

## Жёсткие границы

- Полный Stage 1–7 ещё **NOT CERTIFIED**. Нужна полная атомарная source → UI → handler → business effect → durable readback → feedback/accessibility матрица для всех применимых требований, 121 Action IDs и 13 feedback profiles.
- Не помечай PASS по наличию handler, DOM label, unit test или зелёному CI отдельно от фактического сценария.
- Не смешивай BLOCKED, NOT VERIFIED и OWNER-HOST-DEFERRED.
- Stage 8, production release, tags и Community Plugins publication строго вне scope.
- Не force-push, не удаляй старые ветки, не мержи исторические PR без file/commit-level reconciliation.

## Правило работы

Работай блоками примерно 50–100 GitHub операций. После каждого блока:
1. Зафиксируй append-only report в Vloge.
2. Обнови MASTER HANDOFF и CURRENT LIVE STATE.
3. Повторно прочитай опубликованные файлы с GitHub и подтверди readback SHA.
4. Только затем начинай следующий блок.

В чате давай короткие статусы и существенные результаты; не засоряй диалог отдельными командами и промежуточным логом. Работай автономно по независимым READY-задачам, не ожидая подтверждения между этапами.
