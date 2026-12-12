# Stage 3 Effects — Fork work not yet in upstream delivery
**Date:** 2026-12-12

## Branch

`delivery/w1-stage3-budget-base-2026-12-12` @ fork  
**vs upstream** `11b0c3b683ba`: ahead 3, behind 0

## Commits (already merged into that base via fork PRs #5–#7)

1. `fix(effects): drop over-budget final layer`
2. `fix(effects): isolate provider validation failures`
3. `feat(effects): enforce versioned provider render contracts`

## Files

- `src/core/effects/registry.ts` (+348/−44) — main surface
- `src/core/effects/runtime.ts`, `index.ts`
- `src/core/background/validate.ts` / `types.ts`
- `src/core/visualization/build-render-plan.ts`
- Tests: `tests/render-plan.test.ts`, `tests/unit/effects/budget-adr009.test.ts`, new `registry-provider-failure.test.ts`
- Fixture: `valid-third-party-provider-mesh.json`

## Relevance to master re-audit

Stage 3 atomic matrix and ADR-009 budget rules need this work linked as implementation evidence. It is **not** on upstream `delivery/android-installable` yet.

## Recommended action

1. Open or refresh an upstream PR from this 3-commit stack (or cherry-pick onto current delivery after ZIP/#39).
2. Ensure CI green on upstream base.
3. Append evidence to existing Stage 3 W1-B shards (budget, provider isolation, versioned contracts) — do not create a parallel matrix.
4. Sequence: after critical Stage 7 data PRs, or in parallel if no file conflicts with zip/import paths (effects vs persistence are largely separate).

## Status

ACTIVE / NEEDS-UPSTREAM-PR. High value for Stage 3 PASS evidence once integrated.
