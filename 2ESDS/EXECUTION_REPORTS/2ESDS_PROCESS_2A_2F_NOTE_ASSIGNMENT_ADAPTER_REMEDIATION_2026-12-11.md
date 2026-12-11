# 2ESDS — Process 2A-2f: note-assignment persistence adapter boundary remediation

**Date:** 2026-12-11  
**Status:** DONE — focused remediation committed and verified on an OPEN / DRAFT product PR. Not merged.  
**Canonical product repository:** `MyFajr/2esds`  
**Stacked base:** `delivery/stage1-callout-import-cycle-2026-12-11` @ `001f2911521b7df961310ae5dbdef5fb31fc63fc`  
**Product branch:** `delivery/stage1-note-assignment-adapter-2026-12-11`  
**Final product HEAD:** `c39069873d22ed31066fefa52dfdc819bbda09d9`  
**Product PR:** [#43 — fix(persistence): route note assignment reads through adapter](https://github.com/MyFajr/2esds/pull/43)  
**Dependency:** [PR #42 — remove Callout runtime import cycle](https://github.com/MyFajr/2esds/pull/42)  
**Evidence branch:** `saxaravgl-creator/Vloge:coordination/2esds-stage1-7-30pct-2026-12-11`

> This checkpoint removes the identified composition-root storage-adapter bypass on the unmerged proposal branch. It does not resolve the synchronous Obsidian unload/final-persistence limitation and does not certify Stage 1 or Stage 1–7.

## 1. Starting finding

Process 2A-2b identified one direct host storage read outside the central adapter:

- `src/app/lifecycle/plugin.ts:251`: `extractNoteAssignments(await this.loadData())`.

The application composition root already used `plugin-data-adapter.ts` for the library envelope, note-assignment writes and readback. The single direct note-assignment startup read was an inconsistency with the accepted storage boundary.

The existing model is versioned:
- key: `noteAssignments`;
- current data version: `1`;
- shape: `{ version: 1, notes: Record<path, { paletteId, backgroundId }> }`;
- legacy unversioned assignments are normalized to version 1;
- absent or malformed-shaped legacy payloads previously fell back to an empty normalized assignment set.

## 2. Implementation committed

A focused product branch was created from the final head of PR #42, not from the divergent owner fork and not from the old canonical base directly:

- parent/base: `001f2911521b7df961310ae5dbdef5fb31fc63fc`;
- final branch HEAD: `c39069873d22ed31066fefa52dfdc819bbda09d9`.

### 2.1 Typed adapter read API

Added `loadNoteAssignmentsFromPluginData(host)` to `src/features/persistence/plugin-data-adapter.ts`.

It returns a typed result:
- success: `{ ok: true, code: "LOADED", value: NoteAssignmentsData }`;
- host read failure: `{ ok: false, code: "LOAD_FAILED", message }`;
- invalid normalized payload: typed invalid-payload branch (current adapter extraction retains the previous compatibility fallback for absent/malformed legacy payloads).

The implementation reads host data only inside the persistence adapter and reuses the established `extractNoteAssignments` and `normalizeNoteAssignments` logic. It does not change the persisted key/version/schema or write/migration envelope format.

### 2.2 Composition-root change

In `src/app/lifecycle/plugin.ts`:
- removed direct `this.loadData()` from startup;
- replaced the old extraction/normalization pair with `await loadNoteAssignmentsFromPluginData(this)`;
- passes the validated typed `NoteAssignmentsData` directly to `NoteStylingService`;
- fails startup explicitly on an actual host read failure rather than silently constructing an empty assignment set after storage becomes unreadable;
- consolidated persistence-adapter imports and removed the no-longer-needed direct normalizer import.

The existing write callback continues to use `saveNoteAssignmentsToPluginData(this, data)`.

### 2.3 Regression tests

Extended `tests/unit/persistence/plugin-data-adapter.test.ts` with:
1. legacy unversioned note assignments are normalized and returned through the adapter;
2. absent/unsupported payload continues the existing empty-state compatibility fallback;
3. a host read failure is returned as typed `LOAD_FAILED` with the original error message.

Added `tests/unit/architecture/plugin-data-boundary.test.ts`:
- parses the production `src/**/*.ts(x)` tree with the TypeScript AST;
- finds direct property-call expressions named `loadData()` or `saveData()`;
- excludes the one authorized adapter implementation file;
- fails with source path and line number when a host-storage call is added elsewhere in `src/`.

This makes the single-adapter rule a regression-tested boundary, rather than a one-time manual search.

### 2.4 Package workflow and generated outputs

Added only the exact remediation branch name to the existing Package workflow allowlist for its standard generated-output refresh step.

The Package workflow refreshed the generated bundle and deliverables through its normal reproducible path. The final product branch diff against the PR #43 base includes:
- source changes in `plugin.ts` and `plugin-data-adapter.ts`;
- adapter tests and the AST boundary guard;
- narrow Package workflow allowlist;
- generated `main.js`, `dist/2esds/main.js`, `dist/SHA256SUMS.txt` and the versioned install ZIP.

No manifest version change or data-schema migration was introduced.

## 3. Final exact-PR-head verification

Both workflows ran from the PR event on the same final HEAD `c39069873d22ed31066fefa52dfdc819bbda09d9`.

| Gate | Run | Conclusion | Evidence |
|---|---:|---|---|
| CI | [48832297139](https://github.com/MyFajr/2esds/actions/runs/48832297139) | **SUCCESS** | Typecheck, lint, formatting, tests, build and package validation passed |
| Package | [48832297117](https://github.com/MyFajr/2esds/actions/runs/48832297117) | **SUCCESS** | Package quality gate, manifest/version, dist inventory, source/build reproducibility, SHA-256, ZIP and artifact upload passed |

Final CI test summary on this exact SHA:
- **100 test files passed**;
- **1,108 tests passed**;
- 0 failed.

Package verification explicitly logged:
`Package verified: inventory, SHA-256 and ZIP structure OK`.

The uploaded build artifact:
- artifact ID: `16549160388`;
- name: `2ESDS-Android-install-9eb17809cd31b3bce2ec702e87f1438cca2efd3e`;
- final artifact size: 454,141 bytes;
- not expired at the time of verification.

The final PR snapshot:
- PR #43: **OPEN / DRAFT / NOT MERGED**;
- head branch: `delivery/stage1-note-assignment-adapter-2026-12-11`;
- head SHA: `c390698...`;
- base branch: `delivery/stage1-callout-import-cycle-2026-12-11`, ending at PR #42 final SHA `001f291...`;
- GitHub reports `mergeable=true`;
- 9 changed files.

PR #43 is deliberately stacked on PR #42. PR #42 must be integrated before PR #43 can be retargeted to `delivery/android-installable`. Neither PR has been merged.

## 4. Finding closure and Stage 1 atom status

| Item | Result after Process 2A-2f |
|---|---|
| ARCH-2A-2B-02 — direct note-assignment host read in composition root | **REMEDIATED ON OPEN / DRAFT PR #43**; direct read replaced by typed adapter API |
| S1-C11 — single persistence adapter boundary | **REMEDIATED ON OPEN / DRAFT PR #43**; AST regression guard passes on exact final PR head |
| ARCH-2A-2B-01 / S1-C07 — Callout runtime import cycle | **REMEDIATED ON OPEN / DRAFT PR #42**; PR #43 is stacked on top |
| ARCH-2A-2B-03 — final persistence is fire-and-forget in synchronous `onunload()` | **OPEN** |
| ARCH-2A-2B-04 — no focused test for final persistence through the real plugin hook | **OPEN** |
| Original standalone Stage 1 primary specification | **NOT LOCATED** in the checked-in TZ archive |

Important limit: “remediated” means implemented and passed exact-head checks on an open draft PR. It does not mean the canonical product base branch already contains the change.

## 5. Scope and release status

- Process 2A-2f: **DONE** for the focused persistence-adapter bypass remediation and final exact-PR-head CI/Package checks.
- Product PR #43: OPEN / DRAFT / NOT MERGED.
- Product PR #42: OPEN / DRAFT / NOT MERGED.
- No merge, release or tag was performed.
- No change was made to `delivery/android-installable`.
- The unload-persistence finding remains separate and open.
- Stage 1 remains PARTIAL / NOT CERTIFIED.
- Stage 1–7 remains NOT CERTIFIED.

## 6. Next bounded block — Process 2A-2g

1. Inspect Obsidian's actual lifecycle contract and every plugin-owned listener, timer, observer, child component and view resource in the current branch.
2. Add a focused test that exercises the real `ESDSPlugin.onunload()` hook with a pending persistence operation; prove what the synchronous hook can and cannot guarantee.
3. Keep the final flush result observable/diagnosable where feasible, without pretending that an async Promise can be awaited by a `void` host hook.
4. Decide and document the correct reliability contract for shutdown persistence. Do not silently drop references or label a fire-and-forget write as durable.
5. Keep PR #43 stacked on #42 and open; do not merge. Continue remaining S1-C10/C13/C15/C22 evidence independently.

**Resume invariant:** verify PR #42 and #43 live heads/checks before continuing. PR #43 depends on #42. The source-to-test gate PASS is tied to `c390698...`. The unload gap and missing original Stage 1 specification remain open.
