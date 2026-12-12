# CSS / injection security evidence (Stage 2–4 cross-cutting)
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Primary suite: `tests/unit/visualization/css-emit-security.test.ts`

Labeled P0-D in tests:
- Palette colors only; rejects injection vectors and non-color forms
- Numeric grammars reject NaN/Infinity/out-of-range
- fontFamily rejects CSS fragments; identifiers closed; blend mode enum
- Shadow/gradient only structured objects
- Scope selector sanitization; variable names must be `--esds-*`
- End-to-end session matrix: bag fields drop injection, clean CSS emitted
- Role fields never emitted raw when hostile
- Prototype-polluting keys ignored
- Hostile scope/palette id cannot alter emitted structure

## Owned variables leak: `owned-variables-leak.test.ts` (P1-H)
- Emitted :root variables ⊆ listOwnedCssVariableNames
- Structural/code/mermaid tokens reach session stylesheet
- Builder path consistent between emitter and owned list

## Status

| Concern | Status |
|---------|--------|
| CSS injection adversarial unit suite | PASS (surface + explicit P0-D cases) |
| Variable ownership / cleanup | PASS (unit) |
| Real multi-theme Obsidian DOM | OWNER-HOST-DEFERRED |

Supports Stage 4 “no unsafe CSS/HTML/JS injection” atoms at unit level.
