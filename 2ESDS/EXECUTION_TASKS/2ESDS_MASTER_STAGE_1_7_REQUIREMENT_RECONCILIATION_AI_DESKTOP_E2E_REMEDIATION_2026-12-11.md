# 2ESDS — Единое мастер-ТЗ Stage 1–7: построчная сверка требований, восстановление UX и AI-driven E2E QA

**Task ID:** 2ESDS-MASTER-STAGE-1-7-RECONCILIATION-AI-DESKTOP-E2E-2026-12-11  
**Дата:** 11 декабря 2026  
**Статус:** OWNER-AUTHORIZED — самостоятельное выполнение в рамках действующих полномочий  
**Тип:** master remediation / requirements conformance / test architecture / UI and persistence verification  
**Продукт:** Obsidian plugin 2ESDS  
**Канонический продуктовый репозиторий:** https://github.com/MyFajr/2esds  
**Каноническая продуктовая ветка:** delivery/android-installable  
**Репозиторий требований и исторических документов:** https://github.com/MyFajr/TZ/tree/main/2ESDS  
**Репозиторий текущего handoff/evidence:** https://github.com/saxaravgl-creator/Vloge/tree/coordination/2esds-stage1-7-30pct-2026-12-11  
**Предыдущая задача Stage 1–7:** https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-stage1-7-30pct-2026-12-11/2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_FULL_UI_INTERACTION_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-10.md  
**Предыдущая Gallery follow-up задача:** https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-stage1-7-30pct-2026-12-11/2ESDS/EXECUTION_TASKS/2ESDS_GALLERY_UX_INTERACTION_IMPORT_LOCALIZATION_REMEDIATION_2026-12-11.md  
**Индекс 236 исходных документов:** https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-stage1-7-30pct-2026-12-11/2ESDS/MASTER_HANDOFF/2ESDS_SOURCE_DOCUMENT_INVENTORY_2026-12-10.md

---

# ЧАСТЬ I. ЦЕЛЬ, ПОЛНОМОЧИЯ И ИСТОЧНИКИ

## 0. Главная цель

Нужно не написать ещё один отчёт о предполагаемой готовности 2ESDS, а привести сам продукт в соответствие с первичными требованиями Stage 1–7 и доказать работоспособность каждого применимого пользовательского сценария.

Владелец прямо разрешил исполнителю самостоятельно принимать технические решения в рамках принятых продуктовых правил. Исполнитель действует одновременно как:
- senior software engineer;
- product/UX engineer;
- QA architect;
- integration/E2E test engineer;
- independent requirements auditor;
- AI-driven test operator.

**Целевой пользовательский результат:** человек открывает библиотеку, находит Palette или Background, видит красивый и достоверный предпросмотр, применяет или редактирует объект, выбирает его checkbox, добавляет в избранное, импортирует ZIP, а затем после перезапуска обнаруживает сохранённые данные на ожидаемом месте. Все видимые кнопки либо выполняют обещанное действие, либо честно скрыты/отключены с причиной.

Главная цепочка доказательства:

**требование → реальный UI control → доверенное пользовательское действие → typed Action ID → dispatcher → use case → repository/adapter → сохранённые данные → authoritative reload → правильное состояние UI → подтверждённая обратная связь.**

Наличие UI-компонента, Action ID, handler, unit-теста, мок-результата или зелёного CI по отдельности не доказывает эту цепочку.

## 1. Объём и ожидаемая глубина изменений

Это не косметический patch и не безусловное переписывание всего проекта с нуля. Это **серьёзная ревизия примерно до 30% пользовательского UI/interaction surface и связанных интеграционных путей** — ориентировочная оценка масштаба, а не обязательный процент строк или файлов.

Можно существенно переработать:
- библиотеку Palette/Background и её навигацию;
- карточки, категории и отображение объектов без категории;
- сортировку, фильтры, Grid/List, плотность и поиск;
- большой предпросмотр и связь preview с реальными semantic roles;
- checkbox и selection;
- внутреннюю навигацию 2ESDS;
- import/export/backup user flows;
- локализацию;
- открытие plugin view через Obsidian Workspace;
- автоматизацию проверок и доказательную инфраструктуру.

Но нельзя автоматически заменять стабильные core-domain, semantic, effects, rendering или persistence modules только потому, что интерфейс требует обновления. Сначала найти и доказать дефект. Архитектуру менять только там, где это устраняет подтверждённую проблему и сохраняет контракты.

**Stage 1–7 все входят в scope аудита.** Исправлять разрешено все подтверждённые дефекты, нужные для соответствия продукту, с обязательным сохранением owner-approved инвариантов. Нельзя ограничиваться read-only аудитом Stage 1–6, если найденная проблема прямо блокирует требуемое поведение и находится в разрешённой области проекта.

**Stage 8, production release, tag и публикация в Community Plugins этим заданием не разрешаются.**

## 2. Полномочия и самостоятельность

Разрешено без дополнительных вопросов:
1. Перечитать первичные спецификации, ADR, решения владельца, Stage 1–7 документы, аудит и историю изменений.
2. Выполнить полную инвентаризацию source requirements и сверку с текущим кодом.
3. Самостоятельно выбрать тестовые библиотеки и способы автоматизации, сначала сделав небольшой технический spike и зафиксировав решение.
4. Создавать новые изолированные test vaults, fixture files, test profiles и копии сборки плагина.
5. Перерабатывать UI и исправлять подтверждённые дефекты.
6. Добавлять или обновлять тесты, scripts, CI jobs и evidence artifacts.
7. Создавать focused implementation branches и PR в официальный продуктовый репозиторий.
8. Самостоятельно принимать обычные решения о расположении элементов, структуре модулей, обработке состояний и тестовых сценариях в рамках принятых правил.
9. Продолжать готовые независимые задачи, пока существуют полезные разрешённые READY-задачи; не останавливаться после одного отчёта или первой зелёной сборки.

Owner decision требуется только там, где действие меняет ранее утверждённую семантику, нормативные ограничения, публичный формат данных или owner-only acceptance. Не блокировать независимые задачи ожиданием такого решения.

## 3. Source-of-truth и иерархия требований

В проекте зафиксирован индекс **236 файлов** исходной документации 2ESDS на snapshot 2026-12-10. Индекс хранит Git blob SHA и размеры файлов. Это индекс, а не замена первичных текстов.

Обязательные источники:
1. Live product source: upstream GitHub и фактическая ветка delivery/android-installable.
2. AGENTS.md и действующие ADR, особенно ADR-001 и ADR-002.
3. Первоначальные постановки Stage 1, Stage 2, Stage 3 и Stage 4, включая нормативные спецификации, ограничения и решения владельца.
4. Каноническая UX/UI спецификация Stage 5–7: 2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md.
5. Stage 5 documents: 01_PRODUCT_INVENTORY, 02_INFORMATION_ARCHITECTURE, 03_USER_FLOWS, 04_VISUAL_SYSTEM, 05_WIREFRAMES, 06_COMPONENTS_COMMANDS, 06_ACTION_RECORDS, 07_INTERACTION_DATA_CONTRACTS, 08_COMPLETENESS_AUDIT.
6. Stage 6 specification: 00_SCOPE_AND_GOVERNANCE, 01_ARCHITECTURE_AND_BOUNDARIES, 02_SHARED_CONTRACTS_AND_CAPABILITIES, 06_1_UI_FOUNDATION, 06_2_NAVIGATION, 06_3_CATALOGS, 06_4_ACTIONS_PREVIEW_FEEDBACK, 06_5_EDITORS, 06_6_SELECTION_BULK, 06_7_INTEGRATION_QA_ACCEPTANCE, 09_AI_EXECUTION_PROTOCOL, 10_RESEARCH_AND_DECISIONS.
7. Все Stage 6 waves, owner QA, external audits и актуальные follow-up decisions, если они содержат нормативные требования или принятые owner decisions.
8. Stage 7 original task и цепочка Stage 7 continuation tasks 01–24, особенно 24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md.
9. Текущий handoff, source-document inventory, findings registers, evidence index и самое новое Stage 1–7 execution task.
10. Исторические execution reports и CI results — только как evidence на указанном в них SHA, не как доказательство актуального HEAD.

При конфликте:
- не переписывать первичное требование на основании позднего отчёта;
- найти явное owner decision или superseding addendum;
- сверить актуальный source/ADR и действующую ветку;
- записать conflict и chosen authority в отдельный register;
- не делать вывод «всё принято», если было только PROPOSED или ACCEPT WITH CONDITIONS.

**Не считать все 236 документов 236 одинаково обязательными спецификациями.** Сначала классифицировать: primary requirement, owner decision, architecture/ADR, execution task, test contract, report/evidence, historical note, superseded proposal. В итоговую матрицу включать все действующие normative requirements и все применимые owner decisions. Исторические отчёты использовать как подсказки для поиска дефектов и регрессий, а не как новые product requirements сами по себе.

## 4. Атомарная сверка: предложение за предложением

Это один из главных критериев задачи.

Для каждого нормативного источника:
1. Прочитать документ целиком или весь нормативный раздел, а не отдельные совпавшие ключевые слова.
2. Разбить требования на атомарные единицы: отдельное предложение с обязательством, каждый bullet, каждая строка таблицы, каждый пункт acceptance criteria, каждая схема/инвариант, каждый запрет и каждое owner decision.
3. Не объединять несколько обязательств в один общий статус, если они могут быть выполнены отдельно.
4. Не терять отрицательные требования: «не менять», «не добавлять», «не смешивать», «не применять», «не показывать» — это такие же проверяемые требования.
5. Для каждого атома сохранить исходный документ, раздел/heading, номер строки или устойчивый anchor, исходную формулировку или точный короткий extract, ID, область продукта и evidence.
6. Один атом может ссылаться на несколько тестов; один тест может доказывать несколько атомов только при явной карте покрытия.
7. Если строка является историческим сообщением, proposal или отчётным claim, не превращать её в нормативное требование без оснований; классифицировать отдельно.
8. Если требование неоднозначно, сохранить исходный текст, записать ambiguity и не придумывать владельцу новое решение.
9. Любая непроверенная строка остаётся NOT VERIFIED. Отсутствие известного бага не означает PASS.
10. После исправления повторно проверить все связанные requirement IDs и все upstream/downstream связи.

Не делать вывод «236/236 PASS» только по факту наличия файла в inventory. Файлы должны быть открыты, классифицированы и разобраны до требований. Число атомов определить из реальных документов и сообщить в отчёте; не выдумывать заранее.

---

# ЧАСТЬ II. ПОЛНЫЙ ОБЪЁМ STAGE 1–7

## 5. Stage 1 — Foundation / архитектура и инженерная база

Перепроверить по исходному Stage 1 постановлению, ADR-001, AGENTS.md и текущему source:

- modular monolith, единый plugin package и предсказуемая сборка;
- границы core / features / app / platform и направление зависимостей;
- чистое доменное ядро без Obsidian API, DOM, Node и непосредственного storage implementation;
- composition root и явная регистрация адаптеров;
- thin entry point;
- отсутствие циклических зависимостей и обратных зависимостей;
- единая архитектурная точка входа для UI, actions и storage;
- lifecycle ownership: subscriptions, event listeners, views, observers, timers, async jobs;
- cleanup после view close, plugin unload/reload и повторного открытия;
- типобезопасность, lint, formatting, build reproducibility, package scripts;
- архитектурные запреты и автоматические проверки;
- изоляция тестов от реального пользовательского vault.

Проверки:
- static import-boundary tests;
- dependency graph / cycle checks;
- проверка чистоты core;
- composition-root integration;
- lifecycle open/close/reopen/reload/unload;
- build и package checks;
- тесты на отсутствие утечек listeners/subscriptions/jobs.

**PASS** только если инварианты проверены на текущем точном SHA; исторический Stage 1 audit 2026-12-06 — baseline, не текущая сертификация.

## 6. Stage 2 — Semantic Classes

Проверить и сохранить:
- ровно 30 утверждённых Semantic IDs;
- ровно 5 утверждённых групп и их фиксированный состав/порядок;
- неизменность definitions, IDs и group membership;
- registry/catalog/validators и публичные типизированные контракты;
- матрицу совместимости 435 пар с исходным распределением 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED, если первичный документ не содержит более позднего принятого решения;
- UNDECIDED нельзя автоматически переводить в ALLOWED;
- диагностику неверных, неизвестных и неподдерживаемых сочетаний;
- совместимость semantic classes с effects/rendering/UI;
- тесты полного каталога и матрицы;
- отсутствие дрейфа IDs в импорте, экспорте, preview и editor.

Любое изменение 30 Semantic IDs, их определения или пяти групп запрещено без отдельного owner decision.

## 7. Stage 3 — Effects / ADR-002

Проверить:
- точную границу Semantic Classes ↔ Effects ↔ Rendering;
- EffectRegistry и provider contracts;
- допустимые параметры и валидаторы;
- maxLayers / resource budgets;
- детерминированный порядок, composition и lifecycle cleanup;
- unknown provider/effect безопасно отклоняется или получает согласованный fallback;
- недоверенные CSS, script, URL, javascript: и иные unsafe descriptors запрещены;
- эффекты не мутируют пользовательские заметки и не создают собственный альтернативный styling path;
- Stage 4 потребляет согласованный effect/render plan;
- текущий статус ADR-002 и его owner approval.

Пока ADR-002 не принят владельцем:
- не создавать production parser;
- не добавлять новую note syntax;
- не реализовывать непредусмотренные CM6 semantic decorations;
- не внедрять ::: syntax;
- не выдавать PROPOSED решение за принятое.

Проверить, что preview и callouts используют утверждённые механизмы Obsidian/Stage 4, а не тайно обходят parser gate.

## 8. Stage 4 — Rendering Engine

Проверить все требования Stage 4 implementation specification и rendering audit:
- отдельные validators для Palette и Background;
- независимые Palette Engine и Background Engine;
- отдельные payloads и Render Plans;
- G-11-C / immutable deterministic Render Plan;
- Effect Runtime и StylingController;
- Reading View и Live Preview adapters;
- surface-specific capability checks;
- корректное поведение при неподдерживаемых слоях и diagnostics;
- CSS scoping только внутри plugin/approved ESDS scope;
- отсутствие глобальных theme overrides;
- независимое применение Palette и Background;
- правильное снятие одного оформления без повреждения второго;
- cleanup при повторном применении, смене заметки, reload и unload;
- запрет backgrounds на таблицах: ячейках, строках и колонках;
- фиксированное поведение UI и отсутствие Light/Dark variants;
- безопасность CSS и устойчивость к невалидным объектам.

Проверить renderer на реальных fixtures и через Obsidian Desktop integration test. Нельзя считать unit tests render-plan достаточными для проверки реального DOM/CSS в Obsidian.

## 9. Stage 5 — UX/UI и продуктовые контракты

Сверить полностью все подэтапы 5.1–5.8 и owner-approved product specification:

**5.1 Product Inventory**
- зафиксировать, что уже есть/частично/нет/заблокировано;
- сопоставить продуктовые сущности, функции, состояния и действия с кодом.

**5.2 Information Architecture**
- Palette и Background как самостоятельные типы;
- Category как отдельная сущность/папка внутри typed scope;
- Favorites/Recents/Trash/History;
- телефонная и Desktop навигация;
- карта экранов и переходов.

