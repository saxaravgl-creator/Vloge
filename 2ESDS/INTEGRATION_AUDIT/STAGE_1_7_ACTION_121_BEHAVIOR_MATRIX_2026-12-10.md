# STAGE 1–7 ACTION 121 BEHAVIOR MATRIX — 2026-12-10

Generated programmatically from `src/features/actions/action-visual-metadata.ts` and
`src/features/actions/action-interaction-policy.ts` at branch `mistral/stage-1-7-completion`
(baseline `179475398...`, fixes `bac89bd`). 121 rows = 121 unique canonical Action IDs (script-verified).

Column semantics:
- **Profile** — feedback profile; its contract (presentation/confirmation/undo/retry/cancel/outcomes) is
  defined in `FEEDBACK_PROFILE_CONTRACTS`.
- **Confirmation** — `handler-gate` = `ctx.input.confirmed === true` enforced in the actual registered
  handler AND policy reports `required-handler-gate`; `prompt-key-declared` = confirm-title message key
  declared in metadata (per §8.4 this alone is NOT proof of a gate); `not-declared` = no confirmation by contract.
- Undo/retry/cancel per action follow the profile contract of the row (see audit report §2).

Registry → UI → handler → use case → persistence → tests trace:
- Handlers: `src/features/navigation/register-actions.ts` (all 121 live; `f07-registry-behavioral.test.ts`).
- Use cases/persistence: `src/features/persistence/library-repository.ts` + platform adapters; durable
  readback after mutation for Stage-7 ops.
- Behavioral/integration coverage: `tests/unit/gallery/albums-and-selection.test.ts`,
  `tests/unit/stage7-*.test.ts`, `tests/integration/stage7-*.test.ts`,
  `tests/unit/actions/stage-1-7-confirmation-gates.test.ts` (new).

