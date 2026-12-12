# W1-B — Stage 1 Implementation-to-Test Trace

**Дата проверки:** 2026-12-12  
**Статус:** PARTIAL — автоматический foundation/toolchain gate PASS на exact source SHA; Stage 1 целиком не сертифицирован.  
**Code repository:** `saxaravgl-creator/2esds` (fork only)  
**Docs repository:** `saxaravgl-creator/Vloge`  
**PR:** [#8 — test(stage1): enforce test discovery and core boundaries](https://github.com/saxaravgl-creator/2esds/pull/8)

## 1. Итог

На PR-head `92bef59fa517c56c72189efab57fbcd998876492` независимо подтверждены:

- удаление временного `passWithNoTests: true` и возврат стандартного fail-on-zero-tests поведения;
- AST regression guard для всех 39 отслеживаемых TypeScript/TSX файлов в `src/core`;
- strict TypeScript, lint, Prettier, тесты, production build и package validation;
- одинаковая exact-SHA checkout policy для CI и Package;
- согласование локального `npm run check` с CI: package validation включена в `check`, а `check:full` стал его алиасом;
- Package rebuild, инвентарь, reproducibility, SHA-256 checks и структура Android ZIP.

**CI и Package завершились SUCCESS на одном и том же immutable source SHA.** Это закрывает автоматический regression-пакет PR #8, но не означает полную приёмку всех требований Stage 1.

## 2. Baseline и границы

| Параметр | Значение |
|---|---|
| PR | #8, OPEN / DRAFT |
| Head branch | `fix/vitest-no-empty-suite-2026-12-12` |
| Exact source HEAD | `92bef59fa517c56c72189efab57fbcd998876492` |
| PR base branch | `delivery/w1-stage3-budget-base-2026-12-12` |
| PR base SHA | `017b9a3d5759e1dc8dea6d80da7f9fafa33077c9` |
| Official upstream delivery SHA | `11b0c3b683bafc0e26bb9038f0539a0cc0334743` |
| PR state | OPEN / DRAFT / not merged |

Fork delivery base remained at `017b9a3…`. Upstream `MyFajr/2esds` delivery branch was re-read at `11b0c3b…`; no write was made to the official repository. PR #8 has 6 changed files, 11 commits, 139 additions and 33 deletions. The PR body now records the current SHA, workflow evidence and residual boundaries.

## 3. Normative source completeness

The existing W1-B Stage 1–3 matrix shard contains **166 Stage 1 requirement atoms**. No second Stage 1 matrix was created.

The current stored Stage 1 row statuses in that shard are 162 `NOT VERIFIED`, 3 `N/A — architecture/toolchain contract`, and 1 `BLOCKED`. This trace adds current code/test/CI evidence for the limited foundation/toolchain slice; it does not silently rewrite the remaining row statuses.

The original standalone approved Stage 1 normative specification / complete Stage 1 DoD has still not been located. A recursive tree inspection covered all 19 active branches listed by GitHub in `MyFajr/TZ`, including `main`, the Stage 3 specification branch, the historical Stage 1–7 audit branches, and Task 32 / Task 33 branches. Those refs contain accepted ADRs, architecture guidance, AGENTS instructions, historical audits and execution tasks, but no separate Stage 1 product specification file or dedicated Stage 1 source directory.

Historical documents are corroborating evidence, not replacements for the missing normative source:

- `STAGE_1_AUDIT_2026-12-06.md` is a historical audit on an older product SHA.
- Task 32 `TASK_32_EVIDENCE_MATRIX.md` reduces Stage 1 to two broad audit rows and claims a historical PASS on its own older code baseline.
- Task 33 `TASK_33_EVIDENCE_MATRIX.md` repeats the broad foundation/lifecycle and toolchain audit on a different historical SHA.

Accordingly **W1B-FIND-004 remains BLOCKED**. The applicable current source basis is accepted ADR-001, accepted ADR-022, architecture overview, `AGENTS.md`, toolchain configuration and the current code. Do not declare complete Stage 1 DoD conformance until the original normative source is recovered or its absence is formally reconciled in the audit ledger.

Matrix references:

- [W1-B atomic matrix index](../MASTER_HANDOFF/2ESDS_W1_B_ATOMIC_MATRIX_INDEX_2026-12-12.md)
- [Existing Stage 1–3 matrix shard (166 Stage 1 atoms + Stage 2/3 atoms)](2ESDS_W1_B_ATOMIC_REQUIREMENT_MATRIX_STAGE2_SEMANTIC_2026-12-12.md)
- Finding: `W1B-FIND-004` — BLOCKED.

## 4. Implementation trace

### 4.1 Entry point and composition root

- `src/main.ts` (4 lines) exports `ESDSPlugin` from `src/app/lifecycle/plugin.ts`; the entry point is thin.
- `src/app/lifecycle/plugin.ts` is the composition root (654 lines on this source branch); `onload()` starts at line 78.
- Obsidian-owned view/editor/event integrations include `registerView` at line 338, `registerEditorExtension` at line 351, and event registrations at lines 354, 361 and 368. The Live Preview leaf handler is wired at line 360.
- `onunload()` starts at line 377, clears owned ESDS roots from known documents at line 384, initiates persistence of the healthy library session at line 389, deactivates the controller at line 393, and clears service references.
- `onExternalSettingsChange()` starts at line 630 and marks the library session unhealthy at line 632 before unsafe writes can proceed.

These are static source observations, not proof that Obsidian actually invokes or tears down these paths correctly in a real host.

### 4.2 Core boundary

At exact source SHA `92bef59…`, the repository tree contains **39** tracked `.ts/.tsx` files under `src/core`.

New `tests/unit/core-import-boundaries.test.ts` parses TypeScript ASTs and fails on:
- imports/exports outside `src/core` or to external packages;
- path escapes, `import =`, dynamic import and `require()`;
- host/UI/storage/Node globals: `document`, `window`, `HTMLElement`, `MutationObserver`, `localStorage`, `sessionStorage`, `fetch`, `XMLHttpRequest`, `WebSocket`, `process` and `Buffer`.

The exact-head CI and Package test runs both executed this test successfully (1 test). This is an automated source boundary check; it does not replace a broader manual architecture review.

### 4.3 TypeScript, runtime target and package contract

Direct source readback at the PR head confirmed:

- `tsconfig.json`: `strict: true`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noImplicitReturns`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `forceConsistentCasingInFileNames`, `isolatedModules`, ES2021 target, bundler module resolution and `noEmit: true`.
- `.nvmrc`: Node `24.23.0`; `package.json` engines minimum `>=22`; committed lockfile retained.
- `manifest.json`: id `2esds`, version `0.1.3`, min app `1.5.0`, `isDesktopOnly: false`.
- `scripts/validate-package.mjs`: checks plugin id, package/manifest version consistency, versions.json, minApp consistency and Android-compatible `isDesktopOnly === false`.
- `vitest.config.ts`: tests are discovered from `tests/**/*.test.ts`; Node environment; zero discovered tests now fail by Vitest default behaviour.
- `package.json`: `npm run check` now executes typecheck → lint → formatting → tests → build → package validation; `check:full` is an alias, avoiding a different local/full gate contract.

## 5. Exact-SHA CI and Package evidence

Both workflows ran against the exact PR source commit `92bef59fa517c56c72189efab57fbcd998876492`. Run metadata and checkout logs were checked; each job explicitly checked out that SHA, not `refs/remotes/pull/8/merge`.

| Gate | Run | Job | Result |
|---|---|---|---|
| CI | [48950667967](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667967) | `150556839605` — Quality gate | SUCCESS |
| Package | [48950667974](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667974) | `150556839531` — Rebuild and verify installable package | SUCCESS |

Both logs confirm:

- **100 test files passed; 1,110 tests passed**;
- the new `core-import-boundaries.test.ts` passed;
- `Package OK: 2esds@0.1.3 (minApp 1.5.0)`.

The Package log additionally confirms:

- fresh production build and exact four-file installable inventory;
- committed package output matches the source rebuild;
- `SHA256SUMS.txt` verification passed;
- Android ZIP extracted successfully and the inner inventory/content/checksum files matched;
- `Package verified: inventory, SHA-256 and ZIP structure OK`.

### 5.1 Uploaded workflow artifact

[Download artifact 16606542767](https://github.com/saxaravgl-creator/2esds/actions/runs/48950667974/artifacts/16606542767)

- Name: `2ESDS-Android-install-92bef59fa517c56c72189efab57fbcd998876492`
- Size: 458,333 bytes
- Workflow artifact archive digest: `sha256:0cf69a479839c243d7894e24c36c90d67934bb317575ab357729e031142a9aa6`
- Expiry at readback: 2026-12-19 08:09 UTC.

The digest above is the GitHub Actions uploaded **artifact archive** digest, not a separately measured digest of the inner Android install ZIP.

The checked `dist/SHA256SUMS.txt` contains:

| File | SHA-256 |
|---|---|
| `2esds/main.js` | `f3d76a63e1668afe96360564792819e96838ad39d1e03b6bad01b4259e1bad6e` |
| `2esds/manifest.json` | `a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189` |
| `2esds/styles.css` | `524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a` |
| `2esds/versions.json` | `6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108` |
| `INSTALL-ANDROID.txt` | `1ce9f29fcaf5b671822eb449638e0630acbd5065f66df76e310eb336b48e1ea0` |

## 6. What remains NOT VERIFIED

1. **Real Obsidian Desktop host:** plugin load, actual workspace/vault events, user interactions, disable/unload and re-enable without duplicate listeners have not been executed in a disposable Desktop profile.
2. **External settings change in a live host:** source path is present, but no current test proving the real Obsidian event/reload workflow was found.
3. **Physical Android runtime:** no installation on a physical Android device, touch/safe-area smoke test or runtime interaction was performed. A verified installable ZIP is not evidence that the app was installed or run on a device.
4. **Lifecycle regression tests:** `tests/unit/teardown-idempotency.test.ts` contains 7 synthetic tests for owned style roots and reading-view cleanup. It does not instantiate the real Obsidian plugin or prove actual host lifecycle event behaviour.
5. **Performance:** no real-host or device performance benchmark was run.
6. **Full normative Stage 1 conformance:** blocked by the missing original Stage 1 specification and incomplete row-by-row trace across all 166 atoms.

The owner's normal vault, notes, settings and real plugin data were not used.

## 7. Stage 1 verdict and next work

**Verdict: PARTIAL.** Automated foundation/toolchain regression gates PASS on exact source SHA `92bef59…`; overall Stage 1 is not certified complete.

Next work, in order:

1. Recover the original approved Stage 1 specification / DoD, or formally reconcile W1B-FIND-004 without inventing requirements.
2. Continue row-level implementation/test/evidence mapping in the existing 166-row Stage 1 shard; update statuses only where the evidence meets the matrix's PASS definition.
3. Keep actual host/device checks separate from synthetic tests and CI.
4. Proceed with Stage 2 source recovery and current-SHA semantic verification. Existing Stage 2 matrix atoms and findings remain separate; old Stage 2 audit PASS on an older SHA is historical only.

**No product upstream merge, release or tag occurred. PR #8 remains OPEN / DRAFT. Stage 8 remains out of scope.**
