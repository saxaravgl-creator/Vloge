# CYCLE 3 REPORT — RW-02 Desktop Drag & Drop реализован кодом и тестами (2026-12-10)

Ответ на вызов владельца: «Отложенное тестирование ≠ невозможно реализовать сейчас» — принят.
RW-02 реализован в этом цикле: реальный код в продукте + 4 автоматических теста + зелёный полный гейт.
**Stage 1–7 НЕ объявляются завершёнными.**

## 1. Параметры цикла

- Репозиторий: saxaravgl-creator/2esds, ветка `mistral/stage-1-7-completion`
- HEAD на момент отчёта: `b81a1ef994fa0ffa6ecb2d93c2fa0fb2029fa6ae` (коммит `b81a1ef`)
- Полный гейт: `npm run check:full` (typecheck + eslint + prettier + vitest + esbuild build + validate-package) — **EXIT=0**
- Тесты: **98 файлов / 1092 теста**, 0 упавших (см. §3 — объяснение роста счётчика)

## 2. RW-02 — Desktop drag&drop карточки/выделения на категорию (RQ-SPEC57-239) — CLOSED

### 2.1 Решение

DnD **не создаёт новой семантики действия**: перенос(dispatch) выполняет те же канонические команды, что и явные команды интерфейса — `action.object.move-category` (профиль EDIT) для одиночной карточки и `action.selection.move-category` (профиль BULK) для переноса выделения. Оба действия отсутствуют в `HANDLER_CONFIRMATION_GATES` (`action-interaction-policy.ts:231`), поэтому «те же подтверждения, что и явная команда» = без дополнительного гейта — DnD dispatch-ит те же команды, что и существующие пути.

### 2.2 Изменения кода (все в коммите `b81a1ef`)

| Что | Где (file:line @ `b81a1ef`) |
|---|---|
| Поле-буфер drag-payload | `src/features/navigation/main-view-renderer.ts:142` — `private draggedItemIds: string[] \| null = null` |
| Карточки перетаскиваемы; dragstart пишет payload | `main-view-renderer.ts:1076` — `card.draggable = true` + `addEventListener("dragstart")`: если карточка входит в активное выделение той же библиотеки — payload = все `explicitIds`, иначе только её id; запись в `dataTransfer` ("text/plain", effectAllowed=move) в try/catch с fallback на поле инстанса |
| Хелпер извлечения payload | `main-view-renderer.ts:1296` — `takeDraggedIds(event)`: читает `dataTransfer.getData("text/plain")`, при недоступности API — fallback на `draggedItemIds`; буфер очищается после чтения |
| Чипы категорий — drop-цели | `main-view-renderer.ts:844-865` — `dragover` с `preventDefault()`; `drop`: пустой payload игнорируется; если перетащено выделение (≥2 id, пересекающихся со снапшотом) — `action.selection.move-category` с `input.categoryId`; иначе — `action.object.move-category` с `input.id` + `input.categoryId` |
| `action.object.move-category` принимает явный input | `src/features/navigation/register-actions.ts:451-462` — `ctx.input?.id` перекрывает `state.focusedItemId`, `ctx.input?.categoryId` перекрывает `state.categoryId` (явный `null` = убрать из категории); без input поведение прежнее (обратная совместимость с существующими тестами/путями) |
| `action.selection.move-category` | без изменений — уже принимал `ctx.input.categoryId` (`register-actions.ts:969`) |

### 2.3 Тесты (4 новых, `tests/unit/gallery/albums-and-selection.test.ts:3375`, describe «Desktop drag and drop onto category chips (RW-02 / RQ-SPEC57-239)»)

1. **Перенос карточки**: dragstart на карточке → drop на чип «Target» → после flush `library.get("palette", id).categoryId === targetId`
2. **Drop на свою категорию**: карточка из «Source» → drop на чип «Source» → категория не изменилась
3. **Drop без drag-payload игнорируется**: drop без предшествующего dragstart → состояние не изменилось
4. **Массовый перенос выделения**: 2 элемента в выделении, dragstart на выбранной карточке → drop на чип цели → оба элемента переведены (путь `action.selection.move-category`)

Тесты идут через реальный поток DOM-событий харнесса (`createUiRuntime()`, dispatch "dragstart"/"drop" на фактических элементах рендера, `await flush()`), а не через прямой вызов хендлеров — то есть проверяют связку «рендер → dispatcher → регистр действий → библиотека».

### 2.4 Почему тесты целят категорию с элементами

`listCategorySummaries` (`memory-catalog-repository.ts:471`) строит чипы только из категорий, содержащих хотя бы один элемент (existing product behavior: пустые категории не показываются в быстрой полосе). Тесты кладут «якорный» элемент в целевую категорию, чтобы чип отрендерился. Изменение этого правила отображения — отдельное продуктовое решение, в объём RW-02 не входило.

## 3. Объяснение роста счётчика тестов 1081 → 1087 → 1088 → 1092

Расхождение в отчётах циклов 1–2 — это не ошибка, а монотонный рост от добавления тестов:

