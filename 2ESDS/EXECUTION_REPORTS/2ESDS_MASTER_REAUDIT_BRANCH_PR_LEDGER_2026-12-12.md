# 2ESDS — Branch / PR Integration Ledger
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12  
**Generated:** 2026-12-12 ~15:30 EET  
**Authoritative baseline (upstream):** `MyFajr/2esds@delivery/android-installable` = `11b0c3b683bafc0e26bb9038f0539a0cc0334743`  
**Fork working head:** `saxaravgl-creator/2esds@delivery/android-installable` = `56aaf5fecc2e`  

---

## 1. Official product baseline (live)

| Ref | SHA | Date | Note |
|-----|-----|------|------|
| `delivery/android-installable` | `11b0c3b683ba` | 2026-12-10 | Current installable 0.1.3. Last commit: guard imports + nested nav context |
| `foundation/phase-1-project-foundation` | (default) | — | Historical foundation |

Version in package.json: **0.1.3**  
Test runner: Vitest 5.1.2 + happy-dom (no Playwright yet).

## 2. Open upstream PRs (critical path)

| PR | Title | Head SHA | Base | Mergeable | Status | Recommended action |
|----|-------|----------|------|-----------|--------|--------------------|
| **#38** | fix(palette-library): persist Gallery layout… | `56aaf5fecc2e` (fork delivery) | `11b0c3b…` | **False** | OPEN | Conflicts. Gallery/layout persistence from fork. Needs rebase + conflict resolution. Contains 21 files. |
| **#39** | fix(stage7): preserve other library on scoped ZIP replace | `398922eb2c33` | `11b0c3b…` | True | OPEN | High value. Scoped replace + typed selection + backup integrity. 43 commits (!). Review carefully for ancestry. |
| **#40** | fix(stage7): remove undocumented 16 MiB Palette/Background ZIP payload cap | `4a0affb34571` | `11b0c3b…` | True | OPEN | **Known failed boundary test.** Must align to 50 MiB / 150 MiB policy. Priority. |
| **#41** | fix(stage7): persist migration backup before startup recovery | `3f01253b0e7b` | `11b0c3b…` | True | OPEN | Pre-migration safety. Good. |
| **#42** | fix(architecture): remove callout runtime import cycle | `001f2911521b` | `11b0c3b…` | True | OPEN | Architecture hygiene. Leaf module extraction. |
| **#43** | fix(persistence): route note assignment reads through adapter | `c39069873d22` | **#42 head** | True | OPEN | Continues #42. Storage boundary enforcement. |
| **#44** | fix(lifecycle): own pending resources and observe unload persistence | `db876038d3c5` | **#43 head** | True | OPEN | Continues #43. Unload safety. |

**Chain proven:** #42 → #43 → #44 (correct sequential bases).  
**#38** is the only one with `mergeable: false` right now.

## 3. Fork PRs (saxaravgl-creator/2esds)

| PR | Title | State | Base | Note |
|----|-------|-------|------|------|
| #1 | docs: Mistral Stage 1–7 handoff | open | foundation/… | Docs only |
| #2 | feat: consolidate 0.1.3 + Stage 1–7 | **merged** | delivery/… | Main consolidation |
| #3 | fix(palette-library): grid layout + preview | **merged** | delivery/… | UX |
| #4 | fix(gallery): durable Grid/List on upstream baseline | open | upstream-baseline-11b0c | Related to #38 |
| #5 | fix(effects): drop over-budget layers | **merged** | w1-stage3-budget-base | Budget |
| #6 | fix(effects): isolate provider validation | **merged** | same | Isolation |
| #7 | feat(effects): versioned provider contracts | **merged** | same | Contracts |
| #8 | test(stage1): enforce discovery + boundaries | open | same | Test hardening |
| #9 | audit(stage2): reconcile semantic catalog | open | same | Source reconciliation |

## 4. Branch inventory summary (fork, 69 branches)

Categories observed:
- **delivery/** — product lines + baselines
- **feature/** — stage packages (semantic, rendering, stage-6/7, etc.)
- **fix/** — many focused fixes (effects, stage7, gallery, vitest…)
- **audit/** / **task/** / **work/** — audit and task branches
- **backup/** — historical snapshots (do not delete without proof of no unique work)
- **dependabot/** — dependency bumps
- **mistral/**, **coordination/** — previous AI handoffs

Notable active:
- `delivery/w1-stage3-budget-base-2026-12-12` — used by several recent effect PRs
- `fix/stage7-scoped-import-replace-preserve-other-library` → upstream #39
- `audit/stage2-source-reconciliation-2026-12-12` → fork #9
- `fix/vitest-no-empty-suite-2026-12-12` → fork #8

## 5. Immediate next actions (ordered)

1. **Resolve #40 first** (ZIP size contract) — known failing boundary, normative violation of Stage 7 policy.
2. **Rebase + conflict-resolve #38** (Gallery persistence) against clean `11b0c3b…`.
3. **Validate sequential chain #42→#43→#44** with full test run after each logical merge simulation.
4. **Deep review of #39** (43 commits) — check for hidden regressions and unique Stage 7 value.
5. Spike Playwright / Vitest Browser Mode on a throwaway branch; write short ADR.
6. Continue W1-B atomic matrix updates (append-only) with evidence from the above.

## 6. Status legend used

- ACTIVE — open, mergeable, relevant
- CONFLICTED — open but mergeable=false
- CHAINED — depends on another open PR
- SUPERSEDED / STALE — will be marked after deeper ancestry analysis
- MERGED — already in history

---

**This ledger is the living index.** Next update will add exact merge-base SHAs, unique file ownership, and CI check status for every open PR.
