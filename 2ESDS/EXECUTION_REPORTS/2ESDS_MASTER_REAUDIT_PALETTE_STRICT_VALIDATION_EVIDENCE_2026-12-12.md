# Palette strict validation (P0-C) unit evidence
**Baseline delivery:** `b9134b8f7cab`

`tests/unit/palette/palette-strict-validation.test.ts`:
- Schema version: reject unknown major; accept minor with warning; reject malformed
- Token resolver: chained refs, cycles, over-deep, unresolved
- Role colors via tokens end-to-end; reject non-color; CSS never emits raw `$token`
- Strict bag: drop unknown keys; reject OOR numbers; fontFamily plain names only; tokens inside bags
- Accessibility / paletteEffects disposition: thresholds validated or dropped with warning

Related: palette-corpus, contrast-pipeline, traceability-matrix, background-validate.

Status: strong unit surface for Stage 2/3 palette contracts on delivery.
