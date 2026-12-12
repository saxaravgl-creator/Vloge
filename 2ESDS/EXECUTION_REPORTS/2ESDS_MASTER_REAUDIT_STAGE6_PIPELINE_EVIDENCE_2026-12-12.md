# Stage 6 pipeline / package-E evidence snapshot
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## `tests/integration/stage6-pipeline.test.ts`

Host-independent integration:
- Navigate palette library, search, page; Background stays separate
- Select-all survives paging; invert requires complete scope
- Palette editor open, role validation, preview non-mutating on catalog
- Stage 7 actions hidden at stageCeiling 6
- Reject Background move for Palette selection
- Navigation listener unsubscribe (no orphan callbacks)
- Editor discard closes draft without persistence
- **Invariant:** 30 semantic IDs, **121 actions**, **13 feedback profiles**, G-07 completeness
- OperationReport for session bulk favorite
- Selection stale after query change

## `tests/unit/package-e-ui-reconciliation.test.ts`

- Hotkey config deferred → unavailable, not silent success
- Android compact sheet safe-area insets
- 48px minimum touch targets
- Category chips touch targets via tokens
- Preview example actions end-to-end through navigation state

## Status

| Item | Status |
|------|--------|
| 121 / 30 / 13 invariants asserted in integration | PASS (unit/integration) |
| Stage ceiling gating Stage 7 | PASS (integration) |
| Android touch/safe-area tokens | PASS (unit) |
| Full UI E2E browser | NOT VERIFIED |
| Owner device | OWNER-HOST-DEFERRED |
