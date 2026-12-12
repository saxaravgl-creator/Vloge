# Cross-cutting unit surfaces (beyond Stage 7 ZIP/import)
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Note assignments persistence
`tests/unit/styling/note-assignments-persistence.test.ts`
- Round-trip through plugin data
- Save library after assignments without generation conflicts
- Assignments kept when library envelope saved
- Reject save on invalid generation
- Preserve unrelated plugin data fields
- Keep assignments across backup restore
- **Do not** embed assignments into portable library packages

→ Supports Stage 6/7 styling + package boundary atoms. Strengthened further by PR #43 adapter routing.

## Teardown idempotency
`tests/unit/teardown-idempotency.test.ts`
- clearScopedStyles double-safe
- apply/clear cycles
- clearReadingViewSession repeated
- clearAllEsdsRoots double pass
- plugin-style full unload second pass

→ Supports Stage 4 cleanup / no CSS leakage atoms + PR #44 unload work.

## Search debounce
`tests/unit/search-debounce.test.ts`
- Burst → single final application
- Clear applies immediately
- Latest timer wins; cancel drops pending
- Production render path: one committed query per burst
- Category change cancels pending; dispose clears timers

→ Supports Stage 6 search UX atoms at unit/integration-of-render-path level.

## Status

These suites are **present and non-trivial** on the baseline SHA. They do not by themselves close every related W1-B atom (still need row-level linkage and host proof where required), but they are strong append candidates for Stage 4/6 shards.

## Recommended append targets
- Stage 4: teardown + CSS cleanup rows → teardown-idempotency + css-emit-security
- Stage 6: search debounce, note assignment persistence, confirmation gates
- Stage 7: note assignments not in portable packages; generation conflict handling
