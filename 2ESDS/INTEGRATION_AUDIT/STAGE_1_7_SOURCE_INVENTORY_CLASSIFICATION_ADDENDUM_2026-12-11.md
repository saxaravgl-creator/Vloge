# 2ESDS — дополнение к инвентарю источников: актуальный срез 2026-12-11

**Назначение:** зафиксировать разницу между inventory snapshot от 10 декабря и текущим состоянием `MyFajr/TZ`, а также предварительную классификацию источников по роли.  
**Важно:** это структурная классификация по источнику/папке; она НЕ означает, что все 237 документов уже прочитаны по предложениям.

## 1. Снимок inventory от 10 декабря

Исходный файл: [236-source inventory](../MASTER_HANDOFF/2ESDS_SOURCE_DOCUMENT_INVENTORY_2026-12-10.md)  
Git blob SHA: `96c8b4dcc0621f0abc2573f9be0ea157ef889aae`  
Inventory содержит 236 строк, 236 уникальных путей, без повторяющихся записей.

| Раздел inventory | Файлов |
|---|---:|
| Корневые документы `2ESDS/*` | 43 |
| `CONTINUATION_TASKS` | 10 |
| `EXECUTION_REPORTS` | 43 |
| `EXECUTION_TASKS` | 4 |
| `HANDOFF` | 3 |
| `INTEGRATION_AUDIT` | 18 |
| `STAGE_5` | 16 |
| `STAGE_6` | 72 |
| `STAGE_7` | 26 |
| `Testing` | 1 |
| **Всего** | **236** |

Типы в snapshot: 231 Markdown-файл и 5 SVG. В inventory записаны blob SHA и размеры файлов. Это snapshot на момент фиксации, не гарантия совпадения с live `main`.

## 2. Обнаруженное расхождение: live TZ уже содержит 237 файлов

Live `MyFajr/TZ:main`:
- branch HEAD: `b010edfcd117493e09badc695345295bafbff60e`;
- tree SHA: `77b148ea526782bd19221f3bdcabe05fb9626f45`;
- в `2ESDS/` — 237 файлов.

Commit `b010edf` добавил файл, которого нет в inventory snapshot:
- `2ESDS/CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md`;
- blob SHA: `6877b4facb363de8b414e2dc3af258da869485d5`;
- размер: 38,205 bytes.

Следовательно, текущий структурный срез: 43 root / **11 CONTINUATION_TASKS** / 43 reports / 4 execution tasks / 3 handoffs / 18 integration audits / 16 Stage 5 / 72 Stage 6 / 26 Stage 7 / 1 Testing = **237**. По типам: 232 Markdown и 5 SVG.

**Finding INV-001 — inventory snapshot устарел на один документ.** Исправлять исторический inventory задним числом нельзя: он корректно описывает свой snapshot. Для дальнейшей работы использовать 236-file inventory + явное дополнение к 237th source; новый полный live inventory сформировать отдельным append-only артефактом после классификации содержимого.

## 3. Предварительная классификация по назначению

| Класс | Типичные источники | Как использовать |
|---|---|---|
| Нормативные требования / owner decisions | исходные Stage 5–7 спецификации, Stage 6 specification, Stage 7 tasks, owner decision register, текущие ADR | Источник обязательств; читать целиком и атомизировать |
| Архитектурные и продуктовые контракты | `AGENTS.md`, ADR, architecture overview, схемы/контракты в code repo | Источник текущих инженерных ограничений и исполняемых контрактов |
| Исполнительские задачи / continuation | `EXECUTION_TASKS`, `CONTINUATION_TASKS`, latest owner task | Управляют порядком работы; не отменяют первичные требования |
| Аудит / findings / matrices | `INTEGRATION_AUDIT`, detailed stage audits, requirement/action matrices | Исторические и текущие доказательства; каждое утверждение повторно проверять на live SHA |
| Отчёты и checkpoints | `EXECUTION_REPORTS`, Grok reports, cycle reports | Только evidence на указанном в них SHA; не являются автоматически нормативными требованиями |
| Handoff / context | `HANDOFF`, current context, changelog | Навигация и resume protocol; проверять по live source |
| Визуальные артефакты | SVG wireframes в `STAGE_5/wireframes` | Сверка принятого UI placement; сначала подтвердить статус/актуальность макета |

Это пока классификация по папкам, не построчная классификация каждой записи inventory. Папки смешанные: например, root и continuation содержат как нормативные документы, так и исторические отчёты.

## 4. Фактически прочитанные первичные документы в Process 2A-1

### Продуктовый репозиторий `MyFajr/2esds:delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`

