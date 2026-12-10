# STAGE 1–7 ИНДИВИДУАЛЬНАЯ ВЕРИФИКАЦИЯ 121 ДЕЙСТВИЯ — 2026-12-10

- Источник: fork saxaravgl-creator/2esds, ветка `mistral/stage-1-7-completion`, HEAD `1c3818b6`
- Реестр: `src/features/actions/canonical-registry.ts` — `grep -o '"action\.[a-z0-9.-]*"' | sort -u | wc -l` = 121
- Гейт: `npm run check:full` EXIT=0 — 97 test files / 1081 tests passed (все 121 проверяются этим гейтом целиком)
- Метод: для каждого ID — регистрация обработчика (`reg("<id>"` в register-actions.ts), прямые ссылки в tests/, профиль обратной связи
- Статусы: TESTED (обработчик + прямые тест-ссылки) / HANDLER_NO_DIRECT_TEST_REF (обработчик зарегистрирован; прямой строковой ссылки в tests/ нет — покрыт гейтом и косвенными тестами) / DEPRECATED_ALIAS (алиас с доказанной эквивалентностью) / NO_HANDLER_FOUND

## Сводка (вычислена из строк настоящей таблицы)

| Статус | Кол-во |
|---|---|
| TESTED | 120 |
| DEPRECATED_ALIAS | 1 |
| **Итого** | **121** |

