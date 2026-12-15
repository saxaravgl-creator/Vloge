# 2ESDS Block 13 — Obsidian host lifecycle and modal cancellation contracts

Date: 2026-12-15  
Status: **CLOSED — PR-head and canonical post-merge CI/Package PASS**  
Canonical base: `delivery/android-installable` at `b8dae84acb56746017a3b6bf2d3a879f20883ab3`  
PR: [#61](https://github.com/MyFajr/2esds/pull/61)  
Work branch: `work/stage1-7-block13-host-lifecycle-contract-2026-12-15`  
Final PR head: `3b4faa49b797cca85c329a9a490387dd68a5aeff`  
Canonical merge SHA: `687f7b9f7dae8f5029a608f2f4db7d1ca41509e9`

## Scope

Extend host API contract coverage for Obsidian-owned view and modal lifecycles without changing production behavior.

## Changes

- Added `tests/unit/lifecycle/esds-main-view-lifecycle.test.ts`:
  - closing `EsdsMainView` invokes and clears its navigation unsubscribe callback;
  - the view releases its root element reference;
  - repeated close calls with no active subscription remain safe.
- Added `tests/unit/platform/package-modal-cancellation.test.ts` with six cancellation tests for import-mode selection, nested archive review, import report, import-entry selection, export-entry selection and import-conflict review.
- Expanded `tests/unit/platform/package-file-io-lifecycle.test.ts` with six additional picker tests: browser cancel event, empty selection, invalid extension, oversize ZIP rejection, successful byte read and read-failure cleanup. Together with the existing owner-unload test, that file now contains seven picker lifecycle cases.
- Updated `docs/testing/strategy.md` to describe ItemView close, file-picker lifecycle and modal cancellation coverage while retaining the evidence boundary.
- Updated `.github/workflows/package.yml` so both new tests are included in the formatter input and generated-package commit staging allowlists.

## Validation and evidence

- Final PR head is `3b4faa49b797cca85c329a9a490387dd68a5aeff`; PR #61 contained five changed files: Package workflow, testing strategy, existing file-picker lifecycle test, ItemView lifecycle test and package-modal cancellation test. The final compare to canonical base was 14 commits ahead and 0 behind before squash merge.
- PR [#61](https://github.com/MyFajr/2esds/pull/61) was merged by squash after exact-head gates passed. Merge SHA: `687f7b9f7dae8f5029a608f2f4db7d1ca41509e9`.
- Exact PR-head CI [#1329](https://github.com/MyFajr/2esds/actions/runs/49613274639) **PASS** and Package [#607](https://github.com/MyFajr/2esds/actions/runs/49613274510) **PASS** on the same head `3b4faa49b797cca85c329a9a490387dd68a5aeff`. CI: TypeScript, ESLint, Prettier, 107/107 test files, 1191/1191 tests, production build, validation and Chromium Browser E2E. Package: quality gate, manifest/version, exact inventory, reproducibility, SHA-256 and ZIP structure/integrity.
- No local Vitest, TypeScript, ESLint, Prettier, Chromium or package build was executed in this environment; these checks were executed by GitHub Actions on PR head and canonical merge SHA.
- Canonical post-merge CI [#1330](https://github.com/MyFajr/2esds/actions/runs/49613550403) **PASS** and Package [#608](https://github.com/MyFajr/2esds/actions/runs/49613550646) **PASS** on merge SHA `687f7b9f7dae8f5029a608f2f4db7d1ca41509e9`. Canonical CI confirms 107/107 test files and 1191/1191 tests, TypeScript, ESLint, Prettier, build, validation and Chromium E2E. Package confirms quality, manifest/version consistency, exact installable inventory, reproducible build, SHA-256 and ZIP integrity.
- Canonical compare is identical (ahead=0, behind=0). Browser evidence artifact: [16913154179](https://github.com/MyFajr/2esds/actions/runs/49613550403/artifacts/16913154179). Package artifact: [16913019588](https://github.com/MyFajr/2esds/actions/runs/49613550646/artifacts/16913019588), 465,033 bytes; artifact digest `sha256:e339df2499313cd8e3cd49ebcc52581ef44d73aeb205ffff2ff737cd4322d4c4`.
- These tests use mocked Obsidian API objects. They do not prove native Obsidian Desktop modal behavior, real file picker behavior, keyboard/focus behavior, or physical Android execution.

## Product and certification impact

- No production source, manifest, version, Android compatibility metadata, or installable ZIP was changed.
- Product version remains 0.1.3.
- Stage 1–7 remains **NOT CERTIFIED**.
- Native Desktop/Android host execution remains **NOT VERIFIED**.

## Exit criteria

**Block 13 CLOSED.** PR-head and canonical post-merge CI/Package gates all PASS. The canonical branch is identical to the merge SHA. Native Desktop/Android host execution remains explicitly outside this block's evidence.
