# CYCLE 4 REPORT — Полная перепроверка на HEAD, новый дефект найден и исправлен (F-M21), RW-06/RW-07 повторно верифицированы live (2026-12-10)

**Stage 1–7 НЕ объявлены завершёнными.**

## 1. Параметры цикла

- Репозиторий: saxaravgl-creator/2esds, ветка `mistral/stage-1-7-completion`
- HEAD: `1a9504880944d7718c9dac8a5f2ab587855c758d` (коммит `1a95048`; предыдущий `b81a1ef` — RW-02)
- Полный гейт: `npm run check:full` — **EXIT=0**, **98 файлов / 1093 теста** (+1 тест F-M21)
- Гейт запущен дважды в цикле: на `b81a1ef` (98/1092) и на `1a95048` (98/1093)

## 2. Перепроверка требований Stage 1–7 на актуальном HEAD

- Полный гейт (typecheck + eslint + prettier + vitest + build + validate-package): EXIT=0
- Дельта атомарной матрицы требований (285 строк, [матрица цикла 1](STAGE_1_7_REQUIREMENT_ATOMIC_MATRIX_285_2026-12-10.md)) — три строки изменили статус с момента публикации благодаря код-фиксам:
  - RQ-SPEC57-127 (RW-01): NOT_IMPLEMENTED → **VERIFIED** (коммит `01ac75ff`)
  - RQ-SPEC57-046 (RW-04): PARTIAL → **VERIFIED** (коммит `4b686f5c`)
  - RQ-SPEC57-239 (RW-02): NOT_IMPLEMENTED → **VERIFIED** (коммит `b81a1ef`)
- Обновлённые счётчики матрицы: **VERIFIED 275 / PARTIAL 1 / NOT_IMPLEMENTED 0 / OUT_OF_SCOPE 8 / ARCHIVAL 1** (единственная PARTIAL — RQ-SPEC57-003, дизайн-референс RW-03)
- Сканирование `TODO|FIXME|HACK|XXX` по `src/`: 0 совпадений
- Единственное eslint-предупреждение: `setWarning` deprecated (`package-file-io.ts:708`) — **намеренный** fallback под `requireApiVersion("1.13.0")` для minAppVersion 1.5.0 (задокументировано в коде), не дефект

## 3. RW-06 и RW-07 — повторная live-верификация (в пределах доступных полномочий)

### RW-06 — правка описания upstream PR #28 — остаётся BLOCKED

- PR #28 находится в upstream `MyFajr/2esds` (OPEN, `feature/android-gallery-ux` → `delivery/android-installable`, head `179475398da4…`)
- Live-проверка прав токена: `GET /repos/MyFajr/2esds → permissions` → `{pull: true, push: false, triage: false, maintain: false, admin: false}`
- Редактирование описания PR требует как минимум `triage`; у токена saxaravgl-creator его нет → RW-06 разблокируется только владельцем upstream

### RW-07 — живой CI на форке — остаётся BLOCKED

- `GET /repos/saxaravgl-creator/2esds/actions/workflows` → **пустой список** (форк не зарегистрировал ни одного workflow)
- `GET /repos/saxaravgl-creator/2esds/actions/runs` → `total_count: 0`
- Файлы workflows существуют на ветке (`ci.yml`, `package.yml`, `release.yml`), но `workflow_dispatch`-вызов невозможен из среды исполнения (клиентская политика песочницы блокирует этот mutating-вызов: «Mutating GitHub API calls are not allowed»)
- Включение Actions на форке — настройка владельца; доказательство зелёности остаётся локальный `check:full` EXIT=0 на точном SHA

## 4. Новый дефект, найденный и исправленный в этом цикле (F-M21)

**Обнаружено**: select массового переноса в режиме выделения (`#esds-bulk-move-category`, `main-view-renderer.ts:2335`) строил опции из `listCategorySummaries`:
1. показывал **сырые id** категорий (`cat-g0shdddz (1)`) вместо человеческих имён;
2. включал **только категории с элементами** — пустые категории были недоступны как цель массового переноса.

Паттерн тот же, что у RW-04 (данные есть в репозитории, но UI-путь их не использует).

