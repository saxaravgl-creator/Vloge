# 2ESDS — Process 2A-1 checkpoint: source intake and initial Stage 1–2 matrix

**Date:** 2026-12-11  
**Checkpoint ID:** `2ESDS-PROCESS-2A-1-SOURCE-INTAKE-STAGE1-2`  
**Master task:** [Stage 1–7 requirement reconciliation / AI Desktop E2E](../EXECUTION_TASKS/2ESDS_MASTER_STAGE_1_7_REQUIREMENT_RECONCILIATION_AI_DESKTOP_E2E_REMEDIATION_2026-12-11.md)  
**Vloge branch:** `coordination/2esds-stage1-7-30pct-2026-12-11`  
**Canonical product:** `MyFajr/2esds:delivery/android-installable`

## 1. Boundary of this checkpoint

This is a deliberately bounded first slice of Process 2A. It covers:
- re-reading the 236-source inventory snapshot and reconciling it with live `MyFajr/TZ:main`;
- structural classification of the inventory by folder/type;
- first-pass authority reconciliation for AGENTS, ADRs, owner decisions and Stage 1–2 source pointers;
- initial atomization and source/code/test mapping for 8 Stage 1 and 8 Stage 2 requirements;
- live exact-SHA revalidation of the official product baseline CI/Package.

It does **not** claim all 237 documents were individually read, all Stage 1–2 requirements were atomized, or any stage was certified.

## 2. Live baseline and reproducible evidence

| Item | Confirmed value |
|---|---|
| Product branch | `delivery/android-installable` |
| Exact product HEAD | `11b0c3b683bafc0e26bb9038f0539a0cc0334743` |
| Product version | `0.1.3` |
| CI | [Run 48545220330](https://github.com/MyFajr/2esds/actions/runs/48545220330) — SUCCESS |
| Package | [Run 48545220405](https://github.com/MyFajr/2esds/actions/runs/48545220405) — SUCCESS |
| CI test output | 98 test files / 1,103 tests passed |
| Current stage status | Stage 7 PARTIAL; Stages 1–7 NOT CERTIFIED |

The raw log was fetched for the exact CI run. It lists all five `tests/unit/semantic-classes/*` files and both semantic-markup parser suites as passed. This is exact-SHA automated evidence; not Desktop/Android host acceptance.

## 3. Inventory reconciliation

- Snapshot inventory SHA: `96c8b4dcc0621f0abc2573f9be0ea157ef889aae`.
- Snapshot: 236 unique paths, no duplicate rows; 231 Markdown + 5 SVG.
- Live TZ main SHA: `b010edfcd117493e09badc695345295bafbff60e`; tree SHA: `77b148ea526782bd19221f3bdcabe05fb9626f45`.
- Current live count: 237 files under `2ESDS/`.
- Extra document: `CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md`, SHA `6877b4facb363de8b414e2dc3af258da869485d5`, 38,205 bytes.
- The 236-row inventory remains a valid historical snapshot; it must not be silently edited to appear current.

The directory breakdown and provisional authority classification are in the [inventory classification addendum](../INTEGRATION_AUDIT/STAGE_1_7_SOURCE_INVENTORY_CLASSIFICATION_ADDENDUM_2026-12-11.md).

## 4. First atomic matrix

The first 16 atom rows are published separately:
[Stage 1–2 atomic matrix — Process 2A-1](../INTEGRATION_AUDIT/STAGE_1_2_ATOMIC_REQUIREMENTS_MATRIX_PROCESS_2A_2026-12-11.md).

Key confirmed Stage 2 contracts on current product HEAD:
- exactly 30 IDs, in stable order;
- exactly five groups A–E, 6/8/4/5/7;
- all 435 unordered pairs: 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED;
- parser scope for all 30 IDs is covered by current parser-scope tests;
- `UNDECIDED` remains restricted, not implicitly allowed.

Stage 1 has a mixed status: the entry point/toolchain/mobile static guard is mapped, while exhaustive dependency direction/core purity and the storage adapter boundary are not yet fully audited.

## 5. Reconciled source decisions and gaps

1. ADR-002 is ACCEPTED by the 6 December Task 32 addendum. Historical PROPOSED text inside the document/old WORKLOG is superseded; ADR-004 (7 December) fixes the production inline scope for all 30 canonical IDs. Runtime host verification remains a separate evidence item.
2. The full Stage 2 source specification is not present as a dedicated file in product `docs/phase-2/`; the current WORKLOG explicitly records that it has not been committed. The exact primary source location must be identified.
3. No standalone Stage 1 source specification path was found in the current 237-file inventory. Available requirements are currently grounded in AGENTS, ADR-001, architecture overview and the Stage 1–7 continuation task; find the original Stage 1 source before marking source coverage complete.
4. Possible Stage 1 audit leads, not confirmed defects: a direct `this.loadData()` call in the composition root for note assignments; an unawaited `void this.librarySession.persist()` call in `onunload()`. Trace all adapters/call sites before making a finding.
5. Host E2E remains separately not verified. Do not use the owner's personal vault/profile or claim a host PASS from this CI.

## 6. Process status and next action

<badge color="success">Process 2A-1 — DONE</badge>

**Process 2A overall: IN PROGRESS.**

Next: **Process 2A-2 — Stage 1 full atomization and boundary audit**:
- locate original Stage 1 source or formally record its absence after a wider source-tree search;
- recursively inspect imports and dependency direction for current `src/core`;
- map composition root/platform/infrastructure ownership;
- trace all Plugin load/save call sites and unload persistence semantics;
- inspect architecture/lifecycle tests and add no code until a concrete gap is reproduced.

After 2A-2, create another exact-SHA checkpoint and read it back into MASTER HANDOFF.
