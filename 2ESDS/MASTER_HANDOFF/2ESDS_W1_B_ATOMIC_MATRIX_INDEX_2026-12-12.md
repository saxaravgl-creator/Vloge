# W1-B — индекс атомарной матрицы требований Stage 1–7

**Дата:** 2026-12-12  
**Статус:** IN PROGRESS — source atomization and source/evidence reconciliation continue.  
**Назначение:** единая точка входа для связанных shard-файлов атомарной матрицы W1-B.

The logical matrix is stored as linked stage-specific shards to keep each GitHub document within practical read/write limits. Stable requirement-ID namespaces preserve cross-file traceability. The total below counts only requirement rows, not index/metadata tables or explanatory sections.

## 1. Опубликованные shards

| Диапазон | Файл | Строк |
|---|---|---:|
| Stage 1 foundation/toolchain + Stage 2 semantic subsystem + Stage 3 effects/providers/budget | [W1-B Stage 1–3 matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE2_SEMANTIC_2026-12-12.md) | 1,089 |
| Stage 4 rendering engine | [W1-B Stage 4 rendering matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE4_RENDERING_2026-12-12.md) | 390 |
| Stage 5 owner-accepted product UX/UI specification and Appendices A–D | [W1-B Stage 5 product-spec shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_PRODUCT_SPEC_2026-12-12.md) | 1,463 |
| Stage 5.1–5.5 design artefacts and five SVG wireframes | [W1-B Stage 5 design artefacts shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_DESIGN_ARTIFACTS_2026-12-12.md) | 832 |
| Stage 5.6–5.8 Action IDs, components, interaction contracts and completeness audit | [W1-B Stage 5 actions/contracts shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE5_ACTIONS_CONTRACTS_2026-12-12.md) | 601 |
| Stage 6 normative specification pack | [W1-B Stage 6 specification shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE6_SPEC_2026-12-12.md) | 728 |
| Stage 6 owner QA checklists and stage package status crosswalk | [W1-B Stage 6 owner QA shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_MATRIX_STAGE6_OWNER_QA_2026-12-12.md) | 128 |
| **Current total** | | **5,231** |

### 1.1 Per-stage totals

| Stage | Rows | Source status |
|---|---:|---|
| Stage 1 | 166 | Available-source tranche complete; original specification missing |
| Stage 2 | 843 | Available semantic-source tranche complete; two required source docs missing |
| Stage 3 | 80 | Available-source tranche complete; primary specification and ADR-007/008/009 missing |
| Stage 4 | 390 | Stage4 specification and structured tables atomized |
| Stage 5 | 2,896 | Product spec, 5.1–5.5 design artefacts/wireframes, 5.6–5.8 actions/contracts/audit atomized |
| Stage 6 | 856 | Normative specification pack and owner QA checklists atomized; implementation/host evidence not certified |
| Stage 7 | 0 | NOT STARTED |
| **Total** | **5,231** | **Stages 1–6 source atomization in progress/reconciliation** |

### 1.2 Requirement ID namespaces

- `S1-*` — Stage 1 foundation, architecture and toolchain.
- `S2-*` — Stage 2 semantic classes, registry, rules, accepted markup and combination matrix.
- `S3-*` — Stage 3 effect provider/runtime/budget contract and related source gaps.
- `S4-*` — Stage 4 rendering, validators, render plan, palette/background, adapters, CSS isolation, lifecycle, QA and accepted decisions.
- `S5-SPEC-*` — owner-accepted master product spec atoms and table rows.
- `S5-README-*`, `S5-INVENTORY-*`, `S5-IA-*`, `S5-FLOWS-*`, `S5-VISUAL-*`, `S5-WIREFRAMES-*` — detailed Stage 5 subdocuments.
- `S5-SVG-*` — SVG wireframe geometry metadata and individual visible text labels.
- `S5C-*` — per-action records, component/action catalogue, typed contracts and completeness audit.
- `S6-*` — Stage6 normative specification atoms, decision-status rows and owner QA evidence criteria.

Future Stage7 shards must use `S7-*`; do not reuse IDs.

## 2. Source and status conventions

Every matrix row should include:
1. Stable requirement ID and stage.
2. Exact source path + line/section (or structured table/SVG text node).
3. One independent requirement or acceptance criterion; do not merge unrelated requirements.
4. Owner/ADR status separated from implementation-evidence status.
5. Exact implementation pointer, user path/Action ID where applicable, data/schema contract, tests and exact evidence.
6. Status such as NOT VERIFIED, BLOCKED, NOT MEASURED, SUPERSEDED, ACCEPTED or a supported verified state.
7. Finding/decision/residual where relevant.

Important evidence rules:
- Source atomization is not an implementation PASS.
- A green CI/Package run proves only its exact SHA and actual job steps, not each requirement.
- A handler registry or DOM label alone does not prove a complete user path.
- A historical report's PASS is not current evidence on a different commit.
- Physical Obsidian Desktop/Android behavior and performance measurements must remain separate from CI/synthetic evidence.
- Owner acceptance of a design specification is not acceptance of its implementation.
- Proposed icons/feedback profiles and other proposed decisions must not be silently promoted to accepted.
- Historical code inventory and gaps must be revalidated against live exact product SHA before being treated as present truth.
- Owner QA checklists are acceptance criteria, not completed tests. Every actual run must record installed exact SHA, host/device/app version and observed results.
- Old Stage6 documentation-only / implementation-not-authorized statements from 2026-12-03 are superseded operationally by the owner-authorized full Stage1–7 task dated 2026-12-10; unrelated product-safety boundaries remain in force.

