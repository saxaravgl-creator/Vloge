# W1-B — индекс атомарной матрицы требований Stage 1–7

**Дата:** 2026-12-12  
**Статус:** IN PROGRESS — source atomization and source/evidence reconciliation continue.

## 1. Опубликованные shards

| Диапазон | Файл | Строк |
|---|---|---:|
| Stage 1 foundation/toolchain + Stage 2 semantic subsystem + Stage 3 effects/providers/budget | [W1-B Stage 1–3 matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE2_SEMANTIC_2026-12-12.md) | 1,089 |
| Stage 4 rendering engine | [W1-B Stage 4 rendering matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE4_RENDERING_2026-12-12.md) | 390 |
| Stage 5 owner-accepted product UX/UI specification and Appendices A–D | [W1-B Stage 5 product-spec shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_PRODUCT_SPEC_2026-12-12.md) | 1,463 |
| Stage 5.1–5.5 design artefacts and five SVG wireframes | [W1-B Stage 5 design artefacts shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_DESIGN_ARTIFACTS_2026-12-12.md) | 832 |
| Stage 5.6–5.8 Action IDs, components, interaction contracts and completeness audit | [W1-B Stage 5 actions/contracts shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_ACTIONS_CONTRACTS_2026-12-12.md) | 601 |
| Stage 6 normative specification pack | [W1-B Stage 6 specification shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE6_SPEC_2026-12-12.md) | 728 |
| Stage 6 owner QA checklists | [W1-B Stage 6 owner QA shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_STAGE6_OWNER_QA_2026-12-12.md) | 128 |
| Stage 7 new product data/library/exchange + historical persistence crosswalk | [W1-B Stage 7 matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE7_DATA_LIBRARY_EXCHANGE_2026-12-12.md) | 1179 |
| **Current total** | | **6,410** |

## 2. Per-stage totals and taxonomy

| Stage | Rows | Source status |
|---|---:|---|
| Stage 1 foundation/toolchain | 166 | Available-source tranche complete; original specification missing |
| Stage 2 semantic subsystem | 843 | Available semantic-source tranche complete; two required source docs missing |
| Stage 3 effects/providers/budget | 80 | Available-source tranche complete; primary specification and ADR-007/008/009 missing |
| Stage 4 rendering engine | 390 | Owner-accepted specification atomized; host runtime/performance separate |
| Stage 5 product design/actions/contracts | 2,896 | Owner-accepted design baseline, not implementation acceptance |
| Stage 6 UI/use-case specification and QA criteria | 856 | Normative source and manual QA criteria atomized; no host QA execution |
| Stage 7 data/library/exchange (new product taxonomy) plus legacy technical persistence crosswalk | 1179 | Source atomization complete for available sources; no implementation conformance declared |
| **Total** | **6,410** | **Stages 1–7 sources represented in linked shards; evidence/conformance pass remains** |

### Stage7 row composition
- New taxonomy product-spec §§18–23: 339 atoms/table rows.
- Historical legacy technical Stage7 task/audit/reports: 822 crosswalk rows.
- Current canonical product data/storage/library paths: 17 implementation pointers, not requirements or PASS evidence.
- Taxonomy and owner-acceptance clarifications: 2 rows.

## 3. Stable requirement namespaces

- `S1-*` — Stage 1 foundation/toolchain.
- `S2-*` — Stage 2 semantic classes/markup/combination rules.
- `S3-*` — Stage 3 effects/providers/budgets.
- `S4-*` — Stage 4 rendering.
- `S5-SPEC-*`, `S5-<doc>-*`, `S5-SVG-*`, `S5C-*` — Stage 5 product spec, design artefacts, wireframes, Action IDs/contracts/audit.
- `S6-*` — Stage 6 normative spec and owner-QA acceptance criteria.
- `S7-PRODUCT-SPEC-*` — new product Stage7 data/library/exchange UX requirements.
- `S7-LEGACY-*` — old technical Stage7 persistence task/audit/history crosswalk.
- `S7-PRODUCT-CODE-POINTER-*` — current product code paths found in the W0 baseline; path presence only, not a requirement PASS.

