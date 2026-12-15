# Block 11 — Obsidian host API contract coverage

**Date:** 2026-12-15  
**Product base:** `MyFajr/2esds:delivery/android-installable`  
**Base SHA:** `c08e30b12d86815735d9e4cebfc96546dda42d22`  
**Work branch:** `work/stage1-7-block11-host-contract-tests-2026-12-15`  
**PR:** [#59](https://github.com/MyFajr/2esds/pull/59) — **MERGED (Squash)**  
**PR head SHA:** `7ecfe9ce1c1c0d6be6f673e97dfe666577fe75a2`  
**Canonical merge SHA:** `e4a5cb95cbefb402783a854368962de0bb6a39bd`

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

On PR SHA `7ecfe9ce1c1c0d6be6f673e97dfe666577fe75a2`:
- CI quality gate [#1310](https://github.com/MyFajr/2esds/actions/runs/49606318160): **PASS** — TypeScript, ESLint, Prettier, 105/105 test files, 1177/1177 tests, production build and package validation.
- Package [#588](https://github.com/MyFajr/2esds/actions/runs/49606318269): **PASS** — exact source build, manifest/version, installable inventory, reproducibility, SHA-256 and ZIP structure checks.
- Chromium E2E first attempt hit a Chromium DevToolsActivePort startup timeout; the failed job was rerun without source changes and the retry **PASSED**.

## Post-merge validation — canonical SHA

On merge SHA `e4a5cb95cbefb402783a854368962de0bb6a39bd`:
- Post-merge CI [#1311](https://github.com/MyFajr/2esds/actions/runs/49606814528): **PASS** — Quality gate and Chromium browser UI E2E both passed.
- Post-merge Package [#589](https://github.com/MyFajr/2esds/actions/runs/49606816023): **PASS** — build, quality gate, manifest/version, exact four-file inventory, reproducibility, SHA-256 and ZIP structure/integrity all passed.
- PR #59 is merged by Squash Merge. Canonical branch changes are limited to the three reviewed test/documentation/workflow files; product runtime behavior and plugin version remain unchanged.

## Scope and evidence boundary

These tests use Vitest doubles and exercise the current source-level workspace API call sequence. They do not launch Obsidian, verify native modal/picker behavior, or test real keyboard/focus behavior. They do not certify Android.

The project handoff's execution constraints explicitly distinguish automated simulation from real-host evidence and record physical Obsidian runtime as owner-waived/non-blocking. This block does not change that scope or elevate real-host testing into a release gate.

No live vault, notes, frontmatter/Properties, Obsidian settings, installed plugin or real `data.json` was accessed.

## Disposition

**CLOSED — PR merged and both exact-SHA PR-head and post-merge CI/Package gates passed.** Stage 1–7 certification status is unchanged; native Obsidian runtime and physical Android evidence remain separate, owner-waived/non-blocking checks and must not be inferred from these results.