| Значение | Когда | Причина |
|---|---|---|
| 1081 | Цикл 1, HEAD `1c3818b` | базовая линия после дефект-фикса `bac89bd` |
| 1087 | Коммит `01ac75ff` (RW-01, цикл 2) | +6 unit-тестов `FeedbackCoalescer` (`tests/unit/shared-ui/feedback-coalescer.test.ts`) |
| 1088 | Коммит `4b686f5c` (RW-04, цикл 2) | +1 регрессионный тест isHiddenFromQuickBar (RQ-SPEC57-046) |
| 1092 | Коммит `b81a1ef` (RW-02, цикл 3) | +4 DnD-теста (§2.3) |

Каждое значение зафиксировано выводом `vitest run` соответствующего цикла; промежуточных «пропавших» тестов нет.

## 4. Re-audit всех пунктов со статусами ACCEPTED / BLOCKED / DEFERRED (по требованию владельца)

Каждый пункт перепроверен заново в этом цикле. Ни один не закрыт ошибочно; обоснования ниже.

| ID | Статус | Re-audit в цикле 3 | Почему статус не меняется на READY/CLOSED |
|---|---|---|---|
| RW-03 (дизайн-референс Samsung Galaxy Themes, RQ-SPEC57-003) | ACCEPTED (reference) | Реализация навигации/быстрой полосы существует (`main-view-renderer.ts`, `stylesheet.ts`) и покрыта тестами рендера | Референс — нефальсифицируемое утверждение о сходстве с внешним продуктом: его нельзя «доказать» кодом или тестом. Код-правка по построению невозможна. Остатся документированным референсом |
| RW-05 (физический QA на устройстве) | DEFERRED_BY_OWNER | Перепроверено: ни один автоматический тест не подменяет runtime-проверку | Требует физической установки плагина владельцем (Android/Desktop Obsidian). Автоматизированная часть уже сделана: 1092 теста + build + validate EXIT=0. Ждёт владельца |
| RW-06 (правка описания upstream PR #28) | BLOCKED (permission) | Право на изменение описания PR у токена отсутствует (установлено live-отказом в цикле 1; повторная попытка не предпринималась, чтобы не изменять upstream-объект при успехе) | Единственный доступный канал публикации доказательств — комментарии к PR #2 (используется). Разблокировка — только владелец (дать право или отредактировать описание самому) |
| RW-07 (живой CI/артефакт Actions на форке) | BLOCKED (fork Actions) | **Перепроверено live в этом цикле**: `gh api repos/saxaravgl-creator/2esds/actions/runs` → `total_count: 0` | На форке 0 зарегистрированных workflow-runs; форк не выполняет workflow. Доказательство зелёности — локальный `check:full` EXIT=0 на точном SHA. Включение Actions на форке — настройка владельца |
| RW-08 (устаревший закоммиченный `dist/2esds/main.js`) | ACCEPTED (owner-authorized) | Перепроверено: `package.yml` предписывает обновление dist только на owner-authorized ветке `feature/android-gallery-ux` | ТЗ прямо запрещает трогать committed dist на этой ветке. Регенерированный корневой `main.js` (build-выход гейта) коммитится по прецеденту `4b686f5c`; `dist/2esds/` не изменялся |
| RW-09 (per-action retry-семантика) | ACCEPTED (documented) | Перепроверено: §8.4 ТЗ запрещает массовое продвижение retry-семантики | Изменение контрактовretry — продуктовое решение владельца; контракты живут в 13 feedback-профилях и задокументированы |
| RW-10 (публикация пакета как релиза) | ACCEPTED (honest boundary) | Перепроверено: §3.6 ТЗ запрещает публикацию релизов/тегов | Пакет воспроизводится локально (ZIP SHA-256 согласован 3 методами, цикл 1); Actions-артефакт и релиз недоступны без RW-07 и запрещены ТЗ |

## 5. Статус Stage 1–7

**НЕ завершены.** Открытые позиции:

- **RW-05** — физический QA: ждёт установки плагина владельцем (DEFERRED_BY_OWNER)
- **RW-06** — описания PR #28: нет разрешения на редактирование (BLOCKED)
- **RW-07** — живой CI на форке: 0 runs, подтверждено live в этом цикле (BLOCKED)
- **RW-08 / RW-09 / RW-10** — owner-authorized / documented границы (ACCEPTED)
- **RW-03** — дизайн-референс (ACCEPTED, reference)

Кодовые остатки из регистра (RW-01, RW-02, RW-04) закрыты в циклах 2–3. Реестр: [RESIDUAL_WORK_REGISTER.md](RESIDUAL_WORK_REGISTER.md) (Amendment 2).

## 6. Команды верификации этого цикла

```
npx tsc --noEmit                                   # EXIT=0
npx vitest run tests/unit/gallery/albums-and-selection.test.ts   # 169 passed (вкл. 4 DnD)
npm run check:full                                 # EXIT=0 (98 files / 1092 tests, build+validate OK)
git push origin mistral/stage-1-7-completion       # 4b686f5..b81a1ef
gh api repos/saxaravgl-creator/2esds/actions/runs --jq .total_count   # 0 (RW-07 re-audit)
```
