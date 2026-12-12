# 2ESDS Master Re-Audit — Progress Snapshot
**Timestamp:** 2026-12-12 ~15:35 EET  
**Task ID:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12  
**Baseline:** `MyFajr/2esds@delivery/android-installable` = `11b0c3b683bafc0e26bb9038f0539a0cc0334743` (0.1.3)

---

## 1. Branch / PR Ledger — live status (updated)

Previous ledger committed. Key updates:

### Upstream open PRs (priority ordered)

| PR | Status | CI | Priority | Notes |
|----|--------|----|----------|-------|
| **#40** ZIP 16→metadata-only limit | open, mergeable | **FAIL** (Quality gate + package) | **P0** | Correct code change present. Exact 50 MiB boundary test still fails at line 280 (`expect(exact.ok).toBe(true)`). Nested padding calculation or remaining size check still rejects the crafted archive. |
| **#39** Scoped replace + preserve other library | open, mergeable | ? | P0 | 43 commits — large surface. Needs full ancestry + unique-value analysis before any merge recommendation. |
| **#38** Gallery layout persistence | open, **mergeable=false** | — | P1 | Conflicts with current base. Related fork PR #4 exists on upstream-baseline. |
| **#41** Migration backup before recovery | open, mergeable | — | P1 | Safety ordering. |
| **#42→#43→#44** Callout cycle → adapter → unload | open, mergeable (chained) | — | P1 | Clean sequential architecture fixes. |

### Confirmed defect detail (PR #40)

- Baseline has `MAX_ENTRY_UNCOMPRESSED_BYTES = 16 MiB` applied to Palette/Background records.
- PR #40 correctly renames to `MAX_METADATA_ENTRY_UNCOMPRESSED_BYTES` and removes the check from record payloads.
- New tests added:
  - “round-trips Palette and Background records larger than 16 MiB”
  - “writes an archive at exactly 50 MiB and rejects one byte more”
- The exact 50 MiB test is still red on the PR head (annotation confirms AssertionError at the `exact.ok` assertion).  
  Root cause candidate: interaction between nested-archive size adjustment and the remaining whole-archive / nested budget checks, or off-by-one in the size calculation that targets exactly 50 MiB while staying ≤ 32 MiB nested.

**Decision:** Do not claim Stage 7 ZIP gate PASS until the 50 MiB boundary test is green on a clean SHA. The code direction of #40 is correct; the boundary test needs fixing or the size arithmetic needs tightening.

## 2. Action ID inventory — confirmed

- **Canonical registry** (`src/features/actions/canonical-registry.ts`): **exactly 121** unique `action.*` IDs.
- **Stage 5 fixture** (`tests/fixtures/actions/stage5-action-contracts.json`): also **121** actions.
- Full list captured (activity-log, background, backup, category, editor, export, filter, import, library, migration, object, operation, palette, preview, search, selection, settings, sort, trash, view, …).

This matches the normative “121 Action ID” figure from Stage 5/6 documentation.  
Next required step (section 7 of the task): for every ID produce the chain  
`Registry → UI entry point / command → capability → accessible control → payload → dispatcher → handler → use-case → persistence (if any) → read-back / feedback`.

Existing supporting tests:
- `tests/unit/action-registry.test.ts`
- `tests/unit/action-dispatcher.test.ts`
- `tests/unit/stage6-handler-coverage.test.ts`
- `tests/unit/stage7-handler-wiring.test.ts`
- `tests/unit/actions/f07-registry-behavioral.test.ts`
- `tests/unit/actions/stage-1-7-confirmation-gates.test.ts`

These are necessary but **not sufficient** for the full user-scenario gate (UI + durable write + reload).

## 3. Test infrastructure snapshot

- Current: Vitest 5.1.2 + happy-dom only.
- No Playwright / browser-mode provider present in package.json of the baseline.
- Task requires evaluation of modern browser E2E (Vitest Browser Mode + Playwright) and a short ADR before large-scale adoption.
- Existing integration tests already cover many Stage 7 pipelines under happy-dom (import, backup, persistence faults, package actions, export selection).

**Spike decision pending:** after the critical ZIP boundary is green, run a minimal Playwright + Vitest Browser Mode spike on a throwaway branch to measure:
  - real click / keyboard / viewport behaviour for a few high-value actions (Gallery layout toggle, import inspect/commit, backup create);
  - cost of maintenance vs happy-dom;
  - isolation and fixture strategy.

## 4. Work completed this session

1. Live re-fetch of all key refs and 69 fork branches.
2. Full upstream + fork PR inventory with mergeability and chain analysis.
3. Confirmed 16 MiB normative violation + detailed comparison of PR #40 vs baseline.
4. Confirmed exact 121 Action IDs.
5. Identified that the known 50 MiB boundary test remains red on the proposed fix.
6. Two reports already pushed to Vloge:
   - Branch/PR Integration Ledger
   - Stage 7 Critical Findings

## 5. Immediate ordered backlog

1. **Fix or diagnose the 50 MiB boundary test** (on a focused branch derived from #40 or independent).  
2. Deep ancestry / unique-diff review of the 43-commit PR #39.  
3. Resolve conflicts on #38 (Gallery) or recreate the change cleanly on current baseline.  
4. Action-ID → UI → persistence matrix (start with import/export/backup/selection clusters).  
5. Test-infra spike + short ADR.  
6. Append-only updates to existing W1-B atomic shards with new evidence.

No Stage 8 work. No release actions. No force-push. All changes isolated. OWNER-HOST-DEFERRED items remain deferred.

---

Next concrete output: diagnosis of the 50 MiB test failure + recommended minimal patch, or full analysis of PR #39 if the size arithmetic proves simple.