**5.3 User Flows**
- открыть библиотеку;
- искать и фильтровать;
- открыть category;
- открыть большой preview;
- применить/снять применение;
- выбрать один/несколько объектов;
- создать/редактировать/дублировать/удалить;
- импортировать/экспортировать;
- отменять/восстанавливать;
- возвращаться по навигации без потери состояния.

**5.4 Visual System**
- fixed AMOLED UI, визуальная иерархия и контраст;
- утверждённые поверхности, контуры, радиусы, расстояния, типографика;
- единая система иконок;
- использование фирменного неонового контура как акцента, не на каждой кнопке;
- доступность и touch target rules;
- согласованный вид на narrow/medium/wide panes.

**5.5 Wireframes**
- сопоставить экраны и control placement с принятыми wireframes;
- различать owner-accepted макеты, предложения и устаревшие черновики;
- не скрывать расхождения только из-за того, что экран функционален.

**5.6 Components & Commands / 5.6A Action Records**
- единый Action Registry;
- stable IDs, labels, accessible names, icons, placement, capability, risk, feedback profiles;
- реальные действия соответствуют action records;
- команды видимы только при наличии соответствующего capability/handler;
- ни одного декоративного/no-op control.

**5.7 Interaction & Data Contracts**
- явные state contracts и typed payloads;
- обратная навигация и focus return;
- независимость сущностей;
- предсказуемые apply/unapply;
- сортировка, фильтры, поиск, pagination, selection;
- dirty drafts, editor validation, confirm/cancel;
- импорт/экспорт и error outcomes;
- отсутствие ложных сообщений об успехе.

**5.8 Completeness Audit**
- все исходные критерии и ограничения учтены;
- все открытые owner conditions и ambiguity отмечены;
- readiness спецификации не подменяет runtime acceptance.

## 10. Stage 6 — UI implementation и все пользовательские действия

Сверить все подэтапы 6.1–6.7 с Stage 5 contracts и кодом:

- UI foundation и общая оболочка;
- root/workspace navigation и view lifecycle;
- Palette/Background catalogs и category screens;
- search, sort, filter, pagination, lazy rendering, caching;
- typed dispatcher и все 121 canonical Action ID;
- все 13 feedback profiles;
- apply/unapply, preview и rendering adapter;
- Palette и Background editors;
- selection и bulk operations;
- modal/dialog flows, destructive confirmation, cancel, undo/retry;
- accessibility/focus/keyboard;
- localization;
- integration, lifecycle, regression, error and performance checks.

Старый Stage 1–7 audit Task 27 фиксировал Stage 6 как PARTIAL, включая:
- 121 canonical Action ID / 13 profiles;
- 22 Stage 7 actions без handlers на старом checkpoint;
- 5 Stage 6 placeholders;
- Activity Log wiring mismatch;
- Undo/Redo/version restore gaps;
- virtualization NOT VERIFIED.

Это исторические leads для проверки, а не утверждение, что те же дефекты всё ещё существуют на новом HEAD. Исполнитель обязан открыть current source и доказать actual current status.

Каждое из 121 действий перепроверить:
- ID не изменён и не дублирован;
- entrypoint на экране/в command palette;
- correct typed input;
- capability state;
- handler and use case;
- repository/persistence effect;
- authoritative readback;
- feedback;
- destructive, cancel, retry, undo, conflict behavior;
- тест и evidence.

Deprecated aliases канонизировать до dispatch и не считать отдельным вторым действием.

## 11. Stage 7 — Persistence, data integrity, import/export, recovery

Сверить полностью requirements 7.1–7.7 и все действующие amendments:
- repository ports и durable storage adapter;
- полная библиотечная модель Palette/Background/Category;
- сохранение всех полей, payloads, dates, favorites, tags, applied state/references и preferences по принятому контракту;
- schema/version migrations;
- CRUD и category lifecycle;
- content hashes, checksums и package manifest;
- ZIP parser/writer, структура и schema validation;
- safe paths, no Zip Slip, limits и bounded resource processing;
- import preflight, typed entries, category mapping, conflict handling, partial results;
- запись/import transaction и recovery/rollback;
- export одного объекта, selection, category, library и mixed package;
- backup generation, integrity verify и restore;
- Trash, object versions, Activity Log, Operation Journal;
- external-change detection;
- authoritative readback и generation conflict;
- interrupted operation recovery;
- failure modes: failed read, failed write, corrupted storage, unsupported schema, duplicate ID, missing category, cancel and retry.

Все Palette и Background operations должны оставаться разделёнными по schema, category ownerKind и query scope. Mixed archive может содержать оба типа, но внутри остаются раздельные records.

**Критический критерий:** UI сообщает об успешном импорте только после подтверждённого commit, durable save/readback и обновления typed catalog query. Успешный parse ZIP сам по себе не значит, что объект импортирован и доступен пользователю.

---

# ЧАСТЬ III. ПРОДУКТОВЫЕ ПРОБЛЕМЫ И UX REMEDIATION

## 12. Gallery library — категории и элементы

Сделать библиотеку похожей по логике на современную галерею дизайнов:

- отдельная вкладка Palette и отдельная Background library;
- визуальные category tiles / folders / albums;
- реальные названия категорий, обложки/образцы и счётчики;
- список отдельных объектов без категории;
- внутри category — все соответствующие элементы typed scope;
- empty categories видны и могут быть выбраны как destination;
- Palette category не может содержать Background; Background category не может содержать Palette;
- возвращение восстанавливает route/search/filter/sort/layout/density/scroll context;
- категория не становится «пустой» из-за отсутствия видимых элементов, если есть ошибка загрузки;
- не подменять названия категорий техническими IDs.

Для каждой Palette card:
- preview реальных semantic roles;
- название и category;
- favorite/applied state;
- checkbox selection;
- menu/context actions.

Для Background card:
- preview фактической композиции supported layers;
- название/category/favorite/applied state;
- checkbox selection;
- никакой подмены Palette.

## 13. Grid/List, density, sorting, filters and search

Чётко разделить:
- View: Grid / List;
- Density: Large / Medium / Compact (и List как view, если так определено preference contract);
- Item sorting;
- Category sorting.

Grid/List должен реально менять структуру и компоновку, не только подсветку переключателя. Density должна реально менять размер карточки/число колонок в пределах адаптивной ширины.

Сверить все поддерживаемые варианты сортировки Stage 5:
- default/category order;
- Name A–Z / Z–A;
- Updated newest / oldest;
- Created newest / oldest;
- Last used newest / oldest.

Не добавлять сортировку по несуществующим данным. Не подставлять текущую дату, если дата отсутствует. Обеспечить deterministic tie-breaks (normalized name + stable ID, в соответствии с canonical spec).

Category sorting (manual/name/count/date if field exists) независимо от item sorting.

Filter/search:
- query scope current category / entire current library;
- separate typed scopes Palette/Background;
- exact ranking per Stage 5 spec;
- conjunctive filters unless canonical spec says otherwise;
- visible active chips;
- Reset filters не очищает query;
- stale request responses не заменяют более новые результаты;
- preserve query/filter/sort/selection on preview/back route;
- explicit empty/loading/error/filtered-empty states.

Large library:
- current policy and initial pageSize/cursor contract must be checked against Stage 6 spec;
- no unbounded DOM;
- no full scan at every render;
- selection not tied to mounted DOM;
- no duplicates/skips between pages;
- virtualisation only with evidence, focus and a11y testing.

## 14. Большой полноценный Preview Palette / Background

Нажатие на тело карточки открывает большой полноценный preview. Checkbox управляет selection и не открывает preview.

Palette preview:
- name/category/type;
- H1/H2/H3 and supported heading styles;
- body/secondary/accent/term/translation/pronunciation/example styles;
- inline code and code block;
- approved standard Obsidian Callouts;
- semantic role colors for all applicable examples;
- table remains without cell/row/column backgrounds;
- neutral educational content, not a user note.

Callouts:
- display all supported/approved callout families and corresponding actual semantic-role mapping;
- verify actual color accents, not just label presence;
- callout types not supported by the current contract should not be invented;
- no 32 decorative Callouts and no ::: syntax.

Background preview:
- real supported composite layers, baseColor, gradients and effects;
- preserve source order, opacity and blend modes as permitted by the renderer;
- report unsupported layer diagnostics instead of inventing a visual;
- preview stays read-only and does not apply or mutate a note.

Preview controls:
- Previous;
- Next;
- Apply;
- Favorite / Remove from favorites;
- Trash / Delete with existing safe confirmation and Trash contract;
- Close / Back;
- Edit / More in a non-competing group;
- current position indicator.

Previous/Next follow the active filtered/sorted sequence and disable at boundaries; no wrap by default.

Apply acts on the current object only and does not close preview. Palette apply preserves Background; Background apply preserves Palette. Preview close restores catalog context.

## 15. Checkbox / Selection

Checkbox remains visible on every Palette and Background card at all times. Normal card-body click opens preview; checkbox toggles selection only.

Check:
- single and multi-select;
- touch/keyboard activation;
- selection across view/density/sort/page/re-render;
- selection snapshot semantics;
- selected count and clear/exit;
- typed scope safeguards;
- bulk move/favorite/trash/export and per-item partial results;
- no bulk apply of multiple Palettes or multiple Backgrounds unless explicitly supported;
- focus and screen-reader state.

## 16. Internal 2ESDS navigation and Obsidian launch

Rework the internal 2ESDS bottom navigation (Palette, Background, Favorites, Recents, Menu) for clarity, hierarchy and adaptive width. Preserve all destinations and actions.

Opening 2ESDS from Obsidian command palette/ribbon must open or reveal the main 2ESDS workspace in the central/root workspace, not default to the right sidebar. The previous source review found activateMainView() choosing getRightLeaf(false) before getLeaf(true); confirm on latest source and fix the root behavior.

Test:
- first activation;
- activation while already open;
- repeated activation without duplicates;
- activation when current view is in another pane;
- command palette and ribbon entrypoint;
- focus/current leaf;
- close/reopen;
- no orphan view/listener.

Obsidian's documented Workspace APIs distinguish root and side leaves. Use API-supported root leaf/workspace behavior and preserve view lifecycle.

## 17. Russian localization

Audit all visible strings in:
- all screens and routes;
- command palette and ribbon labels;
- details/preview/editor;
- context menus;
- buttons, labels, tooltips, aria names;
- empty/loading/error states;
- ZIP and nested ZIP import wizard;
- conflicts, progress, cancel and report;
- backup/restore;
- Trash, Activity Log, operation reports, diagnostics;
- success/failure/partial outcomes.

Do not leave English labels such as Palette Library, Edit, Version history, Inspect nested ZIP archives, Open, Back, Use this archive or Cancel when the user-facing interface is expected to be Russian.

Use one typed RU locale dictionary; re-use existing strings where semantically identical; no scattered duplicate dictionaries; keep technical identifiers in English only when they are not user-facing.

---

# ЧАСТЬ IV. AI-DRIVEN TEST ARCHITECTURE

## 18. Обязательная тестовая пирамида

Тестирование должно быть многослойным. Ни один уровень по отдельности не заменяет остальные.

### L0 — Static / architecture / schema checks
- TypeScript typecheck.
- ESLint / Prettier.
- dependency boundaries and cycle checks.
- import safety and prohibited APIs.
- schema validators and ID invariants.
- no TODO/placeholder/no-op in user-visible controls unless intentionally disabled with reason.
- localization literal scan.
- package manifest/version checks.

### L1 — Unit tests
- pure domain rules;
- Palette/Background validators and render plans;
- semantic IDs and compatibility matrix;
- effects budgets and ordering;
- sorting and deterministic tie-breaks;
- query ranking;
- filters;
- selection model;
- editors and validation;
- action resolver and feedback profiles;
- idempotency, confirmation and operation outcomes;
- zip/package parsing and checksums;
- persistence envelope and migration logic.

### L2 — Contract and adapter tests
- same repository contract suite against memory and durable adapters;
- schema/read/write round-trip;
- generation conflicts;
- failure injection;
- idempotency;
- category ownership;
- transaction/rollback;
- interrupted operation recovery;
- backup and restore.

### L3 — UI/DOM behavior tests
- render route;
- find controls by role and accessible name;
- click / type / keyboard;
- confirm expected state transition;
- assert repository/action calls and final rendered state;
- verify feedback;
- assert no duplicate mutation;
- rerender and reopen route;
- verify selection/focus persistence;
- verify empty/loading/error/disabled states.

Use existing framework-free MainViewRenderer and its lifecycle harness. Do not replace UI runtime just to make tests easier.

### L4 — Real Obsidian Desktop integration / E2E (mandatory)

**Primary recommendation: evaluate and adopt obsidian-integration-testing as the first-choice host-level harness.**

Official current guide:
https://mnaoumov.dev/obsidian-integration-testing/guides/getting-started/

The harness runs test assertions inside a real Obsidian Desktop renderer, with real App, Vault and Workspace rather than mocks. Its setup can create an isolated temporary user-data-dir and temporary vault. It currently documents Node.js 22+ and an installed Obsidian Desktop shell. Pin a compatible package version only after a short proof-of-concept against the project's Node/Vitest/build configuration.

Additional docs:
- User input: https://mnaoumov.dev/obsidian-integration-testing/guides/user-input/
- Agent driving: https://mnaoumov.dev/obsidian-integration-testing/guides/agents/
- Vault fixtures: https://mnaoumov.dev/obsidian-integration-testing/guides/vaults/
- Failure artifacts: https://mnaoumov.dev/obsidian-integration-testing/guides/failure-artifacts/
- Version matrix: https://mnaoumov.dev/obsidian-integration-testing/guides/version-matrix/
- Obsidian Dev Toolkit E2E overview: https://mnaoumov.dev/obsidian-dev-toolkit/guides/e2e-testing/

Real Desktop E2E requirements:
1. Launch the built plugin in an isolated Obsidian Desktop instance and a throwaway vault.
2. Ensure the user's own Obsidian instance, vault list, settings and live vault are not touched.
3. Enable the plugin through the real plugin lifecycle.
4. Open the real 2ESDS view through the actual Obsidian command/ribbon route.
5. Inspect visible controls in the actual Obsidian renderer.
6. Perform real keyboard/mouse input via trusted input helpers supported by the harness.
7. Verify Workspace leaf placement, view lifecycle, commands, Vault state and plugin data.
8. Test import/export using files inside the temporary vault.
9. Reopen/reload plugin and verify data still exists.
10. Save screenshots and failure artifacts for every failed real-host test.

The harness supports agent-driven inspection: an AI agent can attach to an already-running isolated Obsidian, query Workspace/Vault/UI state, click with trusted input, type and capture screenshots. Use this ability to debug and explore the UI, then convert successful exploratory sequences into repeatable committed tests.

**Critical false-confidence warning:** untrusted DOM dispatchEvent(new MouseEvent/KeyboardEvent) may not be equivalent to real user input. Obsidian/CodeMirror can ignore events where isTrusted is false. Do not use dispatchEvent or direct handler invocation as the only evidence for a button or keyboard workflow. Use actual trusted input helpers for at least one test of each relevant UI interaction class.