**Исправлено** (коммит `1a95048`): опции строятся из `listCategoriesOrdered(kind)` (исключает удалённые категории) с именами из `CategoryRecord.name` и счётчиками из summaries (0 для пустых); значение `""` = «Без категории» сохранено.

**Регрессионный тест**: «bulk move select shows category names and includes empty categories (F-M21)» — `albums-and-selection.test.ts:3473` — проверяет наличие `Source (1)` и `Target (0)` и отсутствие `cat-…`-меток.

## 5. Полный регрессионный прогон

- `npx vitest run`: 98 файлов / 1093 теста — все зелёные
- `npm run check:full`: EXIT=0 (typecheck, eslint, prettier, vitest, esbuild production, validate-package)

## 6. Сборка, установочный пакет, контрольные суммы (на `1a95048`)

Пакет воспроизведён локально по процедуре `package.yml` (фиксированные метки времени 198001010000, отсортированный список файлов, `zip -X`):

| Артефакт | SHA-256 |
|---|---|
| `2ESDS-Android-install-0.1.3.zip` | `91ef0eacae65ca5fbed6ee77bc3c8aced42fee92f7c0435314c0787a6b46bb1a` (согласован sha256sum + openssl) |
| `main.js` (свежая сборка) | `25aae6293782926e85087ce0154322b919d29c83ffa6667084693c5a399c615b` |
| `manifest.json` | `a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189` (идентичен циклу 1) |
| `styles.css` | `524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a` (идентичен циклу 1) |
| `versions.json` | `6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108` (идентичен циклу 1) |

- `unzip -t`: No errors detected
- Свежая сборка `main.js` идентична закоммиченному корневому `main.js` ветки (рабочее дерево чистое после rebuild)
- `dist/2esds/main.js` остаётся `d0191143…` (устаревший — RW-08, owner-authorized, не трогался)
- Публикация релиза запрещена ТЗ (§3.6) — это локальное воспроизведение, не Actions-артефакт

## 7. PR #2 и PR #28 — актуальность и синхронизация

| PR | Состояние | Head | Синхронизация |
|---|---|---|---|
| [#2](https://github.com/saxaravgl-creator/2esds/pull/2) (saxaravgl-creator/2esds) | OPEN, base `delivery/android-installable` | `1a95048` = текущий HEAD ветки | ahead 360 / behind 0 — полностью синхронизирован; статус-чеки: [] (форк Actions отключён — RW-07); все отчёты публикуются комментариями (последний: `7580118520`) |
| [#28](https://github.com/MyFajr/2esds/pull/28) (MyFajr/2esds) | OPEN, base `delivery/android-installable`, head `feature/android-gallery-ux` | `179475398da4…` | head совпадает с tip ветки upstream (compare: ahead 0 / behind 0); правка описания недоступна (RW-06) |

## 8. Новые проблемы вне реестров — итог поиска

| ID | Тип | Описание | Статус |
|---|---|---|---|
| F-M21 | Defect found & fixed | Bulk-move select: сырые id вместо имён + пропуск пустых категорий | **CLOSED (FIXED)** — `1a95048` + тест |
| F-M22 | Info (recorded) | Чипы быстрой полосы строятся из `listCategorySummaries` → пустые категории не отображаются как drop-цели DnD (существующее поведение отображения полосы; перенос в пустую категорию доступен через bulk-move select после F-M21); изменение правил отображения полосы — продуктовое решение владельца | RECORDED |
| — | Info | `setWarning` deprecated-предупреждение eslint — намеренный minApp 1.5.0 fallback под `requireApiVersion("1.13.0")` | RECORDED (не дефект) |

## 9. Статус Stage 1–7

**НЕ завершены.** Открытые: RW-05 (физический QA — DEFERRED_BY_OWNER), RW-06 (BLOCKED, право токена), RW-07 (BLOCKED, Actions форка). Кодовые остатки регистра исчерпаны (RW-01/02/04 закрыты, RW-03/08/09/10 — documented границы). Реестр: [RESIDUAL_WORK_REGISTER.md](RESIDUAL_WORK_REGISTER.md) Amendment 3.
