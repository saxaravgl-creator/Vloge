# Recommended Merge Order & Live Status
**Date:** 2026-12-12 ~15:40 EET  
**Baseline:** `11b0c3b683ba`  
**Task:** 2ESDS-MASTER-REAUDIT-RECURSIVE-EXECUTION-2026-12-12

---

## Recommended integration sequence

| Order | PR | Why this order | Current blocker |
|-------|----|----------------|-----------------|
| **1** | **#40** ZIP 16 MiB → metadata only | Smallest, purely normative, unblocks correct large-payload behaviour for everything else | Exact 50 MiB boundary test still red |
| **2** | **#41** Migration backup before recovery | Independent safety fix, small surface | None known |
| **3** | **#42** Callout import cycle | Architecture leaf extraction, base of the chain | None known |
| **4** | **#43** Note assignment via adapter | Continues #42 | Depends on #42 |
| **5** | **#44** Unload lifecycle | Continues #43 | Depends on #43 |
| **6** | **#39** Scoped replace + races + history integrity | Large, high value, touches import/backup heavily | Prefer after #40 so ZIP size contract is clean |
| **7** | **#38** Gallery layout persistence | Conflicts today; needs rebase after the above | mergeable=false |

Dependabot PRs (#29–#34) can be handled opportunistically after the product fixes.

## Detailed status matrix

| PR | Mergeable | CI on head | Code direction | Test strength | Risk | Priority |
|----|-----------|------------|----------------|---------------|------|----------|
| #40 | Yes | **FAIL** (50 MiB test) | Correct | Good (needs boundary fix) | Low | **P0** |
| #39 | Yes | Unknown / none recorded | Correct (P0 data loss fix) | Very strong (+1300 lines) | Medium (43 commits) | **P0** |
| #41 | Yes | — | Correct | Present | Low | P1 |
| #42 | Yes | — | Correct | Present | Low | P1 |
| #43 | Yes | — | Correct | Present | Low | P1 |
| #44 | Yes | — | Correct | Present | Low | P1 |
| #38 | **No** | — | Likely correct | — | Medium (conflicts) | P1 |

## Immediate engineering actions (no owner input required)

1. **Fix the 50 MiB boundary test** (robust binary-search or exact-overhead construction) on a focused branch derived from #40 or as a follow-up commit.
2. Once green → merge #40 (or prepare clean PR from fork if upstream write is restricted).
3. Rebase #39 onto the new base and re-run the large import/backup suite.
4. Sequential merge of the #42→#43→#44 chain after quick verification.
5. Rebase #38 last and verify Gallery layout + density persistence (durable write → reload → same layout).

## What is still explicitly NOT claimed

- Real Obsidian Desktop / Android host behaviour → **OWNER-HOST-DEFERRED**
- Full 121-Action UI E2E in real browser → still missing (happy-dom only)
- Production release / Community Plugins publish → out of scope

## Artefacts already in Vloge (this session)

1. Branch/PR Integration Ledger  
2. Stage 7 Critical Findings (16 MiB)  
3. Progress Snapshot (121 Actions)  
4. ZIP 50 MiB Boundary Diagnosis  
5. Deep Analysis of PR #39  
6. Action Cluster Import/Backup/Export  
7. **This merge-order & status document**

Next concrete code-level deliverable: a robust replacement for the failing 50 MiB test + focused branch in the working fork.
