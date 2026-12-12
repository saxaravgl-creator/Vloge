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
