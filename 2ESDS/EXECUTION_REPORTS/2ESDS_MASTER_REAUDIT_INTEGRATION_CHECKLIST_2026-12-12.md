# Integration Checklist — recommended merge sequence with verification gates
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

---

## Gate 0 — Precondition
- [x] Live branch/PR inventory
- [x] 121 Action handlers accounted for
- [x] ZIP 16 MiB defect confirmed and fixed on isolated branch
- [ ] Upstream CI approved for PR #45 (action_required)

## Gate 1 — ZIP contract (P0)
**PR:** #45 (fork head `e1a9e79b9aa7`) or refreshed #40  
**Verify:**
- [x] Unit: zip-container + interop fixtures (green on fork)
- [ ] Upstream Quality gate green after workflow approve
- [ ] Optional: regenerate dist/ if package workflow requires committed build match
- [ ] No regression on nested 32 MiB / depth 10k / depth 3

**Exit:** merge → new baseline SHA recorded

## Gate 2 — Scoped replace + races (P0)
**PR:** #39  
**Verify after rebase onto Gate 1 SHA:**
- [ ] `buildScopedReplacementSnapshot` present
- [ ] Tests: replaces Palette without deleting Background (and reverse)
- [ ] Typed wizard scope filter
- [ ] Import modal race / commit-pending
- [ ] Backup historyIntegrity + restore serialization
- [ ] Full stage7-import-pipeline + stage7-backup suite green

**Exit:** merge → record SHA; promote PASS* → PASS in Stage 7 Action matrix

## Gate 3 — Migration backup ordering (P1)
**PR:** #41  
**Verify:**
- [ ] Pre-migration backup persisted + read-back before recovery write
- [ ] Failure disables Stage 7 writes
- [ ] package-d-plugin-wiring regression

## Gate 4 — Architecture chain (P1)
**PRs:** #42 → #43 → #44 (already chained)  
**Verify each:**
- [ ] #42: no callout runtime import cycle; runtime-import-graph test
- [ ] #43: note assignment reads only via plugin-data-adapter
- [ ] #44: unload lifecycle / pending resources; plugin-unload tests

## Gate 5 — Gallery durable layout (P1)
**PR:** #38 (rebase required)  
**Verify:**
- [ ] `layout: grid|list` in preferences type + schema
- [ ] validPreferences accepts layout
- [ ] set grid → save → reload → grid
- [ ] density independent of layout
- [ ] Gallery unit tests green

## Gate 6 — Stage 1–3 fork stack (parallel-capable)
**Branch family:** `delivery/w1-stage3-budget-base-2026-12-12` + PRs #5–#9  
**Verify:**
- [ ] Effects budget drop + provider isolation + versioned contracts
- [ ] Vitest no empty suite + core AST boundaries (#8)
- [ ] Stage 2 catalog/ADR reconciliation (#9) — docs only honesty

## Gate 7 — Evidence append (continuous)
- [ ] Append PASS rows to W1-B Stage 7 shard with exact SHAs + test IDs
- [ ] Append Stage 3 effect evidence when upstream
- [ ] No parallel matrices

## Gate 8 — Browser spike (optional this task)
- [ ] ADR draft accepted as working decision
- [ ] 3 scenarios under Vitest Browser Mode (Gallery, Import commit, Backup restore)
- [ ] Explicitly labeled browser-DOM, not Obsidian host

## Hard stops
- No Stage 8 / release / force-push
- No OWNER-HOST claims without owner device
- No PASS without reproducible evidence on exact SHA