If Obsidian Desktop is unavailable in the current runner:
- keep all other work moving;
- attempt a documented supported local/CI runner setup;
- if the CI provider cannot provide a desktop session, create or configure a dedicated isolated self-hosted runner only if repository and security permissions allow it;
- otherwise report the exact blocker and mark real-host tests NOT RUN;
- never silently replace real Obsidian E2E with mocks and claim PASS.

### L5 — Visual / responsive / accessibility checks

Use the real Obsidian screenshots when possible, and the DOM harness for component-level visual tests.

Check:
- gallery grid/list;
- category tiles and uncategorized objects;
- large Palette preview;
- large Background preview;
- Callouts and color accents;
- selection/checkbox states;
- internal bottom navigation;
- sort/filter menus;
- import wizard;
- Desktop central/root workspace;
- narrow, medium and wide viewport widths simulated within Desktop.

Automate screenshot baselines only for deterministic screens; freeze time, seed deterministic fixtures, hide caret/volatile data and compare with controlled tolerance. Do not blindly update golden images to make failing tests green.

Accessibility:
- role/name/state;
- keyboard and focus;
- modal focus trap/return;
- screen-reader labels;
- color is not the only state indicator;
- contrast;
- visible focus;
- touch-target geometry in responsive simulations;
- reduced motion;
- text scaling/zoom.

### L6 — Playwright, when it adds value

Playwright may be used for:
- independent DOM component harnesses;
- isolated preview-rendering page;
- visual regression on browser-rendered components;
- test reports, screenshots, trace collection and debugging;
- any purpose for which the application is genuinely a browser page.

Do not claim that Playwright page automation alone is a real Obsidian integration test. Obsidian is an Electron desktop application with application-specific plugin lifecycle, Workspace and Vault APIs. Use obsidian-integration-testing or a verified Obsidian-specific WebdriverIO service to exercise the actual host.

Playwright Trace Viewer reference:
https://playwright.dev/docs/trace-viewer

### L7 — Optional Obsidian WebdriverIO service

Evaluate wdio-obsidian-service if a true outside-in desktop UI driver is needed or if the integration harness cannot cover a specific interaction. Official WebdriverIO service documentation:
https://webdriver.io/docs/wdio-obsidian-service

It is a third-party service. Its documentation describes multiple Obsidian versions, sandboxing, vault switching and CI support. Do not add two overlapping UI automation frameworks without a demonstrated gap. Prefer the smaller toolset that proves the required interactions.

## 19. AI agent execution protocol — the AI must actually operate the app

An AI coding agent must not merely inspect source code and generate hypothetical test reports.

Required loop:
1. Read the task/requirements and select one scenario.
2. Build the actual current plugin output.
3. Launch or attach to an isolated Obsidian Desktop test instance.
4. Open the temporary fixture vault and enable the built plugin.
5. Inspect the UI via accessible roles/names and current DOM.
6. Click controls using trusted input, type and use keyboard.
7. Wait for the expected state transition.
8. Verify resulting data through the public UI and authoritative Vault/plugin-data/repository path.
9. Capture a screenshot and structured state/logs.
10. If the scenario fails, identify root cause in source, fix it and run the test again.
11. Convert the successful exploratory path into a repeatable committed test.
12. Run the entire regression suite after a meaningful change.

AI-specific rules:
- never claim a control works because its element exists;
- never claim persistence because a toast appeared;
- never claim successful import because archive parsing passed;
- never claim UI correctness from mocked Workspace/Vault only;
- never use a direct internal state mutation to simulate the user action under test;
- internal state inspection after a trusted click is allowed as verification, but the action itself must be user-like;
- a test must fail when expected behavior is removed or broken;
- tests that pass regardless of the user-visible result must be redesigned;
- the agent must read screenshots and DOM state, and must inspect failure artifacts instead of retrying blindly;
- no fabricated screenshots, logs, test counts or CI results;
- agent exploratory actions must be logged with test id, exact build SHA, Obsidian version, vault fixture and final assertion;
- once an exploratory action is proven useful, commit it as an automated regression test.

## 20. Required real-host scenarios in isolated Desktop Obsidian

At minimum:
- plugin load/unload/reload;
- plugin view open from command palette;
- plugin view open from ribbon;
- 2ESDS opens in central/root workspace as specified;
- repeated activation reuses appropriate leaf without duplicates;
- navigation among all five plugin destinations;
- command and view registration;
- Palette library with categories and uncategorized items;
- Background library with categories and uncategorized items;
- open category, return and preserve state;
- checkbox select/unselect while card-body opens preview;
- grid/list changes actual layout;
- density changes real card size;
- every supported sort option changes observed ordering;
- filters combine and reset correctly;
- search results and ranking;
- large preview and Previous/Next boundary;
- Apply Palette and Apply Background independently;
- callouts and semantic colors appear in preview;
- editor save, validation, save-copy and discard;
- favorite and Trash with confirmation;
- import single Palette ZIP;
- import single Background ZIP;
- import mixed bundle ZIP;
- import 15-Palette test pack and confirm all 15 appear;
- imported Background appears in Background catalog after commit and reload;
- export and re-import round trip;
- backup, verify and restore;
- cancellation, conflict, failed write, recovery and no false-success;
- plugin close/reopen and reload;
- no duplicate listeners or stale UI after navigation cycles.

For any action that legitimately cannot be exercised in the UI due to a current capability or owner-approved stage gate, prove it is hidden/disabled and that the disabled reason is accurate.

---

# ЧАСТЬ V. СКВОЗНЫЕ СЦЕНАРИИ, ДАННЫЕ И ДОКАЗАТЕЛЬСТВА

## 21. Golden user journeys

Create repeatable E2E journeys that cover complete user-visible workflows rather than isolated buttons.

### Journey A — Find, preview, apply and favorite a Palette
Open 2ESDS → Palette library → search/filter/sort → open a card → inspect large preview → Next/Previous → apply → verify independent Background state → favorite → back → verify catalog and favorites → reload plugin → verify persistence.

### Journey B — Import 15 Palette and Background pack
Open Menu/import → select the generated fixture ZIP → inspect manifest and contents → import intended entries → verify 15 Palette + categories + Background → open both typed libraries → sort and filter → select checkbox → apply/favorite → reload → verify no item loss or type mixing.

### Journey C — Grid/List and categories
Open Palette library → inspect folders and uncategorized items → open a category → change Grid/List → change density → sort by each available criterion → search → preserve state in preview/back → bulk-select and clear → repeat with Background.

### Journey D — Preview fidelity
Open several different Palettes → inspect all supported callout families and role colors → check term, translation, pronunciation, examples, inline code, code block, headings and tables → verify no table cell/row/column fills → verify no mutation to user note or applied state.
Repeat for multiple Backgrounds with supported composite layers and explicit diagnostics for unsupported layers.

### Journey E — Edit, cancel and restore
Open an object → edit a value → validate → preview without losing draft → save or save-copy → reload and verify → test conflict/invalid payload → cancel dirty exit → verify no unwanted mutation → use version/restore only where implemented and confirmed.

### Journey F — Export/backup/recovery
Export one item, selection, category and full typed library → validate ZIP and manifest → re-import into a fresh vault → create backup → verify backup → restore into a disposable library → simulate interrupted operation/failing adapter → verify recovery/rollback and truthful report.

### Journey G — Obsidian Workspace and lifecycle
Activate from command palette and ribbon → confirm central/root location → activate again → confirm no duplicate view → switch notes/workspaces → close and reopen → reload plugin → unload plugin → inspect cleanup and preserved state.

### Journey H — Keyboard/accessibility/localization
Traverse all routes by keyboard → activate buttons and checkboxes → use Escape/Back → verify focus return → inspect accessible names → test every dialog/import screen in Russian → verify visible focus and no keyboard traps.

## 22. Failure injection and resilience tests

Use controlled fault injection in adapters and temporary vaults for:
- storage unavailable;
- read failure;
- write failure;
- stale generation/concurrent update;
- JSON corruption;
- checksum/hash mismatch;
- ZIP structural corruption;
- duplicate stable IDs;
- missing/invalid category refs;
- unsupported schema version;
- cancellation before commit;
- cancellation after a safe boundary;
- partial import failure;
- restore verification failure;
- plugin reload during incomplete operation.

Expected: typed failure, truthful UI, no false-success, safe rollback/recovery, no cross-type corruption, no loss of unrelated existing records, clear report.

## 23. Test fixture corpus

Use:
- existing original owner-provided ZIP;
- generated 15-Palette + 3-category + 1-Background pack, SHA-256: 98d8f279ed15040494b297a0584fc15c5167e6859d52f30b90109c2ba1118635;
- valid and invalid Palette/Background fixtures;
- minimal, empty, medium and large catalogue datasets;
- duplicate, conflict and corrupted ZIPs;
- legacy schema fixtures for migrations;
- large temporary vault fixtures for navigation/lifecycle/scroll tests.

The fixture pack is a test input, not a claim that the import code has passed. Every archive must be passed through the real parser/import pipeline inside the test environment.

## 24. Evidence contract

Every passing test/requirment evidence row must capture as applicable:
- evidence ID;
- atomic requirement ID;
- test ID and test type (unit / contract / DOM / real Obsidian E2E / visual / a11y);
- source document and section/line anchor;
- product repository and exact commit SHA;
- plugin version/build/package SHA where relevant;
- Obsidian version and OS/runtime if host test;
- test runner version and Node version;
- fixture/vault id and seed;
- exact user-like steps;
- expected and actual outcome;
- before/after state assertions;
- screenshot/trace/log/report file reference;
- date and result;
- known limitations and retries.

For failures, preserve:
- screenshot;
- DOM snapshot or UI trace;
- console/errors/notices;
- test output;
- relevant persisted state snapshot from the disposable vault;
- root cause and source code location;
- regression test added and exact rerun result.

Do not store actual owner data, note contents, real vault snapshots, secrets or unrelated personal content in evidence.

---

# ЧАСТЬ VI. TRACEABILITY, MATRIX, REGRESSION AND GATES

## 25. Required requirement matrix

Create an append-only, normalized matrix that covers every active atomic requirement across Stage 1–7.

Required columns:
1. Requirement ID (stable).
2. Stage and substage.
3. Source document path.
4. Source blob SHA (and source branch/tree SHA).
5. Section / paragraph / bullet / table-row anchor.
6. Requirement type: functional / architectural / UI / data / security / accessibility / performance / negative constraint / owner decision.
7. Exact requirement or accurate atomic paraphrase.
8. Status: PASS / FAIL / PARTIAL / NOT TESTED / BLOCKED / NOT APPLICABLE / CONFLICT.
9. Current source file(s) and code symbol(s).
10. Actual behavior observed.
11. Evidence ID(s).
12. Test ID(s).
13. Gap / defect ID.
14. Fix commit SHA.
15. Regression result.
16. Reviewer note / unresolved ambiguity.

No aggregate percentage may be used to hide P0/P1 failures. Coverage counts must distinguish:
- source files classified;
- normative requirements enumerated;
- requirements with code mapping;
- requirements with repeatable tests;
- requirements with real Desktop Obsidian E2E;
- requirements with passing evidence;
- unresolved and not applicable counts.

A requirement is PASS only if the expected behavior has been verified at the level appropriate to that requirement. A typecheck cannot pass a user-flow requirement. A mocked adapter test cannot pass a real Obsidian Workspace requirement. A screenshot cannot pass a persistence requirement.

## 26. All-button/action matrix

For all 121 canonical Action IDs and every visible user control, create a linked UI/action matrix:
- visible label and accessible name;
- route/screen/placement;
- expected enabled/disabled/hidden state;
- target type and typed input;
- canonical Action ID;
- dispatcher/handler/use case;
- domain/persistence operation;
- expected resulting state;
- confirmation/cancel/retry/undo behavior;
- feedback profile and message;
- DOM/integration/real-host test ID;
- evidence and final status.

A visible control without a valid action is a defect. If unsupported or gated, it must be hidden or disabled with a clear reason. Never show an enabled no-op button.

Test each action path through the real entrypoint. Shared handlers may share a test implementation only when every entrypoint's distinct target, context and expected effect are still independently asserted.

## 27. Cross-stage invariant suite

Always run:
- Stage 1 dependency direction and core purity;
- Stage 2 exact 30 IDs / 5 groups / compatibility matrix;
- Stage 3 Effect Registry/budget/unsafe descriptor rejection/ADR-002 gate;
- Stage 4 separate Palette/Background engines and validators, deterministic RenderPlan, CSS isolation and cleanup;
- Stage 5 screen/user-flow/data contracts;
- Stage 6 121 actions / 13 profiles / dispatcher / capability / feedback;
- Stage 7 persistent write/readback, migrations, ZIP, backup, restore and recovery;
- Palette/Background independence;
- no false-success;
- no direct UI repository mutation;
- no Light/Dark variants;
- no table cell/row/column backgrounds;
- no 32 decorative Callouts;
- no ::: syntax;
- preview non-mutation;
- no user-vault writes.

## 28. Regression rules

After each focused fix:
1. Run targeted test.
2. Run associated requirement matrix entries.
3. Run real-host integration test for affected Obsidian/UI behavior.
4. Run broader feature regression.
5. Run cross-stage invariants.
6. Run full check:full.
7. Rebuild installable package.
8. Verify exact package structure, manifest, version, SHA-256 and artifact contents.
9. Ensure all checks are tied to the same exact final product SHA.

If full suite is green but an E2E scenario fails, the scenario remains FAIL. If E2E passes but an atomic source requirement is unverified, the requirement remains NOT TESTED. Do not average them into an overall PASS.

## 29. Severity / stop policy

P0: data loss/corruption, cross-type corruption, security bypass, fake-success on irreversible operations, wrong backup restore. Block affected release candidate.

P1: core user journey broken, import object missing, major navigation or preview unusable, major buttons no-op, incorrect sorting/selection, accessibility blocker.

P2: non-critical UX, localization gaps in secondary areas, visual layout defects, missing convenience flows.

P3: minor style/text polish or low-impact diagnostics.

Do not stop unrelated workstreams because one isolated defect needs investigation. Record blocker and continue independent READY work.

## 30. Definition of done

This master task is technically complete only when:
- primary normative sources for Stages 1–7 and all 236 inventory files have been classified;
- active requirements have been atomically enumerated, with exact source anchors;
- every requirement has a justified status, code mapping and evidence or a visible blocker;
- all P0/P1 defects in authorized scope are fixed and regression-tested;
- Gallery/Preview/import/sorting/checkbox/localization/navigation journeys pass;
- all applicable 121 Action IDs are classified and real UI paths have adequate proof;
- L0–L5 checks pass, and L4 real Obsidian Desktop integration has run in an isolated environment;
- no test uses only untrusted synthetic click/key dispatch as the proof of a real user action;
- full check:full and Package pass on exact same final product SHA;
- ZIP and checksums independently verified;
- evidence report and handoff readback-verified;
- remaining gaps are explicitly NOT TESTED/BLOCKED/NOT APPLICABLE, with reason;
- owner acceptance is not claimed until owner explicitly accepts.

If real Obsidian Desktop cannot be launched due to an environment limitation, the implementation may be technically advanced but this master task's Desktop E2E gate remains NOT VERIFIED; report precisely what blocked it. Do not state full acceptance.

**Real Android device / user's own phone / user's own desktop vault are NOT required for this task.** Real Obsidian Desktop integration in an isolated temporary vault is required. Android device acceptance remains a later, separate owner-side step.

