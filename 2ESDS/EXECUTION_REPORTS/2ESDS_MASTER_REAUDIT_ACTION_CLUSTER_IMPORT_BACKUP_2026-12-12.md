# Action ID Cluster — Import / Backup / Export (first pass)
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`  
**Source of truth for IDs:** `src/features/actions/canonical-registry.ts` (121 total)  
**Handler registration:** `src/features/navigation/register-actions.ts` (2791 lines)

---

## Scope of this cluster

Critical Stage 7 user flows that must be proven end-to-end (UI → dispatcher → handler → repository → durable write → read-back / feedback).

### Action IDs in scope

**Import**
- `action.import.palette`
- `action.import.background`
- `action.import.bundle`
- `action.import.inspect`
- `action.import.choose-entries`
- `action.import.resolve-conflict`
- `action.import.commit`
- `action.import.cancel`

**Backup**
- `action.backup.create`
- `action.backup.restore.inspect`
- `action.backup.restore.commit`
- `action.backup.cancel`

**Export**
- `action.object.export`
- `action.library.export`
- `action.export.cancel`
- `action.category.export` (related)
- `action.selection.export` (related)

## Current evidence (baseline + open PRs)

| Action | Handler present | Unit / Integration test | Durable write + read-back | UI entry point verified | Notes |
|--------|-----------------|--------------------------|---------------------------|-------------------------|-------|
| import.palette / .background / .bundle | Yes (`runScopedImport`) | Strong (stage7-import-pipeline) | Addressed in PR #39 | Modal flow described | P0 scoped-replace fix lives here |
| import.inspect | Yes | Yes | — | Modal | |
| import.choose-entries | Yes | Yes | — | Modal | |
| import.resolve-conflict | Yes | Yes | — | Modal | |
| import.commit | Yes | Yes + race tests in #39 | Yes (PR #39) | Modal + pending flag | Race hardening in #39 |
| import.cancel | Yes | Yes | — | | |
| backup.create | Yes | Yes | — | | |
| backup.restore.inspect | Yes | Yes | — | | |
| backup.restore.commit | Yes | Race + integrity tests in #39 | History integrity in #39 | | Serialized in #39 |
| backup.cancel | Yes | Yes | — | | |
| object.export / library.export | Yes | Partial | ZIP path | | Interacts with #40 size limits |
| export.cancel | Yes | — | — | | |

## Gaps still open for this cluster (honest status)

1. **50 MiB ZIP boundary** still red → any export that produces a large archive is not fully proven under the official contract.
2. **Real browser UI E2E** (click → modal → commit → visible feedback → reload) does not yet exist; current tests are happy-dom / integration level.
3. **OWNER-HOST-DEFERRED**: actual Obsidian Desktop / Android install + personal vault behaviour.
4. Full matrix of negative cases (corrupt ZIP, path traversal, schema mismatch, cancelled at every modal stage, overlapping operations) is partially covered by the new tests in #39 but not yet exhaustively mapped to every Action ID.

## Next concrete steps for this cluster

1. After #40 boundary is green → re-run the entire stage7-import-pipeline + backup suite on the combined base.
2. Build a thin Action → Handler → Test ID crosswalk table (append to this report).
3. Identify the minimal set of Playwright scenarios that would raise the confidence for the most critical 6–8 actions (import commit, scoped replace, backup restore, library export).
4. Update the corresponding W1-B atomic shards with the new evidence links once the PRs land.

## Status summary

- Handler registration for the whole cluster: **PRESENT**
- Critical P0 scoped-replace + race hardening: **IN PR #39** (high quality, large test addition)
- Normative ZIP size contract: **IN PR #40** (code correct, boundary test still failing)
- Full user-scenario + real-host proof: **NOT YET** (expected; OWNER-HOST-DEFERRED + missing browser E2E)

This is the first focused Action cluster under the master re-audit. Subsequent clusters (selection, editor, library navigation, settings, trash, view-layout) will follow the same template.
