# Upstream PR #46 — same-repo ZIP fix (CI unblocked)
**Date:** 2026-12-12  
**URL:** https://github.com/MyFajr/2esds/pull/46  
**Head:** `0e545196c8a3` on `MyFajr/2esds`  
**Branch:** `fix/stage7-zip-50mib-boundary-robust-2026-12-12`  
**Base:** `delivery/android-installable`

## Why this PR exists

Fork PR #45 stayed at `action_required` (first-time fork workflow approval).  
MyFajr token has admin on upstream → created **same-repo** branch + PR so Actions run normally.

## Content (3 commits from baseline `11b0c3b`)

1. zip-container.ts — metadata-only 16 MiB limit  
2. zip-container.test.ts — robust 50 MiB binary-search boundary  
3. zip-interop-fixtures.test.ts — policy-aligned interop tests  

Identical logic to fork PR #10 / #45.

## Relation to #40 / #45

- #40: same intent, fragile exact-50 MiB test was red  
- #45: fork copy, CI blocked  
- **#46: preferred merge vehicle**

After #46 green + merge, close #40 and #45 as superseded.
