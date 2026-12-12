# Full test file inventory — baseline `11b0c3b683ba`
**Date:** 2026-12-12

Approximately **100 `*.test.ts` files** on the product baseline (plus fixtures/helpers).

## By area

### Stage 2 — Semantic
- semantic-classes: catalog, validation, api, combination-rules, all-ids-visual-contract
- semantic-markup: parser, parser-scope
- reading-view/semantic-dom, live-preview/semantic-decoration

### Stage 3 — Effects / contrast / engines
- effects/budget-adr009, budget-cost
- contrast-structural, engines-and-session
- palette/* (corpus, strict validation, contrast-pipeline, traceability)
- background-validate, palette-validate

### Stage 4 — Rendering / visualization
- render-plan
- stage4-adapter-surface, stage4-source-hygiene
- visualization: callout-*, css-emit-security, owned-variables-leak, schema-to-css-trace
- teardown-idempotency

### Stage 5/6 — Actions / UI / Gallery
- action-registry, action-dispatcher, action-visual-metadata
- actions/f07-registry-behavioral, stage-1-7-confirmation-gates
- stage6-handler-coverage, stage6-catalog-dom-bound, stage6-pipeline (integration)
- gallery: albums-and-selection, bottom-nav-and-i18n, chip-scroll-and-empty-state, design-system-preview
- aud006–aud009 suites, catalog-*, navigation-*, selection-model, search-debounce
- editor-session, shared-ui-*
- package-d/e/f wiring and reconciliation

### Stage 7 — Persistence / import / backup
- All tests/unit/persistence/*
- tests/integration/stage7-*
- stage7-handler-wiring, activity-history, object-versions, undo-redo
- note-assignment-session (integration)

## Implication for the re-audit

The project is **not under-tested at unit/integration level**. The gap is:
1. Landing open defect fixes (#45, #39, #41, #42–44, #38)
2. Honest atom→test linkage in W1-B matrices
3. Browser-level UI E2E (still missing)
4. OWNER-HOST-DEFERRED real Obsidian

Do not restart test infrastructure from scratch; extend what exists.