## 4. Source/status rules

- Every row must keep source/line, owner decision state, implementation state, test/evidence, finding and residual separate.
- A source atomization row is not PASS.
- A green CI/Package run proves only its exact SHA and actual job steps.
- Action registry presence does not prove complete visible UI/user journey.
- Owner acceptance of design specifications is not implementation acceptance.
- Physical Desktop/Android, accessibility and performance items require actual host/device records and exact installed SHA.
- Historical Stage7 technical PASS claims do not transfer to new product Stage7 or to a different commit.
- Owner-QA checklists are acceptance criteria, not completed tests.

## 5. Open findings and clarifications

- W1B-FIND-001 P2 OPEN: Group E order discrepancy between approved catalog v1.1 and product ids/registry/local golden order.
- W1B-FIND-002 P2 OPEN: stale product-local semantic-catalog document.
- W1B-FIND-003 BLOCKED: two mandatory Stage2 source docs not found.
- W1B-FIND-004 BLOCKED: no standalone Stage1 normative specification found.
- W1B-FIND-005 BLOCKED: no standalone Stage3 spec and no ADR-007/008/009 sources found.
- W1B-FIND-006 NOT MEASURED: actual effect-composition performance.
- W1B-FIND-007 P2 OPEN: stale ADR-002 PROPOSED / parser-CM6 deferred wording in older docs.
- W1B-FIND-008 NOT VERIFIED/NOT MEASURED: Stage4 host/device runtime and performance evidence outstanding.
- W1B-FIND-009 P2 OPEN: old Stage6 implementation stop/authorization wording superseded operationally by owner-authorized 2026-12-10 task.

Taxonomy clarifications:
- W1B-CLARIFICATION-001 ADR-002 accepted 2026-12-06 + ADR-004 accepted 2026-12-07 are chronological scope decisions.
- W1B-CLARIFICATION-002 historic Stage4 G-01 independent Palette/Background claim is superseded by current exact-baseline source/tests.
- W1B-CLARIFICATION-003 old Stage6 ADR-002 proposal status is superseded.
- Stage7 clarification row distinguishes legacy technical persistence Stage7 from new product data/library/exchange Stage7. Owner acceptance on legacy 7.1–7.7 is not new-taxonomy Stage7 implementation acceptance.

## 6. Next W1-B queue

1. Atomize the active 2026-12-10 full Stage1–7 execution task and its autonomous continuation supplement. Cross-link repeated operational criteria to normative requirement IDs rather than duplicating semantics.
2. Link historical reports/findings/audits to current requirement IDs and classify them as corroborating, historical, superseded, contradictory or unresolved.
3. Populate implementation paths, visible user paths, Action IDs, schemas, exact test names, current-head CI and evidence verdicts after revalidation on exact current SHA.
4. Keep host/device, accessibility and performance evidence separate from CI/synthetic evidence.

## 7. Boundaries

W1-B remains a requirements/source/evidence matrix, not an implementation completion certificate. No product code, product branch, product PR, workflow, tag, release, owner vault, notes, settings or real `data.json` changed. Stage8 remains out of scope.


---

## 8. Active execution mandate crosswalk (separate control layer)

[W1-B active Stage1–7 execution task and autonomous continuation crosswalk](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_ACTIVE_TASK_AND_CONTINUATION_2026-12-12.md)

- Active full owner-authorized task atoms: 597.
- Autonomous continuation supplement atoms: 189.
- **Control/procedure rows: 786.**
- These rows are NOT included in the normative product requirement total of 5,231. They capture execution authority, audit scope, evidence gates, checkpoint/reporting procedure, recursive READY queue and hard constraints.
- Each row carries the related S1–S7 namespace; cross-link these to exact normative requirement IDs rather than duplicating product semantics.
- The active task is dated 2026-12-10, supersedes the older operational resume plan and the continuation supplement adds to it, but neither replaces the primary product specifications or accepted ADRs.


