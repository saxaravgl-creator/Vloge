# STAGE 1–7 FINDINGS REGISTER — 2026-12-10

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M1 | P1 | `action.trash.delete-permanently` performed irreversible `permanentDelete` without a confirmation gate, contradicting the DESTRUCTIVE profile contract (`confirmation: "required"`) while sibling `action.trash.empty` is gated; metadata merely declared `confirm-title` (not proof per §8.4) | **CLOSED (FIXED)** | Handler gate + `HANDLER_CONFIRMATION_GATES` entry in commit `bac89bd` (branch `mistral/stage-1-7-completion`); regression tests: `tests/unit/actions/stage-1-7-confirmation-gates.test.ts` (unconfirmed → warning + record retained; confirmed → success), `albums-and-selection.test.ts` updated; all gates green (97 files / 1081 tests) |
| F-M2 | P1 | `action.object.version.restore` mutated without confirmation; RESTORE profile requires `confirmation: "required"`; versions overlay dispatched the action directly on click | **CLOSED (FIXED)** | Handler gate + policy entry + two-step confirmation panel in `renderVersionsOverlay` (Восстановить/Отмена) in `bac89bd`; UI-DOM coverage in new gates test and `aud006-open-actions-and-export.test.ts`; dispatcher coverage in `stage7-object-versions.test.ts` |
| F-M3 | P3 | `setWarning` deprecation warning at `src/platform/obsidian/persistence/package-file-io.ts:708` | **ACCEPTED** | Deliberate compatibility fallback for minAppVersion 1.5.0, guarded by `requireApiVersion("1.13.0")`; only lint warning (0 errors); decision D6 |
| F-M4 | Residual | Per-action retry semantics declared as `retry: "not-declared"`; real contracts live on the 13 feedback profiles | **OPEN (documented boundary)** | Task §8.4 forbids blanket retry promotion; recorded in decision log D7 and audit report §3 |
| F-M5 | Residual | Atomic matrix is requirement-set-based (execution task + master handoff + audit handoff), not a full row-per-paragraph expansion of all 236 archived documents | **OPEN (declared PARTIAL)** | Declared in traceability matrix header; no false completeness claim |
| F-M6 | Residual | Physical Android/Desktop Obsidian runtime QA | **NOT RUN (owner-waived, non-blocking)** | §16.15; no runtime claim made in any report |
| F-M7 | Process | CI run + installable artifact for the new exact SHA | **PENDING** | Local `check:full` + `validate` PASS at `bac89bd`; GitHub Actions run to be recorded after branch push |
| F-M8 | Info | Baseline F06 (schemas) and F07 (registry trace) residuals partially closed upstream | **VERIFIED** | `schemas/*.schema.json` + `schema-documents.test.ts`; `f07-registry-behavioral.test.ts` — all green at baseline |

No P0 findings. No open P1 findings. No fake-success path, dead control or misleading message remains in the
audited surface (the fix for F-M2 removed the one dispatch-without-confirmation dead-end).

## Amendment (2026-12-10, later same day)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M9 | Process | PR #28 (upstream MyFajr/2esds, author MyFajr) description update per §15.12 | **BLOCKED (permission)** | `UpdatePullRequest` denied for saxaravgl-creator; evidence recorded as a PR comment instead: [PR #28 comment](https://github.com/MyFajr/2esds/pull/28#issuecomment-7575030259) |
| F-M10 | Process | Live CI/Package on `bac89bd` | **BLOCKED (fork Actions)** | Fork `saxaravgl-creator/2esds` has Actions enabled but zero registered workflow runs; workflow_dispatch 404 (workflows not registered on the fork), synchronize push `1c3818b` did not register/run any workflow. Local `npm run check:full` + `validate` PASS at `bac89bd` remain the exact-SHA evidence; CI will be meaningful on the upstream repo where Actions is active |
| F-M11 | Info | Implementation PR published | **DONE** | [saxaravgl-creator/2esds#2](https://github.com/saxaravgl-creator/2esds/pull/2) — draft, base `delivery/android-installable`, head `mistral/stage-1-7-completion` (`bac89bd` + empty `1c3818b` re-trigger attempt); OPEN, not merged |
