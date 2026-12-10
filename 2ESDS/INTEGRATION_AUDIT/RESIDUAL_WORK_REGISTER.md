# RESIDUAL WORK REGISTER — 2ESDS Stage 1–7 (создан 2026-12-10, UTC 04:49)

Append-only реестр честных остатков. Статусы: NOT_IMPLEMENTED / PARTIAL / BLOCKED / DEFERRED / ACCEPTED.

| ID | Источник | Остаток | Статус | Обоснование / условие снятия |
|---|---|---|---|---|
| RW-01 | RQ-SPEC57-127 (SPEC57:1483) | Дедупликация повторяющихся диалогов ошибок в одну сводку | NOT_IMPLEMENTED (P2) | Механизм coalescing/дедупликации в src/ не найден (grep dedup/coalesc/сводк — 0); отдельные ошибки честно показываются; снимается реализацией error-summary |
| RW-02 | RQ-SPEC57-239 (SPEC57:2802) | Desktop drag&drop карточки/выделения на категорию | NOT_IMPLEMENTED (Desktop) | Отсутствует в коде (grep drag/drop/dataTransfer — 0 продуктовых совпадений); Stage 1–7 — Android-объём; снимается в Desktop-цикле |
| RW-03 | RQ-SPEC57-003 (SPEC57:82) | Дизайн-референс Samsung Galaxy Themes: навигация/быстрый доступ/иконки | PARTIAL | Реализация есть (main-view-renderer.ts, stylesheet.ts); специализированного теста нет |
| RW-04 | RQ-SPEC57-046 (SPEC57:680) | isHiddenFromQuickBar | PARTIAL | Реализован (types.ts:109, migrations.ts:71-72, library-repository.ts:742); прямого теста имени нет, покрыто hidden-фильтрами |
| RW-05 | F-M6 | Физический QA на устройстве (Android/Desktop Obsidian) | DEFERRED_BY_OWNER | AWAITING_PLUGIN_INSTALLATION; ни один отчёт не делает runtime-заявку |
| RW-06 | F-M9 | Правка описания upstream PR #28 | BLOCKED (permission) | UpdatePullRequest denied для saxaravgl-creator; доказательства публикуются комментариями |
| RW-07 | F-M10 | Живой CI/артефакт Actions на форке | BLOCKED (fork Actions) | Fork: Actions включены, 0 зарегистрированных workflow; workflow_dispatch 404; доказательство — локальный `check:full` EXIT=0 на точном SHA |
| RW-08 | package.yml | Закоммиченный `dist/2esds/main.js` @ `1c3818b` устарел (`d0191143…` vs fresh `ba0b9d3c…`) | ACCEPTED (owner-authorized) | dist обновляется только на owner-authorized-ветке по package.yml; трогать committed dist запрещено |
| RW-09 | F-M4 | Per-action retry-семантика не продвигается | ACCEPTED (documented) | §8.4 запрещает массовое продвижение retry; контракты живут в 13 feedback-профилях |
| RW-10 | §3.6 | Локальное воспроизведение пакета — не Actions-артефакт | ACCEPTED (honest boundary) | ZIP SHA-256 `ead78bec…3582a7` подтверждён 3 методами; публикация релиза запрещена ТЗ |

## Amendment 1 (2026-12-10, UTC 04:56 — цикл 2)

| ID | Изменение | Статус | Доказательство |
|---|---|---|---|
| RW-01 | Реализован FeedbackCoalescer + подключение в рендерере + 6 тестов | **CLOSED** | Коммит `01ac75ff` (ветка `mistral/stage-1-7-completion`); `src/features/shared-ui/feedback-coalescer.ts`, `main-view-renderer.ts:140,1263`, `tests/unit/shared-ui/feedback-coalescer.test.ts`; `check:full` EXIT=0 (98 файлов / 1088 тестов) |
| RW-04 | Закрыт реальный пробел: isHiddenFromQuickBar не читался UI; добавлены сеттер, фильтр быстрой полосы и регрессионный тест | **CLOSED** | Коммит `4b686f5c`; `library-repository.ts:1560`, `main-view-renderer.ts:817-829`, тест в `tests/unit/gallery/albums-and-selection.test.ts` (RQ-SPEC57-046) |
| RW-03 | Уточнение: дизайн-референс (нефальсифицируемое утверждение), реализация навигации покрыта существующими тестами | ACCEPTED (reference) | Код-правка невозможна по построению; см. [CYCLE_2_REPORT](CYCLE_2_REPORT_2026-12-10_RW01_RW04.md) |

## Amendment 2 (2026-12-10 — цикл 3)

| ID | Изменение | Статус | Доказательство |
|---|---|---|---|
| RW-02 | Реализован Desktop drag&drop: карточки перетаскиваемы, dragstart пишет payload (выделение или одиночный id), чипы категорий стали drop-целями; одиночный перенос dispatch-ит `action.object.move-category` (расширен явным `ctx.input.id`/`ctx.input.categoryId`), перенос выделения — `action.selection.move-category`; +4 DnD-теста | **CLOSED** | Коммит `b81a1ef994fa0ffa6ecb2d93c2fa0fb2029fa6ae`; `main-view-renderer.ts:142,844-865,1076,1296`, `register-actions.ts:451-462`, тесты `albums-and-selection.test.ts:3375`; `check:full` EXIT=0 (98 файлов / 1092 теста); полный разбор — [CYCLE_3_REPORT](CYCLE_3_REPORT_2026-12-10_RW02.md) |
| RW-03…RW-10 | Re-audit всех ACCEPTED/BLOCKED/DEFERRED пунктов по требованию владельца | без изменений | Таблица обоснований по каждому пункту — [CYCLE_3_REPORT, §4](CYCLE_3_REPORT_2026-12-10_RW02.md); RW-07 перепроверен live: `actions/runs` → `total_count: 0` |