| Action ID | Label (RU) | Profile | Min stage | Placement | Confirmation | Priority |
|---|---|---|---|---|---|---|
| Action ID | Label (RU) | Profile | Min stage | Placement | Confirmation | Priority |
|---|---|---|---|---|---|---|
| action.activity-log.clear | Очистить выбранную часть журнала | DESTRUCTIVE | s7 | Activity Log (Stage 7) | handler-gate | secondary |
| action.activity-log.event.open | Открыть запись журнала | READ | s7 | Activity Log (Stage 7) | not-declared | tertiary |
| action.activity-log.filter | Фильтровать журнал | VIEW | s7 | Activity Log (Stage 7) | not-declared | tertiary |
| action.activity-log.rotate | Выполнить ротацию журнала по политике хранения | DESTRUCTIVE | s7 | Activity Log (Stage 7) | prompt-key-declared | secondary |
| action.background.apply | Применить выбранный Background | TOGGLE | s6 | Typed Details → primary | not-declared | tertiary |
| action.background.unapply | Снять применение Background | TOGGLE | s6 | Typed Details → primary | not-declared | tertiary |
| action.backup.cancel | Отменить создание backup на безопасной границе | LONG | s7 | Backup/restore wizard (Stage 7) | not-declared | tertiary |
| action.backup.create | Создать и проверить backup | LONG | s7 | Backup/restore wizard (Stage 7) | not-declared | tertiary |
| action.backup.restore.commit | Подтвердить атомарное восстановление | RESTORE | s7 | Backup/restore wizard (Stage 7) | handler-gate | tertiary |
| action.backup.restore.inspect | Проверить backup и показать план восстановления | READ | s7 | Backup/restore wizard (Stage 7) | not-declared | tertiary |
| action.category.cover.remove | Убрать обложку категории | TOGGLE | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.cover.set | Установить обложку категории | EDIT | s6 | Category index / category overflow | not-declared | secondary |
| action.category.create.background | Создать категорию Background | EDIT | s6 | Category index / category overflow | not-declared | secondary |
| action.category.create.palette | Создать категорию Palette | EDIT | s6 | Category index / category overflow | not-declared | secondary |
| action.category.export | Экспортировать категорию/набор | EXPORT | s7 | Category index / category overflow | not-declared | tertiary |
| action.category.hide | Скрыть категорию только из quick access | TOGGLE | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.merge | Объединить категории после preview | DESTRUCTIVE | s6 | Category index / category overflow | handler-gate | secondary |
| action.category.move-items | Переместить элементы категории в другую категорию того же типа | BULK | s6 | Category index / category overflow | prompt-key-declared | secondary |
| action.category.open | Открыть категорию | NAV | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.pin | Переключить закрепление/открепление категории | TOGGLE | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.rename | Переименовать категорию | EDIT | s6 | Category index / category overflow | not-declared | secondary |
| action.category.reorder | Изменить порядок категории | TOGGLE | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.show | Показать скрытую категорию | TOGGLE | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.sort | Изменить сортировку списка категорий | VIEW | s6 | Category index / category overflow | not-declared | tertiary |
| action.category.trash | Удалить категорию с явным выбором судьбы элементов | DESTRUCTIVE | s6 | Category index / category overflow | handler-gate | secondary |
| action.category.update-metadata | Изменить описание/значок/обложку при поддержке моделью | EDIT | s6 | Category index / category overflow | not-declared | secondary |
| action.command.availability.explain | Показать причину недоступности команды | READ | s6 | Disabled command helper / contextual hint | not-declared | tertiary |
| action.diagnostics.copy-report | Скопировать безопасную диагностику | READ | s6 | Diagnostics / Help | not-declared | tertiary |
| action.editor.discard | Отбросить несохранённый черновик | DESTRUCTIVE | s6 | Editor toolbar / field / exit dialog | prompt-key-declared | secondary |
| action.editor.exit | Выйти из редактора с проверкой черновика | EDIT | s6 | Editor toolbar / field / exit dialog | not-declared | secondary |
| action.editor.preview | Открыть preview из редактора без потери ввода | READ | s6 | Editor toolbar / field / exit dialog | not-declared | tertiary |
| action.editor.redo | Повторить отменённое изменение редактора | TOGGLE | s6 | Editor toolbar / field / exit dialog | not-declared | tertiary |
| action.editor.reset | Сбросить редактор к исходному значению | DESTRUCTIVE | s6 | Editor toolbar / field / exit dialog | prompt-key-declared | secondary |
| action.editor.reset-field | Сбросить выбранное поле | EDIT | s6 | Editor toolbar / field / exit dialog | not-declared | secondary |
| action.editor.save | Сохранить изменения текущего объекта | EDIT | s6 | Editor toolbar / field / exit dialog | not-declared | secondary |
| action.editor.save-copy | Сохранить редактор как новый объект | EDIT | s6 | Editor toolbar / field / exit dialog | not-declared | secondary |
| action.editor.undo | Отменить последнее изменение редактора | TOGGLE | s6 | Editor toolbar / field / exit dialog | not-declared | tertiary |
| action.editor.validate | Запустить валидацию | READ | s6 | Editor toolbar / field / exit dialog | not-declared | tertiary |
| action.editor.validation.toggle-details | Показать/скрыть детали валидации | VIEW | s6 | Editor toolbar / field / exit dialog | not-declared | tertiary |
| action.export.cancel | Отменить экспорт и удалить временный файл | LONG | s7 | Export progress (Stage 7) | not-declared | tertiary |
| action.filter.open | Открыть панель фильтров | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.filter.reset | Сбросить фильтры | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.filter.set | Применить фильтр | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.import.background | Импортировать Background | IMPORT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.bundle | Импортировать пакет с раздельными типами | IMPORT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.cancel | Отменить импорт на безопасной границе | LONG | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.choose-entries | Выбрать объекты/ветви для импорта | VIEW | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.commit | Подтвердить и выполнить commit импорта | IMPORT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.inspect | Открыть архив и выполнить preflight/dry-run | IMPORT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.palette | Импортировать Palette | IMPORT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.import.resolve-conflict | Применить выбранную стратегию конфликта | CONFLICT | s7 | Import wizard (Stage 7) | not-declared | tertiary |
| action.library.export | Экспортировать весь раздел или библиотеку | EXPORT | s7 | Context-specific menu | not-declared | tertiary |
| action.library.open.activity-log | Открыть журнал операций | NAV | s7 | Menu → Журнал операций | not-declared | primary |
| action.library.open.background | Открыть библиотеку Background | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.categories | Открыть управление категориями | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.favorites | Открыть избранное | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.help | Открыть справку/информацию о формате | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.palette | Открыть библиотеку Palette | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.recents | Открыть недавние | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.settings | Открыть настройки библиотеки | NAV | s6 | Основная навигация / Меню | not-declared | primary |
| action.library.open.trash | Открыть Trash | NAV | s7 | Основная навигация / Меню | not-declared | primary |
| action.library.refresh | Явно перечитать библиотеку | READ | s6 | Context-specific menu | not-declared | tertiary |
| action.migration.run | Выполнить миграцию данных | RESTORE | s7 | Maintenance screen (Stage 7) | prompt-key-declared | tertiary |
| action.object.copy-id | Скопировать ID объекта | READ | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.create | Создать объект текущего явно выбранного типа | EDIT | s6 | Карточка / Details → overflow | not-declared | secondary |
| action.object.create-from | Создать объект на основе существующего | EDIT | s6 | Карточка / Details → overflow | not-declared | secondary |
| action.object.duplicate | Дублировать один объект с новым ID | EDIT | s6 | Карточка / Details → overflow | not-declared | secondary |
| action.object.edit | Открыть редактор объекта | NAV | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.export | Экспортировать один объект | EXPORT | s7 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.favorite.add | Добавить объект в избранное | TOGGLE | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.favorite.remove | Убрать объект из избранного | TOGGLE | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.inspect-json | Показать JSON объекта в read-only режиме | READ | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.move-category | Переместить объект в категорию того же типа | DESTRUCTIVE | s6 | Карточка / Details → overflow | prompt-key-declared | secondary |
| action.object.open | Открыть объект соответствующего типа | NAV | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.open-details | Открыть подробности объекта | NAV | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.preview | Открыть изолированный предпросмотр | READ | s6 | Карточка / Details → overflow | not-declared | tertiary |
| action.object.rename | Переименовать объект | EDIT | s6 | Карточка / Details → overflow | not-declared | secondary |
| action.object.trash | Переместить объект в Trash | DESTRUCTIVE | s6 | Карточка / Details → overflow | handler-gate | secondary |
| action.object.update-metadata | Изменить описание/теги объекта | EDIT | s6 | Карточка / Details → overflow | not-declared | secondary |
| action.object.version.restore | Восстановить выбранную версию объекта после сравнения | RESTORE | s7 | Карточка / Details → overflow | handler-gate | tertiary |
| action.object.versions.open | Открыть доступные версии/снимки объекта, если реализованы | READ | s7 | Карточка / Details → overflow | not-declared | tertiary |
| action.operation.redo | Повторить отменённую операцию библиотеки | DESTRUCTIVE | s7 | Operation report / history (Stage 7) | prompt-key-declared | secondary |
| action.operation.report.copy | Скопировать безопасный отчёт | READ | s7 | Operation report / history (Stage 7) | not-declared | tertiary |
| action.operation.report.open | Открыть итог операции | READ | s7 | Operation report / history (Stage 7) | not-declared | tertiary |
| action.operation.undo | Отменить последнюю подтверждённо обратимую операцию библиотеки | DESTRUCTIVE | s7 | Operation report / history (Stage 7) | prompt-key-declared | secondary |
| action.palette.apply | Применить выбранную Palette | TOGGLE | s6 | Typed Details → primary | not-declared | tertiary |
| action.palette.unapply | Снять применение Palette | TOGGLE | s6 | Typed Details → primary | not-declared | tertiary |
| action.preview.example.set | Переключить пример preview | VIEW | s6 | Preview toolbar / preview controls | not-declared | tertiary |
| action.preview.next | Перейти к следующему объекту в preview | READ | s6 | Preview toolbar / preview controls | not-declared | tertiary |
| action.preview.previous | Перейти к предыдущему объекту в preview | READ | s6 | Preview toolbar / preview controls | not-declared | tertiary |
| action.preview.scale.set | Изменить масштаб preview | VIEW | s6 | Preview toolbar / preview controls | not-declared | tertiary |
| action.search.clear | Очистить запрос | VIEW | s6 | Top bar / поле поиска | not-declared | tertiary |
| action.search.history.clear | Очистить историю запросов | DESTRUCTIVE | s6 | Top bar / поле поиска | prompt-key-declared | secondary |
| action.search.open | Открыть ввод поиска | VIEW | s6 | Top bar / поле поиска | not-declared | tertiary |
| action.search.query | Изменить поисковый запрос | VIEW | s6 | Top bar / поле поиска | not-declared | tertiary |
| action.selection.clear | Снять всё выделение | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.duplicate | Дублировать выбранные объекты с новыми ID | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.enter | Войти в режим выделения | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.exit | Выйти из режима выделения | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.export | Экспортировать выбранные объекты | EXPORT | s7 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.favorite.add | Добавить выбранные объекты в избранное | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.favorite.remove | Убрать выбранные объекты из избранного | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.invert | Инвертировать выбор в точно определённой области | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.move-category | Переместить выбранные объекты | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.select-all-results | Выбрать все элементы текущего результата | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.tags.add | Массово назначить теги | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.tags.remove | Массово снять теги | BULK | s6 | Selection toolbar / bulk menu | prompt-key-declared | secondary |
| action.selection.toggle-item | Выбрать/снять один элемент | VIEW | s6 | Selection toolbar / bulk menu | not-declared | tertiary |
| action.selection.trash | Переместить выбранные объекты в Trash | BULK | s6 | Selection toolbar / bulk menu | handler-gate | secondary |
| action.settings.hotkey.configure | Назначить hotkey через возможности Obsidian | SETTINGS | s6 | Settings | not-declared | tertiary |
| action.settings.preference.set | Изменить отдельную настройку интерфейса | SETTINGS | s6 | Settings | not-declared | tertiary |
| action.settings.reset | Сбросить настройки к значениям по умолчанию | DESTRUCTIVE | s6 | Settings | handler-gate | secondary |
| action.sort.set | Установить порядок сортировки | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.trash.delete-permanently | Безвозвратно удалить один объект | DESTRUCTIVE | s7 | Trash screen (Stage 7) | handler-gate | secondary |
| action.trash.empty | Очистить Trash | DESTRUCTIVE | s7 | Trash screen (Stage 7) | handler-gate | secondary |
| action.trash.open | Открыть Trash | NAV | s7 | Trash screen (Stage 7) | not-declared | secondary |
| action.trash.restore | Восстановить объект | EDIT | s7 | Trash screen (Stage 7) | not-declared | secondary |
| action.view.set-density | Изменить плотность отображения | SETTINGS | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.view.set-grid | Переключить каталог в сетку | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.view.set-list | Переключить каталог в список | VIEW | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
| action.view.toggle-metadata | Показать/скрыть метаданные карточек | SETTINGS | s6 | Overflow / Sort-Filter / View sheet | not-declared | tertiary |
