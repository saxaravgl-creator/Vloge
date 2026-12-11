# 2ESDS — Process 2A-2a checkpoint: core boundary and storage review

**Date:** 2026-12-11  
**Checkpoint ID:** `2ESDS-PROCESS-2A-2A-CORE-BOUNDARY-STORAGE`  
**Canonical product HEAD:** `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Repository:** `MyFajr/2esds`, branch `delivery/android-installable`  
**Parent checkpoint:** [Process 2A-1](2ESDS_PROCESS_2A_1_SOURCE_INTAKE_STAGE1_2_CHECKPOINT_2026-12-11.md)

## 1. Scope

This checkpoint performs a bounded source-level pass over:
- all 39 current `src/core/**/*.ts` files;
- imports in the remaining feature/platform source files;
- the app composition root;
- the 15 persistence implementation files plus the plugin entry/composition file;
- relevant lifecycle/persistence tests.

No product source was changed and no new test was committed in this checkpoint.

## 2. Core purity / boundary scan

The product tree at exact HEAD contains 92 tracked TypeScript source files, including 39 under `src/core`.

All 39 core files were fetched from the exact branch and scanned for:
- Obsidian/Electron/Node built-ins and filesystem/network APIs;
- DOM globals/types such as `document`, `window`, `HTMLElement`;
- browser storage APIs and Obsidian storage/host concepts (`localStorage`, `sessionStorage`, `PluginDataHost`, `Vault`);
- imports/re-exports into `features`, `app`, `platform` or `infrastructure`.

**Observed result:** zero matching prohibited API/DOM/storage references and zero cross-layer imports from core into those other layers.

This is a manual source scan on the exact product SHA, not a committed regression test. It does not yet verify all import resolution variants, generated/dynamic imports or cycles across the complete source graph.

## 3. Feature / platform import review

The current source tree has:
- one app composition root: `src/app/lifecycle/plugin.ts`;
- feature modules that import core contracts and other feature contracts;
- Obsidian platform adapters that import host APIs and core contracts.

One explicit adapter boundary is visible:
- `src/platform/obsidian/view/esds-main-view.ts` imports `MainViewRenderer` from `features/navigation` and `UI_ROOT_CLASS` from `features/shared-ui/tokens`.

The class is an Obsidian `ItemView` host wrapper around the framework-free feature renderer. The current AGENTS/architecture docs do not explicitly prohibit this host-view-to-feature presentation dependency. It is therefore recorded as an architecture review note, **not as a confirmed violation**. The next full graph pass should decide whether `shared-ui/tokens` belongs in a dedicated shared UI boundary or whether the existing composition is explicitly accepted.

No complete graph cycle analysis has been run yet.

## 4. Persistence adapter review

Relevant live source files:
- `src/app/lifecycle/plugin.ts` — `4701180ac0394043327128997dd375c81537066e`;
- `src/features/persistence/plugin-data-adapter.ts` — `4d5f68aa290749ee5636687734cb4cea83a1c19d`;
- `src/features/persistence/library-session.ts` — `add2ac80c5a2bfef87c210c08d4053238dc15ef4`;
- `tests/unit/persistence/library-session.test.ts` — `ac7c88e5334e9703eefb3c461add56090e78e0dd`;
- `tests/unit/persistence/plugin-data-adapter.test.ts` — present in current test tree;
- `tests/unit/styling/note-assignments-persistence.test.ts` — present in current test tree.

### Confirmed positive structure

1. `PluginDataHost` defines the host `loadData/saveData` contract in one adapter module.
2. Library load/write operations pass through `loadLibraryFromPluginData` / `saveLibraryToPluginData`.
3. Adapter save uses a per-host write queue, generation/hash validation, and authoritative readback.
4. `LibrarySession.persist()` serializes writes, returns a typed result, updates committed state only after verified persistence, and reconciles uncertain outcomes.
5. Note assignments are written through `saveNoteAssignmentsToPluginData`; this adapter performs read-modify-write-readback and uses the same host write queue, preserving the library envelope/generation metadata.
6. Unit tests cover save failure rollback, concurrent save serialization, authoritative reload, migration backup retention and failure handling.

### Audit leads — not confirmed defects

- Composition root has one direct `this.loadData()` at `plugin.ts:251` to obtain raw note-assignment data before calling `extractNoteAssignments`. There is no direct `this.saveData()` at that call site; note writes use the adapter. Review whether a named adapter load helper would make the boundary clearer. A single composition-root read is not by itself proof of a violation.
- `onunload()` calls `void this.librarySession.persist()` rather than awaiting the promise. The method is asynchronous and returns a tracked save result. Obsidian unload is synchronous in the current plugin shape, and ordinary mutations already persist through the session; therefore this is a durability/lifecycle question to test, not yet a confirmed data-loss defect.
- `tests/unit/teardown-idempotency.test.ts` verifies style-root cleanup and repeated disposal; it is not an end-to-end plugin unload + final persistence test.

## 5. Requirement status update

For the initial Stage 1–2 matrix:
- S1-02 — PARTIAL: core has no observed outward-layer imports; whole-graph/cycle analysis remains open.
- S1-03 — PARTIAL: all 39 core TS files passed this manual prohibited-import/DOM/storage scan; no dedicated automated import-boundary guard has been evidenced.
- S1-05 — PARTIAL: resource cleanup code and style teardown tests exist; actual plugin unload/final persistence is not covered here.
- S1-08 — PARTIAL: central data adapter is used for library and note-assignment writes; one composition-root direct read remains to be reviewed.

Full matrix:
[Stage 1–2 atomic matrix — Process 2A](../INTEGRATION_AUDIT/STAGE_1_2_ATOMIC_REQUIREMENTS_MATRIX_PROCESS_2A_2026-12-11.md).

## 6. Exact-SHA automated context

The same official product HEAD has:
- CI run `48545220330` — SUCCESS; 98 test files / 1,103 tests;
- Package run `48545220405` — SUCCESS.

These runs include unit/persistence and Android runtime-source tests, but do not validate actual Obsidian unload behavior or prove a complete static import-cycle graph.

## 7. Process state and next step

**Process 2A-2a: DONE** — bounded core-purity and persistence-boundary source review published.  
**Process 2A overall: IN PROGRESS.**

Next: **Process 2A-2b**:
1. complete import graph and cycle analysis across all 92 source files;
2. inspect the platform-view/shared-ui dependency against the accepted boundary;
3. verify the unload/final-save contract and add a real regression test only if a reproducible gap is confirmed;
4. finish Stage 1 atomization and locate the full primary Stage 1 specification.

No Stage 1/2 or Stage 1–7 certification is claimed.
