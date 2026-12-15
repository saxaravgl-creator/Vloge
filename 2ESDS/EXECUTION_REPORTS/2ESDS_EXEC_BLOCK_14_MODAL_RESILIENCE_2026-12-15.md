# Block 14 checkpoint — nested archive modal resilience — 2026-12-15

## Scope
Focused Desktop-sized UI/host-contract resilience work on the canonical product branch, continuing Block 13 without claiming native Obsidian runtime coverage.

## Baseline
- Product repository: MyFajr/2esds
- Base branch: `delivery/android-installable`
- Base SHA read from PR #62: `687f7b9f7dae8f5029a608f2f4db7d1ca41509e`
- Product version: 0.1.3
- Work branch: `work/stage1-7-block14-modal-resilience-2026-12-15`
- PR: [#62](https://github.com/MyFajr/2esds/pull/62), OPEN / DRAFT / NOT MERGED

## Finding and change
Audit of `src/platform/obsidian/persistence/package-file-io.ts` found that nested archive opening handled resolved results but did not handle a rejected promise. An unexpected rejection could leave the modal in its busy state and escape as an unhandled rejection.

Changes:
- Added a rejection handler that restores the non-busy state and displays an actionable in-modal error.
- Added settled-state guards to both async completion paths so a dismissed modal is not rendered again.
- Added regression tests for rejection recovery/retry availability and close-during-open behavior.
- Reused the existing package test path; no formatter/package allowlist change was needed.
- No manifest, runtime version, installable inventory or product version change was intended.

## Validation history
- Initial PR-head SHA: `cfb2c44d10729fdbc5aea4718f21e5f299bab65d`.
- CI run [49616673863](https://github.com/MyFajr/2esds/actions/runs/49616673863):
  - Chromium browser UI E2E: PASS.
  - Quality gate: FAIL at TypeScript typecheck in the new close-during-open test. The test resolver used an incomplete fixture shape.
- Package run [49616674208](https://github.com/MyFajr/2esds/actions/runs/49616674208):
  - Formatting and production rebuild steps completed.
  - Exact-source quality gate failed on the same TypeScript issue; subsequent package integrity checks were skipped.
- Corrective test typing commit: `39cc998c36f561f30b4335544f8f52572c6dd21e`.
- This later SHA has been read back from GitHub. At this checkpoint, no new CI or Package run for this final SHA has been observed. Final exact-SHA validation is therefore PENDING / NOT VERIFIED.

## Disposition
- PR #62 remains OPEN / DRAFT / NOT MERGED.
- Do not merge until CI and Package both PASS on the same final PR head, with branch head unchanged.
- Do not report the first failed attempt as success.
- Native Obsidian Desktop modal/file-picker behavior remains NOT VERIFIED; this work is mocked/automated contract coverage only.
- Physical Android execution remains NOT VERIFIED.
- Stage 1–7 remains NOT CERTIFIED.
- No personal vault, notes, settings, plugin data or device were accessed.
- No release/tag/Stage 8 action was taken.

## Next action
Re-trigger or otherwise obtain CI and Package for final head `39cc998c36f561f30b4335544f8f52572c6dd21e`, inspect all job results, correct any further findings, then update this report and MASTER HANDOFF with exact-SHA evidence.

## Latest checkpoint update
- The first two CI/Package attempts exposed test-only defects and were retained as failed evidence:
  - `cfb2c44d10729fdbc5aea4718f21e5f299bab65d`: TypeScript rejected the incomplete deferred ZIP fixture; Chromium E2E passed.
  - `39cc998c36f561f30b4335544f8f52572c6dd21e`: TypeScript still rejected the resolver's inferred Promise shape; Chromium E2E passed.
  - `e25008f86a55251190914e4d53e391284f5276f6`: TypeScript still rejected the test fixture after the previous correction; Chromium E2E passed. The log identified the exact mismatch, and the Promise generic plus fixture cast were corrected afterward.
  - `272fa80b80c7aff66f3b43b73f8184f818360ab8`: TypeScript passed; ESLint found three no-floating-promises issues (two new test calls and the pre-existing modal-cancellation call) in the updated test file. Chromium E2E passed. These were fixed by explicitly marking the intentionally pending modal promises with `void`.
- Package workflow refreshed the generated build artifacts and moved the branch tip from `272fa80b80c7aff66f3b43b73f8184f818360ab8` to `e3fbdba84d3fad82957bd39e940a2b6e1b08886c`. New workflows on that generated SHA were action-required and did not execute.
- A clean PR-open event was used to start fresh exact-head checks from the current branch tip:
  - PR [#63](https://github.com/MyFajr/2esds/pull/63), OPEN / NOT MERGED, base `delivery/android-installable`.
  - Final observed head at this checkpoint: `d29ef62ab626c3cacf453ff6f5fbee2269db1125`.
  - CI [49617354528](https://github.com/MyFajr/2esds/actions/runs/49617354528) and Package [49617354602](https://github.com/MyFajr/2esds/actions/runs/49617354602) are IN PROGRESS at last readback. TypeScript has passed on CI; lint and the remaining gates are not yet confirmed. Package quality gate is also in progress.
- Earlier failed PR #62 was closed unmerged after the corrected branch was retained and PR #63 opened. No product merge occurred.
- Block 14 remains OPEN. Do not merge until both workflows finish PASS on the same final head and the PR head is confirmed unchanged.

## Current run progress — PR #63
- Current head confirmed unchanged: `d29ef62ab626c3cacf453ff6f5fbee2269db1125`.
- CI [49617354528](https://github.com/MyFajr/2esds/actions/runs/49617354528): TypeScript PASS, ESLint PASS, Prettier PASS, Chromium Browser E2E PASS. Unit tests are still IN PROGRESS; Build and package validation have not started yet.
- Package [49617354602](https://github.com/MyFajr/2esds/actions/runs/49617354602): format and rebuild steps PASS; generated output refresh completed without moving the PR head; its quality gate is still IN PROGRESS. Manifest, inventory, reproducibility, SHA-256 and ZIP checks have not yet been confirmed.
- No merge has been attempted. PR #63 remains OPEN / NOT MERGED.


## Exact-head correction and Package result — 2026-12-15

- The PR #63 validation on head `d29ef62ab626c3cacf453ff6f5fbee2269db1125` failed one newly added unit test. The test assigned `void fileIO.reviewNestedArchives(archive)` to `pending`, so the test attempted `.resolves` on `undefined`. This was a test-harness mistake, not a production modal failure.
- Corrected the test to retain the returned Promise and assert cancellation on dismissal.
- Fix commit: `613147e7308bd4d522db00ebc4319c9d5f8708df`.
- Current PR [#63](https://github.com/MyFajr/2esds/pull/63) head and work-branch head both read back as that exact SHA after Package completed; Package generated-output refresh did not move the branch tip.
- CI [49619296121](https://github.com/MyFajr/2esds/actions/runs/49619296121): TypeScript, ESLint, Prettier and Chromium Browser UI E2E PASS. Unit test step remains IN PROGRESS at this checkpoint; the full CI conclusion is not yet available.
- Package [49619295741](https://github.com/MyFajr/2esds/actions/runs/49619295741): PASS, including exact-source quality gate, manifest/version consistency, exact four-file installable inventory, reproducible build, SHA-256 verification, ZIP structure/integrity and artifact upload.
- Package artifact [16916463263](https://github.com/MyFajr/2esds/actions/runs/49619295741/artifacts/16916463263), 465,136 bytes, generated from the exact head above.
- PR #63 remains OPEN / NOT MERGED. Do not merge until CI itself completes PASS on this same unchanged head.
- Native Obsidian Desktop execution and physical Android execution remain NOT VERIFIED; Stage 1–7 remains NOT CERTIFIED.


## Final disposition — Block 14 CLOSED — 2026-12-15

### Merge and canonical branch
- PR [#63](https://github.com/MyFajr/2esds/pull/63) was squash-merged successfully after its exact PR head had both required workflows PASS.
- Validated PR head: `613147e7308bd4d522db00ebc4319c9d5f8708df`.
- Merge commit: `de67e31a849c3b300456ea8f4aa4dec323910466`.
- Canonical branch `delivery/android-installable` was read back after merge and confirmed at exactly `de67e31a849c3b300456ea8f4aa4dec323910466`.
- PR #62 remains historical and closed unmerged; PR #63 is the merged Block 14 change.

### Exact PR-head validation
On unchanged PR head `613147e7308bd4d522db00ebc4319c9d5f8708df`:
- CI #1342 [run 49619296121](https://github.com/MyFajr/2esds/actions/runs/49619296121): PASS. TypeScript, ESLint, Prettier, unit tests, build, package validation and Chromium Browser UI E2E all passed.
- Package #620 [run 49619295741](https://github.com/MyFajr/2esds/actions/runs/49619295741): PASS. Exact-source quality gate, manifest/version consistency, exact four-file installable inventory, reproducible build, SHA-256 and ZIP structure/integrity all passed.
- PR-head package artifact [16916463263](https://github.com/MyFajr/2esds/actions/runs/49619295741/artifacts/16916463263), 465,136 bytes.

### Post-merge canonical validation
On canonical merge commit `de67e31a849c3b300456ea8f4aa4dec323910466`:
- CI #1343 [run 49619624233](https://github.com/MyFajr/2esds/actions/runs/49619624233): PASS. All 107/107 test files and 1,193/1,193 unit tests passed; TypeScript, ESLint, Prettier, build, package validation and Chromium Browser UI E2E passed.
- Package #621 [run 49619624210](https://github.com/MyFajr/2esds/actions/runs/49619624210): PASS. Quality gate, manifest/version, exact inventory, reproducibility, SHA-256, ZIP integrity and artifact upload all passed.
- Canonical installable package artifact [16916743015](https://github.com/MyFajr/2esds/actions/runs/49619624210/artifacts/16916743015), 465,136 bytes, generated from the merge SHA above. Browser E2E evidence artifact [16917826960](https://github.com/MyFajr/2esds/actions/runs/49619624233/artifacts/16917826960), 895,954 bytes.
- Final readback confirmed PR #63 merged, both post-merge workflows completed with conclusion `success`, and canonical branch SHA unchanged at `de67e31a849c3b300456ea8f4aa4dec323910466`.

### Outcome and remaining verification boundary
- Nested ZIP modal now handles a rejected nested-archive open by restoring its non-busy state and showing an actionable in-modal error. Async completion is guarded after modal dismissal.
- Regression tests cover rejection recovery/retry and closing during an unresolved nested archive open; modal cancellation Promise is asserted correctly.
- Product version remains 0.1.3. No manifest version bump, release, tag, or Stage 8 action occurred.
- This is automated CI + Chromium browser evidence, not native Obsidian host certification. Native Obsidian Desktop behavior and physical Android execution remain **NOT VERIFIED**.
- Stage 1–7 overall remains **NOT CERTIFIED** pending those real-host/device validations.
- **Block 14 CLOSED**: PR merged; CI and Package passed both on the unchanged PR head and again on the exact canonical post-merge SHA.
