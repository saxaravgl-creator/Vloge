# Stage 4 Rendering — unit evidence snapshot
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Key tests

### `tests/render-plan.test.ts` — buildRenderPlan
- Deterministic plan for same inputs
- Semantic styles for all Stage-2 IDs present in palette
- Palette and Background resolved independently
- Palette-only / Background-only plans without placeholder branches
- Unknown semantic IDs skipped without dropping valid ones
- Mesh provider skipped when only esds.core registered
- maxBackgroundLayers budget
- Priority floor in runtime policy
- No HTML/JS embedded in plan
- esds.mesh registry accepted
- isCombinationAutoStyleAllowed: UNDECIDED never allowed; contextual not auto without condition

### `tests/unit/stage4-adapter-surface.test.ts`
- Live Preview extension factory export
- Reading View style root resolver
- clearAllEsdsRoots idempotent

### Related (effects — fork stack)
- `tests/unit/effects/budget-adr009.test.ts`
- `tests/unit/effects/registry-provider-failure.test.ts` (on budget-base branch)
- Expanded render-plan tests on Stage 3 effects fork commits

## Status

| Concern | Status |
|---------|--------|
| Deterministic RenderPlan unit tests | PASS (surface) |
| Palette/Background separation in plan | PASS (unit) |
| UNDECIDED not auto-styled | PASS (unit) |
| CSS emission security / leak tests | Present under visualization/* unit tests (separate files) |
| Real theme/DOM multi-state | NOT VERIFIED / host deferred |
| Effect budget on upstream delivery | PARTIAL — 3 commits only on fork budget-base |

Append pointers to W1-B Stage 4 shard; do not duplicate atoms.
