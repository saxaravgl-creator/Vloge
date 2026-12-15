# Block 11 — Obsidian host API contract coverage

**Date:** 2026-12-15  
**Product base:** `MyFajr/2esds:delivery/android-installable`  
**Base SHA:** `c08e30b12d86815735d9e4cebfc96546dda42d22`  
**Work branch:** `work/stage1-7-block11-host-contract-tests-2026-12-15`  
**PR:** [#59](https://github.com/MyFajr/2esds/pull/59) — Draft  
**Current PR SHA:** `f026cd2be58012ec719e196a4a82d5bad7052830`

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

## Validation

- New test file, testing strategy and Package workflow were fetched back from GitHub and inspected.
- Initial CI on `bb05db17d3cc44fcd8c3bca28514e0861269938c` caught a test-harness defect: the private activation method was invoked unbound, so its `this` context was missing. The first test run had 1173 PASS / 4 FAIL; the four failures were all caused by this helper.
- The helper was corrected to bind `activateMainView` to the plugin instance. Corrected PR head: `f026cd2be58012ec719e196a4a82d5bad7052830`.
- Corrected exact-SHA CI run: [49606123316](https://github.com/MyFajr/2esds/actions/runs/49606123316) — **IN PROGRESS at report update**.
- Corrected exact-SHA Package run: [49606123544](https://github.com/MyFajr/2esds/actions/runs/49606123544) — **IN PROGRESS at report update**.
- Earlier corrected-format CI run on `51be8ba65e6c316fb9435499bbe4e41a77a9ddb0` confirmed TypeScript, ESLint and Prettier PASS and Chromium browser E2E PASS, but Unit failed on the unbound helper. Do not treat it as final validation.
- No local execution is claimed. Final PASS/FAIL must be read from the exact final PR SHA and its real workflow runs.

## Scope and evidence boundary

These tests use Vitest doubles and exercise the current source-level workspace API call sequence. They do not launch Obsidian, verify native modal/picker behavior, or test real keyboard/focus behavior. They do not certify Android.

The project handoff's execution constraints explicitly distinguish automated simulation from real-host evidence and record physical Obsidian runtime as owner-waived/non-blocking. This block does not change that scope or elevate real-host testing into a release gate.

No live vault, notes, frontmatter/Properties, Obsidian settings, installed plugin or real `data.json` was accessed.

## Disposition

**OPEN — corrected exact-SHA CI and Package runs are in progress.** Do not merge while either required gate is running or failing. Stage 1–7 certification status is unchanged.