## 3. Current stage coverage and open findings

| Stage | Atomization state | Rows | Important open source/evidence notes |
|---|---|---:|---|
| Stage 1 | Available accepted-source tranche complete | 166 | Original standalone Stage1 specification not found; W1B-FIND-004 BLOCKED. |
| Stage 2 | Available semantic-source tranche complete | 843 | Group E ordering conflict; stale local catalog; two required source docs missing. W1B-FIND-001…003. |
| Stage 3 | Available source tranche complete | 80 | Original Stage3 primary spec and ADR-007/008/009 not found; real effect performance not measured. W1B-FIND-005/006. |
| Stage 4 | Specification source tranche complete | 390 | Stale phase-4 local docs after accepted ADR-002/004; host runtime/performance still outstanding. W1B-FIND-007/008. |
| Stage 5 | Available design/action/contract source tranches complete | 2,896 | Design baseline accepted, not implementation acceptance; action visual/icon proposals remain proposal; historic inventory/audit claims need live revalidation. |
| Stage 6 | Specification and owner-QA source tranches complete | 856 | W1B-FIND-009 stale 2026-12-03 operational stop language; old ADR-002 PROPOSED status superseded; owner QA remains NOT VERIFIED/NOT MEASURED. |
| Stage 7 | NOT STARTED | 0 | Next: schemas, persistence contracts, library semantics, import/export, backups, restore, migration, rollback, corruption/fault recovery and security budgets. |

### 3.1 Open/reconciled findings

- `W1B-FIND-001` — P2 OPEN: approved v1.1 Group E order differs from product ids/registry/local golden order.
- `W1B-FIND-002` — P2 OPEN: product-local `docs/phase-2/semantic-catalog.md` contains stale ADR/proposal language.
- `W1B-FIND-003` — BLOCKED: two mandatory Stage2 source docs not found.
- `W1B-FIND-004` — BLOCKED: no standalone Stage1 normative specification found.
- `W1B-FIND-005` — BLOCKED: no standalone Stage3 spec and no ADR-007/008/009 source files found.
- `W1B-FIND-006` — NOT MEASURED: actual effect-composition performance; ADR-017 defaults are policy, not measurement.
- `W1B-FIND-007` — P2 OPEN: stale Stage4/other local docs still say ADR-002 PROPOSED/CM6 deferred despite later accepted ADR-002/004.
- `W1B-FIND-008` — NOT VERIFIED / NOT MEASURED: Stage4 owner acceptance does not prove host/device runtime or performance.
- `W1B-FIND-009` — P2 OPEN: Stage6 governance/README still retain 2026-12-03 documentation-only / no-implementation authorization wording, superseded operationally by the owner-authorized 2026-12-10 full Stage1–7 task.

Reconciliations:
- `W1B-CLARIFICATION-001`: ADR-002 ACCEPTED (2026-12-06) format + ADR-004 ACCEPTED (2026-12-07) inline scope are chronological supersession, not conflicting current contracts.
- `W1B-CLARIFICATION-002`: historic Stage4 G-01 independent Palette/Background claim is superseded by current exact-baseline optional branches and direct tests.
- `W1B-CLARIFICATION-003`: old Stage6 ADR-002 PROPOSED/CM6 blocked text is superseded by accepted ADR-002/004.
- G-04 is accepted with conditions; G-10 typed repository ports and G-11-C per-surface adapter capabilities are accepted source decisions, not blanket implementation QA.
- Stage6 2026-12-03 research notes are dated evidence; re-check current official standards when implementing a changed or new decision.
- OWNER_QA historical SHA `48550143d09699f2059ad5811e64d21862952cc6` and 145-test CI run `47338805490` are historical only; do not apply to current W0 baseline or a later SHA.

## 4. Next W1-B execution order

1. Atomize Stage7 schemas, persistence contracts, library semantics, import/export, backups/restores, migrations, rollback, corruption/fault recovery and security budgets.
2. Atomize the active 2026-12-10 Stage1–7 execution task and its autonomous continuation supplement. Cross-link repeated operational criteria to normative requirement IDs rather than duplicating semantics.
3. Link historical reports, audit matrices, findings and old checkpoints to current requirement IDs and mark them corroborating, historical, superseded, contradictory or unresolved.
4. Only after source atomization is sufficiently complete, populate per-row implementation trace, user paths, Action IDs, schemas, exact test names, current-head CI and evidence verdicts. Do not claim full Stage1–7 conformance from this matrix alone.

## 5. Boundaries

W1-B is requirements atomization and source/evidence reconciliation. It does not authorize an unbounded implementation rewrite or Stage8. Product code, release/tag and user vault/data boundaries remain in force. Missing sources stay BLOCKED until their authoritative copies are located.
