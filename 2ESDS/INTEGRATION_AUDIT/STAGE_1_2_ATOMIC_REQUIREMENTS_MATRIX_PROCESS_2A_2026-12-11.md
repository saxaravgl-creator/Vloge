# 2ESDS — стартовая атомарная матрица Stage 1–2 (Process 2A-1)

**Product repo:** `MyFajr/2esds`  
**Canonical branch:** `delivery/android-installable`  
**Exact product HEAD:** `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**CI:** [48545220330 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/48545220330)  
**Package:** [48545220405 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/48545220405)  
**Evidence limitation:** эта матрица — первые атомарные строки и source/test mapping, не полная Stage 1–7 matrix и не certification.

Статусы применяются к указанному атому на точном SHA. Исторический audit на другом commit не заменяет текущую evidence.

## 1. Stage 1 — Foundation

| ID | Атомарное требование | Источник | Текущий code/test/evidence | Статус |
|---|---|---|---|---|
| S1-01 | Один feature-oriented modular monolith, один plugin package/build; не переходить к microservices/multi-package без решения | ADR-001 §§Decision/Consequences; architecture overview | Product repo содержит один package/build и feature-oriented `src/`; package.json @ current HEAD; exact-head CI+Package green | **PARTIAL** — layout подтверждён; полная dependency-boundary сверка ещё не выполнена |
| S1-02 | Направление зависимостей: `main → app → features → core`; platform/infrastructure implementations wired at app | AGENTS.md; ADR-001; architecture overview | В 39 core-файлах не найдено импортов в другие слои; composition root импортирует features + platform; полный импорт-граф и циклы ещё не проверены | **PARTIAL** — проверена только часть границ, полный graph/cycle gate впереди |
| S1-03 | `src/core` не импортирует Obsidian API, DOM/UI, Node/Electron или storage APIs | AGENTS.md; architecture overview; Stage1–7 task §3.1 | Все 39 файлов `src/core/**/*.ts` просмотрены; совпадений по Obsidian/Electron/Node/fs/path/DOM/storage/Vault не найдено; scan выполнен на exact HEAD | **PARTIAL** — source scan чистый, но отдельного автоматического boundary regression test пока не найдено |
| S1-04 | Thin entry point; composition root собирает зависимости и host adapters явно | ADR-001; architecture overview | `src/main.ts` SHA `38c63549bf5b8b7526b40c2f9a81591305dd8a80` — 2-line delegate/default export; `src/app/lifecycle/plugin.ts` SHA `4701180ac0394043327128997dd375c81537066e` constructs services and registers views/actions/adapters | **PASS** — source-level criterion only; not a host-runtime claim |
| S1-05 | Lifecycle resources have explicit owners and cleanup on view/plugin teardown | AGENTS.md; architecture overview | `plugin.ts` registers events/extensions/views and clears owned roots on unload; `teardown-idempotency.test.ts` covers CSS/style-root double-dispose; `onunload()` fires `void librarySession.persist()` | **PARTIAL** — real Obsidian unload and final durable flush are not verified by this test |
| S1-06 | Strict TypeScript, lint/format/test/build/package checks are enabled and truthful | ADR-001; package.json; tsconfig.json | `tsconfig.json` SHA `27a99e91e600f62a6cf4c3a1f337160da2bac6cd` enables strict/noUncheckedIndexedAccess/exactOptionalPropertyTypes etc; package scripts `check:full`; exact-head CI+Package SUCCESS; 98 test files / 1,103 tests | **PASS** — automated gate at exact HEAD |
| S1-07 | Android runtime remains supported; no Node/Electron/fs in runtime source; manifest is not desktop-only | AGENTS.md; manifest contract | `manifest.json` SHA `037d3775cd2d6f8109751aaf47ebdd37413ef943`, `isDesktopOnly:false`; `tests/unit/package-f-runtime-io.test.ts` SHA `1239151b6fb5f357c33ef4c6d270e0d1422b77ec` scans tracked runtime TS for Node/Electron APIs; exact-head run PASS | **PASS** — static mobile compatibility gate; physical Android runtime is separate/unverified |
| S1-08 | Persistent state uses the approved adapter/repository boundary; no scattered direct Plugin.loadData/saveData | AGENTS.md; architecture overview | `PluginDataHost`, `loadLibraryFromPluginData`, `saveLibraryToPluginData` and `saveNoteAssignmentsToPluginData` are centralized in `plugin-data-adapter.ts`; 16 app/persistence files reviewed; one direct `this.loadData()` remains in composition root | **PARTIAL** — adapter is central; decide whether the one composition-root read needs an explicit adapter helper |

## 2. Stage 2 — Semantic Classes

| ID | Атомарное требование | Источник | Текущий code/test/evidence | Статус |
|---|---|---|---|---|
| S2-01 | Ровно 30 canonical IDs, без alias IDs, в неизменном утверждённом порядке | AGENTS.md; Stage 1–7 task §3.2; semantic catalog | `ids.ts` SHA `5e441552de698cce7efbecca39aacce0c23df1eb`; `catalog.test.ts` SHA `6dab314a995b202d3fc19257497d45b5f119d10a`; CI: 9 catalog tests + 5 API tests + 38 visual-contract tests PASS | **PASS** |
| S2-02 | Ровно 5 групп A–E; состав и порядок 6/8/4/5/7 | semantic catalog; groups source | `groups.ts` SHA `f91e5e08a1731385bafeb4ff1b88ec6d64fd0b69`; `catalog.test.ts` checks group IDs, order, exact members/counts; exact-head CI PASS | **PASS** |
| S2-03 | Каждое definition существует ровно один раз и имеет обязательные semantic fields/references | semantic catalog; AGENTS.md | `registry.ts` SHA `98f1038167bc857d5979dc0a3bc808e80cee5333`; `catalog.test.ts` checks 30 definitions, nonempty label/description/whenToUse/whenNotToUse/examples and valid distinguishFrom refs; CI PASS | **PASS** |
| S2-04 | Все 435 unordered pairs имеют точное распределение 32 ALLOWED / 12 DISALLOWED / 39 CONTEXTUAL / 352 UNDECIDED | accepted combination matrix; WORKLOG Cycle 04 | `rules.ts` SHA `3f2a93a87dddcc9b8e07816ffd42ce2adef32b09`; `combination-rules.test.ts` SHA `1528a77f73fc1fe590880e24b93b88cc60577fd9` enumerates 435 pairs and exact counts; 6 tests PASS | **PASS** |
| S2-05 | Matrix is symmetric; unclassified pairs remain UNDECIDED and never silently become ALLOWED | AGENTS.md; accepted matrix §2; Stage1–7 task §5 | `combination-rules.test.ts` verifies symmetry and two directions for undecided pairs; exact-head CI PASS | **PASS** |
| S2-06 | CONTEXTUAL rules carry a condition; DISALLOWED rules carry an explanatory reason; validators expose diagnostics | accepted matrix; typed contracts | `rules.ts`, `validation.ts` SHA `2f2b6a29ffadb6a9f111b9012af3af7e21f7786b`; tests assert nonempty conditions/reasons and invalid combinations; CI PASS | **PASS** |
| S2-07 | No unapproved IDs/structural aliases; ID list and group membership cannot drift | AGENTS.md; owner decision register §D1 | exact 30-ID list and catalog golden tests reject extra/duplicate IDs and forbidden structural IDs; exact-head CI PASS | **PASS** |
| S2-08 | Only accepted inline grammar from ADR-002/ADR-004; all 30 IDs are expressible; unknown IDs/code/fenced code/prohibited block syntax stay safe | ADR-002 accepted addendum; ADR-004; AGENTS.md | `parser.ts` SHA `7488c01706b1857a1a7fbef798cf261c2bc65a12`; `parser-scope.test.ts` SHA `b051c1ec695ff319c2dc95854df005d54e66ceac`; CI: parser 22 tests + scope 7 tests PASS; all 30 IDs checked; 870 ordered distinct pairs checked against the matrix | **PARTIAL** — implementation/unit evidence PASS; real Obsidian Reading View/Live Preview host behavior remains NOT VERIFIED |

## 3. Exact-SHA CI evidence (not a general certification)

Live official branch HEAD: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

- CI run `48545220330`: SUCCESS. Quality gate steps Typecheck, Lint, Format check, Test, Build, Validate package all succeeded.
- Test log: 98 test files passed; 1,103 tests passed.
- Relevant Stage 2 logs: semantic class visual contract 38; catalog 9; combination matrix 6; validator 13; API 5; parser 22; parser scope 7.
- Package run `48545220405`: SUCCESS on the same baseline SHA.
- These results prove the automated checks on that exact SHA. They do not prove real Obsidian Desktop/Android host behavior or the full requirements of Stages 1–7.

## 4. Open source/implementation questions carried forward

1. Locate and hash the full original Stage 1 specification; no standalone Stage 1 spec path was found in the 237-file inventory during Process 2A-1.
2. Locate and hash the full original Stage 2 specification; current product `docs/phase-2/WORKLOG.md` explicitly says it is not committed to the product repo.
3. Run a complete import-boundary/cycle audit for Stage 1; current source mapping alone is not a proof of core purity.
4. Trace all `loadData`/`saveData` call sites and adapter paths; the one observed direct `this.loadData()` call in composition root is an audit lead, not yet a finding.
5. Audit plugin unload persistence: `onunload()` invokes `void this.librarySession.persist()`; verify expected lifecycle semantics and failure visibility before classifying it as a defect.
6. Keep runtime-host evidence separate: unit/CI tests above are not a real Obsidian host run.

**Current scope status:** Stage 1–2 requirements have a first mapped subset. This file is a living matrix and must be extended; no Stage 1, Stage 2 or Stage 1–7 certification is claimed.


## 5. Process 2A-2a — core boundary and persistence source review

Baseline: `MyFajr/2esds:delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

