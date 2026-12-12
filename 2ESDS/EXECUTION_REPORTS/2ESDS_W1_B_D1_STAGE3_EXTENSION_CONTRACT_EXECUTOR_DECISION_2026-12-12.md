# W1-B — D1 executor decision: pin Stage 3 Extension as the working contract

**Date:** 2026-12-12  
**Decision:** **D1 = A — use the Stage 3 Extension contract as-is**  
**Decision authority:** Executor selection under the owner's previously delegated engineering discretion. This is not represented as a separate new owner sign-off.

## 1. Selected source baseline

Use the full Stage 3 Extension package from:

- Repository: `MyFajr/TZ`
- Branch: `docs/phase-3-effects-builder-spec`
- Pinned commit: `3f26ecb5358dcda1c16b8386def90830ef7dd0a4`
- Root tree: `56f57e2e1800a3dfe8f75af399e865fcba85a279`
- Recursive tree: 66 entries, `truncated=false`
- Source comparison to `main@b010edfcd117493e09badc695345295bafbff60e`: 15 ahead / 631 behind, merge base `60c47ae3fa90854995b0a16458a8b13bd99a35ef`.

The exact pinned package includes:
- Stage 3 primary architecture / visual model specification;
- Stage 3 Extension — independent Palette / Background systems and extensible Effect Registry;
- Palette Schema v2.0 and Background Schema v1.0;
- Effect Registry Contract;
- ADR-007, ADR-008 and ADR-009;
- Stage 3 extension acceptance checklist PBE-01…PBE-25;
- associated visual, security, migration and adapter contracts.

## 2. Why option A

1. The source branch explicitly marks ADR-007/008/009 and the v2/v1 schemas as Accepted for Stage 3 Extension. The README says extension sub-stages are integrated and the remaining gate is review/acceptance.
2. Current product ADR-017 (accepted 2026-12-08) already aligns runtime budget units, device-class defaults, deterministic progressive simplification and solid fallback with ADR-009.
3. The implementation is already structurally built around Palette/Background separation, a provider registry, immutable RenderPlan and a safe CSS emitter. Using the pinned extension contracts completes the model instead of introducing a competing schema.
4. Pinning the exact commit avoids silently following future branch movement and avoids merging an old documentation branch into current `main`.
5. Provider contributions are structured render-plan nodes, not raw CSS or executable modules. That keeps the extension point narrow and safe, and the serializer remains the only CSS emitter.

## 3. Boundaries and risk controls

- Do not merge or rebase the historical TZ branch into `main`; treat its exact commit as an immutable requirements baseline.
- Do not treat this executor selection as retroactive owner acceptance of unrelated implementation, visual QA, accessibility, performance or Android/Desktop runtime.
- Keep the Stage 3 candidate atom shards separate from the existing 6,410 row total until duplicate/overlap reconciliation is complete. D1 authority is selected; row accounting still needs controlled deduplication and exact cross-links.
- Keep product implementation on focused branches / PRs in the writable fork. No direct writes to the official `MyFajr/2esds` repository; this connector is read-only there.
- Continue to prohibit imported code, network loading, scripts, `eval`, raw CSS, arbitrary selectors and dynamic imports from effect JSON.
- Require every provider to validate parameters, declare compatible API version and supported effects/capabilities, provide deterministic safe render-plan contributions, and expose an explicit safe fallback or unsupported diagnostic.
- Add contract, positive/negative fixture, end-to-end RenderPlan-to-CSS and fault-isolation regression evidence before reporting completion.

## 4. Immediate implementation consequences

The next focused work is to close:
- **W1B-FIND-010:** enforce provider API-major compatibility and effect/capability membership, with fallback/diagnostic semantics.
- **W1B-FIND-011:** ensure every layer marked applied contributes a CSS-safe fragment; otherwise it must be degraded/skipped with a diagnostic and validated layer fallback.
- Extend the existing provider interface with a structured render-plan contribution contract; do not allow providers to return raw CSS.
- Use the existing Stage 4 CSS emitter as the final allow-listed serializer; provider outputs must be structured primitives only.

## 5. Status

D1 is **resolved for execution by the selected pinned contract**. No branch merge or owner approval claim is made. W1-B remains IN PROGRESS; implementation conformance and Stage 1–7 certification remain open.


## 6. Implementation outcome for the pinned D1 contract

The selected pinned contract has now been implemented on the isolated writable-fork delivery candidate and integrated after exact-SHA checks:
- PR #7 merged as `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9`.
- CI [48935252047](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252047): SUCCESS, 99 files / 1,109 tests.
- Package [48935252037](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037): SUCCESS; package 0.1.3, inventory, reproducibility, five SHA-256 checks, six ZIP entries/integrity.
- Structured render-plan provider API enforces API major, effect/capability membership, adapter allow-list, safe core primitive conversion, validation by the canonical CSS serializer and explicit fallback diagnostics.
- Findings W1B-FIND-010 and W1B-FIND-011 are closed on the fork candidate. No merge of the historical TZ source branch into TZ main occurred; the original source SHA remains pinned.

This confirms the executor's selected working contract and implementation. It does not constitute a new explicit owner sign-off, full performance benchmark, real host/device acceptance or Stage 1–7 certification. Official upstream remains unchanged.
