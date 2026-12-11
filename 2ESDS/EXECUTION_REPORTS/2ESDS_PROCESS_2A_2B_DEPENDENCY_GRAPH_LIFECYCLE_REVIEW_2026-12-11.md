# 2ESDS — Process 2A-2b: dependency graph, cycle and lifecycle review

**Date:** 2026-12-11  
**Status:** DONE — bounded source-review checkpoint; no product code changed.  
**Product repository:** `MyFajr/2esds`  
**Exact product branch / HEAD:** `delivery/android-installable` @ `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Documentation repository:** `saxaravgl-creator/Vloge`  
**Evidence branch:** `coordination/2esds-stage1-7-30pct-2026-12-11`

> This report records a static source review at one exact product SHA. It does not certify Stage 1, Stage 2, Stage 1–7, a real Obsidian host runtime, or a release. Findings below are deliberately separated into confirmed source facts, architectural risks and runtime evidence gaps.

## 1. Scope and baseline verification

Live GitHub reads confirmed:

- `MyFajr/2esds:delivery/android-installable` still points to `11b0c3b683bafc0e26bb9038f0539a0cc0334743`.
- The exact commit tree contains **92 tracked `src/**/*.ts(x)` files**, including **39 `src/core` files**.
- The owner's fork `saxaravgl-creator/2esds:delivery/android-installable` points to a different SHA (`56aaf5fecc2e752e4b1f17a117099306db482703`). This report intentionally audits the upstream canonical baseline named in Process 2A-2a, not the fork's divergent ref.
- The Stage 7 implementation line is separate: product PR #39 is OPEN / DRAFT / NOT MERGED, with head `398922eb2c33d8e990d86e9cbf65a673c6f81978` against base `11b0c3b683bafc0e26bb9038f0539a0cc0334743`. It is not part of this dependency-graph audit.

Sources:
- [Exact source tree](https://github.com/MyFajr/2esds/tree/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src)
- [Product PR #39](https://github.com/MyFajr/2esds/pull/39)
- [Previous Process 2A-2a report](./2ESDS_PROCESS_2A_2A_CORE_BOUNDARY_AND_STORAGE_REVIEW_2026-12-11.md)

## 2. Static import graph and dependency direction

All 92 source files were fetched from the exact commit SHA. A static graph was assembled from literal relative TypeScript import/export specifiers (including literal dynamic imports). External package imports are outside this internal-file graph.

### 2.1 Layer map

| Area | Observed dependency direction | Review |
|---|---|---|
| Entry point | `src/main.ts` → `src/app/lifecycle/plugin.ts` | One thin entry-to-composition-root edge |
| Composition root | `src/app/lifecycle/plugin.ts` → core, features and Obsidian platform adapters | The app layer is the wiring point |
| Core | `src/core/**` → `src/core/**` only | No core-to-feature/app/platform edge found in the static graph |
| Features | Feature modules → core and other feature contracts/modules | No feature-to-app or feature-to-platform source import found |
| Obsidian platform | Platform adapters → core and feature contracts; view adapter also imports feature renderer/tokens | Review note below; no reverse platform import was found from core/features |
| Tests | Separate test tree | Test imports are not counted as production-module edges |

The platform view wrapper `src/platform/obsidian/view/esds-main-view.ts` imports `features/navigation/main-view-renderer.ts` and `features/shared-ui/tokens.ts`. This is a platform-to-feature presentation dependency. Current architecture notes do not explicitly prohibit this exact adapter-to-renderer arrangement; it is recorded as a review point, not mislabeled as a confirmed policy violation.

### 2.2 Confirmed cyclic module component

One three-module strongly connected component was identified in core visualization:

1. `callout-styles.ts` imports `parseCalloutContract` from `callout-contract.ts` and `renderCalloutCss` from `callout-render.ts` ([lines 12–17](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/core/visualization/callout-styles.ts#L12-L17)).
2. `callout-contract.ts` imports the runtime values `CALLOUT_ALIAS_TO_FAMILY` and `CALLOUT_FAMILIES` from `callout-styles.ts` ([lines 16–19](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/core/visualization/callout-contract.ts#L16-L19)).
3. `callout-render.ts` imports the same runtime values from `callout-styles.ts` and imports `resolveFamilyStyle` from `callout-contract.ts` ([lines 17–28](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/core/visualization/callout-render.ts#L17-L28)).

This is a real source-level runtime import cycle, not merely a type-only cycle. The inspected references to the imported family values occur inside exported functions; this review did not reproduce a module-initialization exception or a user-visible rendering failure. The cycle is therefore recorded as an **architectural risk / refactoring candidate**, not as a proven runtime defect.

**Recommended contained refactor for a later code block:** move `CALLOUT_FAMILIES`, `CALLOUT_ALIAS_TO_FAMILY` and `CalloutFamily` into a small leaf module (for example `callout-families.ts`). Have the contract, renderer and styles modules depend on that leaf module. Add an architecture regression check that rejects production import cycles. Do not mix this refactor into this documentation-only checkpoint.

## 3. Persistence boundary and unload semantics

### 3.1 Direct host data access

The central adapter defines the minimal `PluginDataHost` contract and owns the library/note-assignment read/write paths ([adapter contract](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/features/persistence/plugin-data-adapter.ts#L13-L29)).

The composition root contains one additional direct host read:

- `src/app/lifecycle/plugin.ts:251`: `extractNoteAssignments(await this.loadData())` ([source](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/app/lifecycle/plugin.ts#L247-L253)).

No direct `this.saveData()` call was found in the composition root. The adapter's own `host.loadData()` / `host.saveData()` calls are expected boundary operations.

**Finding ARCH-2A-2B-02 — confirmed boundary exception:** the composition root bypasses the adapter for this note-assignment read. This is a source-level inconsistency with the stated centralized storage boundary. It is not evidence of data loss. A focused follow-up should expose a typed adapter helper for this read (or reuse a validated startup snapshot) and test the single-load path.

### 3.2 Unload persistence

The composition root's `onunload()`:

- clears plugin-owned style roots across documents;
- starts `void this.librarySession.persist()` when library loading was healthy;
- then clears the plugin's references to the note styler, controller, repositories/session, journal, actions and editor/selection state.

Relevant source: [`plugin.ts` lines 377–404](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/app/lifecycle/plugin.ts#L377-L404).

`LibrarySession.persist()` serializes writes behind `pendingPersistence`, captures the state, awaits the adapter save/readback path and returns a typed result ([lines 305–335](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/features/persistence/library-session.ts#L305-L335)). `flushPending()` can await the currently tracked write ([lines 429–435](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/src/features/persistence/library-session.ts#L429-L435)).

However, `onunload()` itself does not await or inspect the final `persist()` result. Obsidian's published API types expose `Component.onunload(): void` and `Component.unload(): void`; the official lifecycle guide documents `onunload` as the cleanup hook ([official API types](https://github.com/obsidianmd/obsidian-api/blob/master/publish.d.ts), [lifecycle management guide](https://docs.obsidian.md/plugins/guides/lifecycle-management)). Thus this final call is best-effort, not an awaitable shutdown barrier.

**Finding ARCH-2A-2B-03 — confirmed lifecycle limitation, impact unproven:** the final unload flush is fire-and-forget and its typed failure result is not observed. This review does **not** claim that a save is necessarily lost: no real Obsidian unload/reload run was available, and no data-loss reproduction was made. Do not present unit-test success as proof of host unload durability.

Recommended follow-up:
- Keep every user mutation's normal persistence result awaited before the action is reported as successful.
- Decide whether the unload write is only a best-effort safety net or whether a controlled internal shutdown/reload path is needed.
- Ensure a failed final flush is at least diagnosable without relying on a toast after the plugin is already unloading.
- Add a focused lifecycle regression test for the final pending-write scenario; retain the explicit real-host limitation until a host run is actually performed.

### 3.3 Test coverage checked

- `tests/unit/persistence/library-session.test.ts` covers persistence failure, serialized concurrent saves and state publication after storage confirmation ([test source](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/tests/unit/persistence/library-session.test.ts)).
- `tests/unit/persistence/plugin-data-adapter.test.ts` covers adapter persistence/readback and generation controls ([test source](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/tests/unit/persistence/plugin-data-adapter.test.ts)).
- `tests/unit/teardown-idempotency.test.ts` covers idempotent style/root teardown, including a simulated plugin-style cleanup pass; it does not instantiate the real `ESDSPlugin.onunload()` path ([test source](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/tests/unit/teardown-idempotency.test.ts)).
- `tests/unit/package-d-plugin-wiring.test.ts` checks NoteStylingService construction/wiring; it does not exercise final persistence during unload ([test source](https://github.com/MyFajr/2esds/blob/11b0c3b683bafc0e26bb9038f0539a0cc0334743/tests/unit/package-d-plugin-wiring.test.ts)).

## 4. Updated Stage 1 evidence statuses

| Requirement | Updated evidence | Status |
|---|---|---|
| S1-02 — dependency direction / composition boundaries | 92-file static graph mapped; core imports remain within core; one three-module core runtime cycle found; platform view-to-feature renderer dependency recorded for review | **PARTIAL** |
| S1-03 — core isolation | 39 core files reviewed; no core-to-app/features/platform imports or forbidden host/storage dependency found; no dedicated automated cycle/boundary regression gate evidenced | **PARTIAL** |
| S1-05 — lifecycle cleanup | Owned resources are cleaned and teardown helpers are idempotent; unload persistence is fire-and-forget; real Obsidian unload/reload not verified | **PARTIAL** |
| S1-08 — persistence boundary | Central adapter owns the writes and most reads; one direct composition-root `loadData()` remains | **PARTIAL** |

Previously established statuses outside this bounded review are unchanged. Stage 1 and Stage 2 remain non-certified; Stage 1–7 remains **NOT CERTIFIED**.

## 5. Findings register for the next block

| ID | Finding | Severity | Evidence | Next action |
|---|---|---|---|---|
| ARCH-2A-2B-01 | Three-module callout runtime import cycle | Medium / architectural risk | Exact import lines linked in §2.2 | Extract family constants/types to a leaf module; add no-cycle regression test in a separate code PR |
| ARCH-2A-2B-02 | Direct note-assignment `this.loadData()` in composition root | Medium / confirmed boundary exception | `plugin.ts:251` | Move read behind typed persistence adapter and test |
| ARCH-2A-2B-03 | Final unload persistence result is not awaited/observed | Medium / confirmed lifecycle limitation; data-loss impact unproven | `plugin.ts:377–404`; Obsidian `onunload(): void` API contract | Test pending write/unload semantics; document guarantee and diagnostic behavior |
| ARCH-2A-2B-04 | No inspected test covers the actual `ESDSPlugin.onunload()` persistence path | Test gap | Test files in §3.3 | Add focused lifecycle test; real-host evidence remains separate |

## 6. Process status and next execution block

- Process 2A-1: DONE.
- Process 2A-2a: DONE.
- **Process 2A-2b: DONE — source graph/lifecycle/storage review saved.**
- Process 2A overall: IN PROGRESS.
- Stage 1 atomization: still incomplete; the standalone original Stage 1 source must still be located or its absence formally reconciled against the authoritative source archive.
- No product files changed, no product PR created, no merge/release/tag, no Stage 8 action.

**Next bounded block — Process 2A-2c:**
1. Reconcile the exact original Stage 1 wording against the authoritative source archive and finish the Stage 1 atomic rows.
2. Prepare a separate implementation proposal for the callout module cycle and direct adapter read; do not mix these into the report branch.
3. Define and test unload persistence semantics, explicitly separating unit/simulation evidence from real Obsidian host evidence.
4. Save the next checkpoint to the Vloge evidence branch and read all changed documents back from GitHub.

**Resume invariant:** begin from the live branch heads and exact product SHA again. Do not carry historical CI or package PASS claims to a new commit.