### 5.1 Core source scan

- Exact tree: 92 tracked `src/**/*.ts(x)` files; 39 files in `src/core/`.
- All 39 core files were read from the exact branch.
- No imports/references found for Obsidian, Electron, Node built-ins, fs/path/os/process/network/crypto APIs, DOM globals/types, browser storage, PluginDataHost or Vault.
- No import/re-export specifiers were found from core into `features`, `app`, `platform` or `infrastructure`.
- This was a manual source scan, not a committed regression test. It does not prove absence of all import cycles or dynamically constructed dependencies.

### 5.2 Feature/platform structure

- The app composition root is the single `src/app/lifecycle/plugin.ts`.
- Feature modules use core and other feature contracts.
- The Obsidian ItemView wraps the framework-free `MainViewRenderer`; it imports the feature renderer and `features/shared-ui/tokens`. Current architecture docs do not explicitly prohibit this host-view-to-feature presentation dependency; it is a review note, not a confirmed violation.
- A full import graph/cycle analysis remains open.

### 5.3 Persistence boundary

Central adapter path verified:
- `PluginDataHost` contract and generic library load/save live in `src/features/persistence/plugin-data-adapter.ts`.
- Library writes use a per-host queue, generation/hash validation, authoritative readback and reconciliation.
- Note assignments save via `saveNoteAssignmentsToPluginData`, with read-modify-write-readback and the same write queue.
- `LibrarySession.persist()` serializes writes and returns a typed result; tests cover failures, concurrency and reload.
- One direct host read `this.loadData()` remains in the composition root at `plugin.ts:251` before `extractNoteAssignments`; no direct save at that site. This is not yet a confirmed defect.
- `onunload()` starts `void librarySession.persist()`; unload/final-flush completion is not covered by an actual Obsidian unload test.

