# ADR Draft — Test Strategy for Stage 1–7 Re-Audit (Browser / Host boundary)
**Date:** 2026-12-12  
**Status:** PROPOSED (spike decision, not yet adopted as binding product ADR)  
**Context:** Master re-audit task requires evaluation of modern browser E2E after a small technical spike.

---

## Decision drivers

1. Current baseline: Vitest 5.1.2 + happy-dom only. Strong unit/integration surface already exists (zip, stage7 pipelines, action handlers, gallery unit tests).
2. Task explicitly forbids calling browser/DOM harness “real Obsidian Desktop E2E”.
3. OWNER-HOST-DEFERRED: personal device / real Obsidian install is out of scope for this task.
4. Need: higher confidence on click → modal → commit → visible feedback → durable read-back for critical actions, without flaking or inventing host behaviour.

## Options considered

| Option | Pros | Cons |
|--------|------|------|
| A. Stay on happy-dom only | Zero new infra cost; existing suite green | Cannot exercise real layout, focus, pointer, viewport, a11y tree |
| B. Vitest Browser Mode + Playwright provider | Official Vitest path; real Chromium; locators; traces; same runner | New dependency surface; CI time; must keep production bundle clean |
| C. Standalone Playwright test project | Mature, excellent traces/a11y | Second runner, more config drift |
| D. Obsidian Integration Testing / real host | Highest fidelity | Requires host; OWNER-HOST-DEFERRED; not for this task |

## Proposed decision (for this re-audit)

1. **Keep happy-dom + Vitest as the default fast gate** (already in `npm run check`).
2. **Add a thin Vitest Browser Mode (Playwright) lane** for a minimal critical set only:
   - Gallery layout toggle (grid/list) + density + reload of preference (once #38 lands)
   - Import inspect → choose entries → commit (scoped) + feedback
   - Backup create → restore inspect → commit (serialized)
3. **Do not** expand to full 121-action browser matrix in this task.
4. **Do not** claim real Obsidian API behaviour from browser tests.
5. Pin browser + Playwright versions; isolate fixtures; no `sleep`; use role/name locators; capture trace on failure.
6. Spike result to be recorded here; if cost/noise is high, fall back to A and mark browser scenarios NOT VERIFIED / BLOCKED with reason.

## Acceptance for the spike (done when)

- One Gallery + one Import + one Backup scenario run green under Chromium in CI or local.
- Time cost and flake rate documented.
- Explicit statement that these are browser-DOM proofs, not Obsidian host proofs.

## Out of scope

- Stage 8, production release, Community Plugins publish.
- Personal vault / owner device testing.

## Relation to existing evidence

ZIP size and scoped-replace are already proven at unit/integration level (Quality gate green on ZIP fix branch; PR #39 has extensive integration tests). Browser lane is additive confidence for UI wiring only.