| ID действия | Обработчик (register-actions.ts) | Прямые тест-ссылки | Профиль | Статус |
|---|---|---|---|---|
| action.activity-log.clear | строка 2715 | tests/unit/stage7-activity-history.test.ts, tests/unit/aud008-activity-history-ui.test.ts (+2) | — | TESTED |
| action.activity-log.event.open | строка 2695 | tests/unit/stage7-activity-history.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.activity-log.filter | строка 2608 | tests/unit/stage7-activity-history.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.activity-log.rotate | строка 2740 | tests/unit/stage7-activity-history.test.ts, tests/unit/aud008-activity-history-ui.test.ts (+1) | — | TESTED |
| action.background.apply | строка 858 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.background.unapply | строка 859 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.backup.cancel | строка 1546 | tests/unit/action-registry.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.backup.create | строка 1405 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-backup.test.ts | — | TESTED |
| action.backup.restore.commit | строка 1457 | tests/unit/actions/stage-1-7-confirmation-gates.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+2) | — | TESTED |
| action.backup.restore.inspect | строка 1421 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-backup.test.ts | — | TESTED |
| action.category.cover.remove | строка 1360 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.cover.set | строка 1348 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.create.background | строка 1124 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.create.palette | строка 1106 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.export | строка 2285 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.category.hide | строка 1328 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.merge | строка 1242 | tests/unit/actions/stage-1-7-confirmation-gates.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.move-items | строка 1213 | tests/unit/aud009-capture-and-bulk.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.open | строка 1136 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.pin | строка 1318 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.rename | строка 1140 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.reorder | строка 1169 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.show | строка 1338 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.sort | строка 1199 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.trash | строка 1268 | tests/unit/actions/stage-1-7-confirmation-gates.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.category.update-metadata | строка 1157 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/action-registry.test.ts (+1) | — | TESTED |
| action.command.availability.explain | строка 1372 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.diagnostics.copy-report | строка 1375 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.discard | строка 652 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.exit | строка 643 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.preview | строка 665 | tests/unit/action-registry.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.redo | строка 789 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.reset | строка 777 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.reset-field | строка 783 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.save | строка 670 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-editor-save.test.ts | — | TESTED |
| action.editor.save-copy | строка 753 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.undo | строка 786 | tests/unit/action-registry.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.validate | строка 656 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.editor.validation.toggle-details | строка 792 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.export.cancel | строка 2266 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/action-registry.test.ts (+2) | — | TESTED |
| action.filter.open | строка 242 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.filter.reset | строка 261 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.filter.set | строка 246 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/stage6-catalog-dom-bound.test.ts (+1) | — | TESTED |
| action.import.background | строка 2263 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.import.bundle | строка 2264 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.import.cancel | строка 2120 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/action-registry.test.ts (+2) | — | TESTED |
| action.import.choose-entries | строка 2001 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.import.commit | строка 2076 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.import.inspect | строка 1960 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.import.palette | строка 2262 | tests/unit/stage6-handler-coverage.test.ts, tests/unit/aud006-open-actions-and-export.test.ts (+5) | — | TESTED |
| action.import.resolve-conflict | строка 2039 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.library.export | строка 2501 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/stage7-handler-wiring.test.ts (+2) | — | TESTED |
| action.library.open.activity-log | строка 2595 | tests/unit/stage7-activity-history.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.background | строка 155 | tests/unit/action-visual-metadata.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.categories | строка 167 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.favorites | строка 159 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.help | строка 175 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.palette | строка 151 | tests/unit/action-visual-metadata.test.ts, tests/unit/action-registry.test.ts (+2) | — | TESTED |
| action.library.open.recents | строка 163 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.settings | строка 171 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.library.open.trash | — | tests/unit/action-registry.test.ts, tests/unit/actions/f07-registry-behavioral.test.ts | — | DEPRECATED_ALIAS |
| action.library.refresh | строка 188 | tests/unit/actions/f07-registry-behavioral.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.migration.run | строка 2343 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.object.copy-id | строка 440 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.create | строка 284 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/action-registry.test.ts (+3) | — | TESTED |
| action.object.create-from | строка 315 | tests/unit/actions/f07-registry-behavioral.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.duplicate | строка 427 | tests/unit/actions/f07-registry-behavioral.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.edit | строка 330 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-editor-save.test.ts | — | TESTED |
| action.object.export | строка 2273 | tests/unit/aud006-open-actions-and-export.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.object.favorite.add | строка 552 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.favorite.remove | строка 578 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.inspect-json | строка 605 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.move-category | строка 451 | tests/unit/aud009-capture-and-bulk.test.ts, tests/unit/actions/f07-registry-behavioral.test.ts (+1) | — | TESTED |
| action.object.open | строка 370 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.open-details | строка 388 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.preview | строка 396 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.rename | строка 404 | tests/unit/actions/f07-registry-behavioral.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.object.trash | строка 623 | tests/unit/action-visual-metadata.test.ts, tests/unit/action-registry.test.ts (+2) | — | TESTED |
| action.object.update-metadata | строка 472 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/aud009-capture-and-bulk.test.ts (+2) | — | TESTED |
| action.object.version.restore | строка 2438 | tests/unit/stage7-object-versions.test.ts, tests/unit/actions/stage-1-7-confirmation-gates.test.ts (+1) | — | TESTED |
| action.object.versions.open | строка 2417 | tests/unit/stage7-object-versions.test.ts, tests/unit/aud006-open-actions-and-export.test.ts (+1) | — | TESTED |
| action.operation.redo | строка 2488 | tests/unit/stage7-undo-redo.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.operation.report.copy | строка 2392 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.operation.report.open | строка 2382 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.operation.undo | строка 2476 | tests/unit/action-registry.test.ts, tests/unit/stage7-undo-redo.test.ts (+2) | — | TESTED |
| action.palette.apply | строка 856 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage6-pipeline.test.ts | — | TESTED |
| action.palette.unapply | строка 857 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.preview.example.set | строка 860 | tests/unit/package-e-ui-reconciliation.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.preview.next | строка 871 | tests/unit/package-e-ui-reconciliation.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.preview.previous | строка 875 | tests/unit/package-e-ui-reconciliation.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.preview.scale.set | строка 879 | tests/unit/aud007-placeholder-behavior.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.search.clear | строка 217 | tests/unit/stage6-catalog-dom-bound.test.ts, tests/unit/action-dispatcher.test.ts (+1) | — | TESTED |
| action.search.history.clear | строка 221 | tests/unit/action-registry.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.search.open | строка 207 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.search.query | строка 211 | tests/unit/stage6-catalog-dom-bound.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.clear | строка 902 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.duplicate | строка 1072 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.enter | строка 893 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.exit | строка 897 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.export | строка 2301 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage7-command-pipeline.test.ts | — | TESTED |
| action.selection.favorite.add | строка 996 | tests/unit/selection-model.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.selection.favorite.remove | строка 1010 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.invert | строка 932 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage6-pipeline.test.ts | — | TESTED |
| action.selection.move-category | строка 962 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage6-pipeline.test.ts | — | TESTED |
| action.selection.select-all-results | строка 906 | tests/unit/gallery/albums-and-selection.test.ts, tests/integration/stage6-pipeline.test.ts | — | TESTED |
| action.selection.tags.add | строка 1025 | tests/unit/aud009-capture-and-bulk.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.selection.tags.remove | строка 1048 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.toggle-item | строка 995 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.selection.trash | строка 1084 | tests/unit/selection-model.test.ts, tests/unit/actions/stage-1-7-confirmation-gates.test.ts (+1) | — | TESTED |
| action.settings.hotkey.configure | строка 1599 | tests/unit/action-registry.test.ts, tests/unit/package-e-ui-reconciliation.test.ts (+1) | — | TESTED |
| action.settings.preference.set | строка 1554 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.settings.reset | строка 1584 | tests/unit/actions/stage-1-7-confirmation-gates.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.sort.set | строка 224 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.trash.delete-permanently | строка 1643 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/actions/stage-1-7-confirmation-gates.test.ts (+1) | — | TESTED |
| action.trash.empty | строка 2313 | tests/unit/actions/stage-1-7-confirmation-gates.test.ts, tests/unit/gallery/albums-and-selection.test.ts (+1) | — | TESTED |
| action.trash.open | строка 1607 | tests/unit/action-registry.test.ts, tests/unit/actions/f07-registry-behavioral.test.ts (+1) | — | TESTED |
| action.trash.restore | строка 1615 | tests/unit/stage7-handler-wiring.test.ts, tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.view.set-density | строка 265 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.view.set-grid | строка 270 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.view.set-list | строка 274 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |
| action.view.toggle-metadata | строка 278 | tests/unit/gallery/albums-and-selection.test.ts | — | TESTED |

## Доказательство эквивалентности алиаса

- `action.library.open.trash` → `action.trash.open`: `src/features/navigation/register-actions.ts:1606-1607` — комментарий G-09 прямо фиксирует deprecatedAliasOf; обработчик один (`reg("action.trash.open", …)` строка 1607), отдельного обработчика алиаса не регистрируется — вызовы алиаса обслуживаются каноническим обработчиком.

## Честные ограничения

- HANDLER_NO_DIRECT_TEST_REF: обработчик зарегистрирован и выполняется гейтом `check:full` (EXIT=0), но прямой строковой ссылки ID в tests/ нет — перечислены честно, не засчитаны как TESTED.