---

# ЧАСТЬ VII. WORKSTREAMS AND IMPLEMENTATION ORDER

## 31. Mandatory execution waves

### W0 — Restore state and freeze baseline
- Re-fetch delivery/android-installable HEAD.
- Check PRs, compare, CI/Package runs and release state.
- Read current product build and package.
- Read current Vloge handoff and 236-file inventory.
- Confirm source branches and blob SHAs.
- Create a clean working branch from the verified delivery HEAD.
- No reset/force-push/history rewrite.

### W1 — Requirements atomization
- Classify 236 source files.
- Read all primary normative specs and owner decisions for Stages 1–7.
- Enumerate atomically.
- Generate conflict/supersession register.
- Create requirements matrix and per-stage coverage index.
- Preserve historical evidence and distinguish old branch/SHA status.

### W2 — Independent product code audit
- Map each requirement to source modules, user routes and test IDs.
- Inspect actual UI and package output.
- Reproduce known problems.
- Inventory visible controls and placeholders.
- Add executable tests for confirmed failures before/alongside fixes.

### W3 — AI Desktop QA harness proof-of-concept
- Evaluate obsidian-integration-testing against current Node/Vitest/build scripts.
- Install only after verifying version/compatibility and maintainability.
- Launch isolated Obsidian Desktop and temporary vault.
- Load current plugin build.
- Prove real trusted click, key input, screenshot capture, vault readback and cleanup.
- Commit a smoke test before broad scenario expansion.
- If unsupported, evaluate wdio-obsidian-service as alternative; do not add overlapping tools without reason.

### W4 — Core gallery, Preview and selection repair
- Implement actual folder/category and item card browse;
- implement uncategorized items;
- large preview with controls;
- real Grid/List and density;
- sort/filter/query;
- always-available checkbox selection;
- preserve state on navigation.

### W5 — Stage 4/5/6 conformance and visual details
- verify semantic colors and Callouts;
- Background composite preview;
- independent apply/unapply;
- internal bottom nav;
- accessibility, keyboard and localization;
- root/central Obsidian workspace opening.

### W6 — Stage 7 import/persistence/recovery repair
- trace ZIP import end-to-end;
- verify Palette, Background and mixed bundle flows;
- authoritative catalog refresh/readback;
- export round-trip;
- migration/backup/restore/recovery;
- failure injection and no false-success.

### W7 — Real-host and regression expansion
- add every required Obsidian integration scenario;
- AI can explore, inspect and screenshot, then codify;
- complete action matrix;
- run large fixture data and route lifecycle;
- visual baseline and accessibility tests.

### W8 — Final exact-SHA certification
- full check:full;
- full Obsidian Desktop Integration suite;
- relevant Playwright/DOM visual suite;
- Package;
- exact artifact/checksum readback;
- requirements matrix and evidence;
- independent review of open findings;
- handoff update and readback.

### W9 — Recursive completion
After W8, review every FAIL/PARTIAL/NOT TESTED row and every open P0/P1/P2 finding:
- if in-scope, safe and READY, fix it;
- if blocked, document the exact blocker and continue unrelated work;
- if not applicable, prove why;
- if owner decision required, record the precise question and continue independent tasks.
Repeat W2–W9 until no useful READY work remains in authorized scope.

## 32. Required documents and deliverables

Publish dated, append-only files in Vloge:
1. MASTER Stage 1–7 execution report with exact SHA and overall scope.
2. Source inventory classification addendum for the 236 files.
3. Atomic Stage 1–7 Requirements Traceability Matrix.
4. Cross-stage Invariants Matrix.
5. All 121 Action UI-to-Persistence E2E Matrix.
6. Obsidian Desktop Integration Test Plan and run report.
7. Gallery/Preview/Callout/Color acceptance matrix.
8. Sorting/Filter/Grid/List/Selection matrix.
9. Import/Export/ZIP/Backup/Restore/Recovery matrix.
10. Localization/accessibility matrix.
11. Findings register with severity and root-cause evidence.
12. Updated Master Handoff and resume checkpoint.
13. Product PR(s) and exact-SHA CI/Package.
14. Verified installable ZIP and SHA-256 manifest.
15. Failure artifacts and screenshots/traces linked to test IDs.

Do not rewrite the 236 source documents or delete old reports to make the new task appear consistent. Add dated evidence and explicit supersession pointers only.

## 33. Product code PR policy

- Use upstream MyFajr/2esds as canonical product source.
- Work from the live delivery/android-installable HEAD, not from stale Stage 7 or old fork branch.
- Use focused branch and PR(s) back to delivery/android-installable.
- Keep Vloge as requirements/evidence/handoff repository.
- Do not merge automatically without PR review and exact-SHA checks.
- Never edit user's live Obsidian vault or personal data.
- Do not make a release/tag or change default branch under this task.

---

# ЧАСТЬ VIII. RESEARCH REFERENCES AND TECHNICAL DECISIONS

## 34. External tooling research

Research snapshot: 11 December 2026.

**obsidian-integration-testing**
- Getting started: https://mnaoumov.dev/obsidian-integration-testing/guides/getting-started/
- User input / trusted events: https://mnaoumov.dev/obsidian-integration-testing/guides/user-input/
- Driving Obsidian from an agent: https://mnaoumov.dev/obsidian-integration-testing/guides/agents/
- Vault fixtures: https://mnaoumov.dev/obsidian-integration-testing/guides/vaults/
- Failure artifacts: https://mnaoumov.dev/obsidian-integration-testing/guides/failure-artifacts/
- Version matrix: https://mnaoumov.dev/obsidian-integration-testing/guides/version-matrix/

The current docs describe real Obsidian execution, isolated temporary profile/vault, App/Vault/Workspace without mocks, agent access through CDP, trusted input, screenshot/state artifacts and a Vitest-compatible path. The current getting-started guide documents an installed Desktop app and Node 22+ requirement. Verify current compatibility before pinning a specific dependency version.

**WebdriverIO Obsidian Service**
- https://webdriver.io/docs/wdio-obsidian-service
Third-party alternative for outside-in E2E, sandboxed Obsidian versions, vault switching and CI support. Consider only if the primary harness has a demonstrated coverage gap.

**Playwright**
- Trace Viewer: https://playwright.dev/docs/trace-viewer
Use for traceable DOM/browser component tests, screenshots and isolated visual surfaces. Do not mistake browser-only automation for real Obsidian host integration.

**Obsidian Developer Docs**
- https://docs.obsidian.md/
- Workspace guide: https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Workspace.md

Do a small POC before adopting any new dependency. Pin versions, keep lockfile controlled and prove the test tool can load the exact plugin output.

---

# ЧАСТЬ IX. FINAL REPORTING RULES

## 35. Финальная отчётность

Короткое сообщение владельцу должно содержать:
- ссылку на единое master-ТЗ;
- ссылку на обновлённый MASTER HANDOFF;
- implementation PR(s);
- exact SHA;
- exact-SHA CI/Package results;
- count: atomic requirements enumerated / verified / fail / partial / not tested;
- count of action paths tested from real UI;
- real Obsidian Desktop E2E status and environment;
- links to screenshot/trace/failure evidence;
- final installer ZIP and checksum;
- unresolved blockers.

Не писать «готово», «всё работает», «все кнопки проверены», «Stage 1–7 certified» без соответствующих row-level evidence.

Если контекст или инструменты обрывают выполнение, сначала записать checkpoint в GitHub:
- точный current commit;
- последний опубликованный report;
- завершённые workstreams;
- непроверенные матрицы;
- остаточные findings;
- точный следующий шаг;
- какие проверки не запускались и почему.

**Главное правило:** ни одно требование не считается выполненным потому, что ИИ написал об этом в отчёте. Доказательство — только воспроизводимый тест правильного уровня и наблюдаемый фактический результат.


---

## 36. Исполнительский checkpoint — независимый аудит Grok ZIP (2026-12-11)

**Тип записи:** append-only execution evidence; нормативные требования выше не изменяются.  
**Исполнительский срез:** W0 закрыт; первый независимый W2-срез выполнен по корневой активации Workspace, русской локализации, ZIP UI и согласованности source/build. Это около 35–40% запланированного начального аудиторского среза, а не процент готовности всего мастер-задания.

### 36.1 Проверенные источники и baseline

