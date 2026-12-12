# Schema documents + action registry unit evidence
**Delivery tip at write:** `66f049bdf4ca`

## `tests/unit/schema-documents.test.ts`
- Draft 2020-12 dialect and stable IDs
- Palette v2 exact 30 semantic IDs + runtime field names
- Background v1 composition.layers + mandatory fallback
- Callout v1.2 geometry + family definitions
- Local schema references resolvable
- Meta-schema validation for every canonical schema
- Palette/Background/Callout schema↔runtime fixture alignment
- Package manifest + library preferences schemas (F06)

## `tests/unit/action-registry.test.ts`
- Exactly **121** unique stable IDs
- Feedback profiles aligned with Stage 5 contract
- Complete interaction contract for all 121
- Exactly **13** feedback profiles
- G-09 trash alias → action.trash.open
- Stage ceiling 6 hides Stage 7
- Durable-write disabled without persistence host
- Durable storage required for every ZIP import scope
- Hide commands without schema/history
- Deprecated aliases hidden; canonical retained
- Cancel gated to active operations
- Explicit per-action confirmation/undo/retry/cancel/message-key policy
- Dispatcher rejects unknown IDs and duplicate registration

## Status
Strong baseline unit proof for registry completeness and schema conformance — already on delivery.
