# 2ESDS execution checkpoint — Block 02: PR #51 remediation and integration

**Date:** 2026-12-15  
**Task:** `2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12`  
**Scope:** PR #51 residual remediation, exact-head CI/Package validation, PR lineage reconciliation, merge into canonical delivery branch, W2 browser-harness reconnaissance.  
**Product repository:** [MyFajr/2esds](https://github.com/MyFajr/2esds)  
**Evidence repository:** [Vloge](https://github.com/saxaravgl-creator/Vloge), branch `coordination/2esds-master-handoff-2026-12-10`

## 1. Canonical integration result

PR [#51](https://github.com/MyFajr/2esds/pull/51) was merged by squash after the following were re-read immediately before merge: exact PR head/base, mergeable state, CI/Package results, review submissions, inline review threads, changed-file inventory and target branch HEAD.

- PR #51 final head: `e61dbdb71c21089d6c66edd8394122d3c37c1320`.
- Base before merge: `delivery/android-installable` @ `293ced4f1cf1ab6b0ee4b30b332e98ddd5d39c0a`.
- No submitted reviews and no inline review threads were returned.
- GitHub merge result: **MERGED**.
- Squash merge commit: `71f7b0b9d2bae95c9aa544e334812355b7224915`.
- Canonical `delivery/android-installable` now points to that exact merge commit.

The final PR contained 20 changed files spanning product source, test fixtures/regressions, package workflow, generated bundle and install ZIP. The complete diff was reviewed before merge.

## 2. Exact-SHA validation

### PR-head validation

Both gates passed on the same exact PR head `e61dbdb71c21089d6c66edd8394122d3c37c1320`:

- [CI run 49479537542](https://github.com/MyFajr/2esds/actions/runs/49479537542): **SUCCESS** — typecheck, lint, Prettier, 103/103 test files, 1167/1167 tests, production build and package validation.
- [Package run 49479537527](https://github.com/MyFajr/2esds/actions/runs/49479537527): **SUCCESS** — production rebuild, full check, manifest/version consistency, exact dist inventory, source reproducibility, SHA-256, ZIP structure/entry integrity and artifact upload.

PR validation artifact:
- Artifact ID: `16850282231`.
- Size: 464,745 bytes.
- SHA-256: `fa8869851f86101c09d742dcec65df0f27744dd03d4918de67762ff36e82cbf0`.

### Canonical delivery push validation

After merge, both required push workflows also passed on the exact canonical merge commit `71f7b0b9d2bae95c9aa544e334812355b7224915`:

- [CI run 49480187115](https://github.com/MyFajr/2esds/actions/runs/49480187115): **SUCCESS** — typecheck, lint, Prettier, 103/103 test files, 1167/1167 tests, build and package validation.
- [Package run 49480187259](https://github.com/MyFajr/2esds/actions/runs/49480187259): **SUCCESS** — rebuild, full check, manifest, inventory, reproducibility, checksum and ZIP-integrity gates all passed.

Canonical delivery artifact:
- Artifact ID: `16850243634`.
- Name: `2ESDS-Android-install-71f7b0b9d2bae95c9aa544e334812355b7224915`.
- Size: 464,745 bytes.
- SHA-256 of uploaded Actions artifact ZIP: `b56a77a0607ecde957865ae655c4b35af3ee767ae169a499b4347a9ad9014357`.

The installable product ZIP is tracked at:
`dist/2ESDS-Android-install-0.1.3.zip`
- Git blob: `e19f33463cad43397bcb72d12e87f7674ddb0033`.
- Size: 124,888 bytes.
- The package workflow explicitly reported: **Package verified: inventory, SHA-256 and ZIP structure OK**.

The committed `dist/SHA256SUMS.txt` readback:
```text
970576160705bc82fc2efe841d494f1681ac78434c3102d27a56bcf022cab3c4  2esds/main.js
a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189  2esds/manifest.json
77d22f8e59c343c7ca778aede30caa429452bca06417fd3588b8e5f1d88d7476  2esds/styles.css
6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108  2esds/versions.json
1ce9f29fcaf5b671822eb449638e0630acbd5065f66df76e310eb336b48e1ea0  INSTALL-ANDROID.txt
```

## 3. Product findings closed in PR #51

### F-01 — stale import activity after commit
- The discrete import activity flag is cleared in the durable commit finalizer after success, partial warning or uncertain durable attempt.
- Mode-picker cancellation and unresolved-conflict exits do not falsely signal a durable commit.
- Regression tests cover inspect → select → mode cancellation → successful commit, active-state transition and authoritative host readback.
- The partial durable import test additionally asserts the one-shot intent is consumed and the activity flag is cleared.

### F-02 — permanent-delete note-reference cleanup
- Permanent delete now awaits the library persistence result.
- Palette/Background record references are removed from saved note assignments asynchronously and awaited.
- Failed storage confirmation or note-assignment cleanup yields explicit warning feedback and distinct activity codes instead of reporting full success.
- Tests cover cleanup success and failure, note assignment state, activity history and library reload/readback.

### F-04 — transient state on plugin unload
- `onunload()` resets import/export activity flags.
- Tests exercise actual `ESDSPlugin.onunload()`, assert the action context sees both flags as false and check repeated unload is idempotent.

### R-BUDGET — device-class effect budget wiring
- Exported `budgetForDevice` from the public `core/effects` barrel.
- Added optional total effect-cost limit to adapter capabilities and threaded it through render-plan budget calculation.
- The Obsidian composition root selects Android/Desktop budget with `Platform.isAndroidApp`, then wires max layer count, total cost ceiling and minimum priority.
- Tests cover public API export, device budgets, actual render-plan cost limiting and fallback.
- A final over-budget layer is now droppable: the simplifier no longer leaves a single layer that alone exceeds the cost ceiling. Empty layers keep the background renderable through the base-color/solid fallback. Regression coverage verifies both conditions.

### Package workflow
- Formatter and generated package refresh are authorized for same-repository owner-controlled PRs and controlled delivery/mistral push branches.
- Newly added residual and device-budget files are included in both formatter and generated-output git-add lists.
- This solved the initial excluded-branch issue without disabling or weakening Prettier/package validation.

## 4. PR lineage reconciliation

- PR #39 was closed **without merge** as superseded by merged PR #48. Its scoped import replacement, type-scoped selection, backup-history integrity and associated tests were compared with the rebased merged replacement and confirmed preserved.
- PR #43 was closed **without merge** as superseded by merged PR #49. Its note-assignment adapter, composition boundary and adapter tests were confirmed preserved in the rebased replacement.
- Comments on both old PRs record the reason and replacement links.
- PR #48 and #49 remain merged. No old branch was merged or cherry-picked wholesale.

## 5. W2 — browser E2E reconnaissance

Current test environment:
- `vitest.config.ts` runs in `node`.
- `tests/helpers/ui-harness.ts` uses a custom `FakeEl`/fake document; it is not a real browser DOM.
- `happy-dom` is present as a dependency but is not configured as the active test environment.
- There is no Playwright or Puppeteer dependency.
- `MainViewRenderer` is intentionally framework-free and accepts an injected native `Document`, a `UiLifecycleOwner` and typed services. Its production render/interaction surface can therefore be mounted in an actual browser without loading the Obsidian host runtime.
- `esbuild` is already available in the project toolchain.

**Next spike:** build a disposable Chromium test harness using the real `MainViewRenderer`, real DOM clicks/keyboard/focus and the actual in-memory repository/dispatcher, with deterministic synthetic data. Prefer a pinned browser runner and a minimal CDP harness before adding a large testing dependency. Label it browser UI E2E, not real Obsidian-host E2E.

## 6. Current status and remaining limits

- PR #51 residual remediation: **MERGED** and push CI/Package **PASS** on the exact canonical merge commit.
- Stage 1–7 overall: **NOT CERTIFIED**. This block does not close the full atomic source-to-UI evidence matrix or all 121 Action IDs / 13 feedback profiles.
- Real Obsidian Desktop host testing still requires an isolated disposable profile/vault. Do not use the owner's personal vault/profile/device/data.
- Stage 8, production release, tag creation and Community Plugins publication remain out of scope.

## 7. Next execution block

Continue W2: create a Chromium/browser E2E spike using native `Document` + `MainViewRenderer`, wire actual UI actions to the real dispatcher/repository, capture observable DOM/focus/accessibility results, and publish an append-only checkpoint after the next bounded block (approximately 50–100 operations).