- Проверен архив владельца `grok-workspace.zip`; SHA-256: `4ef82eeb3aeea85b5368e087bf0b7e9883e19ab23270cbba4873bf464dd5aa10` (1,821,402 bytes).
- Архив содержит вложенный продуктовый проект `2esds/`, но **не содержит Git metadata** (`.git`). Поэтому его локальная ветка, авторство конкретных diff и commit SHA из архива не устанавливаются.
- Канонический продуктовый HEAD повторно подтверждён: `MyFajr/2esds:delivery/android-installable` = `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Активная handoff-ветка: `saxaravgl-creator/Vloge:coordination/2esds-stage1-7-30pct-2026-12-11`, HEAD на момент проверки: `886f52f7131bf18656dae5082a30ac581a18974f`.
- Проверяемый master task blob до этой записи: `0eb2797dea7b1dabb0bf30cfe3292862b90b8b24`.

### 36.2 Что реально присутствует в Grok ZIP

1. **Workspace placement — SOURCE CHANGE FOUND / REGRESSION NOT PROVEN.**  
   `src/app/lifecycle/plugin.ts` использует новый helper `resolveNewMainViewLeaf(workspace)`; `src/platform/obsidian/view/resolve-main-leaf.ts` возвращает `workspace.getLeaf(true)`. Это реальное изменение относительно официального baseline, где в `plugin.ts` оставался `workspace.getRightLeaf(false) ?? workspace.getLeaf(true)`. Однако тест `tests/unit/plugin-main-view-activation.test.ts` отсутствует; поиск по tests не нашёл проверок `resolveNewMainViewLeaf`, `getRightLeaf` или `activateMainView`. Статус: **PARTIAL**, не PASS.
2. **RU dictionary — CHANGE FOUND / COMPLETENESS NOT PROVEN.**  
   `src/features/shared-ui/i18n-ru.ts` изменён; в архивной версии насчитано 234 top-level dictionary keys, а не заявленные в сообщении Mistral примерно 590. В `register-actions.ts` и `main-view-renderer.ts` есть изменения, но в пользовательских строках остались английские сообщения/подписи. Это не доказывает полную RU-локализацию.
3. **ZIP wizard localization — NOT FIXED IN ARCHIVE.**  
   Реальный Obsidian UI wizard находится в `src/platform/obsidian/persistence/package-file-io.ts` (не путать с интерфейсом `src/features/persistence/package-file-io.ts`). Файл в ZIP имеет тот же Git blob SHA, что и официальный baseline: `b0266ba5f1cf45a85b77073380a00fcaa317635e`. В нём по-прежнему присутствуют английские UI строки, например “Inspect nested ZIP archives”, “Import library”, “Choose package records”, “Resolve import conflicts”, “Use this archive”, “Apply import”. Статус локализации ZIP wizard: **FAIL/PARTIAL**.
4. **Build consistency — FAIL.**  
   `main.js` и `dist/2esds/main.js` в архиве идентичны; SHA-256 обоих: `8d6f3d9fa0a02fae3318a02cfdc61e8fb5846bdd1ce9418988596ba3d1ff5f89`. Их Git blob SHA совпадает с артефактом официального baseline, а в bundle сохраняются английские строки (“Search field focused”, “Activity History” и др.), при этом новые RU-строки из изменённых исходников отсутствуют. Следовательно, ZIP содержит изменённые TS source, но не подтверждает пересборку bundle из этих исходников.
5. **Regression test inventory.** В архиве 98 файлов `*.test.ts`/`*.spec.ts`; заявленный Mistral файл `plugin-main-view-activation.test.ts` отсутствует. Это число файлов, а не число тест-кейсов.
6. **No provenance proof.** Архив без Git history не позволяет подтвердить заявленный commit `a107951`. Названный Mistral execution report не найден в текущей активной Vloge coordination tree по указанному пути; его наличие в отдельной локальной среде этим не опровергается, но здесь он не является доступным подтверждением.

### 36.3 Проверки, выполненные на архиве

- Пять изменённых TS-файлов успешно прошли `typescript.transpileModule` без syntax diagnostics. Это только проверка синтаксиса, не полноценный typecheck.
- `npm run check:full` **не прошёл**: TypeScript остановился на отсутствующих type definitions/modules (`chai`, `codemirror`, `deep-eql`, `estree`, `json-schema`, `json5`, `node`, `tern`, `whatwg-mimetype`, `ws`).
- Попытка `npm ci` заблокирована временной DNS/registry ошибкой `EAI_AGAIN registry.npmjs.org`; поэтому Vitest, ESLint, Prettier и build не были выполнены. Числа `1105/1105` и `99 files` из narrative Mistral не воспроизведены на приложенном ZIP и **не засчитаны** как доказательство.
- `node scripts/validate-package.mjs` выдал `Package OK: 2esds@0.1.3`; этот валидатор проверяет наличие/метаданные package outputs, но не доказывает, что bundle собран из текущих изменённых source.
- `unzip -t` для вложенного installer ZIP и `sha256sum -c dist/SHA256SUMS.txt` прошли. Это подтверждает структурную целостность архива и его внутренних checksums, но не source/build consistency.
- Obsidian Desktop executable в среде не обнаружен; real Desktop E2E не запускался. Статус: **NOT RUN / NOT VERIFIED**.

### 36.4 Текущий статус выполнения

| Workstream | Статус | Основание |
|---|---|---|
| W0 — live baseline / source state | DONE | Официальный HEAD и активная Vloge ветка повторно прочитаны |
| W1 — atomization 236 source docs | NOT STARTED | Требования ещё не разобраны построчно |
| W2 — independent code audit | PARTIAL | Выполнен первый срез по view, localization, ZIP UI, bundle |
| W3 — real Obsidian Desktop E2E POC | NOT RUN / BLOCKED | В среде нет Obsidian Desktop |
| W4–W9 | NOT STARTED | Требуют продолжения после данного checkpoint |

**Stage 1–7 certification не заявляется.** Ни Grok ZIP, ни повествовательный отчёт Mistral не заменяют row-level evidence. Также не заявляется, что весь объём мастер-задания выполнен на 35–40%.

### 36.5 Следующие действия — приоритет

1. Восстановить зависимости в доступной среде и повторить typecheck, lint, test suite и build на точном архивном source snapshot; зафиксировать фактические версии и exit codes.
2. Добавить тест Workspace placement, проверяющий поведение при наличии правой sidebar и отсутствие её использования как default launch target.
3. Довести RU localization на фактическом UI path: `platform/obsidian/persistence/package-file-io.ts`, все пользовательские feedback в `register-actions.ts`, и оставшиеся подписи в `main-view-renderer.ts`.
4. Пересобрать bundle из текущих source; проверить содержимое `main.js`, package checksum и повторно выполнить package validation на том же SHA.
5. Провести real Obsidian Desktop trusted-input smoke test в изолированном профиле/temporary vault, когда доступна установленная Desktop среда; до этого Desktop gate остаётся NOT VERIFIED.
6. Затем продолжить W1/W2 и формировать атомарную requirements/action/evidence matrix, не подменяя её общими процентами или историческими CI результатами.



---

## 37. Дополнительный Stage 7 аудит: scoped ZIP import / PR #39 (2026-12-11)

**Workstream:** W6 — Stage 7 import/persistence; UI-origin integration coverage.  
**Finding severity:** P0 data-integrity defect + P2 scoped wizard UX defect.  
**Source baseline:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 37.1 Reproduced P0 — type-scoped ZIP replace could delete the other library

The actual registered actions `action.import.palette` and `action.import.background` narrow the imported records to the selected type, but the replace path then passed that partial snapshot to `commitPreparedImport(..., mode: "replace")`. The repository's replace operation is library-global. Therefore importing Background could delete existing Palette data (and vice versa) while the action returned a success feedback.

**Reproducer result before fix:**
- Existing library contained `KEEP-PALETTE`.
- Importing a Background-only ZIP through the registered `action.import.background` in replace mode returned `tone: success`.
- Actual post-import Palette list was empty; imported Background was present.

This was a real UI-action dispatch against the project UI runtime and ZIP encoder, not a direct call to the repository method.

### 37.2 Implemented fix submitted for review (not merged)

A focused branch was created in the owner's fork from the exact official baseline:
- Fork branch: `saxaravgl-creator/2esds:fix/stage7-scoped-import-replace-preserve-other-library`.
- Official base SHA: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Latest PR head SHA at this checkpoint: `76063bdfcb1fd76ce4bc9a0f44ce2f3ec20fd5e1`.
- Draft upstream PR: [#39 — preserve other library on scoped ZIP replace](https://github.com/MyFajr/2esds/pull/39).
- PR status: OPEN / DRAFT / NOT MERGED; GitHub reports mergeable, but this is not CI approval.

The new helper constructs a replacement snapshot by combining:
- all existing records outside the selected Palette/Background scope;
- incoming records/categories inside the selected scope;
- existing non-target recents, preferences, trash metadata, activity history, object versions and undo/redo entries;
- incoming metadata belonging to the selected scope.

It then uses the existing import/validation/persistence pipeline. Full-bundle replace remains unchanged.

### 37.3 P0 regression tests and after-fix runtime evidence

Added two integration tests through registered canonical UI actions:
1. Background replace must preserve Palette records, categories, recents and preferences while replacing only Background data.
2. Palette replace must preserve Background records, categories, recents and preferences while replacing only Palette data.

**After-fix runtime reproduction:** the same Background ZIP now returns success while retaining `KEEP-PALETTE`, retaining its Palette category, importing `IMPORT-BG`, removing only the old Background data, keeping Palette preference `compact` and applying incoming Background preference `large`.

### 37.4 Additional P2 — typed merge selection wizard showed the wrong library

Before fix, `runScopedImport` invoked `reviewImportEntries` with every package record in the ZIP even for Palette-only or Background-only actions. The code filtered the chosen keys only after the user completed the wizard. In a mixed ZIP, the Palette wizard therefore displayed Background items/categories which would subsequently be ignored.

The selection list is now filtered by the requested scope before the modal opens. Added a third UI-action integration test with a mixed ZIP; the Palette wizard was offered only Palette items and Palette categories, and only the Palette was imported.

**After-fix UI-runtime check:** captured modal input categories were exactly `["palette", "palette"]`; resulting Palette list contained `VISIBLE-PALETTE`; Background list remained empty.

### 37.5 Validation and CI status — no false PASS

- Targeted source TypeScript check passed: `tsc --noEmit -p /tmp/2esds-audit-tsconfig.json`.
- Targeted integration-test TypeScript check passed with the local Vitest type stub: `tsc --noEmit -p /tmp/2esds-audit-test-tsconfig.json`.
- Manual UI-runtime reproducers passed for both the P0 data-preservation fix and P2 wizard-scope fix.
- Full Vitest / `check:full` still not run: dependencies cannot be restored because npm registry DNS returned `EAI_AGAIN registry.npmjs.org`; local Vitest binary is unavailable.
- GitHub Actions for PR #39 were created but ended `action_required` (run IDs `48712112402` and `48712112429`); check suites have no check runs. This is a pending repository approval gate, **not a passing or failing test result**.
- No merge, package refresh, or installable artifact rebuild is claimed.

### 37.6 Status and next steps

| Item | Status |
|---|---|
| P0 scoped replace data-loss defect | FIX IMPLEMENTED IN DRAFT PR; awaiting CI |
| P0 bidirectional regression tests | ADDED; full Vitest not run |
| P2 typed merge wizard scope defect | FIX IMPLEMENTED IN DRAFT PR; targeted runtime verified |
| P2 wizard regression test | ADDED; full Vitest not run |
| PR #39 | OPEN / DRAFT / NOT MERGED |
| Exact-SHA CI / Package | BLOCKED pending GitHub Actions approval |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

Next actions:
1. Obtain the repository maintainer's approval for the pending GitHub Actions run on PR #39.
2. Run the full CI and Package jobs on the exact latest PR head; fix any failures and refresh the PR head as needed.
3. Do not merge until exact-SHA checks pass and the diff is reviewed.
4. Continue remaining Stage 7 audits (mixed bundle, conflict/selection edge cases, background visibility after import/reload, trash/version/activity scope) and then resume W1/W2 requirement atomization and UI/host testing.
5. Keep the earlier Grok findings from section 36 open: outdated `main.js` in Grok ZIP, incomplete RU strings, unchanged English Obsidian ZIP wizard and missing Workspace regression test.

**No claim of Stage 7 or Stage 1–7 completion is made.**



---

## 38. Stage 7 fix — authoritative readback added to scoped import tests

**Append-only update to section 37.**

- PR #39 remains OPEN / DRAFT / NOT MERGED: https://github.com/MyFajr/2esds/pull/39.
- Latest exact PR head: `40b9b8daaf7be76c816801095395f622ebeb86ae`; base remains official `delivery/android-installable` SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Three integration tests now invoke `await ui.session.reloadFromHost()` after the import and assert `reload.ok === true` before verifying the resulting library state. Thus the intended test assertions include a reload from the persisted host adapter, not merely in-memory records.
- Focused TypeScript checks were rerun after these test updates and passed:
  - `tsc --noEmit -p /tmp/2esds-audit-tsconfig.json`.
  - `tsc --noEmit -p /tmp/2esds-audit-test-tsconfig.json`.
- Manual Background replacement reproduction followed by `ui.session.reloadFromHost()` returned `RELOADED`; `KEEP-PALETTE`, its category and Palette preference `compact` remained, while the incoming Background and its `large` preference were persisted.
- Manual mixed-ZIP Palette merge dispatch offered only Palette items/categories and imported no Background records.
- Latest GitHub Actions runs for PR head `40b9b8da...`: `48712377586` and `48712377585`, both ended `action_required`; no check jobs ran. This is still a maintainer approval gate, not a test result. Full Vitest/check:full remains NOT RUN.
- The PR description has been refreshed to document the P0, P2, three regression tests, authoritative reload assertions and current SHA.

**Current decision:** implementation is submitted for review, but not accepted/merged/certified. Do not treat Stage 7 as complete until repository Actions are approved and required exact-SHA CI/Package checks pass.



---

## 39. Stage 7 backup integrity — verify object versions and undo/redo history

**Workstream:** W6 — Stage 7 Backup / Restore / Recovery integrity.  
**Finding severity:** P1 — unverified backup history could be restored as trusted state.  
**Source baseline:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 39.1 Reproduced backup-integrity gap

`createBackup()` stores the complete `LibrarySnapshot` alongside a validated package. The package includes records, recents, preferences, trash and activity events, but not `objectVersions`, `undoEntries` or `redoEntries`.

Before this fix, `restoreBackup()` compared the snapshot and package after stripping those three history fields, then passed the original snapshot to `library.importSnapshot()`. A modified version/undo/redo history therefore bypassed the package comparison and could be loaded into the destination while all package-backed data still matched.

### 39.2 Implemented fix submitted in PR #39

New backups now include a top-level `historyIntegrity` field calculated using the project's synchronous SHA-256 `integrityHash()` over a deterministic JSON object containing:
- `objectVersions`;
- `undoEntries`;
- `redoEntries`.

Restore behavior:
1. Package-backed snapshot data is still compared with the integrity-verified package.
2. When `historyIntegrity` is present, restore verifies it against the exact history fields from the source snapshot before applying anything.
3. On mismatch or malformed digest, restore returns `BACKUP_HISTORY_INTEGRITY` without mutating the destination library.
4. Backups created before this field existed remain readable. Their unverified history fields are omitted on restore; package-verified library data continues to restore. This compatibility trade-off is intentional and prevents trusting unhashed history.

Changes are in:
- `src/features/persistence/backup-restore.ts`;
- `tests/unit/persistence/backup-restore.test.ts`.

### 39.3 Added tests and observed results

Added regression coverage for:
- valid backup preserving object-version history and undo entries;
- tampered object-version record rejected with `BACKUP_HISTORY_INTEGRITY`;
- tampered redo-entry metadata rejected with `BACKUP_HISTORY_INTEGRITY`;
- legacy backup without history digest restoring verified package data while omitting unverified version history.

**Local exact-source checks:**
- Git blob for the tested `backup-restore.ts`: `ef7dd275122d87523d3a3f06cd4cf47b450d2ddc` — matches the PR branch.
- Git blob for the tested `backup-restore.test.ts`: `5b567e71877bdc1f48addc10b2bf1c2d157ee5c7` — matches the PR branch.
- Strict source TypeScript check passed: `tsc --noEmit -p /tmp/backup-audit-tsconfig.json`.
- Strict unit-test TypeScript check passed with the local Vitest type declaration stub: `tsc --noEmit -p /tmp/backup-audit-test-tsconfig.json`.
- Runtime smoke passed using the project TypeScript modules: valid backup restores current record, one object version and one undo entry; tampered version and redo data are refused before target mutation; legacy backup remains readable and does not restore unhashed version history.
- This is a focused runtime check, not a Vitest run or full `check:full`.

### 39.4 PR and CI state

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Canonical product base remains `delivery/android-installable` SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Latest head at this checkpoint: `dda14c2c731900db0840fb77d7e2bc55b59f1e9f`.
- Four files changed; 455 additions / 15 deletions.
- PR status: OPEN / DRAFT / NOT MERGED.
- Latest exact-head CI runs: `48713173691` and `48713173689`; both ended `action_required`. There are still no executed check jobs. Repository maintainer approval is required before CI and Package can run.
- No exact-SHA green CI, Package result, package refresh or merge is claimed.

### 39.5 Stage 7 status

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed merge wizard P2 fix | IMPLEMENTED IN PR #39; targeted runtime verified |
| Backup history P1 integrity fix | IMPLEMENTED IN PR #39; targeted strict typecheck/runtime verified |
| Legacy backup compatibility | PACKAGE DATA RESTORES; unverified history intentionally omitted |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions, run exact-head CI and Package, fix any failures, review diff, and only then consider merging. Continue Stage 7 mixed-bundle import, conflict resolution, Background catalog readback, rollback/fault injection, and backup/recovery matrix. Keep sections 36–38 findings open until their code/build/test gates are resolved.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 40. Stage 7 backup UI-action and commit-marker fault-injection coverage

**Workstream:** W6 — Stage 7 Backup / Restore / Recovery UI action and failure-path closure.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 40.1 Additional coverage added to PR #39

The backup/restore integration test fixture now uses one shared `OperationJournal` instance in both `LibrarySession` and `registerNavigationActions`, matching the official plugin composition in `src/app/lifecycle/plugin.ts`. This was necessary for commit-marker fault injection to exercise the production persistence envelope rather than an incomplete test fixture.

Added/expanded UI-action integration checks:
1. `action.backup.create` persists a SHA-256 history digest; `action.backup.restore.commit` restores the object-version history and confirms it through host reload.
2. A backup with changed object-version history and the original digest is refused by the registered restore action; the live library remains unchanged, the pre-restore recovery point remains present, and host reload retains the original current records/history.
3. When backup creation cannot persist, the UI action returns a warning and the previously committed library remains intact; no successful backup artifact remains in the session.
4. Commit-marker failure is injected after the replacement snapshot has been written. The restore action returns a warning, rolls back to the pre-restore data, clears the temporary recovery point, and authoritative `reloadFromHost()` confirms the old data is still stored.

The prior four backup unit tests remain in the same PR:
- valid version/undo history round-trip;
- object-version history corruption rejection;
- redo history corruption rejection;
- legacy backup read compatibility with omission of unverifiable history.

### 40.2 Validation on the latest PR source snapshot

- Local files used for focused strict checks were kept aligned with current PR branch code.
- `tsc --noEmit -p tsconfig-source-check.json`: PASS for `backup-restore.ts` and `register-actions.ts`.
- `tsc --noEmit -p tsconfig-test-check.json`: PASS for backup unit and integration test modules.
- Focused TypeScript-transpile/runtime harness (project TS modules transpiled to CommonJS, no mocked repository internals) observed:
  - valid backup UI action restores object-version history and passes authoritative readback;
  - tampered history produces warning without applying the restored snapshot; current records survive reload;
  - failed backup creation produces warning and retains the previously committed library;
  - commit-marker write fault produces a warning, rolls back, and survives authoritative reload.
- This remains a focused runtime/typecheck, **not** a Vitest run or full `check:full`.

### 40.3 Latest PR and CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact PR head: `33262107aef082902f3c7ad3c329c44857ea3e4c`.
- Official base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Five files changed; 569 additions / 21 deletions.
- PR remains OPEN / DRAFT / NOT MERGED.
- Latest exact-head CI workflow runs: `48713994702` and `48713994736`; both ended `action_required`. No test/build/package job has executed yet. Maintainer approval is still required.
- Full Vitest, `check:full`, Package validation on new product SHA, merge and installable ZIP rebuild are all still pending.

### 40.4 Reconciliation of restore action behavior

The source audit confirmed:
- `LibrarySession.persist()` reconciles failed/uncertain writes against authoritative host data and rolls back to its last committed snapshot when the attempted write is not durable.
- The production plugin constructs `LibrarySession` with the same `OperationJournal` that is passed to the navigation action registration.
- The commit-marker branch explicitly applies the saved pre-restore recovery artifact, restores the prior recovery-point reference, persists the rollback and warns. The new fault-injection test now verifies this end-to-end.
- No separate product defect was confirmed in these restore action branches during this pass; the concrete missing evidence was UI-action failure-path coverage and the integration-test journal wiring.

### 40.5 Current Stage 7 status

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed merge wizard P2 fix | IMPLEMENTED IN PR #39; targeted runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; unit + UI-action runtime checks |
| Backup create storage failure path | UI-action tested; targeted runtime passes |
| Restore commit-marker rollback | fault-injection UI-action test added; targeted runtime passes |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 mixed-bundle import/conflict matrix, ZIP selection edge cases, Background catalog readback and recovery/failure-injection scenarios. Keep all earlier Grok findings open until their implementation and exact-SHA package gates are closed.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 41. Mixed-bundle import readback: preserve provenance and optional category hash

**Workstream:** W6 — Stage 7 mixed ZIP bundle, merge conflict resolution and authoritative reload.  
**Finding severity:** P1 — successful import could leave the session unable to verify an authoritative readback at the same persisted generation.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 41.1 New defect discovered by mixed-bundle UI test

A mixed ZIP was imported through the registered `action.import.bundle` action. The fixture contained:
- an existing Palette and Palette category in the target;
- incoming versions of the same stable IDs with changed names (conflicts);
- a new Background record.

Conflict resolution selected `duplicate` for the incoming Palette/category and imported the Background.

**Before fix:**
- UI action returned success;
- copied Palette and category were created and their category reference was remapped correctly;
- Background was imported;
- `LibrarySession.reloadFromHost()` returned `GENERATION_CONFLICT` at the same generation, because reconstructed authoritative data did not equal the last committed snapshot.

This is not a cosmetic mismatch: the session correctly refused to replace its in-memory state when the authoritative readback was different at an unchanged generation.

### 41.2 Root causes confirmed

Two normalization issues existed in `MemoryLibraryRepository.importSnapshot(..., "replace")`, which is used by storage loading, authoritative readback and backup restore:

1. **Import provenance rewritten during readback.** The method recalculated `importProvenance.result` for every record that already had provenance. When the source was a persisted snapshot loaded in replace mode, a historical `copied` or `updated` result was rewritten to `created`. Provenance is persisted history and must not be reinterpreted during restore/readback.
2. **Optional category contentHash added during readback.** Categories created by the current repository may legitimately omit `contentHash`. The replace path always assigned a new hash, so a saved category with no hash was different after reconstruction despite the same generation.

### 41.3 Implemented fix submitted in PR #39

In `src/features/persistence/library-repository.ts`:
- Only merge-mode imports recalculate an existing provenance result to `created`, `updated` or `copied`.
- Replace mode preserves incoming provenance exactly; this makes storage readback and backup restore idempotent.
- For a category with no incoming `contentHash`, replace mode preserves the absent optional field. If a category already carries a hash, the hash is still refreshed after ID/reference remapping. Palette and Background records keep their existing hash recomputation behavior.

This change avoids suppressing the generation conflict check; it makes the reconstructed snapshot match the persisted one.

### 41.4 Regression evidence

Added:
- A snapshot-replacement integration test with `created`, `copied` and `updated` provenance entries. It asserts the outcomes are unchanged and exact category/record snapshots match after replace.
- A mixed-bundle UI-action test using real ZIP encoding, registered action dispatch, conflict selection and duplicate ID remapping. It asserts:
  - original Palette/category remain unchanged;
  - duplicated Palette/category exist;
  - copied Palette points to the copied category;
  - Background import succeeds;
  - `reloadFromHost()` returns `RELOADED`;
  - the copied relationship and all imported records remain after authoritative readback.

**Observed local runtime after fix:**
- mixed bundle UI import: PASS;
- copied Palette/category duplication and remapped category link: PASS;
- incoming Background visible: PASS;
- authoritative readback: `RELOADED`, generation unchanged and snapshot equality verified.

The new UI scenario reproduced the failure before this fix and passed afterward.

### 41.5 Validation and latest PR checkpoint

- Strict TypeScript source check: PASS (`tsc --noEmit -p tsconfig-source-check.json`).
- Strict TypeScript test check: PASS (`tsc --noEmit -p tsconfig-test-check.json`).
- Mixed-bundle targeted runtime: PASS.
- Backup UI runtime rerun after the repository readback change: PASS for verified history restore, tampered history refusal, failed backup creation and commit-marker rollback/reload.
- Full Vitest / `check:full`: NOT RUN; npm registry remains unavailable in the local environment.
- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Exact PR head: `40e667e0660acfddb1ef0f6e8f4336ad9c56530b`.
- Base remains `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Six files changed; 734 additions / 23 deletions.
- Latest exact-head Actions runs: `48714520766` and `48714520772`; both ended `action_required`, with no job execution. Maintainer approval is still required.
- PR remains OPEN / DRAFT / NOT MERGED. No exact-SHA green CI, Package result, merge or installer rebuild is claimed.

