# W1-B — Stage 3 source recovery, authority reconciliation and exact-SHA implementation findings

**Date:** 2026-12-12  
**Canonical product:** `MyFajr/2esds:delivery/android-installable`  
**Canonical product baseline:** `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Evidence repository:** `saxaravgl-creator/Vloge`

## 1. Executive result

The earlier W1-B source-completeness statement that the Stage 3 specification and ADR-007/008/009 were not found “in TZ/main or the product tree” was too broad. A complete branch search of `MyFajr/TZ` found the documents on the historical branch `docs/phase-3-effects-builder-spec`.

This recovers the source artifacts, but **does not silently approve that branch as the current normative owner baseline**:
- The branch is `3f26ecb5358dcda1c16b8386def90830ef7dd0a4`, tree `56f57e2e1800a3dfe8f75af399e865fcba85a279`.
- Recursive tree search returned `truncated=false` and 66 entries.
- Compared with current TZ `main` at `b010edfcd117493e09badc695345295bafbff60e`, it is **15 commits ahead / 631 behind**, with merge base `60c47ae3fa90854995b0a16458a8b13bd99a35ef`.
- The branch has no pull request in the live query.
- Its own `docs/phase-3/README.md` says the next gate is owner review and explicit acceptance, and Stage 4 must not start before acceptance.
- Product `docs/phase-4/owner-decisions.md` D1 asks whether this exact branch is the normative Stage 3 extension contract; the checked-in decision file does not record an answer.

Therefore W1B-FIND-005 is reclassified from “source files missing” to **“candidate sources recovered; normative authority/owner D1 remains unresolved.”** The recovered documents are atomized in separate candidate-source shards and are not added to the existing normative total of 6,410 rows until their authority is reconciled.

## 2. Exhaustive branch/tree search

The live TZ branch listing returned 19 branches. Each commit tree was fetched recursively; all 19 results reported `truncated=false`. Tree SHA values are recorded below.

| Branch | HEAD | Root tree SHA | Recursive entries |
|---|---|---|---:|
| `audit/grok-stage-5-architecture` | `b9abdd93b4e48976634e6ca3569bbb044929d6dc` | `5d9524aaf295ec721de15c576908d40f20936b17` | complete |
| `audit/grok-stage-5-deep-verification` | `8e1ef1a553c0c481fdde6dff67ef51e804d0c4fd` | `9bb50ae80f157139ed4bf185a951907845bcdd3c` | complete |
| `backup/pr-3-head-f52b349` | `f52b34949a53e900f4b09f5565770c0fe841cc26` | `8e09044375ca1c6f48a0f7fdfb55ba794e2d3e54` | complete |
| `ci/docs-validation` | `ad3c14136b79b47410f2695791a9a610fd6eb378` | `fd80d3d3abf06179fee077d1293ef321af2a1b24` | complete |
| `ci/docs-validation-main` | `354e1a71f91af429c95e5e3b7723df367d565954` | `6ec4f2eda1a7a459b1c5032e7c4b5e663f583ae1` | complete |
| `docs/code-visual-contract-1.1` | `9bbaef26b236f77d603faf5a65fe3a383f194aed` | `ca2ad90a647670c38cf922a2dfd977f3eab88902` | complete |
| `docs/phase-3-callout-contract` | `515425c2e6287bcb1afa8bfc6c3b6244261534ad` | `4d1d9dcbd25047869217395113664c30fdb98cca` | complete |
| `docs/phase-3-effects-builder-spec` | `3f26ecb5358dcda1c16b8386def90830ef7dd0a4` | `56f57e2e1800a3dfe8f75af399e865fcba85a279` | complete; 66 entries |
| `docs/phase-3-visual-system-spec` | `df11a83bec582b147341e4a9777f7a9f6163d6a8` | `365adb591f040f54b41e7027391fb651aca201e5` | complete |
| `docs/phase-4-rendering-engine-spec` | `82bbcabf346ff3cea1bfabaaaf64a82c6892c4fe` | `e098efa82b9fe5417b99d155ff032e06c757682e` | complete |
| `docs/stage-5-owner-decisions-2026-12-03` | `6124aff5dbf1a83fedb8cbcc292f8a8fc1eee569` | `810802461b66e6f439a145f656bc8a5d2891f418` | complete |
| `main` | `b010edfcd117493e09badc695345295bafbff60e` | `77b148ea526782bd19221f3bdcabe05fb9626f45` | complete |
| `task/2esds-android-gallery-ux-master-2026-12-07` | `b098737c4baa3222e154f1a2bc8046755da0cbeb` | `32a8f76fd9a4d758512eb05872e6eba51e6f2f21` | complete |
| `work/aud-006-009-autonomous-closure` | `0dbdba49e7ea2149de699d9f72a72623c7c2b6a8` | `5043971a9325a885797b14ba337fb2e033ae2140` | complete |
| `work/task-29-post-task28-gap-closure` | `de2f04371da66f7a1e9828d7f940b9d1f05ffb9a` | `e566ab23b16d5e265beaafc8435428b997fee025` | complete |
| `work/task-30-scroll-virtualization-decision` | `1cc5659a52f2b8a54fea8717687fab0647026ebf` | `ab0dc63205193e6a05550dcbb991ae317ba279d8` | complete |
| `work/task-31-stage-6-7-finalization` | `cbf754c2dbbddd37b82942325b0b87207359ef22` | `c3e8ed963af39e3211e851770e6362fc8769af19` | complete |
| `work/task-32-stage-1-7-independent-audit-closure` | `85db9d121a0add06ee5e088a7db900e3b4171cae` | `ad3ca3405f45e2b114c17c0497c667375a70d343` | complete |
| `work/task-33-independent-deep-audit-stage-1-7` | `e1c764bd204ed1827a8741cee8a437e04634ffc2` | `a8414b483da55ede053c89b68d99f58a1bdd93dd` | complete |

The complete current `main` tree contains none of the recovered Stage 3 source files. The candidate branch includes the master Stage 3 document, Extension specification, ADR-007/008/009, Palette/Background schema documents, Effect Registry contract and acceptance checklist.

## 3. Recovered Stage 3 source set and status

| Source | Blob SHA | Recorded status |
|---|---|---|
| `2ESDS_ТЗ_Этап_3_Архитектура_палитр_и_визуальная_модель.md` | `89925399d323b4823778b47f092ade481e7b1dc2` | Project specification “for agreement and subsequent implementation” |
| `docs/phase-3/palette-background-effects-builder-spec.md` | `c27c3f15caa23918e7ccc8ec532bfb25eb317b68` | Stage 3 Extension specification; source says integrated, owner gate still to be completed |
| `docs/phase-3/adr/ADR-007-independent-palette-background-systems.md` | `d20ff8677556845cbaa2695bb246910b639de7c4` | Accepted on candidate branch |
| `docs/phase-3/adr/ADR-008-extensible-effect-registry.md` | `0819826865fe1374a36fee344da768ad6813eeea` | Accepted on candidate branch |
| `docs/phase-3/adr/ADR-009-runtime-budget-and-progressive-enhancement.md` | `90a4680c848ec9967676ae4aa14258638d9bc3d5` | Accepted on candidate branch |
| `docs/phase-3/schemas/palette-schema-v2.md` | `5487bb6b2cf80dc511020e52a1c4b6e94b6d443a` | Accepted for Stage 3 Extension |
| `docs/phase-3/schemas/background-schema-v1.md` | `15b77fc227ae52ce2c6bcfad1fca4ab5566267b6` | Accepted for Stage 3 Extension |
| `docs/phase-3/schemas/effect-registry-contract.md` | `657806807e45522ae5aefabe4ce4fc46a474c6f1` | Accepted on candidate branch |
| `docs/phase-3/acceptance-checklist-extension.md` | `92a9b8cb04651ada9499a9c573e761dd0af11286` | PBE-01…PBE-25 documentary acceptance set |

**Authority distinction:** candidate-branch ADR/schema statuses are faithfully preserved as source metadata. They are not transformed into a declaration that the entire extension set is accepted for the current upstream product. Product `docs/phase-4/owner-decisions.md` D1 specifically asks whether this branch’s contracts are normative; no answer is recorded in that file. The owner’s earlier delegation permits the executor to make bounded engineering choices, but it does not erase the Stage 3 README’s explicit owner-review/acceptance gate.

## 4. New candidate-source atomization layer

Four source shards were published and read back from GitHub:

| Candidate shard | Atoms | Readback blob SHA |
|---|---:|---|
| [Stage 3 master spec](2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_MASTER_SPEC_2026-12-12.md) | 899 | `7cd2f8830e1b0304c65879ee34598f978be69445` |
| [Stage 3 Extension spec](2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_EXTENSION_SPEC_2026-12-12.md) | 624 | `1d5c72b00a0109179343ce70f6879d21fe7c4aa6` |
| [Stage 3 ADRs and acceptance criteria](2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_ADR_ACCEPTANCE_2026-12-12.md) | 125 | `3c02045803ce6ddb1aa768768590c8e46c81277c` |
| [Stage 3 schema and visual contracts](2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE3_SCHEMA_VISUAL_CONTRACTS_2026-12-12.md) | 349 | `dfdf72cb2418807e8a76ce89a63baf463c56f99e` |
| **Candidate-source subtotal** | **1,997** | |

These 1,997 atoms are held in a separate candidate layer and are **not included** in the existing 6,410 normative rows. Every candidate row is NOT VERIFIED for implementation. This prevents a source-discovery correction from silently changing owner authority or overstating Stage 3 completeness.

## 5. Exact-SHA implementation finding — effect budget

At canonical baseline `11b0c3b683bafc0e26bb9038f0539a0cc0334743`, `src/core/effects/runtime.ts` used:

`while (cost > maxCost && working.length > 1)`

This meant that when the only remaining layer still exceeded `maxCostUnits`, the algorithm retained an over-budget layer. That contradicted the accepted product ADR-017's deterministic budget/fallback contract and left the fallback-collapse case uncovered by a single-layer regression test.

A focused fix and regression test were committed in the writable fork only:
- PR: [saxaravgl-creator/2esds#5](https://github.com/saxaravgl-creator/2esds/pull/5) — OPEN / DRAFT / NOT MERGED.
- Base: clean fork branch `delivery/w1-stage3-budget-base-2026-12-12` at the canonical baseline `11b0c3b`.
- Head: `690a5347558de8774c3969a9f2f9e87073c40708`.
- Change: remove the final `working.length > 1` guard so the final over-budget layer is also dropped; retain the independent solid fallback; add a regression asserting the single expensive layer is dropped.
- Exact-head CI: [run 48932090193](https://github.com/saxaravgl-creator/2esds/actions/runs/48932090193) — SUCCESS.
- Exact-head Package: [run 48932090182](https://github.com/saxaravgl-creator/2esds/actions/runs/48932090182) — SUCCESS, including rebuild, `check:full`, inventory, reproducibility, SHA-256 and ZIP structure/integrity checks.
- No upstream product branch or file was changed, and no merge has occurred.

## 6. Open exact-source conformance finding — Effect Registry

Candidate ADR-008 states that a provider declares a stable ID, API version, capabilities and parameter validation; unknown providers or unsupported major API versions must be rejected or handled through fallback. The current baseline implementation declares `apiVersion` and `capabilities` in `EffectProvider`, but `EffectRegistry.validateLayers` appears to validate provider existence and invoke `provider.validate(params)` without checking major-version compatibility or that `layer.effectType` is supported by the selected provider. The render-plan adapter capability check is currently by provider ID only.

- Finding: **W1B-FIND-010 (P2 OPEN / candidate-contract conformance pending D1 authority).**
- Code anchors: `src/core/effects/registry.ts` blob `73f66ddd402417ef28827a85bf433ec15023fbbc`; `src/core/visualization/build-render-plan.ts` blob `748789a03a85dc61dd5c3080aed35c1b7b6a60f3`.
- The current tests demonstrate unknown-provider skip and explicit registration of a third-party provider, but do not appear to test unsupported major API versions or effectType/capability mismatch.
- No code change was made for this finding pending authority reconciliation and a defined compatibility policy.

## 7. Other remaining evidence boundaries

- Effect-composition CPU/paint/render performance remains **NOT MEASURED**. Static Desktop/Android budgets in accepted product ADR-017 are policy defaults, not real host/device benchmarks.
- Host Desktop/Android and accessibility runtime results remain distinct from CI and synthetic coverage.
- The historic Stage 3 audit dated 2026-12-06 is tied to product SHA `4a1ce1b…`; its PASS is not promoted to current HEAD.
- W1-B overall source/evidence reconciliation remains IN PROGRESS; Stage 1–7 certification is not claimed.
- Stage 8, release, tag and owner data remain out of scope.

## 8. Next queue

1. Reconcile D1 authority for the recovered Stage 3 branch; meanwhile keep its matrix in the separate candidate layer.
2. Trace the accepted product ADR-017 slice end-to-end to exact test assertions and current PR evidence.
3. Build focused registry tests for unsupported major API version and provider capability mismatches once the normative compatibility rule is confirmed.
4. Continue current exact-SHA code/test mapping for the already-authorized Stage 1–7 requirements; retain honest NOT VERIFIED / NOT MEASURED states.


## 9. Additional exact-source rendering gap — custom provider marked applied but silently omitted

**W1B-FIND-011 (P2 OPEN / implementation trace gap; Stage 3 extension details remain authority-pending).**

At canonical product baseline `11b0c3b683bafc0e26bb9038f0539a0cc0334743`:

- `EffectProvider` exposes only `providerId`, `apiVersion`, `capabilities` and `validate(params)`; it has no provider render-plan contribution method. Blob `73f66ddd402417ef28827a85bf433ec15023fbbc`.
- `build-render-plan.ts` accepts registered providers by provider ID, and places accepted descriptors into `backgroundLayers` with `status: "applied"`. It does not invoke a provider-specific renderer. Blob `748789a03a85dc61dd5c3080aed35c1b7b6a60f3`, lines 195–205 and 244–303.
- `layerToBackgroundImage` in the CSS engine has hard-coded handling for solid/linear/radial/conic built-in effect types and returns `null` for other types (lines 125–163). The caller silently `continue`s when an image is `null` (lines 169–201), without changing the plan's applied/skipped/degraded/diagnostic state. Blob `7da5905b69bfe855c1dd13ea2390198e82c555b1`.
- A current render-plan test registers `esds.mesh` and only asserts that the mesh descriptor appears in `plan.backgroundLayers`; it does not assert final CSS emission. `tests/render-plan.test.ts` blob `9ca393d236b159cfe2ac56346586cf72cbd57331`, lines 164–182.
- The current product fixture for the valid third-party mesh contains an explicit layer-level core radial fallback (blob `b86e99cde5cf27910296929d2790338b8dfa2eab`), but the CSS emission path does not consume that fallback. With another valid base layer present, the base image is emitted and the unsupported mesh layer disappears silently; the top-level fallback branch is not selected because the image list is non-empty.

This is inconsistent with the active Stage 4 implementation specification §11, which requires unknown/unsupported descriptors to be skipped with diagnostics and requires progressive degradation/fallback rather than silent loss. Candidate Stage 3 Extension §11.3 provides a stronger intended model (`createRenderPlan` returning a safe structured plan), but that candidate source is still under D1 authority review.

**Disposition:** keep OPEN; do not make a speculative provider API migration while D1 is unresolved. Next READY engineering step is a focused integration contract/test proving that any layer marked applied either contributes a CSS fragment or is explicitly degraded/skipped with a diagnostic and safe fallback. Use only a trusted built-in render plan; never execute provider code or imported scripts from JSON.



## 10. Post-merge fork delivery checkpoint — 2026-12-12

The focused budget fix was squash-merged after the green exact-PR checks, using the previously delegated engineering discretion. The merge was limited to the clean isolated branch in the writable fork; canonical upstream was not modified.

- PR [saxaravgl-creator/2esds#5](https://github.com/saxaravgl-creator/2esds/pull/5): CLOSED / MERGED.
- Target branch: `delivery/w1-stage3-budget-base-2026-12-12`.
- Squash commit: `08e01f61c7b3fcdcc41d6470f270d178ff0824bb`.
- Compare from canonical baseline `11b0c3b683bafc0e26bb9038f0539a0cc0334743`: one commit ahead / zero behind; seven changed paths (runtime source, regression test, Package allowlist, regenerated bundle, checksums and install ZIP).
- Post-merge CI [48932692294](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692294): **SUCCESS**, 98/98 test files and 1,104/1,104 tests; typecheck, lint (0 errors), format, test, build and package validation passed.
- Post-merge Package [48932692291](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692291): **SUCCESS**; package 0.1.3, source reproducibility, exactly four dist files, five SHA-256 entries, six ZIP entries and entry integrity verified.
- Uploaded artifact [16599175447](https://github.com/saxaravgl-creator/2esds/actions/runs/48932692291/artifacts/16599175447), archive SHA-256 `f87bbb399640394a79adc7a1e1882ea676223b2c937b92de5d84a2f99aca4813`.

This is a fork-only integration checkpoint, not an upstream merge or release. The product fix is post-merge green in the fork branch, but still requires a separately authorized/available upstream integration path. Findings W1B-FIND-010 and W1B-FIND-011 remain OPEN pending the Stage 3 authority/API compatibility resolution and full rendered-output contract.


## 11. Provider fault-isolation fix — PR #6 merged and verified

**Finding W1B-FIND-012: CLOSED ON THE ISOLATED FORK DELIVERY CANDIDATE.**

- PR [saxaravgl-creator/2esds#6](https://github.com/saxaravgl-creator/2esds/pull/6): CLOSED / MERGED by squash.
- Pre-merge exact head: `d32f8aef6d368838f5091eca5d10850a5d3aa0d6`.
- Squash commit: `6ba0df66ef4193845039bb16a127be49e0082f85`.
- Target: `delivery/w1-stage3-budget-base-2026-12-12` in the writable fork.
- Exact-head CI [48933174863](https://github.com/saxaravgl-creator/2esds/actions/runs/48933174863): SUCCESS; 99/99 test files and 1,105/1,105 tests.
- Exact-head Package [48933174834](https://github.com/saxaravgl-creator/2esds/actions/runs/48933174834): SUCCESS; 0.1.3, source reproducibility, dist inventory, five SHA-256 files, six ZIP entries and ZIP integrity.
- Post-merge CI [48933375714](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375714): SUCCESS; 99/99 files and 1,105/1,105 tests.
- Post-merge Package [48933375748](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375748): SUCCESS; same 0.1.3 package/checksum/ZIP integrity gates.
- Artifact [16598902123](https://github.com/saxaravgl-creator/2esds/actions/runs/48933375748/artifacts/16598902123), digest `sha256:9f231ae83d758d507aedae7b831da658ec80b467bef50a92de370d5ceae5469e`.

The provider exception now emits `EFFECT_PROVIDER_VALIDATION_FAILED`, marks only that layer skipped with `safeAction: skip-layer`, and does not stop validation of subsequent providers. Regression test is included. This closes checklist item 6 at the source/test level on the fork candidate.

The fork delivery branch is now two commits ahead / zero behind canonical `11b0c3b`. Both remediation PRs (#5 and #6) are fork-only; official upstream remains unchanged. No release/tag.

**Current remaining findings:** W1B-FIND-010 (provider API version/effect capabilities) and W1B-FIND-011 (custom effect RenderPlan-to-CSS emission/fallback) remain OPEN. Stage 3 extension authority is now ready for an explicit executor decision under the owner's delegated engineering mandate; do not describe it as a new explicit owner sign-off.


## 12. Stage 3 provider contract remediation — PR #7 merged and post-merge green

**W1B-FIND-010: CLOSED ON ISOLATED FORK DELIVERY CANDIDATE.**  
**W1B-FIND-011: CLOSED ON ISOLATED FORK DELIVERY CANDIDATE.**

The D1-pinned Stage 3 Extension provider contract is implemented in the writable fork and merged after exact-head CI/Package success.

- PR [saxaravgl-creator/2esds#7](https://github.com/saxaravgl-creator/2esds/pull/7): CLOSED / MERGED by squash.
- PR head: `1f9869ae6b614dd193f8548ecbb925e7e1d843b6`.
- Merge commit: `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9`.
- Target: `delivery/w1-stage3-budget-base-2026-12-12` in the writable fork.
- PR-head CI [48935015369](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015369): SUCCESS; 99/99 files, 1,109/1,109 tests.
- PR-head Package [48935015377](https://github.com/saxaravgl-creator/2esds/actions/runs/48935015377): SUCCESS; manifest/version, exact inventory, source reproducibility, five SHA-256 files and six-entry ZIP integrity.
- Post-merge CI [48935252047](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252047): SUCCESS; 99/99 files, 1,109/1,109 tests.
- Post-merge Package [48935252037](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037): SUCCESS; version 0.1.3, source reproducibility, inventory, five SHA-256 checks and six ZIP entries/integrity verified.
- Post-merge artifact [16599967178](https://github.com/saxaravgl-creator/2esds/actions/runs/48935252037/artifacts/16599967178), digest `sha256:45f13534760b4e04470acf640c201d5b5bf3bf20c8075b17e534547d7111fcd9`.

### 12.1 Implemented guarantees

- Provider API major is checked against host-supported major 1; optional descriptor `providerApiVersion` must match the registered provider major.
- Provider `capabilities` must include its declared effect type and all layer-required capabilities.
- Adapter `effectProviders` allow-list is enforced before expansion; a registered but non-enabled provider cannot bypass the adapter gate.
- Provider output is a structured render-plan contribution only. The registry converts it exclusively to validated `esds.core` primitives; raw CSS, DOM, script, dynamic import and network execution are not part of the contract.
- Every accepted contribution is validated by the same CSS serializer used by the final renderer; an unsupported/unsafe/throwing/empty contribution is not marked applied.
- Layer fallback has precedence over provider fallback, is restricted to the core provider and is itself validated by the core serializer. Degraded/skipped IDs and diagnostics are reflected in RenderPlan.
- Tests exercise actual final CSS emission for a custom mesh provider, unsupported API major, capability mismatch, unsafe URL-like output, adapter allow-list rejection and fallback behavior.

### 12.2 Updated Stage 3 findings and gate

W1B-FIND-010 and W1B-FIND-011 are closed for the isolated fork candidate after merge and post-merge checks. W1B-FIND-012 (provider validation fault isolation) was already closed by PR #6 at `6ba0df6`. The current fork delivery branch is **3 commits ahead / 0 behind** canonical `11b0c3b` (PR #5, #6, #7), with exact post-merge CI/Package green after each merge.

The eight-item Stage 3 checklist now has items **1, 2, 6 and 7 PASS on the fork candidate**; items **3, 4 and 5 remain PARTIAL** (negative security corpus completeness, exhaustive provider parameter-schema/normalization coverage, and provider-specific lifecycle/dispose evidence); item **8 source status is reconciled** (ADR-002/004 accepted; no new markup grammar change). Performance is NOT MEASURED. Physical host/device runtime is NOT VERIFIED. This does not certify Stages 1–7.

Official `MyFajr/2esds` remains unchanged and read-only; these integrations exist only in the writable fork. No release/tag.
