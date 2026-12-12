# W1-B — индекс атомарной матрицы требований Stage 1–7

**Дата:** 2026-12-12  
**Статус:** IN PROGRESS — атомизация источников и связка требований с implementation/evidence продолжаются.  
**Назначение:** единая точка входа для всех shards атомарной матрицы W1-B.

Из-за размера Stage 1–3 файла и ограничений GitHub Contents API единая логическая матрица хранится в связанных stage-specific shards. Ни один shard не следует трактовать как отдельное полное ТЗ. Stable requirement IDs обеспечивают связь и последующее объединение.

## 1. Опубликованные shards

| Диапазон | Файл | Строк |
|---|---|---:|
| Stage 1 foundation/toolchain + Stage 2 semantic subsystem + Stage 3 effects/providers/budget | [W1-B Stage 1–3 matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE2_SEMANTIC_2026-12-12.md) | 1,089 |
| Stage 4 rendering engine | [W1-B Stage 4 rendering matrix shard](../EXECUTION_REPORTS/2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE4_RENDERING_2026-12-12.md) | 390 |
| **Current total** | | **1,479** |

### 1.1 Requirement ID namespaces

- `S1-*` — Stage 1 foundation, architecture and toolchain.
- `S2-*` — Stage 2 semantic classes, registry, rules, accepted markup and combination matrix.
- `S3-*` — Stage 3 effect provider/runtime/budget contract and related source gaps.
- `S4-*` — Stage 4 rendering, validators, render plan, palette/background, adapters, CSS isolation, lifecycle, QA and accepted decisions.
- Future Stage 5–7 shards must use `S5-*`, `S6-*`, `S7-*` respectively. Do not reuse IDs.

## 2. Source and status conventions

Every matrix row should include:
1. Stable requirement ID and stage.
2. Exact source path + line/section (or structured table row).
3. One independent requirement/acceptance criterion; don't combine unrelated requirements.
4. Owner/ADR status separated from implementation-evidence status.
5. Exact implementation pointer, user path/Action ID where applicable, data/schema contract, tests and exact evidence.
6. Status such as NOT VERIFIED, BLOCKED, NOT MEASURED, SUPERSEDED or a supported verified state.
7. Finding/decision/residual where relevant.

Important evidence rules:
- A source atomization row is not a PASS verdict.
- A green CI/Package run proves only its exact SHA and its actual job steps, not every requirement.
- A handler registry or DOM label alone does not prove a complete user path.
- A historical report's PASS is not current evidence on a different commit.
- Physical Obsidian Desktop/Android behavior and performance measurements must remain separate from synthetic/CI evidence.
- A historical claim superseded by a later accepted ADR or live source must be labelled as such, with the supersession reason preserved.

## 3. Current stage coverage

| Stage | Atomization state | Rows | Important open source/evidence notes |
|---|---|---:|---|
| Stage 1 | Available accepted-source tranche complete | 166 | Original standalone Stage 1 specification not found; `W1B-FIND-004` BLOCKED. |
| Stage 2 | Available semantic-source tranche complete | 843 | Group E ordering conflict; stale local catalog; two required source docs missing. `W1B-FIND-001…003`. |
| Stage 3 | Available source tranche complete | 80 | Original Stage 3 primary spec and ADR-007/008/009 not found; real effect performance not measured. `W1B-FIND-005/006`. |
| Stage 4 | Source-specification tranche complete | 390 | Stale phase-4 local docs after accepted ADR-002/004; host runtime/performance still outstanding. `W1B-FIND-007/008`. |
| Stage 5 | NOT STARTED | 0 | Next: owner-accepted product spec + all 5.x design docs and SVG wireframes. |
| Stage 6 | NOT STARTED | 0 | Next: normative specification pack, governance, contracts, 6.1–6.7 and QA protocols. |
| Stage 7 | NOT STARTED | 0 | Next: persistence, schemas, library/exchange, import/export, backups, restore, migration, recovery. |

## 4. Current open/reconciled findings

- `W1B-FIND-001` — P2 OPEN: approved v1.1 Group E order differs from product ids/registry/local golden order.
- `W1B-FIND-002` — P2 OPEN: product-local `docs/phase-2/semantic-catalog.md` contains stale ADR/proposal language.
- `W1B-FIND-003` — BLOCKED: two mandatory Stage 2 source docs not found.
- `W1B-FIND-004` — BLOCKED: no standalone Stage 1 normative specification found.
- `W1B-FIND-005` — BLOCKED: no standalone Stage 3 spec and no ADR-007/008/009 source files found.
- `W1B-FIND-006` — NOT MEASURED: actual effect-composition performance; ADR-017 defaults are policy, not measurement.
- `W1B-FIND-007` — P2 OPEN: stale Stage 4 local docs still say ADR-002 PROPOSED/CM6 deferred despite later accepted ADR-002/004.
- `W1B-FIND-008` — NOT VERIFIED / NOT MEASURED: Stage 4 owner acceptance does not prove host/device runtime or performance.

Reconciliations:
- `W1B-CLARIFICATION-001`: ADR-002 ACCEPTED (2026-12-06) format + ADR-004 ACCEPTED (2026-12-07) inline scope are chronological supersession, not conflicting current contracts.
- `W1B-CLARIFICATION-002`: historic Stage 4 G-01 independent Palette/Background claim is superseded by current exact-baseline optional branches and direct tests.

## 5. Next W1-B execution order

1. Atomize the owner-accepted Stage 5 UX/UI product spec and every Stage 5 design artifact, including all wireframes/SVGs; make visual requirements individually traceable.
2. Atomize the full Stage 6 specification pack, UI foundation, navigation, catalog, actions/feedback, editors, selection/bulk operations, integration QA and owner QA checklists.
3. Atomize Stage 7 schemas, persistence contracts, library semantics, import/export, backup/restore, migration, rollback, corruption/fault recovery and security budgets.
4. Atomize the active 2026-12-10 Stage 1–7 execution task and its autonomous continuation supplement. Cross-link repeated operational criteria to normative requirement IDs instead of duplicating requirements.
5. Link historical reports, audit matrices, findings and old checkpoints to current requirement IDs and mark them corroborating, historical, superseded, contradictory or unresolved.
6. Only after source atomization is sufficiently complete, populate per-row implementation trace, user paths, Action IDs, schemas, exact test names, current-head CI and evidence verdicts. Do not claim full Stage 1–7 conformance from this matrix alone.

## 6. Boundaries

W1-B is requirements atomization and source/evidence reconciliation. It does not authorize an unbounded implementation rewrite or Stage 8. Product code, release/tag and user vault/data boundaries remain in force. Missing sources stay BLOCKED until their authoritative copies are located.