### 41.6 Current status

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard P2 fix | IMPLEMENTED IN PR #39; targeted runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; targeted unit/UI runtime verified |
| Backup commit-marker rollback | fault-injection UI-action test added; targeted runtime passes |
| Provenance + category hash readback P1 fix | IMPLEMENTED IN PR #39; exact snapshot readback verified |
| Mixed-bundle import conflicts / duplicate remapping | UI-action integration test added; targeted runtime passes |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 edge cases (nested ZIP selection, category destination conflicts, background catalog refresh and interrupted import recovery), then resume atomic W1/W2 requirement reconciliation and Desktop E2E proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 42. Best-effort import: report partial results as warning, not success

**Workstream:** W6 — Stage 7 best-effort import reporting / no-false-success invariant.  
**Finding severity:** P2 — partial import was shown as success-tone feedback even when selected records failed.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 42.1 Reproduced partial-import feedback gap

The best-effort import pipeline can persist some records while another selected record fails validation or becomes unavailable (for example, the destination category selected in the import wizard no longer exists when the operation is committed).

Before the fix:
- the import report included the failed record;
- the durable activity log marked the action as not fully successful;
- the action dispatcher nevertheless received success-tone feedback, because the final `commitPreparedImport` return path always called `ok(...)` after a persisted best-effort run, even when `failures.length > 0`.

### 42.2 Fix submitted in PR #39

The final action feedback now branches on the accumulated failure list:
- if `failures.length > 0`, return warning-tone feedback: `Import partially completed ... Review the import report.`;
- if the failure list is empty, preserve the existing success-tone feedback.
- skipped conflicts alone do not trigger a warning when the import otherwise completed successfully.

This keeps best-effort semantics (successful records remain persisted) while preventing a partial result from being presented as an unqualified success.

### 42.3 UI-action regression scenario

Added an integration test that:
1. Builds a valid Palette ZIP containing one category and one Palette.
2. Uses the registered `action.import.palette` route and ZIP import pipeline.
3. Simulates a destination category becoming unavailable before commit by returning a stale destination ID from the selection adapter.
4. Captures the import report and verifies `CATEGORY_DESTINATION`.
5. Verifies the action returns warning tone and the explicit partial-completion message.
6. Verifies the already processed category remains durable and `reloadFromHost()` confirms the committed partial state; the Palette itself is not incorrectly reported as imported.

### 42.4 Validation

- Local UI-runtime reproduction: PASS — warning returned, report contains `CATEGORY_DESTINATION`, persisted partial state survives authoritative reload.
- Strict TypeScript source check: PASS.
- Strict TypeScript unit/integration test check: PASS.
- Full Vitest / `check:full`: NOT RUN; npm registry remains inaccessible in the local environment.
- Latest PR Actions are still gated by `action_required`; no test job ran.

### 42.5 PR status and Stage 7 position

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `b8125c0739d9535715adb186e99c0908a0cc4329`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Six files changed; 799 additions / 24 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions: `48714836342` and `48714836313`; both ended `action_required`.
- Full Vitest, exact-head CI/Package, official merge and installer rebuild remain pending.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback P1 fix | IMPLEMENTED IN PR #39; mixed-bundle readback verified |
| Partial import warning P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions, run exact-head CI and Package, fix failures before merge. Continue the remaining W6 edge cases: nested ZIP archive selection and depth/corruption failures; import destination and conflict permutations; interruption/restart recovery; Background catalog refresh/readback; then return to atomic W1/W2 requirement reconciliation and real Desktop E2E.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 43. Background catalog projection verified after mixed ZIP import and host reload

**Workstream:** W6 — Stage 7 Background import visibility / catalog readback.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 43.1 Additional assertion added to mixed-bundle UI test

The mixed bundle fixture already imported a new Background record alongside duplicate Palette/category conflicts. Its authoritative reload assertion proved that the record existed in `LibraryRepository`, but did not yet assert the catalog projection used by the Gallery UI.

The test now also performs:
- `await ui.session.reloadFromHost()`;
- `ui.catalogs.getById("background", incomingBackground.id)`;
- assertion that the catalog record exists and its name/ID match the imported Background.

This explicitly covers the full persistence-to-catalog projection for Background after import/readback rather than only checking the underlying library repository.

### 43.2 Observed result

- Mixed ZIP import: PASS.
- Existing Palette/category preserved: PASS.
- Duplicate Palette/category conflict resolution and category-ID remapping: PASS.
- Background record imported: PASS.
- Authoritative host readback: `RELOADED`, with no generation conflict: PASS.
- Background catalog lookup by canonical imported ID after readback: PASS.
- Focused strict TypeScript source and integration-test checks: PASS.
- Full Vitest/check:full remains NOT RUN because npm registry DNS is unavailable locally.
- Exact-head GitHub Actions remain gated by `action_required`.

### 43.3 Latest PR checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `19d9692de2f3224bd22b34d0c9faa72b237a65a4`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Six files changed; 804 additions / 24 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48715021074` and `48715021063`; both ended `action_required`; no test/build/package job executed.

**Stage 7 remains PARTIAL / NOT CERTIFIED. No package or official delivery branch update is claimed.**



---

## 44. UI-origin ZIP export: category dependencies, type isolation and save-failure handling

**Workstream:** W6 — Stage 7 Export / ZIP round-trip / error feedback.  
**Finding severity:** P2 — save errors in object/category/selection export could escape the ActionDispatcher as rejected promises rather than a user-visible warning.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 44.1 Source audit finding

- `action.library.export` had a surrounding try/catch and already converted file-save errors to warning feedback.
- The shared `exportRecordsToZip()` helper used by `action.object.export`, `action.category.export` and `action.selection.export` caught neither an exception from `fileIO.saveZipFile()` nor unexpected encoder/host failures. It used `finally` only to clear `activeExport`.
- `ActionDispatcher.dispatch()` awaits the registered handler without a general catch. Therefore a rejected file-picker/download operation escaped the normal `ActionFeedback` path for those three routes.

### 44.2 Fix submitted in PR #39

The shared helper now catches exceptions, records an activity-log entry:
- action ID `action.object.export`;
- code `ZIP_EXPORT_FAILED`;
- original error message;
- `ok: false`.

It returns warning feedback `ZIP export failed: ...` and still clears the active export state in `finally`.

The direct library export action retains its existing catch behavior.

### 44.3 UI-origin ZIP export evidence

Added integration coverage through the actual registered `action.object.export` UI action:
1. A Palette with a referenced Palette category is exported while a Background also exists.
2. The produced ZIP is decoded through the project's ZIP decoder.
3. The archive contains only the Palette and its required category, never the Background.
4. Only the exported Palette's recent event is included.
5. The live library's records/category relationship remain unchanged.
6. When the file save adapter rejects with `download permission denied`, dispatch resolves with warning feedback (not a rejected promise) and `ZIP_EXPORT_FAILED` is recorded.

A separate `action.library.export` integration test invokes the export wizard with only one Palette selected. `selectLibraryExportRecords()` automatically includes its required category, excludes other items/types and includes only that Palette's recents in the resulting ZIP.

**Targeted runtime outcome:** all three export checks passed:
- object export with category/type isolation;
- export wizard selection with automatic category dependency;
- rejected save converted to warning and activity-log failure.

Strict TypeScript checks for source and integration tests passed.

### 44.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `40a4db6046fe50c24204dcdb4269ec8c73132703`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Six files changed; 955 additions / 24 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48715372336` and `48715372310`; both ended `action_required` and no job ran.
- Full Vitest/check:full, CI/Package, official merge and installer rebuild remain pending.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback P1 fix | IMPLEMENTED IN PR #39; mixed-bundle readback verified |
| Partial import warning P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Object/category/selection export save-failure handling | IMPLEMENTED IN PR #39; UI runtime verified |
| Library export wizard category dependency/type isolation | UI integration test and runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining ZIP edge cases and recovery testing, then resume W1/W2 requirement atomization and real Obsidian Desktop integration.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 45. Nested ZIP archive failures: typed results, recoverable sibling selection

**Workstream:** W6 — Stage 7 nested ZIP inspection / selection and archive-depth validation.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 45.1 Existing nested ZIP protection rechecked

The current ZIP implementation already enforces:
- maximum nesting depth: 3;
- per-archive size: 50 MiB;
- per-entry uncompressed size: 16 MiB;
- total uncompressed nested archive tree: 150 MiB;
- nested ZIP memory budget: 32 MiB;
- total entry count: 10,000;
- strict path/name checks, duplicate-path rejection, checksum and declared-size validation;
- shared `ZipImportBudget` across nested archive decoding.

Existing unit tests already verify shared nested budgets, inner archive extraction, depth 3 and rejection beyond that depth, oversized individual nested archive and aggregate nested archive payloads.

### 45.2 Nested open error handling reviewed

`openNestedLibraryZip(parent, path)` returns a typed `Promise<ParsedZipPackage | ZipPackageError>`:
- missing path produces `ZIP_NESTED_MISSING`;
- archive decoding errors are returned as typed ZIP failures by `decodeLibraryZip`;
- successful nested decode increments depth and uses the same shared budget.

The Obsidian `NestedZipBrowserModal` consumes the resolved result: it clears its opening state, displays the failure code/message, or pushes the valid child archive onto its navigation stack. No unhandled rejected-promise path was reproduced for malformed nested input; no product-code change was justified by this pass.

### 45.3 Added regression test

Added to `tests/unit/persistence/zip-container.test.ts`:
1. Build an outer ZIP with one malformed nested ZIP and one valid nested ZIP.
2. Opening a nonexistent child returns `ZIP_NESTED_MISSING`.
3. Opening the malformed child returns `ZIP_END`.
4. The valid sibling remains openable after both failures and returns the expected package at depth 2.

This checks that failed child selection returns a typed failure and does not prevent subsequent valid nested archive selection.

**Runtime outcome:** PASS — `PASS nested ZIP: missing/broken child returns typed error; valid sibling remains readable`.

**Strict type checks:** source TypeScript PASS; test TypeScript PASS. This is a focused runtime/typecheck, not a Vitest run or real Obsidian Desktop modal E2E.

### 45.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `75e0d3690ef922f7e9ee2aeb2cedd52ce12f7ce5`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Seven files changed; 985 additions / 24 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48715649129` and `48715649171`; both ended `action_required`, no test/build/package job executed.
- Full Vitest/check:full, CI/Package, official merge and installer rebuild remain pending.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback P1 fix | IMPLEMENTED IN PR #39; mixed-bundle readback verified |
| Partial import warning P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection after mixed import | UI test + runtime verified |
| Nested ZIP missing/malformed child handling | typed failure + valid sibling test added; runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining W6 conflict/cancellation/recovery cases, then resume W1/W2 requirement atomization and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 46. Discrete import dialog failures: warning feedback, retry and cancellation safety

**Workstream:** W6 — Stage 7 discrete import action pipeline (inspect → choose entries → resolve conflict → commit/cancel).  
**Finding severity:** P2 — several rejected dialog promises could escape the dispatcher instead of returning an action warning.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 46.1 Defect confirmed

A source read of the registered UI actions found four asynchronous file-dialog calls not protected by a local error boundary:
1. `action.import.inspect` awaited `fileIO.pickZipFile()` before entering its `try/catch`.
2. `action.import.choose-entries` awaited `reviewImportEntries()` without a catch.
3. `action.import.resolve-conflict` awaited `reviewConflicts()` without a catch.
4. `action.import.commit` awaited `chooseImportMode()` without a catch.

