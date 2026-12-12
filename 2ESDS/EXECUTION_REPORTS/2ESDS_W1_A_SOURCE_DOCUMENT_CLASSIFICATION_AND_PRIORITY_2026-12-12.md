# W1-A — классификация источников проекта 2ESDS и приоритеты

**Дата:** 2026-12-12  
**Task ID:** 2ESDS-W1-A-SOURCE-DOCUMENT-CLASSIFICATION-2026-12-12  
**Статус:** COMPLETE — file-level classification of the live 237-document `2ESDS/` tree; W1-B is NOT STARTED.  
**Отчётный репозиторий:** [saxaravgl-creator/Vloge](https://github.com/saxaravgl-creator/Vloge)  
**Канонический источник требований:** [MyFajr/TZ](https://github.com/MyFajr/TZ)

---

## 1. Что охватывает этот checkpoint

W1-A классифицирует все файлы текущего каталога `MyFajr/TZ/2ESDS/` по роли в проекте, авторитетности и приоритету для следующей атомизации требований. Это **не** построчное чтение всех 237 файлов и не матрица соответствия требованиям. Для каждого файла зафиксированы путь, размер, точный Git blob SHA и категория использования. Для контролирующих документов отдельно прочитаны заголовки/начальные разделы и важные блоки; полная атомизация содержания выполняется только в W1-B.

Ничего в продуктовый код, продуктовые ветки, PR, workflow, релизы или пользовательские данные не изменялось. Изменения этого checkpoint относятся только к отчётности/координации.

## 2. Live baseline и полнота инвентаризации

Сверка выполнена по GitHub tree API:

- Репозиторий: `MyFajr/TZ`
- Ветка: `main`
- Commit HEAD: `b010edfcd117493e09badc695345295bafbff60e`
- Root tree SHA: `77b148ea526782bd19221f3bdcabe05fb9626f45`
- Полученный recursive tree: `truncated=false`
- Файловых blob в `2ESDS/`: **237**
- Расхождение с подтверждённым W0-B счётчиком: **0**

### Разбивка по каталогам первого уровня

| Раздел | Файлов |
| CONTINUATION_TASKS | 11 |
| EXECUTION_REPORTS | 43 |
| EXECUTION_TASKS | 4 |
| HANDOFF | 3 |
| INTEGRATION_AUDIT | 18 |
| ROOT | 43 |
| STAGE_5 | 16 |
| STAGE_6 | 72 |
| STAGE_7 | 26 |
| Testing | 1 |
| **Всего** | **237** |

### Приоритеты

- **P0 — действующее управление:** активное owner-authorized Stage 1–7 execution task и его обязательное дополнение от 10 декабря. Приоритет операционного выполнения, не источник новых продуктовых требований.
- **P1 — нормативная основа:** актуальные owner-approved продуктовые решения, первичные спецификации Stage 1–7, ADR/архитектурные контракты и Stage 5 design baseline.
- **P2 — доказательства и уточняющие материалы:** матрицы traceability, audits/findings, QA protocols, research, архитектурные планы и недавние отчёты. Важны для обнаружения gaps, но любое утверждение о текущем коде перепроверяется на exact live SHA.
- **P3 — исторический архив:** старые continuation prompts, waves, checkpoints, handoffs, контекстные сводки и отчёты. Историю сохраняем, но старые статусы READY/PASS/CLOSED не переносим в текущий статус без revalidation.

### Сводка классификации 237 файлов

| Класс | Количество |
|---|---:|
| ACTIVE_EXECUTION_POLICY | 1 |
| ACTIVE_EXECUTION_TASK | 1 |
| AUDIT_TRACEABILITY_ARTIFACT | 5 |
| CONTEXT_CHANGELOG_ARCHIVE | 1 |
| CROSS_CUTTING_AUDIT_REFERENCE | 3 |
| HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | 9 |
| HISTORICAL_CONTINUATION_TASK | 10 |
| HISTORICAL_EXECUTION_EVIDENCE | 17 |
| HISTORICAL_EXECUTION_TASK | 3 |
| HISTORICAL_HANDOFF | 4 |
| HISTORICAL_PROJECT_REPORT | 2 |
| HISTORICAL_REMAINDER_AUDIT | 6 |
| HISTORICAL_TASK_OR_EXECUTION_REPORT | 12 |
| LEGACY_CONTEXT_OR_AGENT_GUIDE | 3 |
| OWNER_ACCEPTANCE_CHECKLIST | 5 |
| OWNER_ACCEPTED_PRODUCT_BASELINE | 1 |
| OWNER_GOVERNANCE_REGISTER | 1 |
| RECENT_EXECUTION_EVIDENCE | 26 |
| ROOT_CONTEXT_OR_EVIDENCE | 2 |
| STAGE_4_NORMATIVE_SPEC | 1 |
| STAGE_5_DESIGN_REQUIREMENT | 10 |
| STAGE_5_WIREFRAME | 6 |
| STAGE_6_AUDIT_EVIDENCE | 23 |
| STAGE_6_HISTORICAL_EXECUTION_TASK | 1 |
| STAGE_6_HISTORICAL_WAVE_MATERIAL | 22 |
| STAGE_6_NORMATIVE_SPEC | 13 |
| STAGE_6_PLAN_AND_INDEX | 2 |
| STAGE_6_PLANNING_TRACEABILITY | 6 |
| STAGE_7_AUDIT_EVIDENCE | 2 |
| STAGE_7_HISTORICAL_EXECUTION_TASK | 24 |
| STAGE_AUDIT_EVIDENCE | 13 |
| STALE_CONTEXT_SNAPSHOT | 1 |
| TESTING_REFERENCE | 1 |
| **Всего** | **237** |

| Приоритет | Количество |
|---|---:|
| P0 | 2 |
| P1 | 32 |
| P2 | 95 |
| P3 | 108 |
| **Всего** | **237** |

## 3. Иерархия источников для W1-B

Применять следующий порядок, не смешивая нормативные требования с исполнительской историей:

1. **Текущий живой GitHub state** для commit/tree/PR/CI/package/artifact facts. Не использовать старый SHA или зелёный запуск как доказательство другого HEAD.
2. **Последнее явное решение владельца** и актуальные owner-approved решения/ограничения. Если позднее решение прямо supersedes старое, сохранить историю, но использовать новую формулировку в действующем контракте.
3. **Активное полное execution task от 2026-12-10** — оно заменяет операционный resume-план задачи от 2026-12-09, не удаляет её историю и не отменяет действующие ограничения.
4. **Continuation instruction от 2026-12-10** — дополнение к активному task/handoff, но не замена первичных продуктовых спецификаций.
5. **Нормативные спецификации Stage 1–7, принятые ADR и owner-approved product decisions.** Stage 5–7 UX/UI product spec имеет статус OWNER-ACCEPTED / DESIGN BASELINE; это принятие спецификации, а не приёмка реализации Stage 5/6/7.
6. **Матрицы, аудиты и execution reports** — evidence/reference. Каждое техническое утверждение привязывается к точному текущему product SHA и реальному тесту/логу.
7. **Старые handoff/context/checkpoint документы** — навигация и историческая запись, но не источник актуального статуса, если они расходятся с новым W0 checkpoint или live GitHub.

### Основные выводы по контрольным документам

- Активный полный task: `2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_FULL_UI_INTERACTION_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-10.md`, blob `32df445b30fffb6153662adf5f1cbabf3352f41b`. Это P0. В нём задан полный аудит Stage 1–7, атомарная трассировка и рекурсивное закрытие READY-задач; прежние количества handlers/tests и статусы требуют перепроверки на live baseline.
- Дополнение по автономному исполнению: `2ESDS/CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md`, blob `6877b4facb363de8b414e2dc3af258da869485d5`. Это P0 операционная инструкция, прямо указывающая, что дополняет исходное ТЗ и не заменяет его.
- `STAGE_5_7_UX_UI_PRODUCT_SPEC.md`, blob `a91a413ca96214d7b0fe2650c5b72d4b5df4d42f`, имеет OWNER-ACCEPTED / DESIGN BASELINE. Она задаёт продуктовый контракт; не объявляет Stage 5/6/7 implementation complete.
- `OWNER_DECISION_AND_BACKLOG_REGISTER.md`, blob `4c25b3c62202ab88276363ef24e2bd10e5a2434e`, содержит owner decisions и делегирование, но датирован 7 декабря; читать совместно с более поздними task и W0 handoff.
- `CURRENT_CONTEXT.md`, blob `73ac7e50a706080b8ee29fc3ed0fc866e90b3f9c`, имеет большой исторический журнал, однако его последние видимые checkpoint-записи относятся к 8 декабря. Не считать его текущим оперативным состоянием вместо W0-A/W0-B handoff.
- `CONTEXT_CHANGELOG.md` и прежние handoffs сохраняют историю, но не подтверждают сегодняшнее состояние веток/PR/CI.
- Stage 4 spec, Stage 5 accepted product baseline и Stage 6 specification pack нужно трактовать как разные домены; старые Stage 5–7 taxonomy notes и legacy Stage 6/7 terminology могут относиться к другой системе нумерации. В W1-B называть taxonomy явно.

## 4. Важные источники вне каталога 2ESDS/ — не потерять в W1-B

Счётчик 237 относится строго к каталогу `2ESDS/`, а не ко всему нормативному universe. Live tree `MyFajr/TZ:main` содержит ещё шесть файлов в корне репозитория, напрямую относящихся к Stage 2 / семантическому контракту:

| Путь в MyFajr/TZ:main | Blob SHA | Роль |
|---|---|---|
| `2ESDS_STAGE_2_GROK_MASTER_TASK.md` | `b189f411524c4dde25cd063586d59f0fedffb5a3` | Stage 2 master task; source/implementation brief |
| `2ESDS_STAGE_2_GROK_POST_COMMIT_FULL_INDEPENDENT_AUDIT.md` | `b029cb6f0057aa613761269e3a9073c51656637d` | Stage 2 post-commit independent audit |
| `2ESDS_STAGE_2_MISTRAL_FULL_TECHNICAL_AUDIT.md` | `c21680fb193df1832c0ce2d04f65a043286dae5d` | Stage 2 supplementary technical audit; auditor declared limited independence |
| `2ESDS_STAGE_2_POST_TRANSFER_AUDIT_AND_ACCEPTANCE.md` | `2605b5d78151f200f04238295aa6a27349f66af1` | Stage 2 transfer audit and acceptance supplement |
| `2ESDS_Каталог_семантических_классов_v1.1_утверждённые_определения.md` | `5a180bbd97ec38e0ee97d1edec55f6d27cefe328` | Owner-approved 30 semantic class definitions and five fixed groups |
| `2ESDS_ТЗ_семантические_классы_и_визуальная_система.md` | `d217168750246bc40b1f2028ce706c6e721646cf` | Version 1.2 semantic and visual system specification |

Эти шесть документов не являются частью 237-file inventory и должны быть добавлены отдельными строками в расширенный source register W1-B. Особо сохранить утверждённые 30 semantic IDs и пять групп; не выводить новые ID из старых отчётов.

Помимо TZ, активный task требует читать repository-local instructions и ADR на product baseline `MyFajr/2esds@11b0c3b683bafc0e26bb9038f0539a0cc0334743`. В его дереве обнаружены следующие релевантные документы:

| Product source path | Blob SHA | Назначение |
|---|---|---|
| `AGENTS.md` | `9c720934505137c10ad8ce68ea01d9374a933532` | Repository-level execution instructions |
| `docs/architecture/decisions/001-modular-monolith-and-toolchain.md` | `87a09f520da9ba388614592d7bca013bcef7fe72` | ADR-001 |
| `docs/architecture/decisions/002-semantic-markup-format.md` | `37f7b3257b183314387dcaaf23c279a05d8cb235` | ADR-002 |
| `docs/architecture/decisions/003-durable-undo-redo-and-object-versions.md` | `12a5a357dd3f7bb8569c4bd22f221af72e50ff77` | ADR-003 |
| `docs/architecture/decisions/004-semantic-inline-scope.md` | `843c2ebc2a7b050aa1d4ebb1331054b0e95724b7` | ADR-004 |
| `docs/architecture/decisions/010-callout-color-host-contract.md` | `d0c91334dfdf8e914dd66d967f9969cbf1867122` | ADR-010 |
| `docs/architecture/decisions/011-syntax-highlight-deferred.md` | `1d6e2accf2f58ae21a668cf81c32c4b8dfcc0522` | ADR-011 |
| `docs/architecture/decisions/012-callout-color-version-adaptation.md` | `933c65b1d5f8d31bb7ef00532d596bcbd44308b0` | ADR-012 |
| `docs/architecture/decisions/013-callout-v12-contract-json-names.md` | `ee57d92c03069ba78e956174537f43f2b8a944a5` | ADR-013 |
| `docs/architecture/decisions/014-palette-strict-validator-decision.md` | `2096555006e176e7e8ae64a1d904c65a9c79c590` | ADR-014 |
| `docs/architecture/decisions/015-safe-typed-css-emitter.md` | `5e408f2a2267d48915d16f8d5e1b10ffdc143f13` | ADR-015 |
| `docs/architecture/decisions/016-wcag-contrast-pipeline.md` | `28ee4201c5eae67898c2ea59bc25270a8b2b9a19` | ADR-016 |
| `docs/architecture/decisions/017-effect-budget-adr009-alignment.md` | `a9ccee3646edd060af36213a83e771172faf117e` | ADR-017 |
| `docs/architecture/decisions/018-gallery-findings-reconciliation.md` | `151ce0555fb8945161e196d7a40b8752cb9f45c9` | ADR-018 |
| `docs/architecture/decisions/019-catalog-sort-nine-choices.md` | `30d0c0b69a18730a0652bb98ecd9537ce9673072` | ADR-019 (catalog sort) |
| `docs/architecture/decisions/019-semantic-ids-visual-contract.md` | `1fb00834a1366e07a86873a018668e66029568b2` | ADR-019 (semantic IDs visual contract; duplicate numbering must be resolved) |
| `docs/architecture/decisions/020-palette-traceability-matrix.md` | `b7eb3f198c9c122996b53c121ce28c0f21940ae9` | ADR-020 |
| `docs/architecture/decisions/021-design-system-preview.md` | `61eaf564be8adf71790ad2143e78e10b938a5c9a` | ADR-021 |
| `docs/architecture/decisions/022-modular-boundaries-and-lifecycle.md` | `edabddb689e062cbcd7bf0654b07267df49b2b8b` | ADR-022 (present in baseline even though active task's ADR range ends at 021) |
| `docs/phase-4/owner-decisions.md` | `12403df20e7366678a08f957e33cdcd42d2b4746` | Phase 4 owner decisions |
| `docs/phase-6/G-04-ui-technology-decision.md` | `6c03597fab8c31a94b8cff86f9a02516bcd71df7` | Phase 6 G-04 UI technology decision |

**Open source-register issue:** active task refers to ADR-009 and ADR-010…021. In the inspected canonical product tree, files ADR-001…004 and ADR-010…022 are present; no standalone ADR-009 file and no ADR-005…009 path were found by the filename scan. ADR-017's title mentions alignment with ADR-009. Do not silently assume ADR-009 is absent from every historical/ref path; locate and reconcile its authoritative record during W1-B. Also note two different product files both labelled ADR-019 — the duplicate numbering requires explicit source/decision reconciliation, not arbitrary preference. ADR-022 is present on the inspected product baseline even though active task's named range ends at 021.

## 5. Document family rules and identified traps

1. **Execution task vs requirement:** a task may repeat, operationalize or refine requirements; it is not automatically a new user-visible product requirement. W1-B should map such instructions to the underlying source criterion or tag them as execution procedure.
2. **Report vs fact:** execution reports preserve evidence at the commit and date stated in the report. They do not prove current behavior or current CI.
3. **Matrix vs complete matrix:** the existing Cycle 04 atomic traceability matrix and audit findings are valuable seeds, but cannot be assumed complete or current. W1-B must re-derive the atomic universe from the active task and all normative clauses.
4. **Stage 5 approval vs implementation acceptance:** the product spec is accepted as a design baseline only; this does not certify Stage 5, Stage 6 or Stage 7 completion.
5. **Taxonomy collision:** old technical Stage 6/7 usage and new UX product Stage 5–7 taxonomy are not interchangeable. Every W1-B row must include the taxonomy/document origin.
6. **Runtime evidence:** automated tests, DOM simulation and package PASS cannot be reported as physical Android/Obsidian runtime PASS. Host/device items retain their explicit owner-deferred / NOT VERIFIED status as recorded in current W0 handoff.
7. **Owner-only decisions:** technical implementation may be delegated, but product-semantic changes contrary to accepted contracts need an owner decision. Do not resolve such a conflict silently.
8. **Scope limits:** preserve all current hard constraints, including Stage 8 out of scope, no release/tag, no personal vault/notes/settings/data.json, no modification of approved semantic IDs/groups, independent Palette/Background, table background restrictions, and other constraints in the active task/master handoff.

## 6. File-level classification — all 237 live documents

The classification below is based on the verified live tree path, file family, title/role and readback of controlling documents. It is intentionally conservative: file role/priority is classified here; full content/requirement extraction remains W1-B.

| Source path | Bytes | Git blob SHA | Classification | Priority | Treatment |
|---|---:|---|---|---|---|
| `2ESDS/2ESDS_STAGE_4_RENDERING_ENGINE_IMPLEMENTATION_SPEC.md` | 72540 | `308e1490fe189ba60fb3cb720e0f505146dda841` | STAGE_4_NORMATIVE_SPEC | P1 | Первичная техническая спецификация Stage 4; статус отдельных решений сверять с owner decision/ADR. |
| `2ESDS/AI_HANDOFF_CURRENT_STATUS_2026-12-07.md` | 17146 | `5edb4e4d4fb497a85702161101cafbfd8a45ef7d` | ROOT_CONTEXT_OR_EVIDENCE | P3 | Корневой исторический/контекстный документ; уточнить роль по содержимому в W1-B. |
| `2ESDS/ANDROID_INSTALLABLE_BUILD_MASTER_TASK_2026-12-07.md` | 44268 | `b68629cfa5edd3c086f08f14a58d4909ab530e6a` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/AUTONOMOUS_REMAINDER_AUDIT_REPORT.md` | 14556 | `9cb0f3ea7f94af0d043df4fc3780e937f7877638` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/AUTONOMOUS_REMAINDER_BACKLOG.md` | 10404 | `4493015fa28c80d997e05ba482ac43e662bea653` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/AUTONOMOUS_REMAINING_WORK_FINAL_REPORT_2026-12-07.md` | 14386 | `3c5c1f1b6e6bafff88e15cd5178baac0442eb9ab` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/CHATGPT_PROJECT_INSTRUCTIONS.md` | 8259 | `1133211e1ffca8780e1d253db5caf227506c6b4a` | LEGACY_CONTEXT_OR_AGENT_GUIDE | P3 | Контекстная/агентская инструкция ранних дат; ниже по авторитетности, чем активное ТЗ и владелец. |
| `2ESDS/COMPREHENSIVE_PRODUCT_AUDIT_MATRIX.md` | 18670 | `94f7a4b5e3991413a452cc558156d496a8c70c84` | CROSS_CUTTING_AUDIT_REFERENCE | P2 | Сквозной аудит/бэклог; использовать как historical coverage map и source of findings. |
| `2ESDS/COMPREHENSIVE_PRODUCT_AUDIT_REPORT.md` | 23847 | `bc7c5b874c901fb9579af783477f578cf4f9c538` | CROSS_CUTTING_AUDIT_REFERENCE | P2 | Сквозной аудит/бэклог; использовать как historical coverage map и source of findings. |
| `2ESDS/COMPREHENSIVE_PRODUCT_REMEDIATION_BACKLOG.md` | 19107 | `7fbb14469c81b8ea31b181b96c4cd17e819127d9` | CROSS_CUTTING_AUDIT_REFERENCE | P2 | Сквозной аудит/бэклог; использовать как historical coverage map и source of findings. |
| `2ESDS/CONTEXT_CHANGELOG.md` | 218704 | `b984bbd846ca0a7ffa91f32d121b8fe82cbca660` | CONTEXT_CHANGELOG_ARCHIVE | P3 | Хронология изменений; не доказательство текущего состояния без live readback. |
| `2ESDS/CONTINUATION_TASKS/ANDROID_GALLERY_UX_REMAINING_WORK_CONTINUATION_2026-12-07.md` | 62019 | `1abb96b80e162c5d19cdb938b9f81ff1d0e57eb2` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/INDEPENDENT_AUDIT_AND_REMAINING_PRODUCT_GAPS_2026-12-08.md` | 32554 | `1b47ee73ac7e6553a5c5a739b4d9f025f78ebee2` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/POST_0_1_3_DEEP_AUDIT_AND_PRODUCT_GAP_CLOSURE_2026-12-08.md` | 32858 | `096e68e548a5ce6c5ff04dcca46bb0363646ace8` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/POST_0_1_3_GAP_CLOSURE_AFTER_EA4F24_AUTONOMOUS_TASK_2026-12-08.md` | 40583 | `ce2fd422925181e292a43d665efac7c4fd41aef0` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/POST_CYCLE_03_FULL_STAGE_1_7_SPEC_CONFORMANCE_AND_PR_COMPLETION_2026-12-08.md` | 38839 | `bb629b9ccea1900eb0f3f1fa710627794e8d3b36` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/POST_CYCLE_04_FULL_INDEPENDENT_STAGE_1_7_AUDIT_AND_AUTONOMOUS_RECURSIVE_COMPLETION_2026-12-08.md` | 59270 | `7f37c59172fa14b9d903f89ddc71bc6a2036f4a1` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/POST_F64_GALLERY_UX_RECONCILIATION_AND_COMPLETION_2026-12-08.md` | 38626 | `4bbefa7f5d5d96aa4d3d8a44038c636c7acc8487` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/STAGE_1_7_AND_ORIGINAL_PRODUCT_FULL_GAP_CLOSURE_2026-12-08.md` | 38860 | `573138148a7aa3326771ae5e04347f3005d83c89` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md` | 38205 | `6877b4facb363de8b414e2dc3af258da869485d5` | ACTIVE_EXECUTION_POLICY | P0 | Дополняет активное ТЗ; задаёт рекурсивный цикл и GitHub-only доказательность, не заменяет спецификации. |
| `2ESDS/CONTINUATION_TASKS/STAGE_1_7_DEEP_AUDIT_AND_RESIDUAL_CLOSURE_AFTER_AD655DE_2026-12-08.md` | 67654 | `c37447dcbdd12cfc362205ce14ced13f6602181e` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CONTINUATION_TASKS/STAGE_1_7_RESIDUAL_CLOSURE_AND_ANDROID_RELEASE_VERIFICATION_2026-12-08.md` | 18596 | `2920297c2c743f21947c121633664a38698f6cab` | HISTORICAL_CONTINUATION_TASK | P3 | Старая continuation-задача; полезна для traceability и истории, но операционный приоритет у 2026-12-10 task. |
| `2ESDS/CURRENT_CONTEXT.md` | 340305 | `73ac7e50a706080b8ee29fc3ed0fc866e90b3f9c` | STALE_CONTEXT_SNAPSHOT | P3 | Исторический контекст; последний видимый checkpoint старше W0-A/W0-B и не является текущим resume-state. |
| `2ESDS/EXECUTION_REPORTS/ANDROID_0.1.2_CRITICAL_FIXES_GROK_REPORT_2026-12-07.md` | 5295 | `920c33dd2c98910d1977fc5e4f005db8b69d168a` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_GROK_REPORT_2026-12-07.md` | 5097 | `60063a1d310a471a0525d6cb32f0c2b6824fe499` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_POST_F64_FINAL_REPORT_2026-12-08.md` | 778 | `5c80b41546696039c2528ea1728bf20a6ae50626` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/ANDROID_GALLERY_UX_REMAINING_WORK_REPORT_2026-12-07.md` | 463 | `4662f9cc61d59ae1dcaf267569722c700871cc90` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_031EEE1_2026-12-08.md` | 1143 | `d6f311b8a256cd700dad947f070c410a99f2c1e3` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_059B108_2026-12-08.md` | 303 | `13039cdd64b96280e1895c59026a21a29f343b95` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_1A036A3_2026-12-08.md` | 1452 | `9a00bcbaf3cdf3a649717932dfd652509a86a888` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_5A44D99_2026-12-08.md` | 3388 | `9baaa33350a64c8736469487582a7d0f7613c2a8` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_7DF3133_2026-12-08.md` | 1289 | `148c9e47805f6dd58b00f5f6c8f3803c3d24ee16` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_A1F6EF9_2026-12-09.md` | 21884 | `0cd2f506fa5638f41b177914ab47666e9f728e86` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_CE48B50_2026-12-08.md` | 943 | `d8338682fc516449ff666bc1ca4172b192623de6` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_EDED796_2026-12-08.md` | 1317 | `03a3d1ea3a5643be6715ec195573faf28e0ddca8` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_CHECKPOINT_F83E020_2026-12-08.md` | 4494 | `90c13fec9e86047be6c2a61c7c2ddecf872db064` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F01_BORDER_SIDES_2026-12-08.md` | 333 | `554793df10d82346cb0ad9d2ac7d71049a1b1750` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F01_DENSITY_2026-12-08.md` | 513 | `2da17b0e8db51ba65a848db63b2ba071f780f2a4` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F01_PARTIAL_GEOMETRY_2026-12-08.md` | 1003 | `922a5c1e6b63db02d4a49f5f394cc81c7c8610c4` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F02_CONTRAST_PARTIAL_2026-12-08.md` | 395 | `ff7c9858d6db515b96215e3183ade975f8208854` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F03_MODIFIED_FILTER_2026-12-08.md` | 174 | `8719ccd257cde634825b80cc3896f636cda9f076` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F03_NINE_SORTS_2026-12-08.md` | 736 | `db8c18fc20eb9533b8cb5aae3a7b673f68266d23` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F04_LIBRARY_REFRESH_2026-12-08.md` | 321 | `250eb084e834f5d91efac144e8a46503949d12e1` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F05_ACTION_ICONS_2026-12-08.md` | 691 | `a6019960fff969b3231f531aa66764905e752b65` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F06_JSON_SCHEMA_FIXTURES_2026-12-08.md` | 743 | `63ffdbcd64991f9e652831a84f1f1dd26f9a67ba` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F08_CHIP_TARGETS_2026-12-08.md` | 321 | `b6845f2cc84e85f77eb622e626fc783512a26d0f` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F10_PALETTE_CORPUS_2026-12-08.md` | 690 | `e5a641ce77220ea18855c2f8d1d5edfd835183b3` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_F11_STAGE4_ADAPTER_SURFACE_2026-12-08.md` | 605 | `7b1eab4388fac71b9d1e53df83037728acc83e02` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_INTAKE_AND_BASELINE_CONFIRMATION_2026-12-08.md` | 1666 | `580d7d532d3ed0b2a31105b551ee56fe45d5eccc` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_PROGRESS_467C9F9_2026-12-08.md` | 694 | `2dc9d62eb326914fc1df31c3656a788b3a4ee57f` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_SCHEMA_UI_AUDIT_AND_CLEAN_PACKAGE_2026-12-09.md` | 13748 | `03b08514b895269a2e4bbf11a29c527228bfe584` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/CYCLE_04_TEST_AND_PACKAGE_RECOVERY_2026-12-09.md` | 8165 | `ca518580704b2f95a1f2c482a07b0648e10688b5` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/GROK_MASTER_COMPLETION_REPORT_2026-12-07.md` | 18066 | `632c4b109f09551d96cddee4c807d4a614552fd5` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/INDEPENDENT_AUDIT_CLOSURE_2026-12-08.md` | 637 | `6c2218fea1c8926ac27bdbb86f151c9663485118` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/INDEPENDENT_AUDIT_INTAKE_BEFORE_CYCLE_04_2026-12-08.md` | 16433 | `01b65d3ecc7fb43fbdb14a2cb75451458b4bb6c3` | RECENT_EXECUTION_EVIDENCE | P2 | Датированная evidence-запись; привязывать к точному SHA и не переносить PASS на другой commit. |
| `2ESDS/EXECUTION_REPORTS/INDEPENDENT_AUDIT_POST_0_1_3_CYCLE_00_2026-12-08.md` | 9050 | `7bbb105671ca923495d5d93de89d2bd2a09ac748` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_0_1_3_AUDIT_CLOSURE_2026-12-08.md` | 361 | `2f54368674bd58edb5ab0fc1c4649d4bffeca885` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_0_1_3_INDEPENDENT_REAUDIT_EA4F24_CYCLE_02_2026-12-08.md` | 5699 | `8b3715ed7fe80e0085850802d8a0aa7025769a31` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_0_1_3_INDEPENDENT_REAUDIT_EA4F24_CYCLE_03_2026-12-08.md` | 7931 | `84b665f31e5998a95d7da7cb84dc654a66ff3bcd` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_0_1_3_PACKAGE_WORKFLOW_FIX_CYCLE_01_2026-12-08.md` | 4007 | `1f8bf3a348d078f5f34469b0c3088c804b018ade` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_CYCLE_03_INDEPENDENT_LINE_BY_LINE_REAUDIT_2026-12-08.md` | 9315 | `9c015521807634cdc4d78cbc4f0357e754692777` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/POST_INSTALL_ACCEPTANCE_REPORT_2026-12-07.md` | 8552 | `a3ee35112a86882611afd11760af7ca06f33ff5d` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/STAGE_1_7_DEEP_AUDIT_CHECKPOINT_2026-12-08.md` | 889 | `0efe5611d132564fb7628f97b26976b1b5e694c2` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/STAGE_1_7_FULL_GAP_CLOSURE_CHECKPOINT_2026-12-08.md` | 890 | `1a04a2eeca9a24a91166c4242ecfc7aa1c9ef9e7` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/STAGE_1_7_FULL_GAP_CLOSURE_FINAL_2026-12-08.md` | 1407 | `6ebed1d0468145fb4ccd98ff0f52ab2678b1add9` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_REPORTS/STAGE_1_7_RESIDUAL_CLOSURE_CHECKPOINT_2026-12-08.md` | 617 | `4fda74ce6652beab6b9951093e726148c9735ff4` | HISTORICAL_EXECUTION_EVIDENCE | P3 | Исторический отчёт/чекпоинт; assertions требуют live revalidation. |
| `2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_FULL_UI_INTERACTION_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-10.md` | 79415 | `32df445b30fffb6153662adf5f1cbabf3352f41b` | ACTIVE_EXECUTION_TASK | P0 | Действующее owner-authorized ТЗ; операционный приоритет до более нового решения владельца. |
| `2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_GALLERY_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-09.md` | 59481 | `f39b54ef76903cca0e28310f8a71798e537b2042` | HISTORICAL_EXECUTION_TASK | P3 | Ранее ограниченная execution-задача; исторический scope/решения сверять с текущим master task. |
| `2ESDS/EXECUTION_TASKS/ANDROID_0.1.2_CRITICAL_FIXES_SPEC_2026-12-07.md` | 28922 | `07cd10b9b648e4f41d046f7a925faf41a1a898d3` | HISTORICAL_EXECUTION_TASK | P3 | Ранее ограниченная execution-задача; исторический scope/решения сверять с текущим master task. |
| `2ESDS/EXECUTION_TASKS/AUTONOMOUS_CONTINUATION_AND_GITHUB_REPORTING_2026-12-07.md` | 22669 | `5a0907f09657c00e01e272e6356491ee9719e1b1` | HISTORICAL_EXECUTION_TASK | P3 | Ранее ограниченная execution-задача; исторический scope/решения сверять с текущим master task. |
| `2ESDS/FINAL_HOST_ACCEPTANCE_AND_STAGE_GATE_REPORT_2026-12-07.md` | 24575 | `f43c3df5964e60ba0c8e94e779e2436796e08d20` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/FOLLOWUP_PR_REVIEW_AND_EVIDENCE_RECONCILIATION_REPORT_2026-12-07.md` | 16084 | `ac560290075eb04ba8436e574482eb6abc9d6ad0` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/GROK_AUTONOMOUS_RECURSIVE_EXECUTION_REPORT.md` | 2949 | `b00c00bf2edfb37938428c61267506db28b7fdbe` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/GROK_BRANCH_INTEGRATION_AND_RELEASE_REPORT.md` | 24147 | `31fdeb07494fe00a9a999fa0e4dd71f9d68d8e38` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/GROK_FOLLOWUP_02_RECONCILE_AND_BACKLOG_REPORT.md` | 3787 | `b3462949f91b27dfb429d2a21ad089b741a09412` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/GROK_RELEASE_READINESS_EXECUTION_REPORT.md` | 7918 | `490e2436fb00086b3a258cbc6541910cdb1a800c` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/GROK_STAGE_5_EXECUTION_BRIEF.md` | 30413 | `ed64773f3cd7640c681cdbf793fcf8eec69824fe` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_2026-12-07.md` | 93429 | `97a15fdf13700705e15b981877f2a2b33d0a9548` | HISTORICAL_HANDOFF | P3 | Передача контекста 7–8 декабря; сохранить историю, но использовать W0 MASTER HANDOFF как актуальную точку возобновления. |
| `2ESDS/HANDOFF/2ESDS_GALLERY_UX_GROK_AUDIT_HANDOFF_ADDENDUM_2026-12-08.md` | 6846 | `ee626b3470c9951e18f55c711cc95a26fa9616af` | HISTORICAL_HANDOFF | P3 | Передача контекста 7–8 декабря; сохранить историю, но использовать W0 MASTER HANDOFF как актуальную точку возобновления. |
| `2ESDS/HANDOFF/ANDROID_GALLERY_UX_REMAINING_HANDOFF_2026-12-07.md` | 543 | `1dbf4dad07e73826ae379a4071590acc0f920a8f` | HISTORICAL_HANDOFF | P3 | Передача контекста 7–8 декабря; сохранить историю, но использовать W0 MASTER HANDOFF как актуальную точку возобновления. |
| `2ESDS/HANDOFF_STAGE_4_GROK.md` | 16112 | `ead10fe145f1baabf85459f4152b0d1b8e021068` | HISTORICAL_HANDOFF | P3 | Передача контекста 7–8 декабря; сохранить историю, но использовать W0 MASTER HANDOFF как актуальную точку возобновления. |
| `2ESDS/INTEGRATION_AUDIT/ANDROID_GALLERY_UX_REQUIREMENTS_MATRIX_2026-12-08.md` | 3476 | `f3863cf735ea70bc05b4b2946b4b820e8ff01bef` | AUDIT_TRACEABILITY_ARTIFACT | P2 | Полезный исходный индекс/матрица/реестр findings; seed, но не замена новой атомарной матрице W1-B. |
| `2ESDS/INTEGRATION_AUDIT/CYCLE_04_ACTION_REGISTRY_TRACE_F07.md` | 93661 | `804fd082546def24ac88ec15355bbcfdd26e8b4d` | AUDIT_TRACEABILITY_ARTIFACT | P2 | Полезный исходный индекс/матрица/реестр findings; seed, но не замена новой атомарной матрице W1-B. |
| `2ESDS/INTEGRATION_AUDIT/CYCLE_04_F09_WIREFRAME_REAUDIT_2026-12-08.md` | 5676 | `b8ae2cbdf69885e6e97a0d42160fb38a2cfec81e` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/CYCLE_04_STAGE_1_7_ATOMIC_TRACEABILITY_MATRIX.md` | 28349 | `636f2f948ae01dd929d20b952ef0bbdb1439c468` | AUDIT_TRACEABILITY_ARTIFACT | P2 | Полезный исходный индекс/матрица/реестр findings; seed, но не замена новой атомарной матрице W1-B. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_1_AUDIT_2026-12-06.md` | 11505 | `39c4c85f2891d474dd42447a9826e22c035de5b7` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_2_AUDIT_2026-12-06.md` | 9793 | `05a943ebfbafa78a63bf7cb54627e33a399acbf9` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_3_AUDIT_2026-12-06.md` | 9868 | `acce92da8e18fd888b6f0948671175c1a8d29e35` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_4_AUDIT_2026-12-06.md` | 10628 | `bdf83e00dc0e3a4c114f92140ffadd08d426754f` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_5_AUDIT_2026-12-06.md` | 11282 | `72a360fd09f93f6d6266a4e669c6ff70b528f538` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_6_AUDIT_2026-12-06.md` | 42596 | `1418b89c38f5ebec6f27253dc4cac9915968f34d` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_7_AUDIT_2026-12-06.md` | 16177 | `f655506aabdad4696731d3f8da13661c49b98362` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_EVIDENCE_INDEX_2026-12-06.md` | 6610 | `86c06a6c39f420325be53444900713f1a7c30eff` | AUDIT_TRACEABILITY_ARTIFACT | P2 | Полезный исходный индекс/матрица/реестр findings; seed, но не замена новой атомарной матрице W1-B. |
| `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_FINAL_AUDIT_FINDINGS.md` | 43669 | `daf2f6027616658c3f3dc736121dc6d8ed41c1de` | AUDIT_TRACEABILITY_ARTIFACT | P2 | Полезный исходный индекс/матрица/реестр findings; seed, но не замена новой атомарной матрице W1-B. |
| `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_MASTER_AUDIT_2026-12-06.md` | 12748 | `45712a2e3c2cd44f9e7824b0c603feab93114fa8` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/STAGE_1_7_REAUDIT_2026-12-06.md` | 13963 | `a8755cfa2df2f6843e4f490c8f8b2539dbeece9f` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/TASK_25_INDEPENDENT_EVIDENCE_REVIEW.md` | 13942 | `02a6c373f71bf06050185a026bb0b9b19f611f72` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/TASK_26_FINAL_PUBLICATION_CONSISTENCY_REVIEW.md` | 9203 | `f4e9ef4a837e14d32106252442cafc42f706b31b` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/INTEGRATION_AUDIT/TASK_27_STAGE_7_FINAL_CLOSURE_AND_FULL_STAGE_1_7_AUDIT.md` | 65818 | `72c721d0f43e771f894fb1ee1789b8a3b517b9bd` | STAGE_AUDIT_EVIDENCE | P2 | Детальные аудиты/рецензии; исторические verdicts не переносить без проверки exact SHA. |
| `2ESDS/MASTER_RECURSIVE_COMPLETION_TASK_2026-12-07.md` | 29625 | `a4ee3ee2a49d457344dc499b0b9f9dad82c7cd17` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/OWNER_DECISION_AND_BACKLOG_REGISTER.md` | 33433 | `4c25b3c62202ab88276363ef24e2bd10e5a2434e` | OWNER_GOVERNANCE_REGISTER | P1 | Реестр решений/делегирования; применять после сверки с более поздними handoff и задачами. |
| `2ESDS/POST_GROK_DEEP_VERIFICATION_AND_RECURSIVE_CLOSEOUT_REPORT_2026-12-07.md` | 20218 | `13103a53537cacc618424025cea51e04b2ec9d8d` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/POST_GROK_REMAINDER_FINAL_REPORT_2026-12-07.md` | 18414 | `6bcf503c6ed11ecd069c3eeb4a074886dd09c6b1` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/POST_INSTALL_ACCEPTANCE_RECURSIVE_TASK_2026-12-07.md` | 19979 | `b6ddf2aa9e5a89c1b3f953900b482a3daa8b52a5` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/POST_MERGE_VALIDATION_AND_RECURSIVE_REMAINDER_2026-12-07.md` | 13964 | `e6d80c81307032d637e9a2f8d2141aa02530e29d` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/STAGE_5/01_PRODUCT_INVENTORY.md` | 17281 | `867680d826f60447da3758d250823d6ef4e4614e` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/02_INFORMATION_ARCHITECTURE.md` | 13850 | `0c555610f7eb4fa8eb0ee8f9d2586c2c7be42c8f` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/03_USER_FLOWS.md` | 15464 | `a465491fc19b3ea2d49709416950bdaf1dfdcdba` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/04_VISUAL_SYSTEM.md` | 11060 | `7b9efbc875e9cb3e21a0c1b9e7c2c4d1114785e9` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/05_WIREFRAMES.md` | 9946 | `2378a80b1ed49714aa3c3abe5f80e3b73dcd7317` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/06_ACTION_RECORDS.md` | 27537 | `57ba21cd100c180fee632bed0e23e8da08fc1480` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/06_COMPONENTS_COMMANDS.md` | 21893 | `df4a57ea75deecbdf5250cf336715a25bb6a38ee` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/07_INTERACTION_DATA_CONTRACTS.md` | 27959 | `e4f1555c274b0f8b47b2b6431256cb59c21e2e62` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/08_COMPLETENESS_AUDIT.md` | 18075 | `5b9257f6a0d8f86d4ac05ea438098f4a41b257ce` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/README.md` | 8575 | `e35062cf37137041dabbcc87eb480393c3a7ade4` | STAGE_5_DESIGN_REQUIREMENT | P1 | Детализирует принятый продуктовый UX/UI baseline; нормативен для соответствующего Stage 5 scope. |
| `2ESDS/STAGE_5/wireframes/README.md` | 813 | `b13db05bac1704a2f4f6a5745a3b90177ffcbaf9` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5/wireframes/compact.svg` | 10147 | `37ff9feab3bba39ad21c2f43c851a96d7fe081d6` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5/wireframes/editor-preview.svg` | 9144 | `ea283ac77ab24527ff897b36837fc84e7ac14a7a` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5/wireframes/expanded.svg` | 16896 | `a57fc90bc3103dc4e800e0c8e1e7b1b0ab4e32f1` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5/wireframes/medium.svg` | 13356 | `afe9f25d92999907ade65ed1834899b516981969` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5/wireframes/screen-atlas.svg` | 37138 | `9968418b1c29a79b0db050b265d31c9d8d22856c` | STAGE_5_WIREFRAME | P1 | Визуальный/design baseline; сохранять исходные артефакты и сопоставлять каждый экран/состояние. |
| `2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md` | 342659 | `a91a413ca96214d7b0fe2650c5b72d4b5df4d42f` | OWNER_ACCEPTED_PRODUCT_BASELINE | P1 | Принятая продуктовая/дизайн-основа; принятие спецификации не означает приёмку реализации. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_PREPARATION_REPORT_2026-12-03.md` | 10033 | `642323212617b871471a06e3e9bdd07d0a63f3ce` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_1_ACCEPTANCE_AUDIT.md` | 4412 | `cc66a68f28dca602806201cd5a94fb4c56aba491` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_1_COMPLETION_REPORT.md` | 3178 | `38a754c8f484d4b685c3015a908c881bb7b4469e` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_CONTINUATION_REPORT.md` | 2709 | `1aeaec64094477b563822f39587b5da408228bae` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_EXECUTION_REPORT.md` | 3157 | `80a0f25aa448048dfa02517b1b2fd90e7ef4f7db` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_FUNCTIONAL_DEPTH_REPORT.md` | 2892 | `422dd3e16965ddc86861f6a709f04c599b78d2d2` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_HARDENING_REPORT.md` | 3923 | `b246f0b9d404c19b80a9068a8e4775760968748c` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_RECURSIVE_CLOSEOUT_REPORT.md` | 2522 | `8ea5fe46c22fc9f830198bd242e3a5510ec73831` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_10_EDITOR_AND_CONFORMANCE_CLOSEOUT_REPORT.md` | 2078 | `830cd39d62bbb59c61f3d8e2c4b516790d514e2d` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_11_REMAINING_GAPS_AND_6_7_READINESS_REPORT.md` | 2487 | `7ed6af595df04f03067be1d2031b5e712e901e7e` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_12_SELECTION_BULK_AND_CLOSEOUT_REPORT.md` | 2096 | `f67cf4ba4c9040806b31de00d3d3a4b3f54a3ff0` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_8_G07_AND_CODELEVEL_CLOSEOUT_REPORT.md` | 2309 | `8431b9a447ace2a27a1d78f62b1bbb58d04eb59b` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_2_TO_6_6_WAVE_9_REMAINING_FUNCTIONAL_GAP_CLOSURE_REPORT.md` | 2187 | `5544336de3aba628d05c0a1c7af652a1f5686b2b` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_FINAL_OWNER_EVIDENCE_RECURSIVE_CLOSEOUT_REPORT.md` | 1792 | `359bc956c51e7a7e67d03dcdf1db9b326fdc8107` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_INTEGRATION_QA_ACCEPTANCE_REPORT.md` | 2538 | `86674760b5025dd10440c8754e2c1d7c67427794` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_RECURSIVE_CLOSEOUT_REPORT.md` | 1997 | `afe3bd1381c00ce2fa8c0a29c0bad3112f7d96b2` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_WAVE_15_FINAL_AUDIT_AND_OWNER_QA_HANDOFF.md` | 1884 | `709f43305ea512fe5b24afe3968cebacd949d2bc` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_WAVE_16_RECURSIVE_EVIDENCE_INTAKE_AND_CLOSEOUT_REPORT.md` | 2112 | `f227c050fce065bd91dc7bfb7eb6db43ade67bf6` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_WAVE_17_OWNER_EVIDENCE_RECURSIVE_CLOSEOUT_REPORT.md` | 2110 | `295f9c4bc7927affe5f97ec5e47949b3f36164eb` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_7_WAVE_18_FINAL_OWNER_EVIDENCE_INTAKE_AND_CONDITIONAL_CLOSEOUT.md` | 1757 | `ddd607626ff96084d1276f80fb336bc121287451` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_FULL_AUDIT_2026-12-06.md` | 6701 | `4570b02fcdc63871090ec2de32c422bcd54bee8a` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_G07_ICON_METADATA_CLOSEOUT_REPORT.md` | 2445 | `87a739b0a6d26ed65663bec6e7880ab0aa004e1d` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/EXTERNAL_AUDIT/GROK_STAGE_6_WAVE2_PREPARATION_REPORT.md` | 1144 | `81a05ba5f2343ddd6b83453d29dc833bd5e0eccb` | STAGE_6_AUDIT_EVIDENCE | P2 | Независимые/внешние аудиты и отчёты; исторические assertions должны быть переоценены на текущем baseline. |
| `2ESDS/STAGE_6/FINAL_GROK_REQUEST/01_STAGE_6_7_FINAL_OWNER_EVIDENCE_RECURSIVE_EXECUTION.md` | 9383 | `17e39b5532222d1a1c8c59cdea163ca627b8978c` | STAGE_6_HISTORICAL_EXECUTION_TASK | P3 | Исполнительский запрос предыдущего этапа/волны; архив, не текущая управляющая задача. |
| `2ESDS/STAGE_6/OWNER_QA/ACCESSIBILITY_CHECKLIST.md` | 812 | `936c6fa641be949060cc13d2de48b7047e394a0e` | OWNER_ACCEPTANCE_CHECKLIST | P2 | Дополнительный протокол owner/host QA; не объявлять выполненным без фактических host/device доказательств. |
| `2ESDS/STAGE_6/OWNER_QA/ANDROID_RUNTIME_CHECKLIST.md` | 1034 | `ff199db43202a4dbf5ffd82d48b3766aeae69302` | OWNER_ACCEPTANCE_CHECKLIST | P2 | Дополнительный протокол owner/host QA; не объявлять выполненным без фактических host/device доказательств. |
| `2ESDS/STAGE_6/OWNER_QA/DESKTOP_RUNTIME_CHECKLIST.md` | 1849 | `44be9b5dc67c5285f7475d4958417d1b3ffd6899` | OWNER_ACCEPTANCE_CHECKLIST | P2 | Дополнительный протокол owner/host QA; не объявлять выполненным без фактических host/device доказательств. |
| `2ESDS/STAGE_6/OWNER_QA/PERFORMANCE_PROTOCOL.md` | 1069 | `dce325f5e97112b1f1ba3819fd9897ebf3d2a9dc` | OWNER_ACCEPTANCE_CHECKLIST | P2 | Дополнительный протокол owner/host QA; не объявлять выполненным без фактических host/device доказательств. |
| `2ESDS/STAGE_6/OWNER_QA/README.md` | 1772 | `d5823fc62704dc0e32e433d9fb4dd95e713425fc` | OWNER_ACCEPTANCE_CHECKLIST | P2 | Дополнительный протокол owner/host QA; не объявлять выполненным без фактических host/device доказательств. |
| `2ESDS/STAGE_6/PLAN_V1.md` | 49232 | `fa3f1cbe7d8a37526faeef65a8fcddab66b38264` | STAGE_6_PLAN_AND_INDEX | P2 | План и навигация Stage 6; сопоставлять с активным task и свежими решениями. |
| `2ESDS/STAGE_6/README.md` | 7746 | `9a098f26112800094278ef9aab7fd4cc7a8775e4` | STAGE_6_PLAN_AND_INDEX | P2 | План и навигация Stage 6; сопоставлять с активным task и свежими решениями. |
| `2ESDS/STAGE_6/SPECIFICATION/00_SCOPE_AND_GOVERNANCE.md` | 7811 | `ba37d5a9c27b7b65c211088eaea0c37e42b1d099` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/01_ARCHITECTURE_AND_BOUNDARIES.md` | 9222 | `b1f7b936099669d1791b93ba6c5ef36d811b6212` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/02_SHARED_CONTRACTS_AND_CAPABILITIES.md` | 12531 | `591cb3ac2bce570ac020cd79e2d9e2c6db713f4d` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_1_UI_FOUNDATION.md` | 8152 | `d93268f886eb3f7e4a24de2b1fca83a8534a9324` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_2_NAVIGATION.md` | 5303 | `4835a92eb1b7a9c3d77d525bfa30e8a7e2fba1c2` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_3_CATALOGS.md` | 7214 | `5d2580edcd26e75926b73fb2a5c7cff0b7289b44` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_4_ACTIONS_PREVIEW_FEEDBACK.md` | 6269 | `459b95e58d9fbda30110f45c0103f8b998e0f2ef` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_5_EDITORS.md` | 5199 | `041cd06312ba3b47aeeac6cf7a486bf9ae09b88a` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_6_SELECTION_BULK.md` | 4358 | `8ede505851ec1bb9a64edc91ea81fbef55095f1e` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/06_7_INTEGRATION_QA_ACCEPTANCE.md` | 5453 | `45e0826958124f8021398bd4d05728e6c0125a4f` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/09_AI_EXECUTION_PROTOCOL.md` | 11049 | `f394dde6d105b797607be337940f9bf893daec03` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/10_RESEARCH_AND_DECISIONS.md` | 9932 | `a09fa920660c062ccb3459f47eeb7f3ce52ca653` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/SPECIFICATION/README.md` | 12467 | `8ce2d9d19cf9f92a39873bd3047f653569cc7ccf` | STAGE_6_NORMATIVE_SPEC | P1 | Основной нормативный пакет Stage 6; читать README, scope/governance, contracts и конкретные 6.x разделы. |
| `2ESDS/STAGE_6/WAVE_0/01_SECTION_36_TRACEABILITY.md` | 5624 | `b59faf28c277c51d52286f49d118b9e03e24581e` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_0/02_DEPENDENCY_AWARE_TASK_LEDGER.md` | 7648 | `cce922c35a8c7414fa62ad374e8d05307bf76b1a` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_0/03_G04_SPIKE_RESULTS.md` | 6242 | `4bb01d42a87e4edc6820ce84422fa68cad2db4a8` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_0/04_ARCHITECTURE_CHECK_DESIGN.md` | 4843 | `e98a1dcecb33abd9ccfc93192ccb6511fd8701fe` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_0/05_RISK_REGISTER.md` | 3852 | `b9ee9e0656cdabf3c5504886bf24ef8344dcbd8f` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_0/README.md` | 3168 | `f46a8bba9b8c452b4bea92713552ebedae21cbe3` | STAGE_6_PLANNING_TRACEABILITY | P2 | Начальная dependency/traceability/design evidence; использовать как контекст и seed, перепроверять по текущему коду. |
| `2ESDS/STAGE_6/WAVE_1/01_6_1_AUTONOMOUS_COMPLETION_TASK.md` | 20750 | `6ca59dac99fa3c459e9d075877186b5ea4812385` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_1/02_6_1_ACCEPTANCE_AUDIT_AND_RECURSIVE_CLOSEOUT.md` | 10908 | `88a67001756ece9022f9ca50bc69c2885530857e` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_10/01_STAGE_6_5_EDITOR_CONTRACT_COMPLETION_AND_STAGE_6_2_TO_6_6_CONFORMANCE.md` | 8991 | `9e2afc175b31fc9e338aa53e2f355e3a7e5a3b5a` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_11/01_STAGE_6_2_TO_6_6_REMAINING_RUNTIME_INDEPENDENT_GAPS_AND_READINESS.md` | 8129 | `fa245e53cc3bf640b40810a829fd683af4ec4b8c` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_12/01_STAGE_6_2_TO_6_6_SELECTION_BULK_LAZY_RENDERING_AND_RECURSIVE_CLOSEOUT.md` | 9654 | `b8b90b2096e7857d01def08a480a614410581715` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_13/01_STAGE_6_7_INTEGRATION_QA_ACCEPTANCE_AND_RECURSIVE_CLOSEOUT.md` | 17239 | `07c2dcb3036551ddfd44ce2c8b50a798b68be711` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_14/01_STAGE_6_7_RECURSIVE_REMAINING_GAPS_AND_FINAL_OWNER_ACCEPTANCE.md` | 10231 | `07af1b8f1efe86ea3d1c4ed8dc03cac6709a99bf` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_15/01_STAGE_6_7_FINAL_AUDIT_OWNER_QA_HANDOFF_AND_RECURSIVE_EXECUTION.md` | 13059 | `fb6dfd3d9ea215b18ed45fa2327b7ec31c2bbc42` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_16/01_STAGE_6_7_RECURSIVE_EVIDENCE_INTAKE_AND_FINAL_CLOSEOUT.md` | 6779 | `8c12a496e6bcd90358166b250dbb3de762fd9991` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_17/01_STAGE_6_7_OWNER_EVIDENCE_RECURSIVE_CLOSEOUT.md` | 11154 | `2d8bb6a48dac71203e9c50c1a639a9a353828fe5` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_18/01_STAGE_6_7_FINAL_OWNER_EVIDENCE_INTAKE_AND_CONDITIONAL_CLOSEOUT.md` | 9111 | `940e8e858192c9ec84ef103f9e21fc25b8c56c81` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_2/01_STAGE_6_1_OWNER_DECISION_AND_6_2_TO_6_6_AUTONOMOUS_HANDOFF.md` | 12497 | `8e16ce1d5e2949c56d4aaaec31ef27682fda2f9b` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_2/02_STAGE_6_1_OWNER_DECISION_PACKET.md` | 1555 | `9a677dc9b91aac4a0ca8d6e4590d18f4d6adba37` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_2/03_MASTER_6_2_TO_6_6_EXECUTION_PACKAGE.md` | 3802 | `c7c677f305c9717f5cdd94a225ef152049f492e7` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_2/04_OWNER_AUTHORIZATION_AND_RECURSIVE_6_2_TO_6_6_EXECUTION.md` | 7500 | `895d0ae8b56b0b5e772840a30466d1c97d105042` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_3/01_STAGE_6_2_TO_6_6_INDEPENDENT_AUDIT_AND_RECURSIVE_HARDENING.md` | 10589 | `535791abd6f9ae6213014dcbafb0f94c481a410c` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_4/01_STAGE_6_2_TO_6_6_CONTINUATION_AND_RECURSIVE_COMPLETION.md` | 10531 | `3e4807a18c0939773665ea059cd0d0a044ce7341` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_5/01_STAGE_6_2_TO_6_6_FUNCTIONAL_DEPTH_AND_RECURSIVE_COMPLETION.md` | 13687 | `3f3489d25588288ebee4690adcb82ab0dd343bde` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_6/01_STAGE_6_2_TO_6_6_RECURSIVE_GAP_CLOSURE.md` | 11251 | `d3381509c0f61a7391b33ef3315292a1ce054b4a` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_7/01_G07_ICON_METADATA_AUTONOMOUS_RESOLUTION.md` | 13827 | `225726e05d2cac90c834160d1d7fcc15929ab93b` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_8/01_G07_METADATA_COMPLETENESS_AND_RECURSIVE_CODELEVEL_CLOSEOUT.md` | 16391 | `0a6a956ada84b09f46ac9c59a6c75c7c9fb8c084` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_6/WAVE_9/01_STAGE_6_2_TO_6_6_REMAINING_FUNCTIONAL_GAP_CLOSURE.md` | 10180 | `de23691a7fdf2d8cad2e2d1c282329ccbf2fc7ff` | STAGE_6_HISTORICAL_WAVE_MATERIAL | P3 | Материал предыдущей волны/итерации; история выполнения и evidence, не новый нормативный контракт. |
| `2ESDS/STAGE_7/01_STAGE_7_IMPLEMENTATION_AND_RECURSIVE_EXECUTION.md` | 20722 | `78f71fb90895568912d652eb48bbbc4c3fa8302d` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/02_STAGE_7_CONTINUATION_RECURSIVE_GAP_CLOSURE.md` | 12421 | `8ccd3497c7204d001b2b51aec03f1d84ecf7a4c5` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/03_STAGE_7_CONTINUOUS_EXECUTION_NO_IDLE_STOP.md` | 10340 | `9e4d7af14d75870b0083d709e0e2ca7ac912c188` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/04_STAGE_7_CONTINUE_FROM_CI159_AND_CLOSE_READY_QUEUE.md` | 10886 | `4b56e7c7920c2816d8e143a953217ab583edaa93` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/05_STAGE_7_CONTINUE_FROM_CI160_AND_CLOSE_REMAINING_READY_QUEUE.md` | 15458 | `3cee8fec2791166c84d5ce21b8f6ed3bd6024796` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/06_STAGE_7_CONTINUE_FROM_CI161_AND_UNBLOCK_INDEPENDENT_WORK.md` | 14659 | `a3ffbc9c475c206cad893dd0167d2a276d3892a6` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/07_STAGE_7_CONTINUE_FROM_CI162_RECURSIVE_REMAINING_REQUIREMENTS.md` | 11357 | `da9bc3c54f1eda016ab7cc3ed4733b9c8540524f` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/08_STAGE_7_CONTINUE_FROM_CI163_RECURSIVE_CLOSEOUT.md` | 13002 | `b6ed267f4caf50d3bfdcad8c0ff68857cf66d6b6` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/09_STAGE_7_CONTINUOUS_RECURSIVE_EXECUTION_UNTIL_NO_READY_WORK.md` | 10062 | `84984205e851ef9dda458835a949730502701b3b` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/10_STAGE_7_INDEPENDENT_GAP_AUDIT_AND_RECURSIVE_CLOSEOUT.md` | 7708 | `ad14914b671b3279e357bf54c055ee51c375f9b9` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/11_STAGE_7_RECURSIVE_CONTINUATION_AFTER_GAP_AUDIT.md` | 7065 | `da371bc0d1ac22816bb0503c0a9b716dd819b396` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/12_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI168.md` | 9001 | `f14beb4e179a25454a90f824d4f1380fd9e99d60` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/13_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI169.md` | 11695 | `2aff7c59292686e7b5e96ca1d950f354cd7fb09b` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/14_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI171.md` | 11901 | `7403813b1f98765bd8c0c2995ffe5b49c439f91c` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/15_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI172.md` | 11892 | `6acfd9eac38af25132b8e38415dd661feb752b18` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/16_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI173.md` | 9388 | `0113918dc18be40ecf8d7fc0872ccfc686c6df6e` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/17_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI174.md` | 10336 | `65f8931e3b30d5e46533dd521a0504098ad1fa98` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/18_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI175_BACKUP_IMPORT_GAP_CLOSURE.md` | 11671 | `fb406caa894fc6715ad899cad5ec1319b4875dc1` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/19_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI176_CRITERION_CLOSURE.md` | 13237 | `065c6d22f8e5369d364221df20e419342fd0ecb0` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/20_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI177_JOURNAL_AND_CRITERION_CLOSURE.md` | 10657 | `4e4e510d1914e19332e443f1a25cc8d9e77ce9a6` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/21_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI178_FULL_CRITERION_GAP_CLOSURE.md` | 9550 | `52f8b684d9effdde6322fa6aa31a5e2de39a894d` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/22_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI179_RECOVERY_INSPECTION_AND_FINAL_GAP_CLOSURE.md` | 8941 | `874c283b68b517a5cb26f57b03a9c3dbfd15f2af` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/23_STAGE_7_RECURSIVE_CONTINUATION_FROM_CI180_AUTONOMOUS_GAP_CLOSURE.md` | 9338 | `51e061d5c54b3c6fc91e991df56687f9d2b3db8b` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/24_STAGE_7_FINAL_RECURSIVE_CLOSURE_AND_STAGES_1_7_AUDIT.md` | 53679 | `9b51de0d5a85fad48db09a9f0948ecfe0eeae243` | STAGE_7_HISTORICAL_EXECUTION_TASK | P3 | Нумерованная цепочка continuation/closure Stage 7; архив исполнения, не самостоятельный текущий source of truth. |
| `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_FULL_AUDIT_2026-12-06.md` | 9635 | `f64f7b8da019e89438ac992ccc4c8ff156e7c0bd` | STAGE_7_AUDIT_EVIDENCE | P2 | Исторический аудит Stage 7; использовать как checklist/gap history, перепроверять текущие утверждения. |
| `2ESDS/STAGE_7/EXTERNAL_AUDIT/GROK_STAGE_7_RECURSIVE_EXECUTION_REPORT.md` | 70952 | `c9377bb09b7e39af581f71a76ae576022af64efa` | STAGE_7_AUDIT_EVIDENCE | P2 | Исторический аудит Stage 7; использовать как checklist/gap history, перепроверять текущие утверждения. |
| `2ESDS/TZ_2ESDS_AUTONOMOUS_REMAINDER_CONTINUATION_03.md` | 31821 | `b642e5a32f029eb4967c78f80a5e233ec02d2a04` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/TZ_2ESDS_AUTONOMOUS_REMAINING_WORK_AND_FINAL_ACCEPTANCE_07.md` | 29739 | `7eb0b1a8fa8481a18da259cfc56fbb85f82a6a52` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/TZ_2ESDS_FINAL_EVIDENCE_TRACEABILITY_AND_STOP_GATE_AUDIT_06.md` | 8781 | `1f66c51289f21b640cd772214715c5417f1e99dd` | HISTORICAL_PROJECT_REPORT | P3 | Историческая проектная сводка; не является текущим статусом. |
| `2ESDS/TZ_2ESDS_FINAL_HOST_ACCEPTANCE_AND_STAGE_GATE_RECONCILIATION_05.md` | 13903 | `d77e9711da5ef2a4335a3bccdf186af155bf6b0c` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/TZ_2ESDS_FOLLOWUP_OPEN_PR_AND_EVIDENCE_RECONCILIATION_04.md` | 12475 | `ce585a771c312cd971419d723f7fe30f1bb904f8` | HISTORICAL_PROJECT_REPORT | P3 | Историческая проектная сводка; не является текущим статусом. |
| `2ESDS/TZ_2ESDS_POST_GROK_DEEP_VERIFICATION_AND_RECURSIVE_CLOSEOUT_09.md` | 31189 | `519b6d4149cbf000e32de814292ad49dd778a8a5` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/TZ_2ESDS_POST_GROK_REMAINDER_AND_CONFLICT_RESOLUTION_08.md` | 30415 | `0a04a05f0b6b7514a8424863bcf3f42ae2864de7` | HISTORICAL_ACCEPTANCE_OR_RECONCILIATION | P2 | Исторический acceptance/reconciliation evidence; применять с явной датой/статусом и повторной сверкой. |
| `2ESDS/TZ_AUTONOMOUS_REMAINDER_AUDIT_AND_RECURSIVE_CLOSURE.md` | 22559 | `80054a40a2b1a254204438f3a7d7b596393a4b36` | HISTORICAL_REMAINDER_AUDIT | P3 | Старая очередь/аудит остатка; не переносить READY/CLOSED без live evidence. |
| `2ESDS/TZ_FINAL_RELEASE_READINESS_AND_PUBLICATION_GROK.md` | 39868 | `32d9fade2ba269942ac4bc343311b6c82abd1c33` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/TZ_GROK_AUTONOMOUS_RECURSIVE_EXECUTION.md` | 29881 | `9f7f1d9116ceb75348d579dbb0433b92d2be74bc` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/TZ_GROK_BRANCH_INTEGRATION_AND_RELEASE.md` | 45950 | `a79d01ec4e85e326d37d842a5811518a83ca1739` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/TZ_GROK_FOLLOWUP_02_RECONCILE_AND_BACKLOG_AUDIT.md` | 26462 | `69fbe8c734c1812d2e819d5bd1a085839c34626f` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/TZ_OWNER_AUTHORIZED_COMPREHENSIVE_PRODUCT_AUDIT_AND_REMEDIATION.md` | 70576 | `65c311cc54d3c8bb8dd75a196606a616fe11e458` | HISTORICAL_TASK_OR_EXECUTION_REPORT | P3 | Историческая задача/отчёт; сохраняется для аудита хронологии, не управляет текущим W1. |
| `2ESDS/Testing/2ESDS_ADR-002_Test_Note.md` | 25319 | `9412e065c16f684096bf7a8a15c0fedf4e1257a0` | TESTING_REFERENCE | P2 | Тестовая/ADR supporting note; сопоставить с живым ADR и фактическими тестами. |
| `2ESDS/СВОДКА_ПЕРЕДАЧА_КОНТЕКСТА_ЧАТ_2026-12-03.md` | 13206 | `bbdf4e8b5510dc2f3c98eca3c9db42f2a9e325f1` | LEGACY_CONTEXT_OR_AGENT_GUIDE | P3 | Контекстная/агентская инструкция ранних дат; ниже по авторитетности, чем активное ТЗ и владелец. |
| `2ESDS/СВОДКА_ТЕКУЩЕЕ_СОСТОЯНИЕ_STAGE_2_STAGE_4_2026-12-02.md` | 20578 | `e9acf2c1290822827b7593985079d3b2d8b0e07e` | LEGACY_CONTEXT_OR_AGENT_GUIDE | P3 | Контекстная/агентская инструкция ранних дат; ниже по авторитетности, чем активное ТЗ и владелец. |
| `2ESDS/ТЗ_АВТОСОХРАНЕНИЕ_КОНТЕКСТА_ИИ.md` | 26381 | `6310c9aea0efa2618ce9e97fbc54ff86812f7fc1` | ROOT_CONTEXT_OR_EVIDENCE | P3 | Корневой исторический/контекстный документ; уточнить роль по содержимому в W1-B. |

## 7. W1-B handoff — ready sequence

1. Build an expanded source register that includes all 237 files plus the six TZ root-level Stage 2/semantic files, active W0 MASTER HANDOFF/reports, and product-repository instructions/ADRs at exact baseline SHA.
2. Read normative sources fully in authority order: Stage 1 and ADRs; Stage 2 master/audits/accepted semantic catalog and combination rules; Stage 3 providers/effects/budgets; Stage 4 implementation spec + accepted ADRs/owner decisions; Stage 5 all eight design documents and all six wireframes; Stage 6 specification pack; Stage 7 data/library/exchange contracts and owner decisions.
3. Resolve every duplicate, supersession, status conflict and taxonomy conflict with source path, date, exact blob SHA, precedence reason and disposition.
4. Derive a unique atomic ID for each independent paragraph, bullet, table row, field, invariant, UI interaction, state, data contract, error/cancel/retry path, test criterion and acceptance criterion. Retain the source location and verbatim/faithful requirement wording; never merge unrelated atoms.
5. Cross-link tasks, prior matrices, reports and findings to the normative atomic IDs; classify each as corroborating evidence, historical, superseded, contradictory, or unresolved.
6. Publish the requirement matrix and evidence index as a separate checkpoint; do not infer implementation completion from the source register.

**W1-B status: NOT STARTED.** This W1-A report does not certify Stage 1–7 conformance or completion.

## 8. Verification and boundaries

- Live TZ branch/tree readback: VERIFIED at `b010edfcd117493e09badc695345295bafbff60e` / `77b148ea526782bd19221f3bdcabe05fb9626f45`.
- Recursive tree response: not truncated; exact count `237`.
- Every file-level row below uses path, size and blob SHA from that same live tree snapshot.
- Full content of every file was **not** read in W1-A; no clause-level requirement is claimed extracted.
- Product source/branches/PRs/CI/releases and user data: NOT MODIFIED.
- W1-A classification of 237 files: COMPLETE.
- W1-B atomic requirements matrix: NOT STARTED.

---
