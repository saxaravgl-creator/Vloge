# W1-B — Stage 3 accepted-baseline implementation-to-test trace

**Date:** 2026-12-12  
**Canonical product baseline:** `MyFajr/2esds:delivery/android-installable@11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Fork delivery candidate after budget fix:** `saxaravgl-creator/2esds:delivery/w1-stage3-budget-base-2026-12-12@08e01f61c7b3fcdcc41d6470f270d178ff0824bb`  
**Active checklist source:** `MyFajr/TZ/2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_FULL_UI_INTERACTION_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-10.md#L270-L290`

This trace uses the active Stage 3 checklist and accepted product ADR-017 as the authority for the already-adopted budget slice. Candidate Stage 3 branch documents remain a separate source layer pending D1; they are used only to describe potential extension conformance gaps and do not silently become owner-approved product contracts.

## 1. Stage 3 checklist trace

| Check | Current code path | Test/evidence | Verdict |
|---|---|---|---|
| 1. Known/unknown provider, fallback and safe degradation | `src/core/effects/registry.ts`; `src/core/visualization/build-render-plan.ts` | `tests/background-validate.test.ts#L43-L65`; `tests/render-plan.test.ts#L120-L125` | **PARTIAL** — unknown providers are skipped/reported; custom provider runtime contract and fallback output remain incomplete (FIND-010/011). |
| 2. Layer ordering, max budget, over-budget and determinism | `src/core/effects/runtime.ts`; planner budget path | `tests/unit/effects/budget-adr009.test.ts`; `tests/unit/effects/budget-cost.test.ts`; exact post-merge CI/Package on fork commit `08e01f6` | **PASS ON FORK CANDIDATE** — one-layer-over-budget defect fixed; deterministic priority/order, cost units, device-class budgets and fallback collapse are tested. Canonical upstream is unchanged. |
| 3. Prevent raw CSS, script, javascript URL and unsupported descriptor injection | `src/core/background/validate.ts` | `tests/background-validate.test.ts#L19-L22,L43-L56`; `tests/engines-and-session.test.ts#L136-L150` | **PARTIAL** — recursive forbidden payload detection and CSS emission allow-list are present; complete adversarial/negative corpus is not established by these few cases. |
| 4. Validation and normalization before execution | `src/core/background/validate.ts`; `src/core/effects/registry.ts`; `src/core/visualization/build-render-plan.ts`; `src/core/background/engine.ts` | `tests/background-validate.test.ts`; `tests/render-plan.test.ts`; `tests/engines-and-session.test.ts` | **PARTIAL** — structural validation precedes planning; built-in renderer validates consumed values. Provider-specific parameter schemas/normalization and provider API compatibility are not fully demonstrated. |
| 5. Idempotency, cleanup/dispose and no residual layers | Pure registry, budget, RenderPlan and CSS builder functions | `tests/render-plan.test.ts#L51-L60`; `tests/unit/teardown-idempotency.test.ts` is cross-cutting plugin lifecycle evidence, not provider-specific runtime proof | **PARTIAL** — core computation is pure and deterministic; no external provider resource lifecycle API is currently present, so provider-specific dispose semantics are not implemented/proven. |
| 6. Failure of one provider must not break independent providers | `EffectRegistry.validateLayers` | Existing baseline had no try/catch around `provider.validate`; regression is added in PR [#6](https://github.com/saxaravgl-creator/2esds/pull/6) | **OPEN / FIX IN PR #6** — exception previously escaped the validation loop and aborted later layers. Exact-head CI/Package pending. |
| 7. Stage 3 → Stage 4 integration: effect reflected in render plan only by contract | `registry.ts` → `build-render-plan.ts` → `background/engine.ts` | `tests/render-plan.test.ts#L164-L182` checks only plan inclusion for `esds.mesh`, not final CSS emission | **OPEN / W1B-FIND-011** — custom provider can be marked applied and later be silently omitted by the CSS serializer; layer fallback is not consumed and no diagnostic is appended. |
| 8. ADR-002 status | Current accepted ADR-002/004 and semantic tests | Current product docs record ADR-002 accepted (2026-12-06) and ADR-004 accepted (2026-12-07); stale proposal statements in historical documents are superseded | **SOURCE STATUS RECONCILED** — no new markup grammar change made by this Stage 3 work. |

## 2. Exact code and test anchors

### Validation and security

- `src/core/background/validate.ts`, blob `123a2e6dc06246a7ccadf5ad8689153b2ad9b1f8`: recursive forbidden payload check catches `url(`, `var(--`, `expression(`, `<script`, `javascript:`, and keys `rawCss`, `script`, `css`; validates layer ID/provider/effect type/params object/opacity/order/priority and mandatory top-level solid fallback.
- `tests/background-validate.test.ts`, blob `5692f469e2ab6752264115f0d21f9d49a8acfb02`: valid multi-layer fixture, raw CSS rejection, required fallback, unknown provider/forbidden payload, and unsupported mesh skip.
- `src/core/background/engine.ts`, blob `7da5905b69bfe855c1dd13ea2390198e82c555b1`: hard-coded safe CSS primitives, strict stop/color/position/angle emission; unsupported effect type returns `null`.
- `tests/engines-and-session.test.ts`, blob `b05e6b5d3f8475f6775350845887e36a920c9eb0`: CSS fragment emission and malformed URL-like color rejection.

### Registry and planner

- `src/core/effects/registry.ts`, blob `73f66ddd402417ef28827a85bf433ec15023fbbc`: registered provider looked up and `provider.validate(params)` invoked directly; baseline has no exception boundary, API-major compatibility check or explicit supported-effect membership check.
- `src/core/visualization/build-render-plan.ts`, blob `748789a03a85dc61dd5c3080aed35c1b7b6a60f3`: validates layers, checks adapter provider IDs, applies budget and marks surviving descriptors as `status: "applied"`.
- `tests/render-plan.test.ts`, blob `9ca393d236b159cfe2ac56346586cf72cbd57331`: mesh test asserts registry-added mesh descriptor appears in RenderPlan, but does not carry it through CSS emission.

### Budget fix evidence

- Fork PR [#5](https://github.com/saxaravgl-creator/2esds/pull/5) merged by squash into the isolated fork delivery branch at `08e01f61c7b3fcdcc41d6470f270d178ff0824bb`.
- Post-merge CI [48932692294](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692294): **SUCCESS**, 98/98 files and 1,104/1,104 tests.
- Post-merge Package [48932692291](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692291): **SUCCESS**, version 0.1.3, source reproducibility, checksums and six-entry ZIP integrity verified.
- These results apply to the fork candidate commit only; official upstream remains at baseline.

## 3. Open findings and active remediation

- **W1B-FIND-010 (P2 OPEN):** provider API-version/capability enforcement is missing or not proven; exact normative extension source remains D1-gated.
- **W1B-FIND-011 (P2 OPEN):** RenderPlan can mark a custom effect applied but the CSS emitter silently discards unknown effect types; full final-output integration test and truthful status/fallback are missing.
- **W1B-FIND-012 (P2 OPEN / fix in PR #6):** an exception thrown by one provider's `validate` function previously escaped the registry loop and aborted validation of independent layers. PR #6 catches the exception, emits a layer-local error diagnostic and continues with subsequent providers. Exact-head CI/Package pending.

No Stage 3 extension owner acceptance is inferred from this trace. Performance remains NOT MEASURED; physical host/device QA remains NOT VERIFIED; Stage 1–7 certification is not claimed.


## 4. Post-merge update — checklist item 6 closed on fork candidate

The provider fault-isolation fix is now merged and post-merge green:
- PR [#6](https://github.com/saxaravgl-creator/2esds/pull/6), squash commit `6ba0df66ef4193845039bb16a127be49e0082f85`.
- Pre-merge CI [48933174863](https://github.com/saxaravgl-creator/2esds/actions/runs/48933174863) and Package [48933174834](https://github.com/saxaravgl-creator/2esds/actions/runs/48933174834): SUCCESS on exact PR HEAD `d32f8aef...`, 99 files / 1,105 tests.
- Post-merge CI [48933375714](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375714) and Package [48933375748](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375748): SUCCESS on merge SHA `6ba0df...`, 99 files / 1,105 tests; package 0.1.3 and all checksum/ZIP checks passed.

**Checklist item 6: PASS ON ISOLATED FORK CANDIDATE. W1B-FIND-012 CLOSED for this candidate.** A thrown provider validator now generates a layer-scoped diagnostic and skip action, while validation proceeds to the healthy core provider. This is not an upstream merge or Stage 1–7 certification.

Updated item verdicts: 2 PASS on fork candidate; 6 PASS on fork candidate; 1, 3, 4, 5 PARTIAL; 7 OPEN (FIND-011); 8 owner ADR-002 status reconciled. FIND-010 remains OPEN pending API compatibility decision.


## 5. Post-merge update — provider API and custom rendering contract closed on fork candidate

PR [#7](https://github.com/saxaravgl-creator/2esds/pull/7) was squash-merged at `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9` into the isolated writable-fork delivery branch. It closes the two remaining Stage 3 provider findings on this candidate.

- PR-head CI [48935015369](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015369) and Package [48935015377](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015377): SUCCESS, 99 files / 1,109 tests.
- Post-merge CI [48935252047](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252047) and Package [48935252037](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037): SUCCESS on merge SHA `017b9a3`, 99 files / 1,109 tests; package 0.1.3, five SHA-256 checks and six-entry ZIP integrity verified.
- Artifact [16599967178](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037/artifacts/16599967178), digest `sha256:45f13534760b4e04470acf640c201d5b5bf3bf20c8075b17e534547d7111fcd9`.

Updated checklist verdicts on the isolated fork candidate:
- **1 PASS:** known/unknown providers, safe fallback and diagnostic degradation are traced through final CSS.
- **2 PASS:** deterministic budget and final-layer over-budget correction (PR #5).
- **3 PARTIAL:** safe serializer, unsafe-output rejection and URL-like payload regression exist; exhaustive adversarial corpus still required.
- **4 PARTIAL:** API version/capabilities and structured parameters are enforced; exhaustive schema-boundary and normalization corpus still open.
- **5 PARTIAL:** pure deterministic computation; explicit provider resource/dispose lifecycle contract remains unimplemented/unverified.
- **6 PASS:** provider validator exceptions are isolated; layer-local diagnostic and independent-provider continuation (PR #6).
- **7 PASS:** custom provider contributes structured primitives that the final CSS serializer emits; unsupported/unsafe output uses validated fallback and diagnostics (PR #7).
- **8 SOURCE RECONCILED:** ADR-002 and ADR-004 accepted; no markup grammar change.

**Finding status:** W1B-FIND-010 CLOSED on fork candidate; W1B-FIND-011 CLOSED on fork candidate; W1B-FIND-012 CLOSED on fork candidate. Official upstream remains unchanged. Performance stays NOT MEASURED; physical host/device QA stays NOT VERIFIED. This is not Stage 1–7 certification.