If any adapter promise rejected (system picker failure, modal error, host exception), the rejected handler promise escaped `ActionDispatcher`; the caller did not receive normal `ActionFeedback`. This was inconsistent with the adjacent `runScopedImport` path, which already wraps its file-picker and modal operations in a catch boundary.

### 46.2 Fix submitted in PR #39

The file-picker invocation is now inside the inspect action's `try/catch`. Entry-selection, conflict-resolution and mode-selection dialogs each have their own error boundary. They return warning feedback carrying the underlying error text and explicitly state that nothing was committed.

The import operation is retained after selection/conflict/mode dialog failure, so the owner can retry that specific step or cancel. No commit is attempted when the mode chooser rejects.

### 46.3 Five UI-action regression tests

Added in `tests/integration/stage7-import-pipeline.test.ts`:
1. File picker rejects during inspect → warning feedback, existing library snapshot unchanged.
2. Entry-selection modal rejects → warning; a subsequent explicit selection and commit succeeds.
3. Conflict-resolution modal rejects → warning; existing library snapshot remains unchanged; a subsequent explicit `skip` resolution succeeds.
4. Merge/replace mode modal rejects → warning; no records imported; a subsequent explicit merge retry succeeds.
5. Explicit `action.import.cancel` after inspect → library remains unchanged; a subsequent commit attempt is refused because the active import intent was cleared.

### 46.4 Runtime and typecheck results

Focused runtime execution against the actual registered UI dispatcher passed all five cases:
- picker failure warning / no mutation;
- selection-dialog failure and successful retry;
- conflict-dialog failure and explicit recovery;
- mode-dialog failure, no commit and explicit retry;
- explicit cancel, no mutation and later commit refusal.

Strict TypeScript source check: PASS.  
Strict TypeScript integration-test check: PASS.  
Full Vitest / `check:full`: NOT RUN; local npm registry access remains unavailable.  
Real Obsidian Desktop UI modal E2E: NOT RUN; the focused tests use the project UI runtime and injected file adapter.

### 46.5 Latest PR and CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `5e90f5622f3846dacfb417f9c4bcf829e34e0829`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Seven files changed; 1,223 additions / 53 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48715929523` and `48715929530`; both ended `action_required`. No test/build/package job executed; repository approval is still required.
- Full Vitest/check:full, CI/Package, official merge and installer rebuild remain pending.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity P1 fix | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback P1 fix | IMPLEMENTED IN PR #39; mixed-bundle readback verified |
| Partial import warning P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback P2 fix | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection after mixed import | UI test + runtime verified |
| Nested ZIP missing/malformed child handling | typed failure + valid sibling test; runtime verified |
| Discrete import picker/modal rejection and cancellation | five UI-action tests + runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining W6 crash/restart recovery and conflict permutations, then resume W1/W2 requirement atomization and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 47. Interrupted import: persisted recovery point and journal verified across fresh-session reload

**Workstream:** W6 — Stage 7 interrupted import recovery / durable restart state.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 47.1 Cross-session recovery scenario added

The previous startup-recovery unit tests proved the pure rollback function, and Stage 7 persistence tests separately proved journal/recovery-point envelope serialization. This test now joins the complete persistence boundary:
1. Create a durable baseline Palette.
2. Create and persist a pre-import recovery backup plus a `started` `package.import` journal entry and import intent.
3. Simulate an interrupted incremental import by adding a partial Palette and progress update.
4. Persist the partial state to plugin-data, then load it into a fresh `MemoryLibraryRepository`.
5. Hydrate a fresh `OperationJournal` from the saved envelope.
6. Call `recoverInterruptedImport()` with the loaded recovery point.
7. Verify the partial mutation is removed, the journal becomes `rolled_back`, and the saved import intent is returned for explicit resume only.
8. Persist the recovered session in a new generation with the recovery point cleared.
9. Load the plugin-data envelope independently again and verify the baseline record, cleared recovery point, no incomplete journal entries and retained resumable intent.

### 47.2 Observed result

**Runtime:** PASS — recovery point and started journal survive serialization; partial import is rolled back after fresh-session load; the journal is finalized; recovery point clears durably; import intent remains resumable but is not executed automatically.

**Strict TypeScript:** source PASS; integration test PASS.

This is an isolated host-adapter/fresh-session recovery test, not a real Obsidian Desktop reload or full Vitest run. Full Vitest/check:full remains NOT RUN due unavailable npm registry access.

### 47.3 Latest PR checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `a7ab18e1de00c308188da5cdd212fa971ff17ef7`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Eight files changed; 1,436 additions / 58 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48716382530` and `48716382532`; both ended `action_required` and no job executed.

**Stage 7 remains PARTIAL / NOT CERTIFIED.**

---

## 48. Explicit empty import selection must never fall back to select-all

**Workstream:** W6 — Stage 7 discrete import selection / no unintended import invariant.  
**Finding severity:** P1 — explicit deselection of every entry silently fell back to importing all records.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 48.1 P1 defect reproduced through registered UI actions

The discrete import workflow stored an empty `selectedKeys` array both when the user had not yet made a selection and when the user explicitly selected zero records. At commit, the code treated every empty array as “selection not set” and substituted every record in the inspected package.

Reproduction through the registered dispatcher:
- inspect a ZIP containing one Palette;
- dispatch `action.import.choose-entries` with `selectedKeys: []`;
- the action reports `Import entries chosen: 0 of 1`;
- dispatch `action.import.commit` with mode `merge`;
- before fix, it returned success and imported the Palette despite the explicit empty selection.

### 48.2 Fix submitted in PR #39

The import operation now records two additional states:
- `selectionConfirmed`: distinguishes “selection was never completed” from a deliberate empty selection;
- `selectionFailed`: records rejected modal/invalid selection attempts that must be retried before commit.

Commit behavior:
- selection never started: retain the existing default-all behavior;
- selection explicitly completed with zero records: return warning `No package records selected; nothing was committed`;
- selection dialog cancelled: treat as an explicitly empty selection, never select-all;
- selection modal rejects or unknown record IDs are supplied: block commit until selection is successfully retried or import is cancelled;
- valid subsequent selection resets the failure state and can proceed normally.

This avoids replacing a user-confirmed empty set with a full archive import.

### 48.3 Added regression tests and runtime evidence

Added UI-action tests for:
1. Explicit `selectedKeys: []` → warning on commit, zero imported records.
2. Entry-selection modal returns `null` → warning, zero imported records.
3. Invalid entry ID → commit blocked until a valid selection is explicitly supplied.
4. Entry-selection modal throws → commit blocked; a valid retry followed by commit succeeds.

**Before-fix runtime:** reproduced unintended import-all (one record imported despite 0 selected).

**After-fix runtime:** PASS — explicit empty selection imports zero; cancelled modal imports zero; invalid selection blocks commit until retry; valid retry imports only the selected entry.

**Strict TypeScript:** source PASS; integration test PASS. Full Vitest/check:full remains NOT RUN pending registry access.

### 48.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `a7ab18e1de00c308188da5cdd212fa971ff17ef7`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Eight files changed; 1,436 additions / 58 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48716382530` and `48716382532`; both ended `action_required`. No test/build/package job executed.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation handling | five UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 conflict/cancellation/recovery permutations and then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 49. Partial import commit is one-shot: prevent replay after durable partial results

**Workstream:** W6 — Stage 7 best-effort partial import / duplicate-commit prevention.  
**Finding severity:** P1 — a partially persisted best-effort transaction could be submitted again using the same inspected intent.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 49.1 Defect reproduced through the registered UI action

The discrete import state had a `committed` flag, but `action.import.commit` set it only when the commit feedback tone was `success`.

Best-effort imports can persist one or more successful records while another selected record fails (for example, because a selected destination category no longer exists). Such an operation correctly returns warning feedback, but its durable subset has already been saved. Before the fix, the same inspected operation remained eligible for a second commit.

The reproduced setup:
- ZIP contains one Palette category and one Palette referencing it.
- Selection includes both records.
- The Palette has a stale/missing destination category ID.
- First commit persists the category and returns partial-result warning for the Palette.
- A second commit against the same inspection was previously accepted and re-ran the import operation.

### 49.2 Fix submitted in PR #39

The discrete action now marks the inspected operation `committed = true` immediately after `commitPreparedImport()` resolves, regardless of whether the result feedback is success or warning.

Rationale:
- the transaction function has already reached its durable commit/partial-result handling;
- reusing the original inspection after that point would replay a stale intent against a changed library;
- a retry must re-inspect the archive and rebuild its preview, conflict set and selection against the new authoritative state.

Dialog failures that occur **before** the durable commit attempt remain retryable and do not consume the inspection. Storage/persistence failures still return their warning; the commit attempt is nevertheless one-shot.

### 49.3 Regression scenario and observed result

Added to `tests/integration/stage7-import-pipeline.test.ts`:
1. Build ZIP with Palette category + Palette.
2. Return selected keys for both and a deliberately missing Palette destination category.
3. First commit returns `Import partially completed`; the category is saved and the Palette is not.
4. Call `reloadFromHost()`; assert the partial committed state is authoritative.
5. Call commit again with the same inspection; assert warning `already committed` and exact snapshot equality.

**Focused runtime result: PASS**
- First commit: warning; category remains; Palette rejected.
- Authoritative reload: PASS; snapshot unchanged.
- Second commit: warning “This inspected package was already committed; run import inspect again for a new import”.
- No second transaction replay; the post-first-commit snapshot remains unchanged.

**Strict TypeScript checks:**
- `tsc --noEmit -p tsconfig-source-check.json`: PASS.
- `tsc --noEmit -p tsconfig-test-check.json`: PASS.

These are focused typechecks and a UI-runtime reproduction, not a Vitest run or full `check:full`.

### 49.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `b240bea4105d372d988c96d2dac98e86b1ac0ab0`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Eight files changed; 1,494 additions / 59 deletions.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48716640057` and `48716640204`; both ended `action_required`. No test/build/package job executed; maintainer approval remains pending.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import duplicate-commit prevention | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation | UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 conflict/cancellation/recovery permutations and then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 50. Validate selection and conflict-resolution modal payloads before allowing commit

**Workstream:** W6 — Stage 7 discrete import wizard / modal adapter payload validation.  
**Finding severity:** P1 — unvalidated modal results could select non-existent package records or apply untrusted conflict actions.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 50.1 Source audit finding

The discrete import workflow validated `selectedKeys` supplied through Action input, but the result from `fileIO.reviewImportEntries()` was previously copied directly into import state. It did not independently verify:
- every selected record key belongs to the inspected package;
- category destination mapping keys refer to selected Palette/Background items;
- category destination values are `null` or string values.

Similarly, the result returned by `fileIO.reviewConflicts()` was accepted without runtime validation, despite crossing an async UI adapter boundary. The import operation therefore relied solely on compile-time types for data returned at runtime.

### 50.2 Fix submitted in PR #39

The modal payload is now validated before it is committed into the operation state:
- selected IDs must be strings and exist in the inspected package;
- destination-map entries must reference selected Palette/Background records and have valid destination value types;
- conflict keys must belong to the inspected conflict set;
- conflict actions must be exactly `skip`, `replace` or `duplicate`.

A malformed result sets a failed selection or failed conflict-resolution flag. Commit is refused until the user repeats the step with valid values or cancels the import. Valid subsequent input clears the failed flag.

### 50.3 Regression tests and runtime evidence

Added UI-action integration tests:
1. Unknown selected record ID returned by the selection modal → warning, commit blocked, target library unchanged.
2. Category destination entry for a non-selected record → warning, commit blocked, no import.
3. Invalid action returned by conflict modal → warning, commit blocked, no mutation; valid explicit `skip` retry clears the failure and lets the commit finish.

**Focused runtime result:** PASS for all three cases.

**Strict TypeScript:**
- `tsc --noEmit -p tsconfig-source-check.json`: PASS.
- `tsc --noEmit -p tsconfig-test-check.json`: PASS.

These are focused UI-runtime and typecheck results; full Vitest and real Obsidian Desktop modal E2E remain NOT RUN.

### 50.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `c91f6d46f8bacad3eec52bb4d00833477b6015f5`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Eight files changed; latest additions/deletions reported in PR metadata.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48716990203` and `48716990111`; both ended `action_required`. No test/build/package job executed.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import one-shot commit | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation | UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Selection/conflict modal payload validation | P1 fix + runtime tests verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 conflict/cancellation/recovery permutations and then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 51. A new Inspect invalidates previous uncommitted import state

**Workstream:** W6 — Stage 7 discrete import inspection state / stale-intent prevention.  
**Finding severity:** P1 — cancelling or failing a new inspection could leave an older ZIP intent active and commit-ready.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 51.1 Reproduced stale import intent

The discrete workflow stores one active `importOperation` between inspect, choose entries, conflict resolution and commit.

Before the fix, starting a second `action.import.inspect` did not invalidate a previously inspected but uncommitted operation until a new package had been fully decoded and previewed. If the second picker, ZIP decoder or nested-archive dialog failed/cancelled, the previous import operation remained in memory.

A subsequent `action.import.commit` could therefore apply the first ZIP even though the latest Inspect attempt had been cancelled.

### 51.2 Fix submitted in PR #39

At the start of every valid Stage 7 `action.import.inspect`, the action now sets `importOperation = null` before entering the async picker/decode/nested archive workflow.

Result:
- new inspection starts → previous uncommitted import intent is invalidated;
- picker failure or cancellation → no previous intent remains;
- malformed ZIP → no previous intent remains;
- nested archive inspection cancellation → no previous intent remains;
- new valid inspection completes → only that new package becomes active.

This does not affect a durable transaction already attempted: such an intent is already marked committed and still requires a new Inspect for another import.

### 51.3 Regression scenario and result

Added to `tests/integration/stage7-import-pipeline.test.ts`:
1. First inspection reads ZIP A and selects its Palette record.
2. Second inspection reads ZIP B but the nested-archive adapter returns `null`.
3. Second inspect returns warning `Nested archive inspection cancelled`.
4. A subsequent commit attempt is refused with `Run import inspect first`.
5. Target library remains empty; ZIP A is not applied and ZIP B was never accepted.

**Focused UI-runtime result:** PASS — stale import intent invalidated and no data imported.

**Strict TypeScript:**
- `tsc --noEmit -p tsconfig-source-check.json`: PASS.
- `tsc --noEmit -p tsconfig-test-check.json`: PASS.

Additional combined runtime checks after this change also passed:
- malformed selection modal IDs and unrelated category destination keys are rejected;
- invalid conflict actions are rejected and commit is blocked until a valid resolution is retried;
- explicit empty selection refuses commit;
- cancelled selection modal imports zero records;
- invalid selection retries import only the explicitly selected record.

These are focused runtime/typecheck checks, not full Vitest or real Obsidian Desktop E2E.

### 51.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Latest exact head: `1735044ae8278b3a9a85db4ca02eb6831d27e29c`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Eight files changed; latest PR additions/deletions reported by GitHub.
- OPEN / DRAFT / NOT MERGED.
- Latest exact-head Actions runs: `48717306492` and `48717306497`; both ended `action_required`. No test/build/package job executed.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import one-shot commit | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation | UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Selection/conflict modal payload validation | P1 fix + runtime verified |
| Stale import intent invalidation on new Inspect | P1 fix + runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | BLOCKED: GitHub Actions `action_required` |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 crash/cancellation/conflict permutations, then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 52. Serialize import UI state transitions and protect asynchronous dialogs from races

