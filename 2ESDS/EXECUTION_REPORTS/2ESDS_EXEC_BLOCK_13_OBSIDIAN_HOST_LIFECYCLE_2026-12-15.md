# 2ESDS Block 13 — Obsidian host lifecycle and modal cancellation contracts

Date: 2026-12-15  
Status: **OPEN — exact-head CI/Package validation pending**  
Canonical base: `delivery/android-installable` at `b8dae84acb56746017a3b6bf2d3a879f20883ab3`  
PR: [#61](https://github.com/MyFajr/2esds/pull/61)  
Work branch: `work/stage1-7-block13-host-lifecycle-contract-2026-12-15`  
Last observed PR head: `97ad15a53d64b39c1ac5672620dc1885ca1ab9c9`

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

- GitHub compare initially reported the branch 10 commits ahead and 0 behind; the latest PR snapshot reports 13 commits and five changed files (Package workflow, testing strategy, existing file-picker lifecycle test, ItemView lifecycle test and package-modal cancellation test). The latest observed head is `97ad15a53d64b39c1ac5672620dc1885ca1ab9c9`.
- PR #61 remains open and unmerged. The latest PR snapshot reports `mergeable=false` while GitHub recalculates; recheck before any merge decision.
- The GitHub workflow-run and combined-status lookups for the observed PR head did not return any run/status records. Therefore exact-head CI and Package are **NOT VERIFIED**; no passing result is claimed.
- The source changes were reviewed through GitHub file retrieval. No local Vitest, TypeScript, ESLint, Prettier, Chromium or package build was executed in this environment.
- These tests use mocked Obsidian API objects. They do not prove native Obsidian Desktop modal behavior, real file picker behavior, keyboard/focus behavior, or physical Android execution.

## Product and certification impact

- No production source, manifest, version, Android compatibility metadata, or installable ZIP was changed.
- Product version remains 0.1.3.
- Stage 1–7 remains **NOT CERTIFIED**.
- Native Desktop/Android host execution remains **NOT VERIFIED**.

## Exit criteria

Keep Block 13 open until CI and Package both report PASS on the same final PR head, generated package changes (if any) are reconciled and revalidated, and canonical post-merge checks are confirmed. Do not merge based on an empty status response.
