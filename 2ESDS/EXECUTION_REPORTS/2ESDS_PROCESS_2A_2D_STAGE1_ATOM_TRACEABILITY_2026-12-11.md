# 2ESDS — Process 2A-2d checkpoint: Stage 1 source-to-code/test traceability

**Date:** 2026-12-11  
**Status:** PARTIAL — accepted-source atom traceability started; architecture/lifecycle gaps retained; not a Stage 1 certification.  
**Canonical product:** `MyFajr/2esds:delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Evidence branch:** `saxaravgl-creator/Vloge:coordination/2esds-stage1-7-30pct-2026-12-11`

## 1. Exact-SHA evidence revalidation

Live GitHub reads confirmed the canonical product branch still points to `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.

Matching workflows on that exact SHA:
- [CI run 48545220330](https://github.com/MyFajr/2esds/actions/runs/48545220330) — SUCCESS; head SHA exactly `11b0c3b...`.
- [Package run 48545220405](https://github.com/MyFajr/2esds/actions/runs/48545220405) — SUCCESS; head SHA exactly `11b0c3b...`.

The previously published run output records 98 test files / 1,103 tests passed. These are historical CI/Package results for the same unchanged product SHA, not a new local run in this checkpoint.

## 2. Source-to-code/test traceability status

The following table updates only what was inspected or independently re-read. “Verified” is limited to the exact source/config/test/CI evidence stated; it does not imply host acceptance or recovery of the missing original Stage 1 specification.

| Atom | Exact code/config evidence | Test / automated evidence | Status |
|---|---|---|---|
| S1-C01 — single modular monolith | `package.json` package `2esds`; `manifest.json` plugin ID `2esds`; one `src/main.ts` bundle entry in `esbuild.config.mjs`; one `main.js` output | Exact-SHA package workflow succeeded | **VERIFIED — structure/package shape** |
| S1-C02 — no microservices/multipackage/heavy DI absent evidence | ADR-001/ADR-022 and architecture overview explicitly reject these premature structures; source graph is within one source tree | No dedicated test needed to prove source count; broader coupling review remains | **PARTIAL — architecture decision mapped** |
| S1-C03 — explicit layer ownership | `src/main.ts`, `src/app/lifecycle/plugin.ts`, `src/core`, `src/features`, `src/platform/obsidian` | Full 92-file source graph assembled | **VERIFIED — observed layout** |
| S1-C04 — thin entry / composition root | `src/main.ts` delegates to app; `plugin.ts` wires services and adapters | `tests/unit/package-d-plugin-wiring.test.ts` covers NoteStylingService construction order and injection only | **VERIFIED — source shape; wiring test is narrow** |
| S1-C05 — inward dependency direction | Static relative-import graph across all 92 production TS/TSX files; core imports remain within core; features import core/feature modules; platform-to-feature renderer dependency recorded | No dedicated architecture boundary test identified in tracked test-path inventory | **PARTIAL — source graph mapped; cycle found** |
| S1-C06 — explicit typed contracts / constructor injection | ADR-022, feature contracts, composition root and platform adapter ports | Existing unit/integration tests cover selected contracts, not all cross-feature dependencies | **PARTIAL — deeper contract audit pending** |
| S1-C07 — no cycles/global service locator/implicit mutable singletons | Three-module runtime cycle: `callout-styles.ts` ↔ `callout-contract.ts` ↔ `callout-render.ts` | No no-cycle regression gate identified | **NOT MET — confirmed source-level cycle; no runtime crash reproduced** |
| S1-C08 — pure core | 39 `src/core` files manually scanned; no core→app/features/platform import or forbidden Obsidian/DOM/Node/storage dependency found | Pure core tests exist; no dedicated automated outer-layer import guard identified | **VERIFIED — source scan only; regression guard absent** |
| S1-C09 — lifecycle ownership and cleanup | `plugin.ts:onunload()` clears owned style roots and disposes references; final library persist is fire-and-forget | `tests/unit/teardown-idempotency.test.ts` verifies helper cleanup/idempotency, not actual plugin unload persistence | **PARTIAL — helper cleanup covered; final durable flush not guaranteed** |
| S1-C10 — lifecycle helper registration | AGENTS/ADR-022 mandate Obsidian lifecycle ownership and helper registration | Full registration/call-site audit remains open | **PARTIAL** |
| S1-C11 — single persistence adapter | Normal library reads/writes and verification use `plugin-data-adapter.ts`; `plugin.ts:251` directly invokes `this.loadData()` for note assignments | Adapter tests cover round-trip, corruption, generation, stale sessions and typed failures; no guard against a new direct callsite | **PARTIAL — one confirmed boundary exception** |
| S1-C12 — migrations + regression tests for persisted contract changes | `src/features/persistence/migrations.ts` | `tests/unit/persistence/migrations.test.ts` covers v0→current, v1→current, unknown optional fields and future-schema rejection | **PARTIAL — covered migration paths; exhaustive persisted-contract change policy not proven** |
| S1-C13 — Android compatibility | `manifest.json:isDesktopOnly=false`, `minAppVersion=1.5.0`; esbuild target ES2021 | Package CI passed; real Android host/API verification not performed here | **PARTIAL — declaration/build evidence; host/API inventory open** |
| S1-C14 — TypeScript strict | `tsconfig.json`: `strict`, `noImplicitOverride`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitReturns` and related flags | CI Typecheck on exact SHA succeeded | **VERIFIED — config + CI** |
| S1-C15 — no unsafe `any`/TS suppression | AGENTS hard rule; ESLint config sets `@typescript-eslint/no-explicit-any: error` | CI lint on exact SHA succeeded; complete audit of suppression comments/local exceptions remains open | **PARTIAL** |
| S1-C16 — esbuild single bundle | `esbuild.config.mjs`: `src/main.ts` entry, `bundle: true`, `outfile: main.js`, target ES2021 and configured externals | Build step and Package workflow on exact SHA succeeded | **VERIFIED — build config + CI** |
| S1-C17 — reproducible Node/npm setup | `.nvmrc=24.23.0`; `package.json` engines `>=22`; committed `package-lock.json`; npm scripts use locked toolchain | CI installs via `npm ci` on exact SHA | **VERIFIED — configuration + workflow** |
| S1-C18 — lint/format/test tooling | ESLint flat config, typescript-eslint/Obsidian rules and type-aware project service; Prettier; package scripts | Exact-SHA CI ran lint and format check successfully | **VERIFIED — configuration + CI** |
| S1-C19 — meaningful Vitest suite | `package.json` test command `vitest run`; tracked unit/integration test suites exist | Exact-SHA CI reports 98 test files / 1,103 tests passed | **VERIFIED — automated suite at exact SHA** |
| S1-C20 — exact-SHA engineering gates | `.github/workflows/ci.yml` runs npm ci, typecheck, lint, format, tests, build and validate; `package.yml` checks out PR head SHA | CI and Package check runs both completed SUCCESS on `11b0c3b...` | **VERIFIED — exact-SHA workflow evidence** |
| S1-C21 — artifact/ZIP/checksum consistency | `.github/workflows/package.yml` validates dist inventory, source-vs-dist equality, SHA256 sums and ZIP entries | Package run 48545220405 SUCCESS on exact SHA | **VERIFIED — Package workflow evidence** |
| S1-C22 — accessibility patterns | ADR-022 and Architecture overview define accessible names/states, focus, keyboard patterns and restoration | Existing UI tests cover selected focus/interaction behavior; a complete Stage 1–7 accessibility audit is not complete | **PARTIAL** |
| S1-C23 — minimal cohesive changes / no broad rewrite | ADR-022 and Architecture overview require evidence-led, small cohesive change | No product source changed in Processes 2A-2b/2A-2c | **VERIFIED — current checkpoint obeys rule; broader historical compliance not audited** |
| S1-C24 — scoped branch work and truthful reports | AGENTS hard rules 5–7 | This audit's documentation was written to a non-default Vloge branch; no product default-branch push or false fresh-run claim | **VERIFIED — this execution block only** |

## 3. Test-strength notes

The inspected tests have useful but bounded purposes:
- `tests/unit/stage4-source-hygiene.test.ts` checks two specific historical source-hygiene regressions; it is not an import-boundary or dependency-cycle test.
- `tests/unit/stage4-adapter-surface.test.ts` checks adapter exports and idempotent cleanup on empty roots; it is not the full plugin lifecycle.
- `tests/unit/package-d-plugin-wiring.test.ts` checks NoteStylingService ordering/injection; it does not validate the complete composition graph.
- `tests/unit/teardown-idempotency.test.ts` verifies style-root cleanup and repeated cleanup; it does not await or assert final persistence inside `ESDSPlugin.onunload()`.
- `tests/unit/persistence/plugin-data-adapter.test.ts` provides meaningful adapter tests for read/write, corruption, generation conflicts, concurrent sessions and typed failures.
- `tests/unit/persistence/migrations.test.ts` proves several versioned migration cases, including future schema rejection.

No tracked test path or inspected source-hygiene test provided a dedicated import-cycle/boundary regression guard. That absence is a test-architecture gap, especially in light of ARCH-2A-2B-01.

## 4. Findings and next code work

1. **ARCH-2A-2B-01 — cycle:** propose extracting family constants/aliases/type into a leaf `callout-families.ts` module, leaving styles/contract/renderer to import from that leaf. Add a deterministic no-cycle guard. This should be a separate product PR.
2. **ARCH-2A-2B-02 — adapter bypass:** route note-assignment startup read through a typed adapter operation (or a validated startup snapshot) and add a regression test that prevents composition-root direct storage reads.
3. **ARCH-2A-2B-03/04 — unload final save:** define the guarantee precisely. Keep user mutation persistence awaited at the action boundary; treat `onunload(): void` final save as best-effort unless the host contract allows another reliable strategy. Add a plugin-hook regression test; do not pretend a unit mock proves real Obsidian shutdown durability.
4. **Boundary regression:** add architecture tests for forbidden core imports and dependency cycles. Ensure test resolves TypeScript extensions, index modules, and literal dynamic imports without treating type-only dependencies as runtime cycles.
5. **Compatibility:** complete a full inventory of platform API usages and registerEvent/registerDomEvent/registerInterval callsites before closing Android/lifecycle atoms.

## 5. Status

- Process 2A-2d: **PARTIAL — 24 derived Stage 1 atoms cross-referenced against current source/config/test evidence; several architecture and lifecycle rows remain open.**
- The original standalone Stage 1 specification remains NOT LOCATED (Process 2A-2c source gap).
- Stage 1 remains PARTIAL / NOT CERTIFIED.
- Stage 1–7 remains NOT CERTIFIED.
- No product source, tests, branch or PR changed in this checkpoint; this report is evidence-only.
