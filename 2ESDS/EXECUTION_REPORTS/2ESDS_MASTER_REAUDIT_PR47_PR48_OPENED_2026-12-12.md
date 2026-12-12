# Rebased PRs opened after delivery moved
**Date:** 2026-12-12

## Delivery history (this re-audit)

| Commit | PR | Topic |
|--------|-----|-------|
| `36381cddfede` | #46 | ZIP 16 MiB + robust boundary |
| `b9134b8f7cab` | #41 | Migration backup before recovery |

## New same-repo PRs

| PR | Replaces | Topic | Head |
|----|----------|-------|------|
| **#47** | #42 | Callout import cycle (source-only rebase) | `205365f21314` |
| **#48** | #39 | Scoped ZIP replace + races + historyIntegrity | `49ecf56213f1` |

## Why rebased instead of force-merge

#42 conflicted on dist/main.js after #41. #39 was behind delivery by the ZIP merge. Rebased source-only branches avoid dist fights and pick up Gate 1 ZIP baseline.

## CI
Running at open time (Quality gate + Package).
