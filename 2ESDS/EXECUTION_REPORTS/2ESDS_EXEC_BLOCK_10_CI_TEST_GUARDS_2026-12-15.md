# Block 10 — Fail-closed test discovery, core AST boundary and exact-SHA CI

**Date:** 2026-12-15  
**Status:** COMPLETE — PR merged; PR-head and canonical post-merge CI/Package gates PASS.

## Canonical result

- Product repository: [MyFajr/2esds](https://github.com/MyFajr/2esds)
- PR [#58](https://github.com/MyFajr/2esds/pull/58): CLOSED / MERGED by squash.
- PR head SHA checked before merge: `484c1c41190b86587c7838b042720ac48e831750`.
- Canonical merge SHA / HEAD after merge: `c08e30b12d86815735d9e4cebfc96546dda42d22`.
- Exactly six files changed. No product runtime, UI handler or generated installable product source was intentionally changed.

## Changes

1. Removed `passWithNoTests: true` from `vitest.config.ts`. Vitest's default zero-test failure behavior is now active.
2. Added `tests/unit/core-import-boundaries.test.ts`, an AST-based guard over tracked TypeScript files in `src/core`. It rejects non-relative/external imports, relative imports escaping `src/core`, dynamic imports, import-type expressions, import-equals, `require`, and host/UI/storage/Node runtime globals.
3. Added fixture-based negative tests proving representative boundary violations are detected, plus a positive test for an allowed relative import within `src/core`.
4. Updated `package.json`: `npm run check` now includes package validation; `check:full` is an alias and no longer invokes validation twice.
5. Updated CI and Package checkout to explicitly use `github.event.pull_request.head.sha || github.sha`. Browser and installable Package artifact names use the same exact source SHA.
6. Added the new test and strategy files to Package's authorized formatting/staging list, so automated formatting is committed rather than left only in the workflow workspace.
7. Rewrote `docs/testing/strategy.md` to distinguish unit/integration/DOM/Chromium evidence from native Obsidian Desktop and physical Android evidence.

## PR-head validation — exact source SHA

- CI run [49603333970](https://github.com/MyFajr/2esds/actions/runs/49603333970): **PASS** on `484c1c41190b86587c7838b042720ac48e831750`.
- Test result: **104/104 files, 1171/1171 tests PASS**.
- Typecheck, ESLint, Prettier, build and package validation: PASS.
- Chromium browser UI E2E: PASS. Artifact [16911545299](https://github.com/MyFajr/2esds/actions/runs/49603333970/artifacts/16911545299), 112,788 bytes; artifact name includes exact PR source SHA.
- Package run [49603333759](https://github.com/MyFajr/2esds/actions/runs/49603333759): **PASS**. Manifest/version, exact dist inventory, source-build reproducibility, SHA-256 and ZIP structure/integrity all PASS.
- Package artifact [16911820476](https://github.com/MyFajr/2esds/actions/runs/49603333759/artifacts/16911820476), 465,033 bytes; artifact name includes exact PR source SHA.

## Canonical post-merge validation

- Merge commit: `c08e30b12d86815735d9e4cebfc96546dda42d22`.
- Post-merge CI [49603743409](https://github.com/MyFajr/2esds/actions/runs/49603743409): **PASS** on the canonical merge SHA; 104/104 test files and 1171/1171 tests PASS; typecheck, lint, formatting, build, package validation and Chromium browser UI E2E PASS.
- Post-merge Browser evidence [16910732663](https://github.com/MyFajr/2esds/actions/runs/49603743409/artifacts/16910732663), 112,788 bytes; artifact name includes the canonical merge SHA.
- Post-merge Package [49603743629](https://github.com/MyFajr/2esds/actions/runs/49603743629): **PASS**. Manifest/version, exact four-file installable inventory, reproducibility, SHA-256, ZIP structure and entry integrity PASS.
- Post-merge Package artifact [16911915553](https://github.com/MyFajr/2esds/actions/runs/49603743629/artifacts/16911915553), 465,033 bytes; artifact name includes the canonical merge SHA.

## Evidence boundaries and remaining work

- The AST check is a static architectural regression guard; it does not prove all runtime paths or complete dependency purity.
- Chromium E2E is browser-level evidence, not native Obsidian host E2E.
- Native Obsidian file pickers/modals, real Desktop lifecycle, modal keyboard/focus/accessibility, physical Android installation/device behavior, full feedback matrix and full tablet/Desktop viewport matrix remain **NOT VERIFIED**.
- **Stage 1–7 remains NOT CERTIFIED.** No release, tag, Stage 8 or Community Plugins work was started.
- No personal vault, profile, device or private user data was accessed.

## Stop point

**Block 10 is complete.** PR #58 is merged; PR-head and canonical post-merge CI and Package gates all PASS. The canonical HEAD is `c08e30b12d86815735d9e4cebfc96546dda42d22`. No subsequent block has been started.