## Amendment 3 (2026-12-10 — цикл 4)

| ID | Изменение | Статус | Доказательство |
|---|---|---|---|
| RW-06 | Повторная live-верификация прав токена на upstream: `GET /repos/MyFajr/2esds → permissions` = `{pull:true, push:false, triage:false, maintain:false, admin:false}` | BLOCKED (permission) — подтверждено | Редактирование описания PR #28 требует triage; разблокировка только владельцем upstream; см. [CYCLE_4_REPORT, §3](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md) |
| RW-07 | Повторная live-верификация: `actions/workflows` на форке — пустой список; `actions/runs` → 0; dispatch-вызов блокируется политикой среды исполнения | BLOCKED (fork Actions) — подтверждено | Файлы workflows на ветке есть (ci/package/release); включение Actions — настройка владельца; см. [CYCLE_4_REPORT, §3](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md) |
| RW-05 | Остатся отложенным до установки плагина владельцем; автоматическая часть — 1093 теста + build + validate EXIT=0 на `1a95048` | DEFERRED_BY_OWNER | [CYCLE_4_REPORT, §1, §5](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md) |
| Кодовые остатки | READY-пунктов в реестре не осталось: RW-01/02/04 CLOSED, RW-03/08/09/10 ACCEPTED (documented границы) | — | Матрица-дельта: VERIFIED 275 / PARTIAL 1 / NOT_IMPLEMENTED 0 ([CYCLE_4_REPORT, §2](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md)) |

## Amendment 4 (2026-12-10 — цикл 5: финальная подготовка к передаче владельцу)

| ID | Изменение | Статус | Доказательство |
|---|---|---|---|
| RW-05 | Финальный пакет собран строго из HEAD `1a95048` (ZIP `fa8dee2b…`, 3 метода, структура 6 файлов, unzip -t 0, diff -r идентично) и опубликован в Vloge вместе с пошаговой инструкцией установки/отката | DEFERRED_BY_OWNER — готово к установке | [PACKAGE/](../PACKAGE/INSTALL-OWNER-2026-12-10.md); [CYCLE_5_REPORT, §2–3](CYCLE_5_REPORT_2026-12-10_FINAL_HANDOFF.md) |
| RW-06 | Точное append-изменение описания PR #28 подготовлено; права токена подтверждены live: `{pull:true, push:false, triage:false}` | BLOCKED (permission) | [RW06_PROPOSED_PR28_DESCRIPTION](RW06_PROPOSED_PR28_DESCRIPTION_2026-12-10.md); применяется только владельцем upstream |
| RW-07 | Точная диагностика: файлы workflows есть даже на дефолтной ветке форка, но Actions на форке отключены по умолчанию → GitHub не регистрирует ни одного workflow (total_count 0, runs 0) | BLOCKED (fork Actions) | Действие владельца: Settings → Actions → General → Allow all actions; [CYCLE_5_REPORT, §5](CYCLE_5_REPORT_2026-12-10_FINAL_HANDOFF.md) |
| RW-08 | dist/2esds/main.js не тронут (`d0191143…`); противоречие с корневым main.js снято как раздельные артефакты | ACCEPTED (owner-authorized) | [CYCLE_5_REPORT, §6](CYCLE_5_REPORT_2026-12-10_FINAL_HANDOFF.md) |
| RW-10 | Пакет опубликован как файл репозитория отчётов Vloge — НЕ Release, НЕ Tag (запрет ТЗ §3.6 соблюдён) | ACCEPTED (honest boundary) | [PACKAGE/2ESDS-Android-install-0.1.3.zip](../PACKAGE/2ESDS-Android-install-0.1.3.zip) |

## Amendment 5 (2026-12-10 — цикл 6: F-M25 исправлен)

| ID | Изменение | Статус | Доказательство |
|---|---|---|---|
| RW-05 | Пакет актуализирован: пересобран из HEAD `1a95048` со свежим SHA256SUMS.txt (F-M25 CLOSED) и канонической раскладкой `2esds/`; ZIP `322688ea…0423b` (3 метода), структура/diff -r/внутренняя проверка сумм — OK; опубликован и сверен с GitHub (обратное чтение ZIP по SHA-256) | DEFERRED_BY_OWNER — готов к установке | [SHA256SUMS-CYCLE6](../PACKAGE/SHA256SUMS-CYCLE6.txt), [CYCLE_6_REPORT](CYCLE_6_REPORT_2026-12-10_FM25_FIXED.md) |
| RW-06 | Окончательный запрос владельцу: вставить блок в PR #28 или выдать роль triage+; нехватка прав указана точно (`{pull:true, push:false, triage:false}`) | BLOCKED (permission) | [OWNER_ACTIONS_RW06_RW07](OWNER_ACTIONS_RW06_RW07_2026-12-10.md) |
| RW-07 | Короткая инструкция владельцу: включить Actions на форке (Settings → Actions → Allow all) + первый запуск ci.yml; CI не объявляется работающим до реального запуска (0 runs) | BLOCKED (fork Actions) | [OWNER_ACTIONS_RW06_RW07](OWNER_ACTIONS_RW06_RW07_2026-12-10.md) |