---

## 9. Historical audit and active-task crosswalks (separate control/evidence layers)

- [Active Stage1–7 execution task and autonomous continuation crosswalk](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_ACTIVE_TASK_AND_CONTINUATION_2026-12-12.md) — **786 control/procedure rows**. These are separate from product requirement totals.
- [Historical audit/findings/evidence crosswalk](../EXECUTION_REPORTS/2ESDS_W1_B_EVIDENCE_AND_HISTORICAL_AUDIT_CROSSWALK_2026-12-12.md) — **1563 historical/evidence rows**. These are separate from product requirement totals and must not transfer historical PASS/CLOSED to the current product SHA.


---

## 10. Stage 3 recovered candidate-source layer — 2026-12-12

The earlier W1B-FIND-005 “missing Stage 3 specification / ADR-007/008/009” conclusion is corrected: the sources were found on the divergent historical TZ branch `docs/phase-3-effects-builder-spec` @ `3f26ecb5358dcda1c16b8386def90830ef7dd0a4` (tree `56f57e2e1800a3dfe8f75af399e865fcba85a279`, 66 entries, `truncated=false`). The branch is 15 ahead / 631 behind TZ main; it has no PR. The branch README and product D1 owner-decision document retain an explicit owner-acceptance gate. Therefore source availability is recovered, but current normative authority is **BLOCKED / D1 OPEN**.

### 10.1 Candidate shards — not included in 6,410 normative rows

| Candidate shard | Atoms | Readback blob SHA |
|---|---:|---|
| [Stage 3 master spec](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_MASTER_SPEC_2026-12-12.md) | 899 | `7cd2f8830e1b0304c65879ee34598f978be69445` |
| [Stage 3 Extension spec](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_EXTENSION_SPEC_2026-12-12.md) | 624 | `1d5c72b00a0109179343ce70f6879d21fe7c4aa6` |
| [Stage 3 ADRs and acceptance criteria](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_ADR_ACCEPTANCE_2026-12-12.md) | 125 | `3c02045803ce6ddb1aa768768590c8e46c81277c` |
| [Stage 3 schemas and visual contracts](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_SCHEMA_VISUAL_CONTRACTS_2026-12-12.md) | 349 | `dfdf72cb2418807e8a76ce89a63baf463c56f99e` |
| **Candidate subtotal** | **1,997** | |

All candidate rows are NOT VERIFIED. Keep them separate until D1 is resolved; do not add them to the normative 6,410 total.

Detailed source/authority and implementation checkpoint: [W1-B Stage 3 source recovery and implementation findings](../EXECUTION_REPORTS/2ESDS_W1_B_STAGE3_SOURCE_RECOVERY_AND_IMPLEMENTATION_FINDINGS_2026-12-12.md).

### 10.2 Implementation trace addition

