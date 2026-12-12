# Action ID Cluster — Editor
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Actions in cluster

| Action ID | Handler present | Notes |
|-----------|-----------------|-------|
| action.editor.discard | Yes | |
| action.editor.exit | Yes | |
| action.editor.preview | Yes | |
| action.editor.redo | Yes | |
| action.editor.reset | Yes | |
| action.editor.reset-field | Yes | |
| action.editor.save | Yes | durable path |
| action.editor.save-copy | Yes | |
| action.editor.undo | Yes | |
| action.editor.validate | Yes | |
| action.editor.validation.toggle-details | Yes | |

## Evidence

- Handlers registered in `register-actions.ts`.
- Related tests: stage7-editor-save, undo-redo unit tests, validation paths.
- PR #39 / backup-restore work touches history that editor undo/redo participates in.

## Gaps

- Full save → reload → same content proof at UI level still OWNER-HOST-DEFERRED / browser-E2E pending.
- Concurrent edit + import race is partially covered by the new pending-flag work in #39.

Status: handlers + unit/integration evidence present; durable UI-level proof still open.
