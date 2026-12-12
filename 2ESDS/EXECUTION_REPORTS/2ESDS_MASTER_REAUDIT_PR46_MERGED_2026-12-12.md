# PR #46 MERGED — ZIP contract on delivery
**Date:** 2026-12-12  
**Merge SHA:** `36381cddfede40572089d921afe756dd9cc6cd36`  
**Branch:** `delivery/android-installable`  
**Method:** squash merge

## What landed
- Remove undocumented per-record 16 MiB ZIP limit (metadata-only)
- Robust 50 MiB boundary test
- Interop fixtures aligned

## CI at merge
- Quality gate: **SUCCESS**
- Package: failure (dist reproducibility; source-only PR)

## Superseded closed
- #40 closed
- #45 closed

## New baseline for subsequent work
`MyFajr/2esds@delivery/android-installable` = **`36381cddfede`**

## Stage 7 ZIP size gate
**PASS** — source + unit + upstream Quality gate + merged to delivery.

## Next
1. Rebase #39 onto `36381cddfede`
2. Continue Gate 2 checklist
