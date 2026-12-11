# 2ESDS — гибкий план выполнения и checkpoint процесса 1

**Дата:** 2026-12-11  
**Master Task:** [единое ТЗ Stage 1–7](../EXECUTION_TASKS/2ESDS_MASTER_STAGE_1_7_REQUIREMENT_RECONCILIATION_AI_DESKTOP_E2E_REMEDIATION_2026-12-11.md)  
**Канонический продукт:** [MyFajr/2esds](https://github.com/MyFajr/2esds)  
**Handoff:** [MASTER HANDOFF](../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md)  
**Текущая ветка evidence:** `coordination/2esds-stage1-7-30pct-2026-12-11`

## 1. Как выполняем ТЗ

ТЗ остаётся единым. Разбивка нужна для управления выполнением и сохранности результата, а не для сокращения требований.

- Работа идёт небольшими законченными процессами с понятной границей и критериями выхода.
- Проценты — ориентир по объёму/усилиям, а не измерение готовности продукта и не обещание точной длительности.
- Если очередной подпроцесс становится слишком большим, он дробится **до продолжения** на 2A/2B или 4A/4B/4C. Количество заходов не фиксировано.
- Ни один завершённый результат не переносится только «в памяти чата»: в конце каждого захода обновляются execution report и MASTER HANDOFF в GitHub.
- Для каждой реализации фиксируются точные product SHA, PR, изменённые пути, тесты, exact-SHA CI/Package и ограничения.
- При блокере фиксируется точное место остановки, что уже завершено, что не запускалось и следующий конкретный шаг. Независимые READY-задачи могут продолжаться.
- Процент не заменяет доказательства: строки требований остаются PASS / FAIL / PARTIAL / NOT TESTED / BLOCKED / NOT APPLICABLE / CONFLICT по фактическим результатам.
- Не расширять scope самовольно за пределы мастер-ТЗ; не сливать PR и не выпускать релиз только на основании зелёного CI.

## 2. Основные процессы

| Процесс | Ориентир | Содержание | Критерий завершения |
|---|---:|---|---|
| **1. Зафиксировать состояние и очередь изменений** | **≈20%** | W0; свежая проверка канонического HEAD, Vloge handoff, PR и exact-SHA CI/Package; разбор уже подготовленных PR; карта зависимостей/блокеров; рабочий план и checkpoint. | Baseline и PR-очередь подтверждены; точные SHA и результаты сохранены; следующий процесс имеет конкретный вход и критерии. |
| **2. Требования и техническая основа — Stage 1–4** | **≈25%** | W1/W2: классификация 236 источников; атомарная матрица требований; конфликты/owner decisions; аудит архитектуры, Semantic IDs, Effects, Rendering; тесты и исправления подтверждённых дефектов. | Для применимых требований Stage 1–4 есть источник, anchor, code/test/evidence или честный открытый статус; P0/P1 находки имеют план исправления. |
| **3. UX/UI и действия — Stage 5–6** | **≈25%** | Галерея Palette/Background, категории и uncategorized; Grid/List/density/sort/filter/search; Preview, Callouts и семантические цвета; selection; navigation/root workspace; RU localization; все 121 Action ID и 13 feedback profiles. | Матрица экранов и действий связана с настоящими entrypoints/use cases/persistence/feedback; подтверждённые дефекты исправлены и регрессионно проверены. |
| **4. Данные, интеграция и финальная проверка — Stage 7 + L4/L5** | **≈30%** | ZIP/import/export; typed catalog readback; schema/migration; backup/restore/recovery; trusted-input Obsidian Desktop E2E; Golden Journeys; visual/a11y; полный regression, package и exact-SHA evidence; W9 recursive closure. | Требования Stage 7 и сквозные сценарии имеют evidence; L0–L5 закрыты либо явно BLOCKED/NOT TESTED; CI и Package привязаны к одному финальному SHA; handoff readback-verified. |

### 2.1 Гибкое дробление больших процессов

Процессы 2–4 не выполняются одним гигантским заходом:

- **Процесс 2:** 2A — инвентаризация/authority; 2B — Stage 1–2; 2C — Stage 3–4; 2D — проверка инвариантов и закрытие находок.
- **Процесс 3:** 3A — каталог/навигация; 3B — Preview/semantic visuals; 3C — selection/sort/filter/actions; 3D — локализация, доступность и регрессия.
- **Процесс 4:** 4A — ZIP limits/import/export; 4B — schema/migration; 4C — backup/restore/recovery; 4D — Desktop harness POC; 4E — доверенные UI-сценарии, visual/a11y; 4F — общий exact-SHA regression и рекурсивное закрытие.
- Любой из подпроцессов дополнительно делится, если его фактическая сложность выше ожидаемой. Это нормальный режим, а не отклонение от плана.

## 3. Процесс 1 — выполненный checkpoint

### 3.1 Live baseline

| Объект | Подтверждённое состояние на момент checkpoint |
|---|---|
| Canonical product branch | `MyFajr/2esds:delivery/android-installable` |
| Canonical product HEAD | `11b0c3b683bafc0e26bb9038f0539a0cc0334743` |
| Product package baseline | `0.1.3` |
| Vloge evidence branch | `coordination/2esds-stage1-7-30pct-2026-12-11` |
| Vloge documentation PR | [PR #3](https://github.com/saxaravgl-creator/Vloge/pull/3), OPEN / DRAFT / NOT MERGED |
| Stage certification | Stage 7 PARTIAL; Stage 1–7 NOT CERTIFIED |

### 3.2 Текущая очередь продуктовых PR

| PR | Exact head | CI | Package | Текущее решение |
|---|---|---|---|---|
| [#39 — scoped ZIP import / backup integrity](https://github.com/MyFajr/2esds/pull/39) | `398922eb2c33d8e990d86e9cbf65a673c6f81978` | `48718824898` — ACTION_REQUIRED | `48718825109` — ACTION_REQUIRED | OPEN / DRAFT / NOT MERGED. Workflow jobs не стартовали; не считать PASS и не сливать. |
| [#40 — ZIP object payload limits](https://github.com/MyFajr/2esds/pull/40) | `800a2eb79f1f7a38a6270d9a971c7399b18c95c0` | `48794382561` — SUCCESS | `48794382551` — SUCCESS | OPEN / DRAFT / NOT MERGED. Старый FAILURE был на предшествующем SHA `41cb6d27…`; новый exact-head успешно прошёл CI и Package. |
| [#41 — migration backup before recovery](https://github.com/MyFajr/2esds/pull/41) | `3f01253b0e7b10dc03ebfed5cb382812c2cc20fd` | `48791571018` — SUCCESS | `48791570983` — SUCCESS | OPEN / DRAFT / NOT MERGED. Exact-head проверки зелёные; требуется review и интеграционное подтверждение. |

### 3.3 Существенные выводы процесса 1

1. PR #40 убирает общий 16 MiB лимит для Palette/Background/category record payloads, оставляя его для metadata; сохраняет общие 50 MiB archive / 150 MiB decompressed tree / 10,000 entries / depth 3 / 32 MiB retained nested ZIP budget. Добавлены boundary и round-trip tests. CI и Package подтверждены на текущем exact head.
2. PR #41 добавляет durable pre-migration backup до startup interrupted-import recovery. CI и Package подтверждены на exact head. Наличие зелёных тестов не закрывает само по себе полную migration/recovery matrix.
3. PR #40 и #41 оба меняют `.github/workflows/package.yml` в части allow-list веток. При интеграции требуется сохранить обе ветки в условии и перепроверить Package после каждого нового merge SHA.
4. PR #39 остаётся заблокированным approval gate. Focused runtime checks из отчёта не заменяют полный CI/Package.
5. Никакой продуктовый PR в рамках этого checkpoint не слит. Релиз/tag не создавались.
6. Ранее зафиксированные 30% относятся к ограниченному checkpoint W0 + первому срезу W1/W2 + W3 preflight, а не к 30% полной сертификации продукта.

### 3.4 Что закрыто / что не закрыто

- **Закрыто:** повторное чтение canonical HEAD; повторная проверка текущих PR #39–41; привязка CI/Package к точным SHA; выявление workflow allow-list зависимости PR #40/#41; подготовка адаптивной схемы процессов.
- **Не закрыто:** финальный code review и интеграционное слияние PR; полная атомизация 236 источников; Stage 1–7 certification; real Obsidian Desktop E2E.
- **Следующий конкретный шаг:** начать Process 2A — заново прочитать inventory 236 источников и действующие Governance/AGENTS/ADR/Stage 1–2 первичные документы, зафиксировать authority-классификацию и первые атомарные строки матрицы на актуальных blob SHA.

**Process 1 status: DONE.**  
**Overall master task status: IN PROGRESS; no certification claim.**



---

## 5. Process 2A — гибкое дробление

| Подпроцесс | Охват | Выходной критерий | Статус |
|---|---|---|---|
| **2A-1** | Сверить 236-file inventory с live TZ; folder/type breakdown; owner authority/ADR reconciliation; первый mapping Stage 1–2 | Опубликованы inventory addendum, первичная atomic matrix и checkpoint; exact-SHA CI/Package re-read | **DONE** |
| **2A-2** | Полная атомизация Stage 1; dependency/import graph; core purity; composition root; lifecycle/cleanup; storage adapter call sites | Каждая Stage 1 строка связана с source anchor, code/test/evidence или честным открытым статусом | NEXT |
| **2A-3** | Найти и привязать полную Stage 2 source specification; проверить все 30 definitions, 5 groups, 435 pairs, Unicode/validator rules, parser contracts | Полная Stage 2 matrix, source SHA и code/test evidence без promotion UNDECIDED | QUEUED |
| **2A-4** | Завершить authority/supersession register; классифицировать оставшиеся inventory files индивидуально; reconciliate historical claims | Каждый документ имеет authority/type/supersession/current relevance; открытые source gaps и conflicts зафиксированы | QUEUED |

Если 2A-2, 2A-3 или 2A-4 окажется крупнее ожидаемого, он дополнительно разбивается на 2A-2a/2A-2b и т. п. Проценты не являются целью или доказательством завершения.

### Process 2A-1 closeout

- Inventory snapshot SHA: `96c8b4dcc0621f0abc2573f9be0ea157ef889aae` — 236 rows.
- Live TZ main SHA: `b010edfcd117493e09badc695345295bafbff60e` — 237 2ESDS files.
- Product baseline: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Exact CI: `48545220330` PASS (98 files / 1,103 tests); Package `48545220405` PASS.
- Initial Stage 1–2 matrix and source inventory addendum are linked from §27 of the MASTER HANDOFF.

Next: Process 2A-2, not a Stage-wide certification claim.


## 6. Process 2A-2a — core boundary and storage

| Subprocess | Scope | Status |
|---|---|---|
| **2A-2a** | Read all 39 core files; scan host/DOM/Node/storage and cross-layer references; map source imports; review 16 app/persistence files and unload save path | **DONE** — no forbidden core references found; adapter is central; two lifecycle/storage leads remain open |
| **2A-2b** | Build full dependency graph/cycle check; reconcile platform ItemView → feature renderer/shared-ui boundary; verify unload flush semantics and finish Stage 1 atomization | NEXT |

2A-2a is source review only. No product code was changed; no new automated guard was added; do not promote the source scan to a Stage 1 certification.
