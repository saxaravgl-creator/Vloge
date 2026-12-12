# Long session progress log
**Date:** 2026-12-12 evening

## Merged to delivery

| Order | PR | SHA | Topic |
|------|-----|-----|-------|
| 1 | #46 | 36381cddfede | ZIP 16 MiB + robust 50 MiB |
| 2 | #41 | b9134b8f7cab | Migration backup before recovery |
| 3 | #47 | 66f049bdf4ca | Callout import cycle (rebased #42) |

**Current delivery:** `66f049bdf4ca` (at #47 merge; confirm tip after)

## Open rebased PRs

| PR | Topic | Notes |
|----|-------|-------|
| #48 | Scoped replace (#39 rebased) | Type-fix iteration on import-pipeline tests; CI re-running |
| #49 | Note assignment adapter (#43 rebased) | CI pending |

## Closed superseded
#40, #45, #42

## Still pending
#44 (after #49), #38 Gallery conflicts, original #39/#43

## Technical notes
- Draft PRs blocked merge until GraphQL `markPullRequestReadyForReview`
- Fork PRs hit `action_required`; same-repo PRs run CI
- Package job often fails source-only PRs on dist reproducibility; Quality gate is the merge signal used
