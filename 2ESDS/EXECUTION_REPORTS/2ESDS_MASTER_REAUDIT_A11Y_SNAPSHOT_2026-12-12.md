# Accessibility snapshot
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Present evidence

### `createButton` / `createIconButton` (`tests/unit/shared-ui/button-icon.test.ts`)
- `accessibleName` → `aria-label`
- Icon marked `aria-hidden="true"` when separate label exists
- Icon-only button **requires** accessible name
- 48px target class for icon buttons (touch target)

### UI harness usage
Confirmation-gate and gallery tests use role/label-oriented helpers in places (`buttonByLabel`, `findByAttr`).

## Gaps
- No dedicated axe/Playwright accessibility suite on baseline
- Full keyboard traversal / focus trap in modals: NOT VERIFIED at browser level
- Screen-reader announcement of feedback coalescer: NOT VERIFIED
- ADR/test-strategy draft proposes Playwright a11y only as optional spike

## Status
| Item | Status |
|------|--------|
| Accessible name on icon buttons | PASS (unit) |
| aria-hidden on decorative icons | PASS (unit) |
| Touch target class 48px | PASS (unit surface) |
| Full a11y audit | NOT VERIFIED |
| Real device a11y | OWNER-HOST-DEFERRED |
