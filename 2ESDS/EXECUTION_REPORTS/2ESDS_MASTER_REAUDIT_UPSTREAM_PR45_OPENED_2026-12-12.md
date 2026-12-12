# Upstream PR #45 opened — ZIP contract fix
**Date:** 2026-12-12  
**URL:** https://github.com/MyFajr/2esds/pull/45  
**Head:** `saxaravgl-creator:fix/stage7-zip-50mib-boundary-robust-2026-12-12` (`e1a9e79b9aa7`)  
**Base:** `delivery/android-installable`

## Content

- Normative removal of per-record 16 MiB ZIP limit (metadata-only)
- Robust 50 MiB boundary test (binary-search)
- Interop fixtures aligned

## Prior evidence

- Fork Quality gate **SUCCESS**
- Supersedes the failing boundary aspect of upstream #40 while keeping the same code direction

## Next

- Wait for upstream CI on #45
- If green → recommend merge before #39 rebase
- Close or supersede #40 as appropriate once #45 is accepted

## Status

ACTIVE / OPEN on upstream. P0.
