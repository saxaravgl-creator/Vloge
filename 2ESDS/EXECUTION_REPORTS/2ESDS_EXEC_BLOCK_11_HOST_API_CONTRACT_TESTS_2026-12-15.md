# Block 11 — Obsidian host API contract coverage

**Date:** 2026-12-15  
**Product base:** `MyFajr/2esds:delivery/android-installable`  
**Base SHA:** `c08e30b12d86815735d9e4cebfc96546dda42d22`  
**Work branch:** `work/stage1-7-block11-host-contract-tests-2026-12-15`  
**PR:** [#59](https://github.com/MyFajr/2esds/pull/59) — Draft  
**Current PR SHA:** `7ecfe9ce1c1c0d6be6f673e97dfe666577fe75a2`

## Objective

Strengthen automated verification of the Obsidian-facing workspace contract without claiming that a mocked test is a real Obsidian Desktop run. This is a bounded contract-testing block, not native-host certification.

## Changes

1. Added `tests/unit/lifecycle/plugin-host-contract.test.ts` with six focused cases:
   - Reuse an existing ESDS workspace leaf.
   - Choose the right leaf when no ESDS view exists.
   - Fall back to a newly-created leaf when no right leaf is available.
   - Convert a view activation failure into a user-facing Notice without an unhandled rejection.
   - Mark the library session unhealthy after an external plugin-data change and show the reload warning.
   - Avoid duplicate external-change handling when startup already marked the library unhealthy.
2. Updated `docs/testing/strategy.md` to distinguish Host API contract tests from Host integration and Device smoke. It explicitly states that mocked Obsidian API tests and Chromium E2E do not prove native host behavior.
3. Added the new test file to the existing Package workflow's explicit Prettier and staging lists so the workflow formats and commits it consistently with the other curated test files.

## Validation — exact PR SHA

**Final source SHA at this update:** `7ecfe9ce1c1c0d6be6f673e97dfe666577fe75a2`.

- CI quality gate [#1310](https://github.com/MyFajr/2esds/actions/runs/49606318160): **PASS** — TypeScript, ESLint, Prettier, 105/105 test files, 1177/1177 tests, production build and package validation.
- Package [#588](https://github.com/MyFajr/2esds/actions/runs/49606318269): **PASS** — exact source build, manifest/version, installable inventory, reproducibility, SHA-256 and ZIP structure checks.
- Chromium E2E first attempt in CI #1310 failed to start Chromium because the DevToolsActivePort endpoint file did not appear before timeout. This is an infrastructure startup failure, not a reported UI assertion failure.
- The failed Chromium E2E job was rerun without source changes. The retry was **IN PROGRESS at report update**. Overall CI is not yet green until this retry passes.

## Scope and evidence boundary

These tests use Vitest doubles and exercise the current source-level workspace API call sequence. They do not launch Obsidian, verify native modal/picker behavior, or test real keyboard/focus behavior. They do not certify Android.

The project handoff's execution constraints explicitly distinguish automated simulation from real-host evidence and record physical Obsidian runtime as owner-waived/non-blocking. This block does not change that scope or elevate real-host testing into a release gate.

No live vault, notes, frontmatter/Properties, Obsidian settings, installed plugin or real `data.json` was accessed.

## Disposition

**OPEN — CI quality gate and Package are PASS on the same SHA; only the Chromium E2E retry remains pending.** PR #59 remains Draft and must not be merged until the rerun completes successfully and final head is rechecked. Stage 1–7 certification status is unchanged.