- Product budget overrun fix is proposed in fork Draft PR [#5](https://github.com/saxaravgl-creator/2esds/pull/5), exact head `690a5347558de8774c3969a9f2f9e87073c40708`; CI `48932090193` and Package `48932090182` both SUCCESS. Not merged upstream.
- W1B-FIND-010 P2 OPEN: candidate ADR-008 API-major/capability enforcement does not appear implemented/tested by the current effect registry. Authority gate remains D1; no code change made for this finding.
- W1B-FIND-006 remains NOT MEASURED; static budget limits are not physical performance benchmarks.

## 11. Updated W1-B queue

1. Continue exact-SHA code/test mapping for the already-authorized Stage 1–7 requirements.
2. Trace the accepted product ADR-017 budget contract and the PR #5 regression on its final exact head.
3. Keep the recovered Stage 3 Extension candidate rows separate until D1 authority is reconciled; meanwhile test only the portion already anchored by accepted product ADR-017.
4. Verify registry major-version and capability behavior once the authoritative compatibility contract is settled.
5. Keep host/device, accessibility and performance evidence separate from CI/synthetic evidence.


### 10.3 Additional code-trace finding

- **W1B-FIND-011 (P2 OPEN):** custom provider descriptors can be marked `applied` in RenderPlan, but the CSS emitter only converts built-in effect types and silently drops unrecognized types (`layerToBackgroundImage → null → continue`). The current `esds.mesh` test asserts RenderPlan inclusion but not final CSS emission; its fixture contains a per-layer core radial fallback that is not consumed by the emitter. Detailed anchors and disposition are in the Stage 3 recovery/findings report. Do not redesign the provider API until D1 authority is resolved; next READY step is an integration contract/test for applied-vs-emitted state and diagnostic fallback.


### 10.4 Post-merge status correction

PR [#5](https://github.com/saxaravgl-creator/2esds/pull/5) is now CLOSED / MERGED by squash into the isolated fork branch `delivery/w1-stage3-budget-base-2026-12-12` at `08e01f61c7b3fcdcc41d6470f270d178ff0824bb`. The branch is one commit ahead / zero behind canonical `11b0c3b`. Post-merge CI [48932692294](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692294) and Package [48932692291](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692291) both SUCCESS; 98 files / 1,104 tests. This remains a fork-only integration, not an upstream merge/release.

The detailed Stage 3 recovery report includes new W1B-FIND-011: custom provider layers may be marked applied in RenderPlan and then silently omitted by the built-in CSS emitter, without consuming the fixture's layer fallback or issuing a diagnostic. W1B-FIND-010 and W1B-FIND-011 remain OPEN.


### 10.5 Stage 3 implementation-to-test trace and current PR #6

[Stage 3 implementation-to-test trace](../EXECUTION_REPORTS/2ESDS_W1_B_STAGE3_IMPLEMENTATION_TO_TEST_TRACE_2026-12-12.md), blob `5756c7f06ab443666e635a42daaa2bcb0b38f3e2`, maps all eight active Stage 3 acceptance checks to current code, tests and exact evidence. No matrix row totals changed.

- Check 2 (budget) is PASS on fork candidate after PR #5 merge `08e01f6`, post-merge CI/Package PASS, 98 files / 1,104 tests.
- Checks 1, 3, 4 and 5 are PARTIAL; checks 6 and 7 remain OPEN; check 8 ADR-002 owner status is reconciled as accepted.
- **W1B-FIND-012 P2 OPEN:** provider.validate exceptions previously escaped and aborted validation of independent layers. Fix + regression test in [PR #6](https://github.com/saxaravgl-creator/2esds/pull/6), head `64685007eb9d91935c94e06eb0f7bc36e91e5d5d`; exact-head CI `48933035174` and Package `48933035183` pending at this checkpoint.
- Findings W1B-FIND-010, -011 and -012 remain tracked separately; candidate Stage 3 extension authority is still D1-gated.


### 10.6 PR #6 post-merge update

**W1B-FIND-012 is CLOSED on the isolated fork delivery candidate.** Draft PR [#6](https://github.com/saxaravgl-creator/2esds/pull/6) was squash-merged at `6ba0df66ef4193845039bb16a127be49e0082f85`. Pre-merge exact-head CI/Package runs `48933174863` / `48933174834` passed (99 files / 1,105 tests). Post-merge CI [48933375714](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375714) and Package [48933375748](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375748) also passed on the merge SHA; 0.1.3 package, checksums and six-entry ZIP integrity verified. Artifact [16598902123](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375748/artifacts/16598902123), SHA-256 `9f231ae83d758d507aedae7b831da658ec80b467bef50a92de370d5ceae5469e`.

Stage 3 trace checklist: budget item 2 and provider fault-isolation item 6 are PASS on the fork candidate; 1, 3, 4, 5 remain PARTIAL; 7 remains OPEN / FIND-011; 8 source status reconciled. FIND-010 remains OPEN. Both PR #5 and #6 are fork-only integrations; the fork delivery branch is now 2 ahead / 0 behind the canonical baseline. Official upstream is unchanged.


### 10.7 PR #7 — provider contract and custom rendering closure

**W1B-FIND-010 and W1B-FIND-011 are CLOSED on the isolated fork delivery candidate.** PR [#7](https://github.com/saxaravgl-creator/2esds/pull/7) merged by squash at `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9` into `delivery/w1-stage3-budget-base-2026-12-12`.

- PR-head CI [48935015369](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015369) / Package [48935015377](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015377): SUCCESS, 99 files / 1,109 tests.
- Post-merge CI [48935252047](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252047) / Package [48935252037](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037): SUCCESS on exact merge SHA, 99 files / 1,109 tests; 0.1.3 package, checksums and ZIP integrity.
- Artifact [16599967178](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037/artifacts/16599967178), digest `sha256:45f13534760b4e04470acf640c201d5b5bf3bf20c8075b17e534547d7111fcd9`.

Updated Stage 3 checklist: items 1, 2, 6 and 7 PASS on fork candidate; 3, 4, 5 PARTIAL; 8 source reconciled. Findings 010/011/012 CLOSED on this candidate. This is not upstream integration; official MyFajr/2esds remains unchanged. Fork branch is three commits ahead / zero behind canonical `11b0c3b`.

---

## 12. Stage 1 implementation-to-test trace — PR #8, 2026-12-12

[Stage 1 implementation-to-test trace](../EXECUTION_REPORTS/2ESDS_W1_B_STAGE1_IMPLEMENTATION_TO_TEST_TRACE_2026-12-12.md)

- Exact PR source HEAD: `92bef59fa517c56c72189efab57fbcd998876492`; PR [#8](https://github.com/saxaravgl-creator/2esds/pull/8) remains OPEN / DRAFT on fork base `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9`.
- Exact-head CI [48950667967](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667967) and Package [48950667974](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667974) both SUCCESS; both checkout logs explicitly show the same source HEAD; 100 test files / 1,110 tests passed.
- Package 0.1.3 / minApp 1.5.0; installable inventory, rebuild reproducibility, SHA-256 checks and Android ZIP structure verified. Artifact [16606542767](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667974/artifacts/16606542767), archive digest `sha256:0cf69a479839c243d7894e24c36c90d67934bb317575ab357729e031142a9aa6`.
- PR #8 adds the fail-on-zero-tests policy, AST core-boundary guard, accurate synthetic/host test boundaries, exact-head CI checkout, artifact source-SHA label and local `npm run check` package-validation parity.
- Stage 1 remains **PARTIAL**, not complete. Existing Stage 1 inventory remains 166 atoms. **W1B-FIND-004 stays BLOCKED** because the standalone approved Stage 1 normative specification/DoD remains unavailable. Current host/device runtime is NOT VERIFIED. No matrix totals or atom statuses were silently changed by this trace.
- Official upstream `MyFajr/2esds` remains unchanged at `delivery/android-installable@11b0c3b683bafc0e26bb9038f0539a0cc0334743`; PR #8 is fork-only and not merged.

**Next:** continue Stage 1 row-level reconciliation / source recovery, then audit Stage 2 against its required primary documents and current exact product SHA. Existing matrix shards and findings remain canonical; do not generate duplicate matrices.

---

## 13. Stage 2 — текущая контрольная точка W1-B2 (2026-12-12)

**Статус:** IN PROGRESS. Это фиксация промежуточного результата проверки, а не закрытие Stage 2 и не PASS.

### 13.1 Что обнаружено по нормативным источникам

Повторная сверка дерева репозитория `MyFajr/TZ` выявила ранее неучтённые источники:

- `2ESDS_Каталог_семантических_классов_v1.1_утверждённые_определения.md` — каталог v1.1 найден, в том числе на `main` и нескольких исторических ветках.
- `2ESDS_ТЗ_семантические_классы_и_визуальная_система.md` — общий документ по семантическим классам и визуальной системе найден на `main`.
- Отдельное подробное ТЗ Этапа 2 и самостоятельное ТЗ независимого аудита по ранее использованным точным названиям не локализованы.

**Важное уточнение:** прежнюю формулировку «каталог v1.1 не найден» считать исправленной. Сам факт наличия файла с названием «утверждённый» ещё не доказывает актуальное владельческое утверждение. Происхождение, история, статус на `main`, связи с ADR/решениями и применимость к текущей реализации ещё предстоит проверить. Поэтому W1B-FIND-003 пока не закрывается; статусы атомов и итоговые totals не меняются.

### 13.2 Начатая сверка реализации

На fork-кандидате `saxaravgl-creator/2esds`, ветка `fix/vitest-no-empty-suite-2026-12-12`, HEAD `92bef59fa517c56c72189efab57fbcd998876492`, просмотрены следующие участки:

- `src/core/semantic-classes/ids.ts`
- `src/core/semantic-classes/groups.ts`
- `src/core/semantic-classes/registry.ts`
- `src/core/semantic-classes/rules.ts`
- `src/core/semantic-classes/validation.ts`
- `src/core/semantic-classes/types.ts`
- `src/core/semantic-classes/index.ts`
- тесты: `catalog.test.ts`, `api.test.ts`, `combination-rules.test.ts`, `validation.test.ts`, `all-ids-visual-contract.test.ts`
- документация: `docs/phase-2/semantic-catalog.md`, `combination-matrix.md`, `baseline.md`, `WORKLOG.md`
- ADR: `docs/architecture/decisions/002-semantic-markup-format.md`

Это список просмотренных файлов, не заключение об их полном соответствии. Детальная построчная сверка всех 30 ID, определений, групп, registry/API, комбинаций и визуальных контрактов ещё не завершена. Отдельный Stage 2 тестовый прогон в рамках этой контрольной точки не выполнялся. Общий зелёный CI для PR #8 не считать доказательством PASS по каждому требованию Stage 2.

### 13.3 Что ещё не подтверждено

- авторитетность и хронология утверждения каталога v1.1;
- соответствие всех 30 определений и идентификаторов каталогу;
- соответствие пяти групп и их порядка нормативному источнику;
- согласованность registry, публичного API, rules и validation;
- полнота и корректность матрицы сочетаний;
- соответствие визуальных контрактов и тестов нормативным определениям;
- наличие обязательного отдельного подробного Stage 2 ТЗ и независимого аудиторского ТЗ либо доказательство, что они заменены другими утверждёнными источниками.

Никакие Stage 2 атомы не переведены в PASS/CLOSED только на основании обнаружения этих файлов. Существующие findings и матричные статусы сохраняются до проверки доказательств.

### 13.4 Следующий шаг при возобновлении

1. Проверить commit history, ветки, PR/merge и ссылки на владельческие решения для каталога v1.1 и общего ТЗ.
2. Зафиксировать точный нормативный baseline либо оставить источник authority-gated.
3. Сверить все 30 ID/определений/групп с кодом и тестами по каждому атомарному требованию Stage 2.
4. Разобрать расхождения и актуализировать существующие findings/матрицу без создания дубликатов.
5. Только затем запускать целевые проверки и, при необходимости, исправления в fork-кандидате с CI/Package на одном exact SHA.

**Граница контрольной точки:** выполнено обнаружение источников и начат первичный code trace. Stage 2 и W1-B2 НЕ завершены. Официальный `MyFajr/2esds` не изменялся; PR/merge/release по Stage 2 не выполнялись.
