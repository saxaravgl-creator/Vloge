# Callout v1.2 + runtime import graph — now on delivery
**SHA:** `66f049bdf4ca` (post-#47)

## Runtime import graph (from #47)
`tests/unit/architecture/runtime-import-graph.test.ts`
- AST walk of `src/**`
- Asserts **no runtime import cycles**
- Supports leaf `callout-families.ts` extraction

## Callout v1.2 contract tests (baseline, still present)
`tests/unit/visualization/callout-v12-contract.test.ts` P0-A:
- Case-insensitive alias matching + CSS Selectors L4 flags
- Unknown custom callouts never restyled
- Defaults + per-family overrides; legacy flat form
- Independent roles (accent, title, body, icon, border, link)
- Border modes none/all/logical (RTL-safe)
- Radius corners; surfaces transparent/solid/alpha/gradient+fallback

## Status
Architecture cycle fix **merged**. Callout visual contract unit surface **PASS** on delivery.
