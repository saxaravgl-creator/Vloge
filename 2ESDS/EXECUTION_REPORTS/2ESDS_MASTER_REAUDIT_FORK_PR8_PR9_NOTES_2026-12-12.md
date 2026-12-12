# Fork PRs #8 and #9 — Stage 1 test hygiene + Stage 2 ADR reconciliation
**Date:** 2026-12-12  
**Base for both:** `delivery/w1-stage3-budget-base-2026-12-12`

---

## PR #8 — test(stage1): enforce test discovery and core boundaries
https://github.com/saxaravgl-creator/2esds/pull/8

- Removes `passWithNoTests: true` (empty suites must fail).
- AST regression guard for every tracked file under `src/core`: no external imports, path escapes, require, dynamic imports, forbidden host/UI/storage/Node.
- 11 commits, 6 files, mergeable.

**Value for re-audit:** strengthens the static/architecture gate. Should land on the same stack as the Stage 3 effects commits before or with upstream promotion.

## PR #9 — audit(stage2): reconcile semantic catalog status with accepted ADRs
https://github.com/saxaravgl-creator/2esds/pull/9

- Aligns historical local semantic-catalog docs and `SemanticClassScope` comments with accepted ADR-002 / ADR-004 and the 435-pair matrix.
- Explicitly NOT claiming implementation PASS — source reconciliation only.
- 18 commits, 13 files, mergeable, remains open/draft posture per body.

**Value for re-audit:** reduces false “undecided/proposed” signals that contradict accepted ADRs. Directly supports honesty of Stage 2 W1-B matrix rows.

## Sequencing note

Both sit on `w1-stage3-budget-base` together with the 3 effects commits. Treat that branch family as the Stage 1–3 remediation stack to promote upstream after (or in parallel with, if non-conflicting) Stage 7 data PRs.
