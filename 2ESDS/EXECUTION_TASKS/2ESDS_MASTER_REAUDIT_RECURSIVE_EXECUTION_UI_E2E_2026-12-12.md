# 2ESDS — MASTER RE-AUDIT, REMEDIATION И ПОЛНАЯ СКВОЗНАЯ ПРОВЕРКА STAGE 1–7

**Task ID:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12  
**Дата:** 12 декабря 2026  
**Статус:** OWNER-AUTHORIZED — самостоятельное техническое исполнение в пределах данного задания  
**Продукт:** Obsidian plugin 2ESDS 0.1.3  
**Канонический продуктовый репозиторий:** https://github.com/MyFajr/2esds  
**Каноническая продуктовая ветка:** \`delivery/android-installable\`  
**Рабочий fork:** https://github.com/saxaravgl-creator/2esds  
**Репозиторий документации и доказательств:** https://github.com/saxaravgl-creator/Vloge  
**Рабочая ветка документации:** \`coordination/2esds-master-handoff-2026-12-10\`

---

## 0. Главная цель — закончить работу, а не написать очередной план

Владелец передал ИИ полномочия самостоятельно принимать инженерные решения, проводить аудит, исправлять подтверждённые дефекты, выбирать тестовую инфраструктуру, готовить изолированные ветки и PR, выполнять проверки и продолжать работу без ожидания новых указаний.

Нужно заново свести в одну непротиворечивую картину всю работу над 2ESDS, начиная с исходных требований Stage 1–7, включая результаты других ИИ и все изменения в GitHub. После сверки — не ограничиваться обзором: последовательно устранять подтверждённые дефекты и доказывать завершённость требований реальными тестами поведения.

**Итоговая цель:** каждый применимый нормативный атом Stage 1–7 должен иметь установленный источник, точную связь с реализацией, проверяемый тест, фактическое свидетельство выполнения и честный статус. Каждая пользовательски доступная кнопка/команда/интерактивная область должна быть прослежена до результата, включая сохранение, повторное чтение данных и обратную связь. Успешный CI, наличие Action ID, handler, DOM-элемента или зелёного unit-теста сами по себе не закрывают пользовательский сценарий.

**Это задание заменяет устаревшие operational resume-планы, но не отменяет и не переписывает первичные спецификации, принятые ADR, owner decisions и исторические доказательства.** Не начинать проект заново, не терять уже выполненные блоки и не создавать параллельные матрицы там, где уже существуют актуальные.

## 1. Полномочия и жёсткие границы

### 1.1 Разрешено без дополнительных вопросов

1. Полностью перечитать первичные спецификации Stage 1–7, ADR, решения владельца, историю Git, все текущие и исторические ветки, PR, отчёты, findings, source-inventory, тесты, workflow и package artifacts.
2. Выполнить live re-fetch всех важных GitHub refs и перепроверить SHA, ancestry, PR state, review state, mergeability, Actions, фактические job steps и логи.
3. Выбрать современную тестовую инфраструктуру после небольшого технического spike и сравнительной оценки совместимости, надёжности и стоимости сопровождения.
4. Создавать временные vault fixtures, тестовые данные, mock host adapters, browser contexts, файловые хранилища и изолированные тестовые окружения. Использовать только синтетические данные проекта.
5. Изменять код, UX/UI, архитектурные границы и тесты там, где доказан дефект и изменение не нарушает уже принятый контракт.
6. Исправлять связанные дефекты, а не останавливаться на первом локальном исправлении.
7. Создавать focused branches и PR, обновлять package из исходников, выполнять независимые проверки и повторные аудиты.
8. Самостоятельно решать обычные вопросы реализации: модульность, композиция, адаптеры, состояния, обработка ошибок, порядок работ, инструменты QA, безопасная стратегия интеграции.
9. Продолжать все независимые READY-задачи, пока они существуют и выполнение остаётся логичным и безопасным.

### 1.2 Обязательные запреты и границы

- **Stage 8 полностью вне scope.**
- Не выполнять production release, публикацию в Community Plugins, создание/перенос release tags или любые иные release-действия.
- Не менять утверждённые Semantic IDs, их определения, членство пяти групп, нормативную грамматику, публичные форматы данных и owner-approved продуктовую семантику без требуемого owner decision.
- Не менять канонический upstream напрямую, если реальная write permission/branch protection этого не допускает. Не обходить защиту ветвей. При отсутствии права записи подготовить проверенный PR/patch в доступном fork и явно указать, что upstream integration не выполнена.
- Не делать force-push, reset опубликованных веток, удаление старых веток или переписывание истории. Не удалять старые ветки «для чистоты»: сначала доказать, что они не содержат уникальной работы, и только если удаление отдельно разрешено политикой репозитория.
- Не объединять исторические ветки целиком без анализа ancestry/diff и риска возврата старого кода.
- Не использовать личный vault, реальные заметки, личные настройки, личный \`data.json\` или реальные пользовательские данные владельца.
- Не маскировать BLOCKED/NOT VERIFIED под PASS. Не придумывать source approval, test output, test run, screenshots, benchmark или merge.
- Не помечать задачу законченной только из-за аудита, отчёта, плана, зелёного CI, успешной сборки или одного удачного сценария.

### 1.3 Важное уточнение по реальным устройствам и установке владельца

Проверка на личном телефоне владельца, его Android Obsidian, его Desktop Obsidian и в его пользовательском окружении **не входит в текущую задачу**. Владелец выполнит установку и личную проверку позже.

Сейчас нельзя:
- просить владельца устанавливать сборку;
- ждать от него скриншоты, клики, настройки или ручные действия;
- считать отсутствие личной установки блокером для остальных задач;
- запускать тесты против личного профиля/его vault;
- выдавать browser viewport simulation, DOM harness или mock host за реальную проверку Obsidian на устройстве.

Вместо этого выполнить всю доступную автоматическую source-level, unit, integration, persistence, browser-UI, accessibility automation, responsive viewport simulation и regression-проверку на изолированных синтетических данных. Все проверки, требующие настоящего Obsidian host, реального устройства или личной установки владельца, помечать отдельно как **OWNER-HOST-DEFERRED**. Это честно отложенный внешний gate, а не причина приостанавливать независимую инженерную работу.

## 2. Репозитории и порядок авторитетности

Работать с разными репозиториями по их назначению, не смешивать источники требований, код продукта и отчётность:

| Репозиторий | Роль | Правило |
|---|---|---|
| \`MyFajr/TZ\` | первичные требования, спецификации, owner decisions, ADR | читать как основной нормативный источник; не менять нормативные документы без полномочий |
| \`MyFajr/2esds\` | официальный продуктовый код и delivery | канонический upstream; перед каждым решением re-fetch; интеграция только по допустимым правилам |
| \`saxaravgl-creator/2esds\` | writable working fork | изолированные исправления, branches, PR, exact-SHA проверки |
| \`saxaravgl-creator/Vloge\` | master handoff, execution tasks, inventories, matrices, reports, evidence | единое место координации и GitHub-отчётности |

**При конфликте использовать такую последовательность:**
1. более позднее явное owner decision;
2. действующая нормативная спецификация и принятый ADR;
3. более поздний принятый addendum, который прямо supersedes прежнее требование;
4. актуальное состояние кода на точно установленном SHA;
5. матрицы, findings и execution reports как свидетельства/индексы;
6. исторические отчёты и старые ветки только как подсказки для поиска.

Отчёт другой модели не становится нормативным источником только потому, что он опубликован. Сам факт наличия файла, PR, ветки, теста или workflow не доказывает актуальную реализацию.

## 3. Текущая исходная точка — snapshot для последующей live-перепроверки

Нижеприведённые данные подтверждены чтением GitHub 12 декабря 2026 года. Это стартовая точка, не освобождение от повторного re-fetch перед работой.

### 3.1 Документация и матрицы

- В live \`MyFajr/TZ:main\` обнаружено **237 файлов под \`2ESDS/\`**, а не 236, как в историческом inventory 10 декабря. Старый inventory сохранить как исторический snapshot; текущим считать 237 после повторной проверки live tree.
- Кроме этих файлов существуют отдельные нормативные документы в корне \`MyFajr/TZ\`, AGENTS/ADR в продуктовой ветке и дополнительные source branches. Их нельзя потерять при инвентаризации.
- W1-A — классификация всех 237 файлов по роли/приоритету — отмечена как завершённая. Она классифицирует файлы, но не означает, что весь текст каждого нормативного документа уже разобран.
- W1-B index указывает **6 410 атомов/строк Stage 1–7** в связанных shards. Это source atomization и evidence map, не 6 410 подтверждённых PASS.
- Дополнительно существует отдельный shard из **786 control/execution atoms** активного задания и supplement. Не прибавлять их механически к 6 410 продуктовым атомам; вести как отдельный контрольный crosswalk и связывать с нормативными строками.
- Не создавать вторую матрицу Stage 1–7. Продолжать и корректировать существующие shards, сохраняя стабильные IDs, историю и ссылки.

Актуальные точки документации:
- MASTER HANDOFF: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md
- W1-B index: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_W1_B_ATOMIC_MATRIX_INDEX_2026-12-12.md
- W1-A inventory reconciliation: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/MASTER_HANDOFF/2ESDS_SOURCE_DOCUMENT_INVENTORY_RECONCILIATION_2026-12-11.md
- Stage 1–3 atomic shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE2_SEMANTIC_2026-12-12.md
- Stage 4 shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE4_RENDERING_2026-12-12.md
- Stage 5 product-spec shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_PRODUCT_SPEC_2026-12-12.md
- Stage 5 design shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_DESIGN_ARTIFACTS_2026-12-12.md
- Stage 5 actions/contracts shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_ACTIONS_CONTRACTS_2026-12-12.md
- Stage 6 spec shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE6_SPEC_2026-12-12.md
- Stage 6 owner-QA shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_STAGE6_OWNER_QA_2026-12-12.md
- Stage 7 shard: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE7_DATA_LIBRARY_EXCHANGE_2026-12-12.md
- Active-task/supplement control crosswalk: https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-master-handoff-2026-12-10/2ESDS/EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_ACTIVE_TASK_AND_CONTINUATION_2026-12-12.md

### 3.2 Текущий кодовый baseline

Повторно проверить перед началом любого code change:

- Официальный продукт \`MyFajr/2esds:delivery/android-installable\` наблюдался на SHA \`11b0c3b683bafc0e26bb9038f0539a0cc0334743\`.
- Writable fork mirror \`saxaravgl-creator/2esds:delivery/upstream-baseline-11b0c\` указывает на тот же SHA.
- Рабочая ветка fork \`delivery/w1-stage3-budget-base-2026-12-12\` — SHA \`017b9a3d5759e1dc8dea6d80da7f9fafa33077c9\`. Это отдельный candidate: canonical baseline плюс уже интегрированные в fork исправления Stage 3 PR #5–#7.
- Старая fork-ветка \`delivery/android-installable\` наблюдалась на \`56aaf5fecc2e752e4b1f17a117099306db482703\`; она diverged от canonical delivery. Не использовать её как source baseline, не reset и не переписывать.
- Manifest на подтверждённом canonical baseline — 0.1.3. Release/tag не делать.

### 3.3 Уже сделанная работа, которую нужно сохранить

**Stage 1 / fork PR #8**  
PR: https://github.com/saxaravgl-creator/2esds/pull/8  
Head: \`92bef59fa517c56c72189efab57fbcd998876492\`, base: \`017b9a3d5759e1dc8dea6d80da7f9fafa33077c9\`; Open / Draft / Not Merged. В PR удалён \`passWithNoTests: true\`, добавлен AST-based guard import-boundaries для core; обновлена test strategy. Exact-head CI run \`48950667967\` — SUCCESS (100 test files / 1 110 tests). Package run \`48950667974\` — SUCCESS; шаги обновления package output/branch-formatting были SKIPPED, при этом build, quality gate, inventory, reproducibility, SHA-256 и ZIP verification прошли. Не превращать это в утверждение, что весь Stage 1 принят.

**Stage 2 / fork PR #9**  
PR: https://github.com/saxaravgl-creator/2esds/pull/9  
Head: \`69fd983807b161dcac09aeed143f40e3e633ef85\`, base: \`017b9a3d5759e1dc8dea6d80da7f9fafa33077c9\`; Open / Draft / Not Merged. Изменения: golden fixture каталога v1.1, проверка всех 30 определений, исправление wording UNDECIDED, unknown ID diagnostic severity по ADR, cross-line parser regression test и актуализация статуса документации. Exact-head CI \`48965356018\` — SUCCESS (99 files / 1 112 tests). Package \`48965356006\` — SUCCESS; оба auto-refresh/format allowlist шага были SKIPPED, остальные проверки пакета прошли. PR не интегрирован в upstream.

**Stage 3 / fork PR #5–#7**  
PR #5, #6, #7 закрыты/слиты в fork рабочую delivery base; они закрывают over-budget single-layer edge, provider validation exception isolation и versioned structured provider/render-plan contract. Рабочая ветка \`delivery/w1-stage3-budget-base-2026-12-12\` наблюдалась на \`017b9a3...\`. Результат ограничен fork candidate; это не upstream merge, не release и не полная Stage 3 сертификация.

**Официальный продукт, upstream PR #42 → #43 → #44**  
- #42 import-cycle architecture repair; head \`001f2911521b7df961310ae5dbdef5fb31fc63fc\`, base canonical delivery \`11b0c3b...\`.
- #43 storage adapter/note-assignment read path; head \`c39069873d22ed31066fefa52dfdc819bbda09d9\`, base #42.
- #44 lifecycle pending resource / unload persistence ownership; head \`db876038d3c5d3b573dda5e19636dbdd105d4c8e\`, base #43.
Все три на последнем прочитанном snapshot были OPEN / DRAFT / NOT MERGED, формируют зависимую цепочку. Exact-head CI/Package runs для #42, #43, #44 завершились SUCCESS. Для каждого PR отдельно проверить, какие Package steps реально выполнились/были skipped. Не считать stacked PR слитым только из-за green checks и не сливать в произвольном порядке.

**Официальный продукт, upstream PR #39–#41**  
- #39 Stage 7 scoped ZIP replace/import safety: OPEN / DRAFT. Exact-head runs \`48718824898\` CI и \`48718825109\` Package завершились \`action_required\`; job details недоступны на текущем чтении. Не объявлять тесты/пакет PASS. Не считать runtime-reported tests заменой заблокированному exact-head run.
- #40 снятие undocumented 16 MiB per-entry cap: OPEN / DRAFT. Exact head \`4a0affb34571ffdc6b4a1c2335b4553dda6f2a04\`. Runs \`48795793126\` CI и \`48795793087\` Package FAILED. Логи показывают единственный failed test: \`tests/unit/persistence/zip-container.test.ts\`, сценарий “writes an archive at exactly 50 MiB and rejects one byte more”; assertion на ожидаемый \`exact.ok === true\` получила false. Итого 1 109 passed / 1 failed. Typecheck/Lint/Format pass; Build, Validate и следующие package steps были skipped после провала тестов. **Это подтверждённый открытый дефект/регрессия.** Не угадывать исправление: сверить нормативный лимит (50 MiB archive / 150 MiB decompressed tree, отсутствие отдельного 16 MiB entry cap), семантику подсчёта ZIP header/metadata и сами boundary fixtures; исправить реализацию или тест только на основании контракта, затем rerun.
- #41 persist migration backup before recovery: OPEN / DRAFT. Exact head \`3f01253b0e7b10dc03ebfed5cb382812c2cc20fd\`; runs \`48791571018\` CI и \`48791570983\` Package SUCCESS. Это не merge и не общая Stage 7 acceptance.

**Галерея / upstream PR #38 и fork PR #4**  
- Upstream #38: OPEN, не Draft, не merged, head \`56aaf5fecc2e752e4b1f17a117099306db482703\`, 21 file / 347 additions / 113 deletions, mergeable false на последнем snapshot; exact-head Actions results в текущей выборке не установлены.
- Fork #4: OPEN, не Draft, не merged; head \`1c6d00e7699753dfda751e0a697452f40688d83a\`, base fork \`delivery/upstream-baseline-11b0c\` на canonical baseline; 18 files / 259 additions / 81 deletions; mergeable true на последнем snapshot.
- Сопоставить #38, #4, соответствующий Gallery execution task и уже merged #3: выявить дублирование/различия/новые исправления, актуальность base, generated files и тестовое покрытие. Не интегрировать один и тот же feature-дрифт дважды.

**Документация/Vloge**  
- Текущая coordination ветка на момент snapshot: \`13718b30b10a506b25a82ba76c99e103e44c6ffe\`.
- Vloge PR #3 хранит значительный W1 checkpoint (OPEN / DRAFT). Сохранять эту историю. Не заменять checkpoint новыми общими утверждениями.
- В fork также есть открытые PR #1 (Mistral handoff), #4, #8, #9. Исторические ветви/backup/feature/task многочисленны; требуется полный branch ancestry/diff audit, но запрещено массово удалять их или считать их актуальными только по имени.

### 3.4 Известные незакрытые status gates

**Stage 1:** существующий shard содержит 166 атомов: 162 NOT VERIFIED, 3 N/A с обоснованием, 1 BLOCKED. Отдельная исходная утверждённая Stage 1 specification/DoD ещё не обнаружена в проверенных активных source branches. W1B-FIND-004 остаётся BLOCKED до восстановления source или явного owner decision о корректном замещении. PR #8 закрывает лишь часть foundation/toolchain automatic gates. Нельзя объявлять Stage 1 завершённым.

**Stage 2:** 843 атома: 501 PASS, 262 NOT VERIFIED, 2 BLOCKED, 41 N/A (внешнее authoring), 30 N/A (secondary summary), 3 N/A (historical/superseded), 4 PARTIAL. Два самостоятельных обязательных primary source документа пока не найдены; не закрывать соответствующие gates по наличию других похожих файлов. 30 IDs / 5 групп и 435 комбинаций имеют частичную/static parity evidence, но это не полная приёмка. Четыре PARTIAL связаны с diagnostics delivery: parser создаёт diagnostics, но Reading View и Live Preview adapters их теряют (W1B-FIND-006). Исправить/проверить полный путь до UI/пользовательской обратной связи.

**Stage 3:** D1 выбрал pinned accepted extension baseline для выполнения; fork PR #5–#7 устранили часть findings. В актуальном trace items 1,2,6,7 PASS на fork candidate; items 3,4,5 остаются PARTIAL (полнота adversarial security corpus; provider parameter schemas/normalization; provider-specific lifecycle/dispose evidence). Performance NOT MEASURED; host behavior не проверен. Не закрывать весь Stage 3.

**Stage 4:** 390 source atoms; owner-accepted rendering specification atomized, но полный implementation/runtime/UI conformance, CSS/DOM isolation и visual rendering evidence ещё не подтверждены как complete.

**Stage 5:** 2 896 atoms в product spec/design/action contracts. Owner acceptance относится к design baseline, не к acceptance реализации. Нужна полная карта UI/flows/actions/components/data contracts и проверка визуальных wireframes.

**Stage 6:** 856 atoms включая owner QA criteria. Нет доказательства, что все UI entry points, 121 canonical Action ID, 13 feedback profiles и все реальные действия связаны в полную работающую цепочку. Нужен UI/action audit, keyboard/accessibility, errors/cancel/retry, truthful feedback и полный regression.

**Stage 7:** 1 179 атомов нового product taxonomy и legacy persistence crosswalk. Исторические технические работы/отчёты и зелёные тесты не закрывают весь текущий product spec. Открытые PR #39–#41 и их фактические риски должны быть разобраны; особенно #40 failing ZIP boundary test и #39 action_required.

## 4. Требования к источникам и атомарной матрице

1. Прочитать документ целиком или целиком нормативный раздел, а не выборочные упоминания.
2. Каждое отдельное обязательство/запрет/условие, bullet, table row, acceptance criterion и owner decision выделить отдельно.
3. Для каждого атома сохранить: стабильный ID; repository/path; branch/commit/blob SHA; heading/section/line/anchor; исходный текст или короткий exact extract; тип источника; owner status; stage/feature; severity; implementation symbol/path; UI Action ID (если применимо); test ID и test level; exact command; output/artifact link/hash; observed product SHA; статус; unresolved dependency; regression link; next action.
4. Не смешивать source atomization с implementation verification. Не переводить в PASS по совпадению имени файла или декларации в отчёте.
5. Не объединять независимые обязательства в одну строку со статусом «в целом сделано».
6. Отрицательные требования и ограничения проверять так же тщательно, как positive requirements.
7. Сохранять N/A только с обоснованием scope; PARTIAL, BLOCKED, NOT VERIFIED и OWNER-HOST-DEFERRED — разные статусы.
8. Для каждого заявленного PASS перечислить минимальную воспроизводимую цепочку доказательств: exact source, exact code SHA, test ID/command, фактический output, проверенный пользовательский результат (для UI requirements) и known limitations.
9. Не удалять старые записи findings. Обновлять их append-only или через однозначную историю статусов, связывать закрытые findings с фиксирующим commit и regression tests.

Рекомендуемая классификация результата:
- **PASS** — доказано точным воспроизводимым свидетельством на exact SHA и полностью проверен весь смысл требования.
- **PARTIAL** — часть требования подтверждена, но остался конкретный непроверенный/неработающий кусок.
- **NOT VERIFIED** — необходимого доказательства пока нет.
- **BLOCKED** — доказательство невозможно без конкретного отсутствующего нормативного source/permission/environment/owner decision.
- **N/A** — не применимо, с конкретным обоснованием и ссылкой на scope.
- **OWNER-HOST-DEFERRED** — требуется личная установка/реальный host/device владельца, сознательно перенесено на последующую стадию.

## 5. Обязательная полная инвентаризация всех веток, PR и изменений

Перед любыми merge/cherry-pick:
1. Получить актуальный список веток во всех четырёх репозиториях, если доступно; сохранить branch name, exact SHA, author/date и latest commit message.
2. Найти все открытые, закрытые и merged PR, включая PR других исполнителей/ИИ. Для каждого — head/base refs и SHA, ancestry, merge-base, commits ahead/behind, files changed, additions/deletions, dependencies, reviews, conflicts, checks, current exact-head logs, artifacts.
3. Сравнить изменения не только по PR diff, но и с текущим официальным product base: выяснить, что уже вошло upstream, что есть только в fork, что дублируется, что устарело, что отменено, что потеряло tests и что ещё уникально.
4. Отдельно проанализировать PR #38–#44 в upstream и PR #1–#9 в fork; затем пройти остальные релевантные ветки и PR. Номера/список из snapshot не считать исчерпывающими — live GitHub поискать ещё раз.
5. Результат оформить как единый Branch/PR Integration Ledger: ACTIVE / MERGED / DUPLICATE / SUPERSEDED / STALE / BLOCKED / NEEDS-REBASE / NEEDS-REVIEW, с точным доказательством и рекомендуемым действием.
6. Для последовательных PR #42 → #43 → #44 доказать правильную base/head цепочку и отсутствие скрытой зависимости. Для #38/#4 доказать пересечение Gallery изменений.
7. Для каждой ветки, где тесты зелёные, выяснить, какой именно commit выполнялся; не использовать статус другого SHA.
8. Не объявлять open PR integrated. Не путать closed PR с merged PR.
9. Не делать merge по одному флагу \`mergeable=true\`. Перед merge выполнить code/diff review, зависимостный анализ, exact-head тесты и проверить весь PR body/review context.
10. Если upstream push/write permission отсутствует, оставить согласованную PR-стратегию в доступном fork и подготовить точный integration package. Не обходить permission.

## 6. Современная стратегия автоматизированной проверки (не ограничиваться CI)

У репозитория сейчас уже есть Vitest, \`happy-dom\`, \`npm run check:full\` и Package workflow. Проверить package.json/lockfile на актуальном baseline перед добавлением зависимостей. Не считать существующую тестовую пирамиду достаточной только из-за количества тестов.

### 6.1 Выбранная стратегия

Сделать короткий технический spike и внедрить одну согласованную схему, не плодить несколько конкурирующих browser runners.

**Рекомендуемый вариант по умолчанию:**
- оставить существующий Vitest для unit, domain, contract и быстрых integration tests;
- сохранить/усилить тесты с изолированным strict host adapter, которые проверяют реальные product modules, а не копии бизнес-логики;
- для видимых DOM/UI user journeys использовать Playwright Test с настоящим Chromium/browser context, реальными locator actions, ожиданием реального состояния, трассировками и screenshots. Browser harness должен импортировать/использовать существующие UI, controllers, action registry/dispatcher и repository modules проекта, а не переписывать их в mock UI;
- подключить axe-core через \`@axe-core/playwright\` для автоматического поиска обнаруживаемых accessibility defects; дополнить keyboard/focus assertions;
- сохранить существующие exact-SHA CI/Package как дополнительный gate, но самостоятельно запускать команды/тесты, собирать и анализировать результаты, проверять артефакты и повторять после исправлений.

Если технический spike докажет, что Playwright Test создаёт ненужное дублирование и Vitest Browser Mode с Playwright provider лучше подходит текущему Vitest 5/config, разрешено выбрать Browser Mode вместо отдельного runner. Использовать один основной browser stack. Сравнить размер изменений, стабильность, поддержку DOM/ESM/Obsidian mocks, trace/screenshot artifacts, изоляцию между тестами и удобство отладки. Краткое решение записать в ADR/test-strategy report до масштабного внедрения.

Существующие источники по инструментам:
- Vitest Browser Mode: https://vitest.dev/guide/browser/
- Vitest Playwright provider: https://vitest.dev/config/browser/playwright
- Playwright locator/actions, auto-waiting и trace viewer: https://playwright.dev/docs/locators и https://playwright.dev/docs/trace-viewer
- Testing Library user-event (для DOM/happy-dom тестов, где нет real browser): https://testing-library.com/docs/user-event/intro/
- Playwright accessibility/axe guidance: https://playwright.dev/docs/accessibility-testing
- Obsidian Integration Testing (исследование для будущего host gate; в текущей задаче не запускать против личного окружения владельца): https://mnaoumov.dev/obsidian-integration-testing/
- Obsidian Dev Toolkit E2E stack comparison: https://mnaoumov.dev/obsidian-dev-toolkit/guides/e2e-testing/
- GitHub Actions dependency pinning/security: https://docs.github.com/en/actions/reference/security/secure-use

### 6.2 Что именно доказывает каждый уровень

| Уровень | Что проверяет | Что он НЕ доказывает |
|---|---|---|
| Static/type/import checks | архитектурные границы, запретные зависимости, статические инварианты | работу пользовательского сценария |
| Unit/contract/property tests | domain, schemas, validators, state transitions, budgets, parsers | полный UI/host |
| Integration tests с strict host adapter | реальные product modules на контрактной границе host API | настоящий Obsidian runtime |
| Browser UI E2E (Chromium) | реальные browser DOM, события клика/клавиатуры, переходы, видимые состояния, формы, feedback, viewport, screenshots/traces | фактическое поведение Obsidian API и физического устройства |
| OWNER-HOST-DEFERRED | личная установка и проверка после установки владельцем | не входит в текущую приёмку |

**Запрещено называть Browser UI E2E настоящим Obsidian Desktop E2E.** Разделять доказательства строго.

### 6.3 Обязательные свойства тестовой инфраструктуры

- Каждый тест получает независимое состояние; нет утечек между файлами/сценариями.
- Никаких обращений к личному vault или настройкам владельца.
- Использовать синтетический fixture library с большим и маленьким объёмом данных, пустым состоянием, ошибочными/граничными payloads и ZIP packages.
- Не использовать arbitrary \`sleep\` как способ ожидания. Ждать конкретный DOM/state/persistence condition.
- При падении сохранять Playwright trace, screenshot до/после, console errors, uncaught exceptions, failed assertions и текущий data snapshot. Видео — при необходимости/при падении, не обязательно для каждого теста.
- Локаторы основывать на роли, accessible name и реальном смысловом контроле; не только на CSS-классах/test-id.
- Проверять и положительные, и отрицательные исходы, включая disabled/hidden states.
- После durable write перечитывать данные из repository/storage boundary или создавать новый instance/reload и подтверждать фактическое состояние.
- Не подавлять flaky failures автоматическим retry без анализа. Любой flaky test должен иметь issue/root cause, а не просто зелёную вторую попытку.
- Зафиксировать версии Node, browser, test runner, viewport и test data fixture; зависимости pin/lock.
- Не добавлять тестовую инфраструктуру в production bundle.
- Если браузерная среда недоступна, не имитировать PASS: зафиксировать BLOCKED/NOT RUN, выполнить оставшиеся доступные проверки и подготовить минимальный reproducible setup.

### 6.4 Тесты, которые нельзя подменять моками

Для важных продуктовых сценариев использовать реальные product code paths, реальные action handlers/use cases и реальный repository/persistence adapter с отдельной тестовой реализацией host boundary. Моки допустимы только на внешней границе Obsidian и инфраструктуры. Не мокать саму функцию, которую тест пытается доказать.

Отдельно проверять:
- durable write → read-back;
- reload/new instance → восстановление состояния;
- failure before/after write;
- cancellation и retry;
- конфликт revision/generation;
- ошибку чтения/записи;
- rollback/recovery;
- повторный запуск и idempotency;
- гонки нескольких операций;
- удаление/закрытие view во время pending async operation;
- реальные dispatcher → use case → repository calls;
- отсутствие side effects при отмене или ошибке.

## 7. Полная сквозная проверка всех 121 Action ID и каждого UI-контрола

Это один из основных acceptance gates задачи.

Существующая Stage 5/6 документация указывает 121 canonical Action ID и 13 feedback profiles. Переполучить актуальный перечень, не полагаться на историческое количество, если источник показывает изменение. Каждую canonical action проследить отдельно:

**Action Registry → visible UI entry point/command → capability/availability → accessible control → typed payload → dispatcher → handler → use case/service → repository/storage/API boundary → authoritative read-back → UI state/visible result → truthful feedback → confirm/cancel/undo/retry → cleanup/accessibility.**

Для каждой Action ID заполнить строку evidence matrix:
- где action регистрируется;
- где пользователь реально может её вызвать;
- имя/label/accessible name и тип элемента;
- состояние available/disabled/hidden и почему;
- capability/permission guard;
- typed payload contract;
- handler и downstream business function;
- durable effect или объяснение, почему операция read-only;
- test IDs и exact browser interactions;
- positive, negative, error, cancel, retry and undo path;
- feedback profile и точный вид сообщения;
- post-action source/read-back;
- focus/navigation behavior;
- exact code SHA, test run, trace/screenshot;
- final status и residual.

**Проверка каждой видимой кнопки/интерактивного control:**
1. Инвентаризировать все buttons, icon buttons, links, menu items, cards, checkbox controls, tabs, toolbar actions, command entry points, context menus и clickable surfaces из реального UI.
2. Для каждого проверить, что control имеет доступное имя/роль и ожидаемое состояние.
3. Нажать через реальный browser locator action или keyboard action; убедиться, что запускается корректный Action ID/событие, а не только CSS/class/локальное визуальное переключение.
4. Проверить ожидаемое изменение state/domain data либо корректное отсутствие изменений для read-only/cancel/error.
5. Для сохраняющих операций сделать authoritative read-back и fresh UI render/reload.
6. Проверить, что feedback соответствует реальному результату: нельзя сообщать «сохранено/удалено/импортировано», если запись не состоялась или была частичной.
7. Проверить disable, cancellation, failure, stale intent, duplicate click, concurrent click и повторный вызов.
8. Проверить keyboard Enter/Space/Escape/Tab/arrow navigation, focus return и dialog semantics.
9. Неработающий, декоративный, no-op или «кнопка только меняет UI, но не сохраняет» control — defect.
10. Не считать dispatcher coverage доказательством UI coverage.

Применить тот же подход к 13 feedback profiles:
- все supported statuses и error branches;
- success только после завершившейся операции;
- partial success отдельным сообщением;
- warning vs destructive/error;
- cancellation без ложного подтверждения;
- actionable recovery/retry text;
- отсутствие потери diagnostics между core/parser/adapter/UI.

## 8. Сквозные продуктовые сценарии

Составить перечень сценариев по нормативным требованиям, затем реализовать browser/integration/regression tests на актуальном коде.

### 8.1 App и navigation
- startup, empty/default state, repeat open;
- открыть рабочую область 2ESDS и вернуться;
- навигация между разделами, back/forward/close/reopen;
- root/central view expectations по UX specification;
- сохранение выбранного раздела/фильтра/режима при переходах там, где это предусмотрено;
- недоступные/неподдерживаемые capabilities;
- повторный open не создаёт дублирующие view/listeners/actions.

### 8.2 Palette и Background Gallery
- Palette и Background — независимые типы и каталоги;
- отображение объектов, категорий, категорий без элементов, объектов без категории;
- Grid/List и density modes действительно изменяют рендер;
- preference persist/read-back/reopen;
- сортировка items и categories, фильтры, поиск, pagination/virtualization;
- favorites, recents, trash, restore/delete policy;
- checkbox selection отличается от клика по карточке; обычный card click открывает preview;
- multiselect, select-all/clear, bulk operations и cancellation.

### 8.3 Большой preview
- click по Palette/Background открывает полноценный большой preview согласно accepted wireframes;
- проверять не только shell/заголовок: сам sample реально показывает разные callouts, backgrounds и акценты из тестовой Palette;
- проверять Previous/Next, Apply, Unapply, Favorite, Edit, Duplicate (если предусмотрено), Delete/Trash, Restore, Close, navigation/focus return;
- preview не меняет исходную Palette/Background или заметку до Apply/Save;
- preview isolation cleanup после закрытия, перехода к следующему объекту и ошибки.

### 8.4 Editor/CRUD
- create/read/update/duplicate/delete;
- schema validation и все error states;
- cancel/discard/dirty draft confirmation;
- повторное чтение после save;
- conflict revision and concurrent edit;
- действия не подменяют Palette Background или наоборот.

### 8.5 Import/export/backup (Stage 7)
Использовать существующий источник fixture ZIP и требуемый большой QA пакет с 15 Palette + Background; проверить наличие этих fixture в репозиториях, воспроизвести их структуру и расширить детерминированными synthetic cases, если нужно.

Покрыть:
- inspect ZIP → preview summary → select records → validate → conflict choice → commit → read-back → reload;
- Palette-only, Background-only, mixed package;
- typed selection; unselected objects не импортируются;
- merge/replace semantics и строго ограниченный scope;
- replace Palette не стирает Background и наоборот;
- duplicate IDs, duplicate names, invalid manifest, missing/extra files, corrupt archive, invalid hash, schema version incompatibility, unknown entry, malformed records;
- ZIP path traversal, nested archives, decompression abuse, size/depth limits и отсутствие undocumented per-entry limit;
- cancel at each modal stage — no commit/no mutation;
- stale import intent invalidation on new Inspect/Cancel;
- duplicate Commit, overlapping Inspect/Commit, modal race and delayed Promise responses;
- backup/restore, pre-migration safety backup, history integrity, idempotency, recovery after failed write;
- durable storage failure, timeout, interrupted save and rollback;
- honest partial import result;
- export created from current UI state and the exported archive contains the correct exact data/checksums;
- import → export round-trip and archive read-back.

Boundary test PR #40 (50 MiB exact boundary) is an immediate known failed test; resolve against the accepted ZIP contract before claiming the ZIP gate.

### 8.6 Semantic markup and rendering (Stages 2–4)
- parser valid/invalid/unknown/duplicate/cross-line spans;
- exclusions: inline code, fenced blocks, links/images and other accepted scope exclusions;
- all 30 IDs and five group invariants;
- all 435 pair decisions, including UNDECIDED not silently allowed;
- diagnostics survive parser → Reading View adapter → Live Preview adapter → visible user feedback;
- RenderPlan deterministic ordering, capability gates, unsupported/failing provider fallback;
- Background and Palette separation;
- no global CSS leakage, no unsafe CSS/HTML/JS injection, cleanup/re-apply/unapply;
- table background prohibitions and surface-specific rendering behavior;
- multiple themes/DOM states only where specification allows; preserve fixed visual system;
- full adversarial negative corpus for unsupported URLs, styles, selectors, scripts, malformed descriptors and nested payloads.

### 8.7 Russian localization and accessibility
- all visible UI strings, menus, tooltips, feedback, validation errors, settings and import/export dialog strings;
- no accidental mixed English/Russian except accepted technical terms/product names;
- consistent terminology and pluralization;
- ARIA role, accessible name, labels, focus visibility, dialogs, keyboard reachability, tab order, no duplicate IDs, contrast checks;
- axe-core automated scan on representative screens and modal states;
- keyboard-only full walkthrough of principal paths;
- distinguish automated findings from owner/manual accessibility checks; do not claim manual screen-reader test if not run.

### 8.8 Lifecycle / resources
- view open/close/reopen, plugin load/unload/reload logic at source/adapter level;
- listener/observer/timer/job/subscription ownership and disposer behavior;
- delayed onLayoutReady callback after view close;
- async saves in progress during unload with honest non-awaiting constraints;
- repeat activation does not duplicate commands, views, handlers or style roots;
- exceptions in one provider/job do not leak or block independent operations;
- verify all cleanup using instrumentation, not just snapshots.

## 9. Stage 1–7 work packages and continuation rules

Не ждать закрытия одного Stage, чтобы начать независимый безопасный следующий.

### W0 — current-state re-fetch and repository topology
- refresh all repo branch/PR/head/run facts;
- reconcile 237 source documents and outside-root sources;
- produce ledger and exact current resume pointer.

### W1 — requirements/source authority completion
- complete the current W1-B shards, no duplicates;
- recover missing normative documents if possible; search live branches, historical refs, owner decision registers and merged PR artifacts;
- if still absent, explicitly document the source gap and maintain BLOCKED; do not invent source text;
- reconcile cross-document conflict, ADR precedence and source owner state;
- preserve row totals and stable IDs with a traceable addendum.

### W2 — testing infrastructure spike
- check Node/toolchain/dependency compatibility;
- implement smallest vertical slice of real browser UI harness from actual product modules;
- exercise a simple existing flow such as Gallery open → click card → preview → state effect → repository read-back;
- capture trace and screenshots;
- verify test isolation;
- choose the single browser test runner and document why;
- if browser execution is impossible in current environment, provide verified reproducible setup and mark run NOT RUN/BLOCKED, then continue all other available tests.

### W3 — Stage 1 architecture/toolchain
- resolve missing source gate;
- map all 166 atoms;
- entry point, composition root, core dependency boundary, cycles, adapters, lifecycle, toolchain, build/package reproducibility;
- tests that prevent zero-test success and prohibited dependencies;
- distinguish source-level lifecycle tests from host-runtime evidence.

### W4 — Stage 2 semantic subsystem
- finish all 262 NOT VERIFIED rows where evidence exists;
- preserve 2 mandatory primary-source BLOCKED gates until restored/explicitly superseded by owner decision;
- fix diagnostics-delivery gap (W1B-FIND-006) end-to-end;
- verify catalog, IDs/groups, combination matrix, parser scope and public API.

### W5 — Stage 3 effects/providers/budget
- close remaining PARTIAL provider/security/normalization/lifecycle requirements;
- implement complete adversarial input corpus and safe fallback behavior;
- test deterministic layer budget, skip/collapse behavior and lifecycle cleanup;
- performance remains NOT MEASURED unless benchmark actually run.

### W6 — Stage 4 rendering
- trace all 390 requirements to renderer/adapters/CSS/output/tests;
- verify independent Palette/Background engines;
- prove RenderPlan and CSS output in actual browser DOM harness;
- prove isolation, idempotency, diagnostics and cleanup;
- keep real Obsidian host behavior separate and deferred.

### W7 — Stage 5 design/product contracts
- inspect the accepted Stage 5–7 UX/UI product spec and every accepted artifact/wireframe;
- map actual screens, states, user journeys, Action Records, Interaction/Data Contracts and Completeness Audit;
- list deltas between accepted wireframes and current actual renderer;
- implement confirmed in-scope UI defects, not unaccepted speculative redesigns.

### W8 — Stage 6 UI and actions
- map all 121 current canonical Action IDs and 13 feedback profiles;
- reconcile registry, real visible surfaces, command menu, controls, handlers and business outcomes;
- complete UI inventory + click/keyboard tests for every control;
- close no-op, unreachable, false success, stale state, lost focus, cancel/retry and accessibility defects;
- persist and read-back every durable operation.

### W9 — Stage 7 library/data/exchange
- reconcile current product taxonomy with legacy task requirements without mixing unrelated scopes;
- complete imports/exports/backup/restore/history/recovery/conflict and data integrity requirements;
- resolve current PR #39–#41 findings, test failures and branch integration;
- verify scope isolation for Palette and Background across every import/replace/delete path.

### W10 — full cross-stage regression and audit
- run requirement-to-test trace across all Stage 1–7;
- run unit/contract/integration/browser UI suite independently of GitHub CI;
- run CI/Package on same exact SHA and inspect job logs;
- inspect build artifacts, manifest, ZIP inventory, checksums and source/package equality;
- review all new fixes for regressions in upstream and fork;
- update final status per atom, not by broad stage guess.

## 10. Modern decision rules: flexible but not over-engineered

Выбирать современные и расширяемые решения, но не добавлять абстракции только ради абстракций.

- Предпочитать modular monolith, clear domain/application/adapter boundaries and stable typed contracts unless an accepted ADR requires otherwise.
- New capabilities should use explicit typed extension points, capability checks and version compatibility; avoid raw CSS/DOM/code execution or unrestricted dynamic plugin loading.
- UI actions must route through a single auditable registry/dispatcher where the accepted architecture requires it; do not create a second parallel action system.
- Prefer deterministic state transitions, immutable snapshots/RenderPlans, explicit async operation identities and cancellation/concurrency guards.
- Persist user-visible settings through current validated schema/version migration contracts.
- Treat import/export payloads as untrusted input.
- Keep generated files derived from source and reproducible. Never manually patch a generated \`dist\` bundle or ZIP.
- Add dependencies only after checking maintenance status, compatibility, security, bundle impact and whether the repository already provides the capability.
- Pin test/dev dependencies and lockfile updates. Audit npm advisories and GitHub Actions dependencies as part of supply-chain checks; preserve least-privilege workflow permissions and immutable action references.
- CI workflow logic should be maintainable and not depend on fragile hard-coded branch allowlists that silently skip necessary checks for newly created branches. If changing this, ensure generated artifact writes remain restricted to authorized same-repository branches and never to untrusted fork PRs.
- Prefer reusable fixtures/fixtures builders over repeated one-off test harness implementations.
- Make no product behavior changes outside the accepted contract merely because another option is fashionable.

## 11. Исполнение PR/merge and package integration

1. All product changes must originate from a fresh read of exact current source baseline.
2. Create new work branches from the correct intended base; never use diverged legacy \`delivery/android-installable\` as a baseline.
3. Separate unrelated fixes into reviewable PRs, but avoid dozens of tiny branches when changes share the same invariant or files.
4. Before merge/rebase/cherry-pick, inspect all commits and full file diff, upstream ancestry, generated output, tests, dependencies and PR review notes.
5. Resolve overlapping changes (#38 vs #4, #39–#41, #42–#44, #8/#9) with an explicit integration plan. Do not lose unique work or silently drop a fix.
6. After merging into a fork integration branch, re-run all tests affected by the combined result; exact SHA must be recorded.
7. Package validation must be against the same source SHA that is under review. Verify source build and generated files/ZIP, inventory, checksums, archive payload and manifest. State clearly whether CI wrote package artifacts or skipped that step.
8. Never say a PR is merged until GitHub says merged and base branch head contains the merge.
9. No production release/tag/community publication in this task.
10. If an official upstream branch requires a maintainer-only action, leave a ready PR with evidence and report exact blocker; do not claim upstream integration.

## 12. Автономное рекурсивное исполнение — не останавливаться после отчёта

Рабочий цикл обязателен:

**re-fetch → classify → audit → trace requirements → identify proven defect → choose bounded fix → implement → focused tests → full regression → independent review → fix findings → rerun → inspect actual logs/artifacts → publish report → GitHub read-back → update handoff → choose next READY task.**

После каждого результата:
- не ждать, что владелец пришлёт следующее сообщение/инструкцию;
- самостоятельно определить следующий логичный шаг по готовности и зависимостям;
- продолжать все независимые READY-задачи, даже если одна задача BLOCKED;
- если тест упал — выяснить root cause, исправить и повторить;
- если найден новый дефект — добавить finding с severity/evidence и продолжить;
- если работа большая — публиковать checkpoint на GitHub до прерывания, затем продолжать от него;
- не создавать рекурсию ради активности: остановка допустима только если все доступные READY-задачи закрыты, оставшиеся задачи реально blocked/deferred/out of scope либо дальнейшее действие потребует запрещённого owner-only decision.
  
**Не просить владельца о подтверждении обычных решений.** Owner-only product decision (смена утверждённой семантики/данных/визуального контракта) оформлять отдельной decision note с вариантами, рисками и рекомендуемым решением; всё остальное независимое продолжать.

## 13. Обязательная GitHub-отчётность

Вся подробная отчётность остаётся на GitHub. Не присылать владельцу в чат длинные текстовые отчёты.

Размещать новые подробные отчёты в:
\`saxaravgl-creator/Vloge/2ESDS/EXECUTION_REPORTS/\`

В MASTER HANDOFF:
\`saxaravgl-creator/Vloge/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md\`

Сохранять текущую coordination branch и append-only историю. Не затирать старые отчёты и не переписывать задним числом предыдущие snapshots.

Каждый отчёт должен содержать:
- Task ID и дата/время UTC;
- repositories, branch, exact base/head SHA;
- исходные requirement IDs и findings;
- конкретные проверенные code paths / symbols;
- exact commands and test IDs;
- stdout/stderr excerpts, counts, pass/fail/skipped;
- browser trace/screenshot/artifact URLs и SHA/digests;
- результаты positive/negative/cancel/failure/reload/read-back paths;
- PR number, state, head/base, reviews and current checks;
- package inventory, checksums and ZIP evidence, если менялся package;
- что сделано / что не сделано / что заблокировано / почему;
- один точный следующий шаг;
- ссылки на исходные требования и предыдущий handoff/report.

После каждого commit:
1. re-fetch exact file path and current blob;
2. re-fetch branch ref;
3. verify commit SHA and file contents on GitHub;
4. only then mark the report as published/saved.

**Формат ответа владельцу от исполнителя:** только ссылки на GitHub с короткими подписями. Не вставлять в чат текст отчёта, diff или длинные подробности. При каждом checkpoint и в финале возвращать ссылку на актуальный отчёт/commit/PR, а не пересказывать его текстом.

## 14. Definition of Done / критерии завершения

Полное завершение Stage 1–7 допускается заявить только после того, как:

1. Источники и все owner decisions/ADR классифицированы и conflicts разрешены либо открытые BLOCKED gates честно оставлены без полного acceptance.
2. Все применимые атомарные требования Stage 1–7 имеют точную строку в общей матрице и полный trace to implementation/tests/evidence.
3. Все известные findings закрыты с regression evidence или явно остаются BLOCKED/OWNER-HOST-DEFERRED.
4. Все 121 canonical Action ID (или актуальное число из источника), все 13 feedback profiles (или актуальное число) и все реальные видимые controls трассированы до результата.
5. Browser E2E coverage доказывает основные пользовательские journeys и каждую action path; durable operations подтверждены read-back/reload, ошибки/cancel/retry и race branches проверены.
6. Нет подтверждённых decorative/no-op controls, ложных success messages, потерянных diagnostics или необработанных ошибок в доступной проверяемой области.
7. Stage 1 architecture, Stage 2 semantics, Stage 3 effects, Stage 4 render, Stage 5 UX contracts, Stage 6 UI actions, Stage 7 persistence/exchange — каждый имеет отдельную честную оценку.
8. Независимые тесты и CI/Package прошли на **одном exact final SHA**; логи просмотрены и реальные steps подтверждены.
9. Package воспроизводим из source, inventory/checksums/ZIP проверены; никаких ручных generated-file edits.
10. Ветка/PR integration ledger объясняет, что merged, что остаётся upstream open, что duplicate/stale и что блокировано.
11. Accessibility automated scan и keyboard/browser checks выполнены; ограничения автоматизации записаны.
12. Отдельно сохранён список OWNER-HOST-DEFERRED проверок для будущей установки владельца. Он не маскируется как PASS и не препятствует завершению всех доступных сейчас задач.
13. Финальный MASTER HANDOFF прочитан обратно с GitHub и однозначно задаёт resume point.

Если первичная документация недоступна и без неё нельзя доказать conformance, нельзя давать полный Stage acceptance. Остальную независимую проверяемую работу всё равно довести до конца.

## 15. Первый порядок действий после получения задания

1. Сразу re-fetch active coordination branch, MASTER HANDOFF, исходное мастер-ТЗ 11 декабря, full Stage 1–7 task 10 декабря, autonomous continuation supplement, Gallery UX task, W1 index и все linked matrix/report shards.
2. Re-fetch все четыре repository roles и все current branch/PR/run states. Обновить snapshot из §3: ветки могли измениться.
3. Сначала triage urgent integration risks: PR #40 failing 50 MiB boundary test; PR #39 action_required; PR #41 green but unmerged; PR #38 vs fork #4 overlap; exact status and integration of #42–#44; open PR #8/#9. Не делать merge без diff/dependency audit.
4. Восстановить единый inventory всех открытых/закрытых PR и branch lineage, включая историю других ИИ. Сформировать one current READY queue.
5. Продолжить W1-B Stage 1–3 там, где есть точные источники и evidence; параллельно готовить browser UI test spike и полный Action-ID map.
6. Не блокировать Stage 4–7 работой с отсутствующими Stage 1/2 documents — продолжать независимую source/evidence work.
7. Реализовать и проверить первые полные end-to-end browser scenarios, затем расширять coverage на остальные action families.
8. После каждого блока публиковать GitHub report и обновлять append-only MASTER HANDOFF; продолжать без ожидания отдельного поручения.
9. После каждого нового дефекта — regression test, повторный тест, review и новая проверка точного SHA.
10. Завершить только после Definition of Done либо после исчерпания доступных действий с точным перечнем объективных blockers/deferred gates.

**Главное правило:** не перепутать «есть код», «есть тест», «тест прошёл», «кнопка работает», «данные сохранены», «PR слит» и «требование доказанно выполнено». Это шесть разных фактов. Проверять каждый отдельно.

