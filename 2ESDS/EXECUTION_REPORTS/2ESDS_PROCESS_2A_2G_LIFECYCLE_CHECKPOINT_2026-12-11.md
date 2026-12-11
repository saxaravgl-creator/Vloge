# Execution checkpoint — Process 2A-2g: lifecycle unload/resource ownership

**Date:** 2026-12-11  
**Status:** IMPLEMENTED IN DRAFT PR; exact-head CI and Package PASS; NOT MERGED.  
**Product repository:** https://github.com/MyFajr/2esds  
**PR:** https://github.com/MyFajr/2esds/pull/44  
**Branch:** `delivery/stage1-unload-lifecycle-2026-12-11`  
**Exact head:** `db876038d3c5d3b573dda5e19636dbdd105d4c8e`  
**Base:** `delivery/stage1-note-assignment-adapter-2026-12-11` at `c39069873d22ed31066fefa52dfdc819bbda09d9`.

## Scope completed

1. `src/app/lifecycle/plugin.ts`
   - Supplies the plugin owner to `ObsidianPackageFileIO`.
   - Starts best-effort `librarySession.persist()` synchronously from `onunload()`; logs typed failure results, rejected promises and synchronous throws.
   - Clears package IO and pending import intent references during teardown.
2. `src/platform/obsidian/live-preview/live-preview-adapter.ts`
   - Uses a lifecycle-owned active guard so deferred layout-ready and active-leaf callbacks do not run after unload.
3. `src/platform/obsidian/persistence/package-file-io.ts`
   - Registers disposal with the owning Obsidian component.
   - Cancels a pending ZIP picker on unload, removes listeners and hidden input, and resolves the pending picker promise with `null`.
4. `.github/workflows/package.yml`
   - Adds the delivery branch to the CI/Package branch allowlist.

## Regression tests

- `tests/unit/live-preview/live-preview-adapter.test.ts`: deferred layout and active-leaf callbacks are inert after unload.
- `tests/unit/lifecycle/plugin-unload.test.ts`: exercises actual `ESDSPlugin.onunload()`, synchronous return, persistence start, reference clearing, failure logging and unhealthy-startup behavior.
- `tests/unit/platform/package-file-io-lifecycle.test.ts`: pending picker cancellation, listener/input cleanup and null resolution.

## Verification on exact PR head

- Exact commit: `db876038d3c5d3b573dda5e19636dbdd105d4c8e`.
- CI push run: [48835638376](https://github.com/MyFajr/2esds/actions/runs/48835638376) — SUCCESS; 103 test files / 1,112 tests passed, with typecheck/lint/format/build gates passing.
- Package push run: [48835638388](https://github.com/MyFajr/2esds/actions/runs/48835638388) — SUCCESS; package build, manifest/version, dist inventory, reproducibility, SHA-256 and ZIP integrity checks passed; artifact uploaded.
- PR-triggered CI: [48836183044](https://github.com/MyFajr/2esds/actions/runs/48836183044) — SUCCESS.
- PR-triggered Package: [48836182971](https://github.com/MyFajr/2esds/actions/runs/48836182971) — SUCCESS.
- PR #44 is OPEN, DRAFT, NOT MERGED. It is stacked on PR #43; do not treat it as integrated into the canonical delivery branch.

## Explicit limitations / remaining verification

- Obsidian's unload hook is synchronous. The implementation starts persistence best-effort and records failures, but cannot make Obsidian await an asynchronous Promise during unload. Do not claim guaranteed async flush completion.
- Real Obsidian Desktop/Android unload-reload durability has not been demonstrated by these CI runs. A controlled host-level verification remains necessary under the applicable master task.
- This checkpoint covers only the lifecycle/resource-ownership block. It does not certify Stage 1–7, complete the master audit, or authorize release/tag.
- PR #44 remains dependent on its stacked base PR #43 and is intentionally unmerged.

## Stop point / owner instruction

The owner requested that this completed block be saved and that execution **stop here**. Do not start the next implementation block until the owner explicitly asks to continue.
