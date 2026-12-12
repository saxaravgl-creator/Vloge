# Package workflow notes (Android installable)
**Date:** 2026-12-12

## Manifest
- id: `2esds`
- version: `0.1.3`
- minAppVersion: `1.5.0`
- **isDesktopOnly: false** (Android path required)

## Workflow behavior (`.github/workflows/package.yml`)
- Triggers on `delivery/**`, `mistral/**` push/PR
- Rebuilds package, verifies inventory (exactly main.js, manifest.json, styles.css, versions.json in dist/2esds)
- Runs `npm run check:full` and `validate-package.mjs`
- Auto-commit of refreshed dist **only** for a hard-coded allowlist of branch names (gallery/mistral/import-guard style) when PR head is same-repo

## Implication for PR #45
- Fork PR → `action_required` until maintainer approves workflows
- Even after approve, Package job may fail “Verify committed build is reproducible” if main.js/dist not regenerated on the branch
- Quality gate (tests) is the meaningful gate for the ZIP logic change
- Dist refresh can be a follow-up commit on an authorized same-repo branch after merge, or a workflow allowlist update (owner decision)

## validate-package.mjs checks
- Required files non-empty
- manifest.id === 2esds
- manifest.version === package.json version
- versions.json entry matches minAppVersion
- isDesktopOnly === false
