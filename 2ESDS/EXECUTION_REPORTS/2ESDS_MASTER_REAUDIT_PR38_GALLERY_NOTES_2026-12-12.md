# PR #38 — Gallery layout persistence (prep notes)
**Upstream PR:** https://github.com/MyFajr/2esds/pull/38  
**Head:** `56aaf5fecc2e` (fork delivery)  
**Base:** `11b0c3b683ba`  
**Mergeable:** false (diverged: ahead 1, behind 3)

## Intent

Make Gallery Grid/List layout a durable, independent preference (not only session state), and refresh Android installer assets accordingly.

## Key schema change

`schemas/library-preferences.schema.json`:
- Adds optional `layout: "grid" | "list"` on `LibraryViewPreferences`.
- Absent values migrate using the legacy density field (density still has a `"list"` enum value historically).

## Code surface (21 files, 1 commit)

Notable:
- `src/features/navigation/main-view-renderer.ts` — substantial UI/shell/tab changes + layout wiring
- `src/features/navigation/register-actions.ts` — small view-action adjustments
- `src/features/persistence/library-repository.ts` / `types.ts` / `package-format.ts` — preference persistence
- `schemas/library-preferences.schema.json`
- Gallery unit tests expanded (`aud007-view-renderer`, albums, design-system-preview, …)
- dist/ + package workflow touch (installer assets)

## Conflict reason

Base moved 3 commits ahead while this single commit stayed on older tip. Needs rebase onto current `delivery/android-installable` (or onto the post-#40/#39 stack).

## Recommended handling

1. Do **not** merge until ZIP (#40/our #10) and scoped-replace (#39) are integrated (or explicitly decided otherwise).
2. Rebase the single commit onto the new base.
3. Re-run gallery unit tests + any preference round-trip tests.
4. Verify: set layout grid → durable write → new instance/reload → still grid (and same for list/density).
5. Keep Android asset refresh in the same PR only if still required after rebase.

## Status in re-audit

ACTIVE / CONFLICTED. Correct problem to solve (durable view prefs). Sequenced after P0 Stage 7 data fixes.
