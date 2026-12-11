# 2ESDS — Process 2A-2c: Stage 1 source reconciliation checkpoint

**Date:** 2026-12-11  
**Status:** PARTIAL — source search completed; current accepted sources mapped; original standalone Stage 1 specification not located.  
**Canonical product:** `MyFajr/2esds:delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Requirements archive:** `MyFajr/TZ:main` @ `b010edfcd117493e09badc695345295bafbff60e` (tree `77b148ea526782bd19221f3bdcabe05fb9626f45`)  
**Evidence branch:** `saxaravgl-creator/Vloge:coordination/2esds-stage1-7-30pct-2026-12-11`

> This checkpoint does not invent or reconstruct missing owner wording. The current accepted sources below are sufficient to continue a source-grounded Stage 1 audit, but they do not prove that the original standalone Stage 1 task was recovered.

## 1. Search result: the original Stage 1 source is not identified

### 1.1 Live archive tree

A live recursive tree read of `MyFajr/TZ:main` at commit `b010edfcd117493e09badc695345295bafbff60e` returned:
- **237 files** under `2ESDS/`;
- tree SHA `77b148ea526782bd19221f3bdcabe05fb9626f45`;
- no path representing a standalone original Stage 1 / Phase 1 / Foundation task or specification.

The filename/path review covered terms and naming patterns for Stage 1, Phase 1, Foundation, Architecture, Modular, initial task and related audit/specification folders. The matches were Stage 1–7 continuation tasks, audit reports, architecture material for later stages and the historical Stage 1 audit — not an original Stage 1 specification file.

The existing Vloge inventory is a historical snapshot, not a replacement source:
- Inventory snapshot: 2026-12-10, **236** files, blob `96c8b4dcc0621f0abc2573f9be0ea157ef889aae`.
- Live archive: **237** files. Process 2A-1 identified the additional live file as `CONTINUATION_TASKS/STAGE_1_7_AUTONOMOUS_RECURSIVE_EXECUTION_AND_GITHUB_ONLY_REPORTING_2026-12-10.md`, blob `6877b4facb363de8b414e2dc3af258da869485d5`.
- Do not silently rewrite the 236-file snapshot count to 237; both facts are valid for their respective dates.

### 1.2 Historical repository evidence

The available `MyFajr/TZ` commit history was inspected across all returned history pages (seven pages; the earliest listed commit is 2026-12-01). No commit message in that history identifies an original Stage 1 / Phase 1 / Foundation task.

The early upload commits were inspected:
- `60c47ae3fa90854995b0a16458a8b13bd99a35ef` added only `2ESDS_ТЗ_семантические_классы_и_визуальная_система.md`;
- `eb940d272aacb34a8f1d9a8c4d5351f5a632f267` added only `2ESDS_Каталог_семантических_классов_v1.1_утверждённые_определения.md`;
- `5105b9f33ca184415d75b7bc7d996201e513e0e9` added the Stage 2 Grok master task.

This is evidence that the checked-in TZ history begins with Stage 2 materials; it is not proof that no Stage 1 brief ever existed outside this repository.

### 1.3 Why the 2026-12-06 Stage 1 Audit is not the missing primary source

The historical file `2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_1_AUDIT_2026-12-06.md` (blob `39c4c85f2891d474dd42447a9826e22c035de5b7`) explicitly says its requirements inventory is based on “ADR-001 + Stage 1 постановка в TZ”, but it does not name a path or blob SHA for that Stage 1 постановка.

Its §3 contains the extracted F-01…F-08 summary. It is an audit/evidence report, not a verbatim copy of the original Stage 1 source. Therefore:
- retain F-01…F-08 as historical trace labels;
- use the accepted product-side normative files below for current source mapping;
- do not claim the original Stage 1 wording has been recovered;
- keep full source-level Stage 1 closure PARTIAL until the original document is found or the owner-authorized source hierarchy is formally confirmed as the replacement.

## 2. Current accepted source set for continuing Stage 1

The following sources were opened directly at the exact canonical product commit named above.

| Source | Status / exact blob SHA | Authority and role |
|---|---|---|
| [`AGENTS.md`](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/AGENTS.md) | Repository instructions; `9c720934505137c10ad8ce68ea01d9374a933532` | Binding implementation rules: module boundaries, strict TypeScript, Android restrictions, storage-adapter boundary, lifecycle registration and change hygiene |
| [ADR-001 — modular monolith and toolchain](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/docs/architecture/decisions/001-modular-monolith-and-toolchain.md) | **ACCEPTED**, `87a09f520da9ba388614592d7bca013bcef7fe72` | Phase 1 foundation decision: architecture, TypeScript, bundler, package manager, lint/format, tests and Node version |
| [ADR-022 — modular boundaries and lifecycle](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/docs/architecture/decisions/022-modular-boundaries-and-lifecycle.md) | **ACCEPTED**, `edabddb689e062cbcd7bf0654b07267df49b2b8b` | Later accepted Stage 1–7 continuation authority: inward dependencies, lifecycle ownership, persistence boundary, accessibility, Android and exact-SHA gates |
| [Architecture overview](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/docs/architecture/overview.md) | Architecture/implementation guidance, `8f3bfba62a947fca0fd4b9632948c723ea397334` | Explains actual layer ownership, dependency boundaries, lifecycle, mobile compatibility and verification strategy |
| [Historical Stage 1 Audit](https://github.com/MyFajr/TZ/blob/main/2ESDS/INTEGRATION_AUDIT/DETAILED_STAGE_AUDITS/STAGE_1_AUDIT_2026-12-06.md) | Historical evidence, `39c4c85f2891d474dd42447a9826e22c035de5b7` | F-01…F-08 trace labels and prior results only; not a primary specification |
| [Current authorized Stage 1–7 master task](https://github.com/saxaravgl-creator/Vloge/blob/coordination/2esds-stage1-7-30pct-2026-12-11/2ESDS/EXECUTION_TASKS/2ESDS_MASTER_STAGE_1_7_REQUIREMENT_RECONCILIATION_AI_DESKTOP_E2E_REMEDIATION_2026-12-11.md) | Owner-authorized scope, `01e8c6bdd471ad560d96f0994adffa1800c4a391` | Current continuation scope; its §5 is a checklist for this audit, not the missing original Stage 1 brief |

## 3. Derived atomic map — current source wording only

The following IDs are **derived audit IDs created for traceability in this checkpoint**. They are not represented as the missing original Stage 1 IDs or original verbatim clauses. Each row is a separately testable obligation distilled from the linked accepted sources.

| Derived atom | Source clause | Atomic obligation | Initial verification status |
|---|---|---|---|
| S1-C01 | ADR-001 Decision 1; ADR-022 Decision 1 | Keep 2ESDS as one feature-oriented modular monolith: one plugin, one repository, one production bundle and one installable package. | SOURCE MAPPED; current implementation baseline identified |
| S1-C02 | ADR-001 Decision 1; ADR-022 Decision 1–2 | Do not introduce microservices, multiple independently versioned packages, an internal plugin framework or heavyweight DI without concrete evidence and a new architectural justification. | SOURCE MAPPED; no change proposed |
| S1-C03 | AGENTS Architecture boundaries; Architecture overview | Keep explicit ownership boundaries between `app`, `core`, `features` and `platform/obsidian`; keep implementation adapters separate from pure domain rules. | SOURCE MAPPED; code review partially performed in 2A-2a/2b |
| S1-C04 | AGENTS Architecture boundaries; Architecture overview | Keep `src/main.ts` as a thin entry point that delegates to the plugin composition root. | SOURCE MAPPED; exact source reviewed in 2A-2b |
| S1-C05 | AGENTS Dependency direction; ADR-022 Decision 2; Architecture overview | Preserve inward dependency direction; keep host-specific APIs in platform adapters and wire them through the single application composition root. | SOURCE MAPPED; 92-file graph reviewed in 2A-2b |
| S1-C06 | ADR-022 Decision 2; Architecture overview | Keep feature-to-feature interaction on small, explicit, typed contracts and use constructor/function injection at composition boundaries. | SOURCE MAPPED; deeper contract audit pending |
| S1-C07 | ADR-022 Decision 2; Architecture overview | Avoid circular imports, global service locators and implicit mutable singletons. | SOURCE MAPPED; one callout runtime cycle found in 2A-2b; remediation pending |
| S1-C08 | AGENTS Architecture boundaries; ADR-022 Decision 2; Architecture overview | Keep `src/core` deterministic and independent of Obsidian, DOM, UI, Electron, Node.js and storage APIs. | SOURCE MAPPED; 39 core files source-scanned in 2A-2a |
| S1-C09 | ADR-022 Decision 3; Architecture overview Lifecycle ownership | Assign every listener, timer, observer, DOM handler, child component and view-owned resource an explicit owner and cleanup path. | SOURCE MAPPED; source/test review partial; real-host behavior not verified |
| S1-C10 | AGENTS Hard rule 8; ADR-022 Decision 3 | Register events and DOM handlers through Obsidian lifecycle helpers / child-component ownership; prevent resource callbacks surviving their owner. | SOURCE MAPPED; full call-site inventory pending |
| S1-C11 | AGENTS Hard rule 4; ADR-022 Decision 4; Architecture overview | Keep plugin data reads/writes behind the established repository/adapter boundary; do not scatter direct `Plugin.loadData/saveData` calls through UI/domain/composition modules. | SOURCE MAPPED; direct note-assignment read at `plugin.ts:251` remains a recorded exception |
| S1-C12 | ADR-022 Decision 4 | Any persisted-contract change must include an explicit migration and regression tests. | SOURCE MAPPED; migration audit is separate |
| S1-C13 | AGENTS Hard rule 3; ADR-022 Decision 6; manifest | Preserve Android runtime compatibility: `isDesktopOnly: false`; no Node.js, Electron or filesystem imports in Android runtime paths. | SOURCE MAPPED; manifest value verified; full platform API inventory pending |
| S1-C14 | ADR-001 Decision 2; current `tsconfig.json` | Use TypeScript strict mode and the additional strict compiler checks selected for the project. | SOURCE MAPPED; config blob `27a99e91e600f62a6cf4c3a1f337160da2bac6cd` |
| S1-C15 | AGENTS Hard rule 2; current `eslint.config.mjs` | Do not introduce `any`, `@ts-ignore`, `@ts-expect-error` or disable strict TS/ESLint rules without a documented local reason. | SOURCE MAPPED; current ESLint config explicitly errors on `no-explicit-any` |
| S1-C16 | ADR-001 Decision 3; current `esbuild.config.mjs` | Build one bundled `main.js` with esbuild and externalize host APIs / Node builtins as configured. | SOURCE MAPPED; config blob `4f37b169d983e9735d4e5992c0614f938590c7ea` |
| S1-C17 | ADR-001 Decisions 4 and 7; current `.nvmrc` and `package.json` | Keep npm and a committed lockfile for reproducible installs; pin the project development Node version and maintain a compatible declared engine range. | SOURCE MAPPED; `.nvmrc` is `24.23.0`, `engines.node` is `>=22` |
| S1-C18 | ADR-001 Decision 5; current `eslint.config.mjs` and package scripts | Maintain the accepted ESLint/typescript-eslint/Obsidian lint and Prettier format checks, with type-aware linting configured. | SOURCE MAPPED; current config and scripts inspected |
| S1-C19 | ADR-001 Decision 6; current `package.json` | Use real Vitest tests for pure logic and UI-independent unit tests; do not manufacture passing evidence from fictitious or unexecuted tests. | SOURCE MAPPED; current test suite exists; fresh full run is separate evidence |
| S1-C20 | ADR-022 Decision 7; Architecture overview Change strategy | Associate typecheck, lint, formatting, unit/integration/UI tests, production build and package validation with the exact source SHA proposed for integration. | SOURCE MAPPED; process evidence must remain SHA-specific |
| S1-C21 | ADR-022 Decision 7; Architecture overview Change strategy | Ensure installable ZIP, manifest, generated bundle and checksums correspond to the same exact source SHA. | SOURCE MAPPED; Package workflow provides the intended gate; per-SHA checks are separate |
| S1-C22 | ADR-022 Decision 5; Architecture overview UI/accessibility | Give interactive controls meaningful accessible names/states, visible and predictable focus, correct keyboard behavior and focus restoration after overlays/dialogs/destructive updates. | SOURCE MAPPED; UI accessibility audit remains separate |
| S1-C23 | Architecture overview Change and verification strategy; ADR-022 Rationale | Make the smallest cohesive change; do not rewrite stable architecture for aesthetic reasons or add speculative abstractions. | SOURCE MAPPED; use as change-review criterion |
| S1-C24 | AGENTS Hard rules 5–7 | Keep changes task-scoped, work on feature branches rather than pushing directly to main, and never claim an unrun command/test/build passed. | SOURCE MAPPED; applies to execution governance |

### 3.1 Relationship to the historic F-01…F-08 audit labels

| Historic label | Current derived coverage | Note |
|---|---|---|
| F-01 modular monolith / layers / composition | S1-C01…C03 | Derived expansion, not replacement wording |
| F-02 dependency direction / no cycles | S1-C05…C07 | A cycle is now source-confirmed; the old PASS cannot be carried forward |
| F-03 pure core | S1-C08 | Reconfirmed at exact current product baseline in 2A-2a |
| F-04 thin entry / composition root | S1-C04…C05 | Current source reviewed in 2A-2b |
| F-05 toolchain | S1-C14, C16…C21 | Exact current configuration mapped; current test/CI evidence must stay SHA-bound |
| F-06 type safety | S1-C06, C14–C15 | Public typed-contract/error behavior still needs complete clause-to-code-test coverage |
| F-07 Obsidian compatibility | S1-C09–C10, C13, C22 | Manifest/config is not a substitute for real host execution |
| F-08 repository instructions match code | S1-C03, C08, C10–C18, C24 | Full compliance matrix not yet complete |

## 4. Status decisions

- **Original Stage 1 specification:** NOT LOCATED in the checked-in TZ archive; source gap is OPEN.
- **Accepted replacement/current source set:** identified and read (AGENTS, accepted ADR-001, accepted ADR-022, architecture overview, current authorized master task).
- **Derived source atom map:** 24 atomic obligations published above; this is a traceability aid for the current accepted sources, not proof of completeness against the missing original document.
- **Historic F-01…F-08:** retained as audit labels only; they do not independently close requirements.
- **Stage 1 overall:** PARTIAL / NOT CERTIFIED.
- **Stage 1–7:** NOT CERTIFIED.
- **Product implementation:** unchanged in this block; no product PR, merge, release or tag created.

## 5. Next bounded actions

1. Continue Stage 1 clause-to-code-to-test mapping for S1-C01…C24 using the exact current product SHA; add exact source line/test evidence and mark each atom VERIFIED / PARTIAL / NOT VERIFIED / NOT IMPLEMENTED / NOT APPLICABLE.
2. Keep the missing original Stage 1 source explicitly open. Do not silently promote the historic F-01…F-08 summary into a primary specification. If an external/owner archive contains the original brief, reconcile it as a new primary source without overwriting existing history.
3. Build the focused implementation proposal for the callout import cycle and direct note-assignment adapter read; use a separate product branch/PR only after a concrete change/test plan is prepared.
4. Define the unload persistence guarantee and add a real plugin-hook regression test; keep real Obsidian Desktop/Android host validation separate.
5. Update the matrix and MASTER HANDOFF after each bounded verified block and read back every changed file from GitHub.

**Resume invariant:** use the canonical source SHA and the accepted source set above; do not claim the original Stage 1 source or a complete Stage 1 certification has been recovered.