**Workstream:** W6 — Stage 7 discrete import action concurrency / state-machine safety.  
**Finding severity:** P1 — overlapping modal/commit actions could race against the mutable in-memory import intent.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, base SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 52.1 Race conditions found

The discrete import workflow spans several asynchronous actions and stores state in a mutable `importOperation` variable. The dispatcher invokes handlers asynchronously without serializing them.

Two race classes were confirmed:
1. While the entry-selection modal was awaiting its result, another Commit could execute with the default selection (before the user had confirmed one). Cancel/new Inspect could also replace the global operation before the old modal resolved, and the old handler could write its result into the new operation.
2. While the merge/replace mode chooser was open, another Commit, Cancel or Inspect could act on the same operation before the first Commit had selected a mode and entered the durable transaction.

### 52.2 Fix submitted in PR #39

Added explicit pending-state flags to the import operation:
- `selectionPending`;
- `conflictResolutionPending`;
- `commitPending`;
and a closure-level `importInspectionInProgress` guard.

Behavior:
- overlapping Inspect operations are refused;
- Inspect is blocked while a durable commit is pending;
- Commit is blocked while entry/conflict dialogs are open;
- selection and conflict modals cannot overlap each other;
- each modal captures the operation object and verifies identity after `await`; if Cancel/new Inspect replaced it, the late result is discarded;
- Commit claims `commitPending` before opening the mode chooser and holds it through the durable transaction;
- duplicate Commit, Cancel and Inspect are blocked while that flag is active;
- all error/cancel/unresolved-conflict paths release the pending flag; transaction completion releases it in `finally`;
- invalid runtime mode values other than `merge` and `replace` are refused.

### 52.3 UI-action regression coverage and runtime evidence

Added focused integration tests:
1. Open entry-selection modal → Commit is blocked → explicit Cancel clears the operation → late modal resolution is discarded → no record imported.
2. Open merge/replace mode chooser through Commit → duplicate Commit, Cancel and Inspect are blocked → resolve mode → exactly one import completes.
3. A mode adapter returning invalid string `replace-all` produces warning and commits nothing.

Combined with prior Stage 7 checks, the focused runtime scripts were re-run after these changes:
- modal payload validation: invalid selected IDs, foreign category destination keys and invalid conflict actions are refused;
- import dialog rejection/cancellation and explicit retry;
- explicit empty selection and invalid selection block commit;
- stale import intent cleared after a newer Inspect is cancelled;
- partial durable import is one-shot and cannot be replayed;
- entry-selection / mode dialog concurrency locks behave as expected;
- mixed bundle authoritative reload and catalog projection;
- backup restore, commit-marker rollback and fresh-session interrupted-import recovery;
- nested ZIP malformed/missing child failures and valid sibling selection;
- export category/type isolation and save-failure warning.

Strict TypeScript source and integration-test checks pass:
`tsc --noEmit -p tsconfig-source-check.json` and `tsc --noEmit -p tsconfig-test-check.json`.

These are focused runtime/typecheck results, not a full Vitest run or real Obsidian Desktop modal E2E.

### 52.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Exact PR head: `7f195a7f5668f3ba45e3972a9a6c684e3814e2bc`.
- Base SHA: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- State: `open`; draft: `true`; merged: `false`; mergeable: `true`.
- Changed files: 8; additions: 1892; deletions: 73.
- Latest Actions for this exact head: `48717941305`: completed/action_required; `48717941371`: completed/action_required.
- CI is not considered passing unless the exact-head CI and Package jobs complete successfully. Current workflow runs with conclusion `action_required` have no test/package result and require repository maintainer approval.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import one-shot commit | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation | UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Selection/conflict modal payload validation | P1 fix + runtime verified |
| Stale import intent invalidation on new Inspect | P1 fix + runtime verified |
| Overlapping modal/commit race guards | P1 fix + runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | NOT VERIFIED / approval gate |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining Stage 7 crash/cancellation/conflict permutations, then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 53. Serialize backup restore and block overlapping backup operations

**Workstream:** W6 — Stage 7 backup restore state transition / concurrency safety.  
**Finding severity:** P1 — concurrent restore operations could overlap on one mutable library and recovery envelope.  
**Product base:** `MyFajr/2esds:delivery/android-installable`, base SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 53.1 Race found

`action.backup.restore.commit` had no in-flight guard. A second Restore action could be dispatched while the first one was awaiting persistence of its pre-restore recovery point. Restore/Inspect, Backup/Create or backup cancel could also be dispatched during the same transition.

The restore flow spans multiple awaits:
1. create a pre-restore recovery artifact;
2. persist the recovery point;
3. apply the selected backup;
4. persist the restored snapshot;
5. write and verify the commit marker;
6. if commit marker fails, rollback and persist the pre-restore snapshot.

Overlapping this sequence could make two restore operations compete for the same library/recovery point.

### 53.2 Fix submitted in PR #39

Added a closure-level `backupRestorePending` guard to the registered backup actions:
- duplicate Restore is refused while the first Restore is active;
- Restore/Inspect is refused until the active restore completes;
- Backup/Create is refused while a restore is in progress;
- backup cancel is refused while a restore is in progress;
- the guard is released in a `finally` block for both success and failure;
- unexpected rejected promises are converted to warning feedback; because the persistence outcome may be uncertain, the session is marked unhealthy and the user is told to reload before editing.

### 53.3 Regression test and runtime evidence

Added an integration test that uses a deferred `PluginDataHost.saveData()`:
1. Create a valid backup and a newer live library state.
2. Start Restore and deliberately hold the pre-restore recovery-point write.
3. While Restore is pending, dispatch another Restore, Restore/Inspect, Backup/Create and backup cancel.
4. Release the blocked save and wait for all actions.
5. Verify the first Restore succeeds, all competing actions return warning, the restored library matches the backup snapshot and the session remains healthy.

**Focused runtime:** PASS — all competing actions refused while recovery save is pending; first restore completes; final library contains only the backup's baseline Palette.

**Strict TypeScript:**
- `tsc --noEmit -p tsconfig-source-check.json`: PASS.
- `tsc --noEmit -p tsconfig-test-check.json`: PASS.

These are focused runtime/typecheck checks, not a full Vitest run or real Obsidian Desktop E2E.

### 53.4 Latest PR / CI checkpoint

- Draft PR: [#39 — Stage 7 scoped import and backup integrity fixes](https://github.com/MyFajr/2esds/pull/39).
- Exact PR head: `398922eb2c33d8e990d86e9cbf65a673c6f81978`.
- Base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- State: `open`; draft: `true`; merged: `false`; mergeable: `true`.
- Changed files: 8; additions: 1965; deletions: 73.
- Latest exact-head Actions: `48718825109`: completed/action_required; `48718824898`: completed/action_required.
- Any `action_required` conclusion means no test/build/package result has been produced; repository maintainer approval is still required.

| Item | Status |
|---|---|
| Scoped ZIP replace P0 fix | IMPLEMENTED IN PR #39; CI PENDING |
| Typed import wizard scope | IMPLEMENTED IN PR #39; runtime verified |
| Backup history integrity | IMPLEMENTED IN PR #39; runtime verified |
| Backup restore concurrency guard | IMPLEMENTED IN PR #39; runtime verified |
| Provenance/category hash readback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import warning feedback | IMPLEMENTED IN PR #39; runtime verified |
| Partial import one-shot commit | IMPLEMENTED IN PR #39; runtime verified |
| ZIP export error feedback | IMPLEMENTED IN PR #39; runtime verified |
| Background catalog projection | UI test + runtime verified |
| Nested ZIP malformed/missing child handling | typed failures + valid sibling test verified |
| Import dialog failure/cancellation | UI tests + runtime verified |
| Fresh-session interrupted-import recovery | durable envelope round-trip + rollback verified |
| Empty/invalid import selection safety | P1 fix + regression tests/runtime verified |
| Selection/conflict modal payload validation | P1 fix + runtime verified |
| Stale import intent invalidation on new Inspect | P1 fix + runtime verified |
| Import/commit concurrency guards | UI tests + runtime verified |
| Full Vitest / check:full | NOT RUN |
| Exact-head CI / Package | NOT VERIFIED / approval gate |
| PR merge / official delivery integration | NOT DONE |
| Stage 7 overall | PARTIAL / NOT CERTIFIED |
| Master Stage 1–7 overall | NOT CERTIFIED |

**Next actions:** obtain maintainer approval for PR #39 Actions; run exact-head CI and Package; fix failures before merge. Continue remaining restore/recovery/failure permutations, then resume W1/W2 atomic requirement reconciliation and real Obsidian Desktop integration proof.

**No full Stage 7 or Stage 1–7 completion is claimed.**



---

## 38. Адаптивное разбиение выполнения на checkpoint-процессы — 2026-12-11

Исполнение единого мастер-ТЗ ведётся крупными процессами с обязательным дроблением на законченные подпроцессы. Ориентиры: Process 1 — около 20%, Process 2 (Stage 1–4) — около 25%, Process 3 (Stage 5–6) — около 25%, Process 4 (Stage 7 + Desktop E2E + финальная регрессия) — около 30%. Это оценка распределения работы, не критерий готовности и не срок.

Если процесс/подпроцесс получается слишком большим, он заранее разбивается на 2A/2B или 4A–4F. Количество checkpoint-ов не фиксировано. Каждый завершённый подпроцесс обязан завершаться:
1. exact-SHA status re-read;
2. targeted tests и соответствующими более широкими проверками;
3. записью изменённых файлов, commit/PR, тестов, CI/Package, evidence и блокеров;
4. readback-проверкой обновлённого execution report и MASTER HANDOFF;
5. указанием следующего конкретного шага.

Не использовать проценты вместо атомарных requirement statuses. Не переносить результаты со старых SHA. При остановке сначала фиксировать точку восстановления; не делать вид, что незапущенная проверка прошла.

**Актуальная операционная разбивка и checkpoint Process 1:** [2ESDS_ADAPTIVE_EXECUTION_PLAN_AND_PROCESS_1_CHECKPOINT_2026-12-11.md](../EXECUTION_REPORTS/2ESDS_ADAPTIVE_EXECUTION_PLAN_AND_PROCESS_1_CHECKPOINT_2026-12-11.md).

Статус Process 1: DONE. Process 2A — NEXT. Полный master scope остаётся открытым; Stage 1–7 не сертифицированы.


---

## 39. Process 2A-1 — source intake and initial Stage 1–2 atomization checkpoint (2026-12-11)

**Checkpoint report:** [2ESDS_PROCESS_2A_1_SOURCE_INTAKE_STAGE1_2_CHECKPOINT_2026-12-11.md](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_1_SOURCE_INTAKE_STAGE1_2_CHECKPOINT_2026-12-11.md).

**Published supporting artifacts:**
- [Source inventory classification addendum](../INTEGRATION_AUDIT/STAGE_1_7_SOURCE_INVENTORY_CLASSIFICATION_ADDENDUM_2026-12-11.md).
- [Initial Stage 1–2 atomic matrix](../INTEGRATION_AUDIT/STAGE_1_2_ATOMIC_REQUIREMENTS_MATRIX_PROCESS_2A_2026-12-11.md).

### 39.1 Verified live source state

- Historical inventory snapshot: 236 unique paths, blob SHA `96c8b4dcc0621f0abc2573f9be0ea157ef889aae`.
- Live `MyFajr/TZ:main`: commit `b010edfcd117493e09badc695345295bafbff60e`, tree `77b148ea526782bd19221f3bdcabe05fb9626f45`, 237 files under `2ESDS/`.
- Additional 237th file: `CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md`, blob `6877b4facb363de8b414e2dc3af258da869485d5`.
- This is a snapshot delta, not a retroactive correction of the 236-row historical inventory.

### 39.2 Exact product baseline revalidation

- `MyFajr/2esds:delivery/android-installable` HEAD `11b0c3b683bafc0e26bb9038f0539a0cc0334743`, version 0.1.3.
- Exact-head CI run `48545220330`: SUCCESS; raw log confirms 98 test files / 1,103 tests passed.
- Exact-head Package run `48545220405`: SUCCESS.
- Stage 2 class registry/parser tests are explicitly visible as passed in the raw CI output. These automated results do not prove Desktop/Android host acceptance.

### 39.3 Scope and status

- Completed: first folder/type inventory breakdown; current 236→237 reconciliation; authority review of AGENTS, ADR-001/002/004 and owner decisions; first mapping of 8 Stage 1 and 8 Stage 2 atoms; exact-SHA CI/Package revalidation.
- Not completed: individual semantic reading/classification of all 237 documents; full Stage 1 dependency/core-purity scan; full Stage 2 primary-spec reconstruction; all cross-stage rows; real-host acceptance.
- Specific source gaps and code audit leads are recorded in the Process 2A-1 report and matrix. Direct `loadData()` and asynchronous unload persistence are leads only, not confirmed defects.
- ADR-002 is ACCEPTED by its 6 December addendum; ADR-004 is ACCEPTED and defines inline scope for the 30 IDs. Historical PROPOSED passages are superseded. No grammar redesign or `:::` is authorized.

**Process 2A-1: DONE.**  
**Process 2A overall: IN PROGRESS.**  
**Next:** Process 2A-2 — full Stage 1 atomization, dependency/import-boundary audit, lifecycle review and complete Plugin storage call-site trace. No Stage 1/2 or Stage 1–7 certification is claimed.


---

## 40. Process 2A-2a — core purity and persistence boundary source review (2026-12-11)

**Execution report:** [2ESDS_PROCESS_2A_2A_CORE_BOUNDARY_AND_STORAGE_REVIEW_2026-12-11.md](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2A_CORE_BOUNDARY_AND_STORAGE_REVIEW_2026-12-11.md).  
**Updated matrix:** [Stage 1–2 atomic matrix, Process 2A](../INTEGRATION_AUDIT/STAGE_1_2_ATOMIC_REQUIREMENTS_MATRIX_PROCESS_2A_2026-12-11.md).

- All 39 current `src/core/**/*.ts` files at product HEAD `11b0c3b...` were scanned. No forbidden Obsidian/Electron/Node/fs/path/DOM/storage/Vault imports or tokens were found; no imports from core to features/app/platform/infrastructure were found.
- This is source-level evidence, not a committed automated regression guard. Full dependency graph/cycle analysis is still OPEN.
- The shared persistence adapter was traced: library and note-assignment writes use the adapter/host queue/readback path. One composition-root direct `this.loadData()` call and fire-and-forget `onunload()` persist remain review leads, not confirmed defects.
- No product files were changed; no new tests were committed. Existing exact-SHA CI/Package results remain those in §§39.2 and Process 2A-1; no new gate was run in this source-only review.
- The Obsidian view wrapper imports the feature renderer/shared UI token. This is recorded for architecture-policy reconciliation, not labelled a violation without proof.

**Process 2A-2a: DONE.**  
**Process 2A overall: IN PROGRESS.**  
**Next:** Process 2A-2b — complete import graph/cycle analysis, verify platform-view/shared-ui boundary, review async unload persistence semantics and finish Stage 1 source atomization. No Stage 1 certification is claimed.
