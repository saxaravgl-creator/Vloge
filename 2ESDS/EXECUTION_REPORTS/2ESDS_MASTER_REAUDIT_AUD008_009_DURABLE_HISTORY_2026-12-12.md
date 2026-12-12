# AUD-008 / AUD-009 durable history evidence (baseline)
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## AUD-009 — undo/redo (`stage7-undo-redo.test.ts`)
- Undo reverts last reversible mutation as new revision
- Redo re-applies after undo
- New mutation invalidates redo tail for same record only
- Stale revision refused; empty stacks typed failure codes
- Handlers undo/redo with durable persistence
- **History survives reload via snapshot round-trip**
- Cap 50 undo entries
- Activity events appended for undo/redo

## AUD-009 — object versions (`stage7-object-versions.test.ts`)
- Update captures pre-mutation version
- Newest-first ordering
- Restore applies as new revision; keeps history
- Stale/unknown refused; dangling categoryId nulled
- Palette vs Background isolation
- Cap 20 versions per record
- **Survives reload**
- Dispatcher: versions.open + version.restore with durable readback

## AUD-008 — activity history (`stage7-activity-history.test.ts`)
- Open reports durable history (not volatile diagnostics)
- Filter by result/source without mutation
- Reject unsupported filter values
- event.open read-only; unknown id warns
- clear requires confirmation; never touches library/favorites/trash/journal
- clear meta-event does not self-generate
- rotate newest-N with durable readback; invalid limits rejected
- **Rotate survives reload in fresh repository**

## Relation to open PRs
- #39 adds `historyIntegrity` on **backup** artifacts (separate from in-repo undo/version stacks)
- Baseline already has strong durable undo/version/activity unit evidence

## Status
| Item | Status |
|------|--------|
| Durable undo/redo unit + reload | PASS (unit) |
| Object versions unit + reload + dispatcher | PASS (unit) |
| Activity history durable + clear gates | PASS (unit) |
| Backup package historyIntegrity | in #39 (pending merge) |