Relevant source SHAs:
- `plugin.ts`: `4701180ac0394043327128997dd375c81537066e`;
- `plugin-data-adapter.ts`: `4d5f68aa290749ee5636687734cb4cea83a1c19d`;
- `library-session.ts`: `add2ac80c5a2bfef87c210c08d4053238dc15ef4`;
- `library-session.test.ts`: `ac7c88e5334e9703eefb3c461add56090e78e0dd`;
- `teardown-idempotency.test.ts`: `324da0f1538fd48d689864a01a2075aec11f9d71`.

Detailed checkpoint: [Process 2A-2a report](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2A_CORE_BOUNDARY_AND_STORAGE_REVIEW_2026-12-11.md).

**Status:** source-level core purity scan — clean; S1-02/S1-03/S1-05/S1-08 remain PARTIAL as indicated. Full cycles, unload behavior and complete Stage 1 source reconciliation are still open.


## 6. Process 2A-2b — dependency graph and lifecycle addendum (2026-12-11)

**Exact product baseline:** `MyFajr/2esds:delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.  
**Detailed report:** [Process 2A-2b dependency graph and lifecycle review](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2B_DEPENDENCY_GRAPH_LIFECYCLE_REVIEW_2026-12-11.md).

This addendum supersedes only the open questions in §4–5 above; previous source evidence and historic statuses are retained.

### 6.1 Updated atomic Stage 1 evidence

| ID | New Process 2A-2b evidence | Current status |
|---|---|---|
| S1-02 | Static relative-import graph assembled from all 92 tracked `src/**/*.ts(x)` files. Entry point delegates to the single composition root. Core imports remain within core; features depend on core/feature modules; platform adapters depend on core and feature contracts. One three-module runtime SCC exists in `callout-styles.ts`, `callout-contract.ts`, `callout-render.ts`. Platform view wrapper → feature renderer/tokens is retained as a design review note. | **PARTIAL** — graph is mapped; runtime cycle is a refactoring candidate, not a reproduced behavior defect; no committed no-cycle guard evidenced. |
| S1-03 | Reconfirmed 39 core files and no detected core→app/features/platform edge or forbidden Obsidian/DOM/Node/storage dependency at the exact baseline. | **PARTIAL** — source isolation scan clean; no dedicated automated boundary/cycle regression gate evidenced. |
| S1-05 | `ESDSPlugin.onunload(): void` starts `void librarySession.persist()` and does not observe the result. `LibrarySession.persist()` is queued and returns a typed result; `flushPending()` is available but not used by unload. Existing teardown tests cover owned style-root cleanup, not final persistence through the real plugin hook. | **PARTIAL** — final flush is best-effort; impact on durable data is unproven; real host unload/reload is not verified. |
| S1-08 | Central adapter owns normal library and note-assignment storage operations; one direct composition-root read remains at `plugin.ts:251` (`extractNoteAssignments(await this.loadData())`). No direct `this.saveData()` in the composition root was found. | **PARTIAL** — confirmed storage-boundary exception; no data-loss defect reproduced. |

### 6.2 Findings carried forward

- **ARCH-2A-2B-01:** callout module runtime import cycle — medium architectural risk; extract family definitions/constants into a leaf module in a separate code task and add a no-cycle regression check.
- **ARCH-2A-2B-02:** direct note-assignment host read in composition root — medium boundary deviation; route through a typed adapter helper or validated startup snapshot.
- **ARCH-2A-2B-03:** unload final persistence is fire-and-forget — medium lifecycle limitation; data-loss impact not established; define and test the shutdown guarantee.
- **ARCH-2A-2B-04:** no inspected test exercises the actual `ESDSPlugin.onunload()` final-persistence path — test gap; add a focused lifecycle regression test.

**No product implementation or tests were changed in Process 2A-2b.** The above evidence is static source/test inspection at the exact SHA named above. Do not interpret it as runtime certification. S1-02/S1-03/S1-05/S1-08 remain PARTIAL; Stage 1–2 and Stage 1–7 are not certified.


## 7. Process 2A-2c — Stage 1 source reconciliation and derived atom register (2026-12-11)

**Detailed source report:** [Process 2A-2c source reconciliation](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2C_STAGE1_SOURCE_RECONCILIATION_2026-12-11.md).

### 7.1 Source provenance outcome

Live `MyFajr/TZ:main` was verified at `b010edfcd117493e09badc695345295bafbff60e` (tree `77b148ea526782bd19221f3bdcabe05fb9626f45`): 237 files under `2ESDS/`. A recursive path review and available repository history did not identify a standalone original Stage 1 / Phase 1 / Foundation specification.

The 2026-12-06 Stage 1 Audit lists F-01…F-08 and says it used “Stage 1 постановка в TZ”, but it does not name that document's path or SHA. The audit is historical evidence, not the missing primary source.

Current accepted product-side sources were read at exact product SHA `11b0c3b683bafc0e26bb9038f0539a0cc0334743`:
- `AGENTS.md` — `9c720934505137c10ad8ce68ea01d9374a933532`;
- accepted ADR-001 — `87a09f520da9ba388614592d7bca013bcef7fe72`;
- accepted ADR-022 — `edabddb689e062cbcd7bf0654b07267df49b2b8b`;
- Architecture overview — `8f3bfba62a947fca0fd4b9632948c723ea397334`.

### 7.2 Derived audit atoms (not original Stage 1 IDs)

All 24 rows below are source-grounded audit atoms derived from the accepted sources above. They are **not** claimed to be verbatim clauses or canonical IDs from the missing original Stage 1 document. Their detailed source references and wording are in the linked report.

| Derived atom | Atomic obligation (concise) | Mapping / evidence state |
|---|---|---|
| S1-C01 | One feature-oriented modular monolith, plugin, repository, production bundle and installable package | SOURCE MAPPED; code verification remains SHA-bound |
| S1-C02 | No microservices, multiple packages, internal plugin framework or heavyweight DI without concrete evidence | SOURCE MAPPED; no change proposed |
| S1-C03 | Explicit app/core/features/platform boundaries | SOURCE MAPPED; partial source review |
| S1-C04 | Thin `src/main.ts` delegates to composition root | SOURCE MAPPED; source checked in 2A-2b |
| S1-C05 | Inward dependency direction; host adapters wired through app | SOURCE MAPPED; 92-file graph reviewed in 2A-2b |
| S1-C06 | Small explicit typed feature contracts; constructor/function injection | SOURCE MAPPED; deeper contract audit pending |
| S1-C07 | No cycles, global service locators or implicit mutable singletons | SOURCE MAPPED; callout runtime cycle found; remediation pending |
| S1-C08 | Pure core: no Obsidian/DOM/UI/Electron/Node/storage imports | SOURCE MAPPED; 39 core files source-scanned in 2A-2a |
| S1-C09 | Explicit ownership and cleanup for listeners, timers, observers, DOM and child resources | SOURCE MAPPED; runtime verification partial |
| S1-C10 | Use Obsidian lifecycle helpers / child ownership for event and DOM registrations | SOURCE MAPPED; full call-site inventory pending |
| S1-C11 | Single repository/adapter persistence boundary; no scattered direct Plugin data calls | SOURCE MAPPED; direct note-assignment read at `plugin.ts:251` remains |
| S1-C12 | Persisted contract changes require migration and regression tests | SOURCE MAPPED; separate migration verification pending |
| S1-C13 | Android support; `isDesktopOnly: false`; no Node/Electron/filesystem in Android runtime | SOURCE MAPPED; manifest verified, full API inventory pending |
| S1-C14 | TypeScript strict mode and selected strict compiler flags | SOURCE MAPPED; config inspected |
| S1-C15 | No `any`/TS suppression/strict-rule disable without documented local reason | SOURCE MAPPED; ESLint rule/config inspected |
| S1-C16 | esbuild single `main.js` bundle and configured externals | SOURCE MAPPED; build config inspected |
| S1-C17 | npm lock/reproducible install; pinned development Node and compatible engine range | SOURCE MAPPED; `.nvmrc` 24.23.0, engine `>=22` |
| S1-C18 | Accepted ESLint/typescript-eslint/Obsidian lint + Prettier, type-aware lint | SOURCE MAPPED; config inspected |
| S1-C19 | Real Vitest tests for pure logic and UI-independent units; no fictitious test evidence | SOURCE MAPPED; fresh full run tracked separately |
| S1-C20 | Exact-SHA typecheck/lint/format/test/build/package-validation gates | SOURCE MAPPED; per-SHA proof required |
| S1-C21 | ZIP/manifest/bundle/checksum all correspond to same source SHA | SOURCE MAPPED; per-SHA package proof required |
| S1-C22 | Accessible names/states, visible focus, keyboard patterns and focus restoration | SOURCE MAPPED; full UI accessibility audit pending |
| S1-C23 | Smallest cohesive changes; no broad rewrite/speculative abstraction | SOURCE MAPPED; change-review rule |
| S1-C24 | Task-scoped changes, feature branches, truthful reporting of executed checks | SOURCE MAPPED; execution governance |

**Interpretation:** SOURCE MAPPED does not mean code/test VERIFIED. The Stage 1 source gap remains OPEN; all derived atoms need exact code/test evidence and explicit statuses. Historic F-01…F-08 remain trace labels only.

**Stage 1 status:** PARTIAL / NOT CERTIFIED. **Stage 1–7: NOT CERTIFIED.**


## 8. Process 2A-2d — current code/test evidence status for S1-C01…C24

**Detailed traceability report:** [Process 2A-2d Stage 1 atom traceability](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2D_STAGE1_ATOM_TRACEABILITY_2026-12-11.md).

| Atom group | Evidence result | Current interpretation |
|---|---|---|
| S1-C01…C04 | Single plugin/package/bundle and layer layout observed; thin entry delegates to composition root; current CI/Package passed at exact SHA | **VERIFIED** for source/config structure; package and entry tests are bounded |
| S1-C05…C07 | 92-file import graph mapped; no core outward edge; three-module runtime import cycle in callout visualization; no no-cycle regression test found | **PARTIAL / NOT MET** — cycle requirement is not met; guard missing |
| S1-C08 | 39 core files source-scanned; no forbidden core dependency found | **VERIFIED** source scan only; no automated boundary guard |
| S1-C09…C10 | Plugin cleanup code and idempotent style teardown tests exist; actual unload final persistence is fire-and-forget; full lifecycle call-site inventory remains open | **PARTIAL** |
| S1-C11…C12 | Adapter tests cover roundtrip, corruption, generations/concurrency and migrations; direct `this.loadData()` remains in composition root | **PARTIAL** |
| S1-C13 | Manifest has `isDesktopOnly=false`; package/build gate passes; actual platform API inventory and real host checks remain open | **PARTIAL** |
| S1-C14…C19 | Strict TS config, ESLint/Prettier, esbuild, npm lock/Node pins, Vitest suite and exact-SHA CI are present; CI records 98 files / 1,103 tests | **VERIFIED** for inspected config and exact SHA automated evidence; unsafe suppression and broader compatibility audits remain scoped |
| S1-C20…C21 | CI and Package runs `48545220330` / `48545220405` both SUCCESS on exact `11b0c3b...`; Package validates dist, checksums and ZIP structure | **VERIFIED** at that exact SHA |
| S1-C22 | Accessibility requirements are in ADR-022/Architecture overview; selected UI tests exist, but no complete Stage 1–7 accessibility trace is complete | **PARTIAL** |
| S1-C23…C24 | Current bounded changes obey minimal-scope, feature-branch and truthful-reporting rules | **VERIFIED for this execution only**; not a historical repository-wide certification |

**Important:** these are derived atoms from current accepted sources, not original Stage 1 primary IDs. The source gap remains OPEN. Stage 1 and Stage 1–7 remain NOT CERTIFIED.


## 9. Process 2A-2e — Callout runtime import-cycle remediation on product PR #42

**Detailed implementation report:** [Process 2A-2e Callout cycle remediation](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2E_CALLOUT_CYCLE_REMEDIATION_2026-12-11.md).  
**Product PR:** [MyFajr/2esds #42 — fix(architecture): remove callout runtime import cycle](https://github.com/MyFajr/2esds/pull/42).

### 9.1 Final source and gate evidence

- Original product base: `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- Final PR head: `001f2911521b7df961310ae5dbdef5fb31fc63fc`.
- PR #42: OPEN / DRAFT / NOT MERGED; GitHub reports mergeable.
- [CI run 48829981115](https://github.com/MyFajr/2esds/actions/runs/48829981115): SUCCESS on exact final PR head; 99 test files and 1,104 tests passed.
- [Package run 48829981090](https://github.com/MyFajr/2esds/actions/runs/48829981090): SUCCESS on exact final PR head; source/build reproducibility, four-file dist inventory, SHA-256 and ZIP integrity all passed.

### 9.2 Updated atom/findings interpretation

| Atom / finding | Updated state |
|---|---|
| S1-C05 — inward dependency direction | **PARTIAL / VERIFIED ON PR HEAD** for the focused internal relative-import graph; PR remains unmerged and wider architecture certification is separate |
| S1-C07 — no runtime cycles | **REMEDIATED ON OPEN / DRAFT PR #42**; AST import-graph regression test passes on exact final PR head; do not imply base branch already contains it |
| ARCH-2A-2B-01 — Callout runtime cycle | **REMEDIATED ON OPEN / DRAFT PR #42** by leaf module extraction and stable re-exports |
| ARCH-2A-2B-02 — direct note-assignment `this.loadData()` in `plugin.ts:251` | **OPEN** |
| ARCH-2A-2B-03 — fire-and-forget final persistence in `onunload()` | **OPEN**; durable data loss not reproduced; real host behavior not verified |
| ARCH-2A-2B-04 — no test of real plugin-hook final persistence | **OPEN** |

Section 8 above records the initial 2A-2d audit state. This §9 is the subsequent remediation update for S1-C05/S1-C07 and ARCH-2A-2B-01 only; it does not retroactively change the historical checkpoint or close unrelated obligations.

### 9.3 No certification uplift

The original standalone Stage 1 source remains NOT LOCATED. S1-C01…C24 remain derived atoms from current accepted sources, not recovered original Stage 1 wording. Stage 1 remains PARTIAL / NOT CERTIFIED; Stage 1–7 remains NOT CERTIFIED. PR #42 is not merged.


## 10. Process 2A-2f — persistence adapter boundary remediation

**Detailed implementation report:** [Process 2A-2f note-assignment adapter remediation](../EXECUTION_REPORTS/2ESDS_PROCESS_2A_2F_NOTE_ASSIGNMENT_ADAPTER_REMEDIATION_2026-12-11.md).  
**Product PR:** [MyFajr/2esds #43 — route note-assignment reads through adapter](https://github.com/MyFajr/2esds/pull/43), OPEN / DRAFT / NOT MERGED; stacked on PR #42.

### 10.1 Final exact-head evidence

- PR #43 final head: `c39069873d22ed31066fefa52dfdc819bbda09d9`.
- Base: product PR #42 final head `001f2911521b7df961310ae5dbdef5fb31fc63fc`.
- [CI run 48832297139](https://github.com/MyFajr/2esds/actions/runs/48832297139): SUCCESS on exact PR #43 head; 100 test files / 1,108 tests passed.
- [Package run 48832297117](https://github.com/MyFajr/2esds/actions/runs/48832297117): SUCCESS on exact PR #43 head; source/build reproducibility, exact dist inventory, SHA-256, ZIP integrity and artifact upload passed.

### 10.2 Updated atom/findings interpretation

| Atom / finding | Updated state |
|---|---|
| S1-C11 — single persistence adapter boundary | **REMEDIATED ON OPEN / DRAFT PR #43**; direct composition-root read replaced with typed adapter operation; AST guard rejects direct host data calls outside the adapter |
| ARCH-2A-2B-02 — direct note-assignment `this.loadData()` at `plugin.ts:251` | **REMEDIATED ON OPEN / DRAFT PR #43** |
| ARCH-2A-2B-01 / S1-C07 — Callout runtime import cycle | **REMEDIATED ON OPEN / DRAFT PR #42**; PR #43 is stacked on that branch |
| ARCH-2A-2B-03 — fire-and-forget final persistence in synchronous `onunload()` | **OPEN** |
| ARCH-2A-2B-04 — missing real plugin-hook final-persistence regression test | **OPEN** |

The implementation preserves the existing `noteAssignments` key, version-1 normalization and empty-state compatibility. A real storage read failure is returned as typed failure and prevents the app from proceeding with a false empty-state.

This §10 updates only the storage-boundary atom. The unload lifecycle issue remains explicitly unresolved.

**Stage 1 status:** PARTIAL / NOT CERTIFIED. **Stage 1–7:** NOT CERTIFIED. PR #43 is not merged.