| Документ / код | Blob SHA | Роль |
|---|---|---|
| `AGENTS.md` | `9c720934505137c10ad8ce68ea01d9374a933532` | Текущие hard rules и Stage 2 pointers |
| `docs/architecture/overview.md` | `8f3bfba62a947fca0fd4b9632948c723ea397334` | Архитектура и границы |
| `docs/architecture/decisions/001-modular-monolith-and-toolchain.md` | `87a09f520da9ba388614592d7bca013bcef7fe72` | ADR-001, Accepted |
| `docs/architecture/decisions/002-semantic-markup-format.md` | `37f7b3257b183314387dcaaf23c279a05d8cb235` | ADR-002, ACCEPTED с Task 32 addendum |
| `docs/architecture/decisions/004-semantic-inline-scope.md` | `843c2ebc2a7b050aa1d4ebb1331054b0e95724b7` | ADR-004, ACCEPTED |
| `docs/phase-2/WORKLOG.md` | `3af3c358b906ff33ace41a5678aca90c672ee08c` | Текущее состояние Stage 2 и historical reconciliation |
| `docs/phase-2/baseline.md` | `ccc05ecd5052b987d5a4d6f59fec67133326f331` | Stage 2 baseline |
| `docs/phase-2/semantic-catalog.md` | `9ef9db88dc83422d4fff3007aab97790251ec1fc` | Каталог 30 смысловых ролей |
| `docs/phase-2/combination-matrix.md` | `4a712c3d629ac41fa05a088cb85061c18e43d80e` | Accepted conservative matrix v1.0 |

### Репозиторий исходных требований `MyFajr/TZ:main`

| Документ | Blob SHA | Роль |
|---|---|---|
| `2ESDS/OWNER_DECISION_AND_BACKLOG_REGISTER.md` | `4c25b3c62202ab88276363ef24e2bd10e5a2434e` | Owner approvals, supersession, delegated authority |
| `2ESDS/CONTINUATION_TASKS/STAGE_1_7_DEEP_AUDIT_AND_RESIDUAL_CLOSURE_AFTER_AD655DE_2026-12-08.md` | `c37447dcbdd12cfc362205ce14ced13f6602181e` | Текущая доступная формулировка Stage 1/2 в continuation task; не подменять ей ненайденную исходную спецификацию |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_1_AUDIT_2026-12-06.md` | `39c4c85f2891d474dd42447a9826e22c035de5b7` | Исторический Stage 1 audit |
| `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_2_AUDIT_2026-12-06.md` | `05a943ebfbafa78a63bf7cb54627e33a399acbf9` | Исторический Stage 2 audit |
| 237th task (см. §2) | `6877b4facb363de8b414e2dc3af258da869485d5` | Дополнительная owner instruction по autonomous execution/GitHub-only evidence |

## 5. Разрешение временных и нормативных конфликтов

1. Старые абзацы `PROPOSED` внутри ADR-002 и Stage 2 WORKLOG являются историей. Текущий заголовок ADR-002 и Addendum от 6 декабря фиксируют `ACCEPTED`; WORKLOG §Cycle 04 от 9 декабря прямо говорит, что старые PROPOSED statements superseded.
2. ADR-004 от 7 декабря фиксирует inline bracketed-span scope для всех 30 canonical IDs. Это не разрешает расширять грамматику без нового ADR.
3. Матрица 435 пар остаётся консервативной: 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED. UNDECIDED не становится ALLOWED.
4. Owner Decision Register §G подтверждает делегирование технических решений в границах существующих контрактов; запрещены изменение списка 30 IDs/5 групп, смешение Palette/Background, Light/Dark variants, table cell/row/column backgrounds, 32 декоративных Callouts, `:::` и доступ к личным данным/vault владельца.
5. Инструкция 237th file адресована Grok; её исполнительский scope не следует механически смешивать с текущим Vloge master task. В любом случае личный vault, notes и настройки владельца не трогаются. Любые desktop tests — только в изолированном disposable profile/vault, если это разрешено активным task и среда реально доступна.

## 6. Source gaps — не скрывать

- В `docs/phase-2/` продуктового репозитория есть WORKLOG/baseline/catalog/matrix, но нет отдельного полного `Stage 2 specification`. WORKLOG прямо говорит, что полная спецификация не закоммичена. Нужно установить точный первичный документ/путь в TZ и привязать его blob SHA.
- По 237-file inventory не найден отдельный исходный `Stage 1` specification file; доступные требования Stage 1 реконструируются из ADR-001, AGENTS, architecture overview и Stage1–7 continuation task. Требуется подтвердить, где хранится первоначальное Stage 1 ТЗ.
- 236-file inventory не перечисляет 237th owner task; он добавлен в live main после snapshot и описан в §2.

## 7. Граница завершённости

**Статус этого документа:** preliminary structural/authority classification completed for Process 2A-1. Это НЕ заявление, что прочитаны все 237 документов, атомизированы все требования или сертифицированы Stage 1–2. Полная per-document semantic classification продолжается в следующих checkpoint-ах.
