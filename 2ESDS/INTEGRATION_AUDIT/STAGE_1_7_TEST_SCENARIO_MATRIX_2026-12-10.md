# STAGE 1–7 TEST SCENARIO MATRIX — 2026-12-10

Test evidence at baseline `179475398...` (96 files / 1076 tests PASS) and post-fix `bac89bd`
(**97 files / 1081 tests PASS**, `npm run check:full`). All runs were executed locally in this session on the
cited SHAs; no CI run is claimed.

| Scenario class | Positive | Negative | Boundary / fault | Mapping |
|---|---|---|---|---|
| Registry/coverage | 121 IDs, unique, live handler each | unknown ID rejected | metadata completeness (121 exact) | `tests/unit/actions/f07-registry-behavioral.test.ts`; `action-visual-metadata.test.ts`; `action-registry.test.ts`; `action-dispatcher.test.ts` |
| Confirmation gates | confirmed dispatch applies mutation | **unconfirmed dispatch refuses with warning, zero mutation (new)** | gate ordering before stage/input checks | **new** `tests/unit/actions/stage-1-7-confirmation-gates.test.ts`; updated `albums-and-selection.test.ts`, `stage7-object-versions.test.ts`, `aud006-open-actions-and-export.test.ts` |
| Two-step UI confirmation | confirm panel → apply | cancel → no mutation, panel closes | re-render between steps (stale-listener path) | new gates test (UI DOM), aud006 restore flow |
| Semantics | 30 IDs / groups / allowed pairs | disallowed pairs rejected | 435-pair full matrix pinned; UNDECIDED not promoted | `tests/unit/semantic-classes/*` |
| Persistence | save/load round-trip, durable readback | corruption → fail-closed | startup recovery, generation CAS/rollback | `tests/unit/persistence/*` (startup-recovery, operation-journal, migrations, library-repository, backup-restore) |
| ZIP | 11-case mandatory matrix | fuzz entry names | interop fixtures | `tests/unit/persistence/zip-*` |
| Import/export | preview → conflicts → commit → report | cancel before commit | partial failures reported truthfully | `tests/integration/stage7-package-actions.test.ts`; aud006 |
| Backup/restore | create → restore commit (strategy replace) | unconfirmed/incorrect strategy refused | recovery point before migration | `tests/integration/stage7-backup.test.ts`; gate at `register-actions.ts:1460` |
| Undo/redo | editor + operation undo/redo | empty-stack warning | last-change undo after triple rename | `stage7-undo-redo.test.ts` |
| Version history | open/restore with durable readback | missing versionId / unconfirmed refused | restore to oldest version | `stage7-object-versions.test.ts`; albums epic |
| Trash lifecycle | trash/restore/empty/delete-permanently | unconfirmed permanent delete refused | permanently delete trashed-only | `albums-and-selection.test.ts` + new gates test |
| Activity log | append/filter/open/rotate | clear without confirmation refused | rotate/clear boundaries | `stage7-activity-history.test.ts`; `aud008-activity-history-ui.test.ts` |
| UI composition | destinations render, search+filter, prefs matrix | empty states are not errors | redraw focus restore, chip scroll | `stage6-catalog-dom-bound.test.ts`, `tests/unit/gallery/*`, `aud007-*` |
| Concurrency/isolation | multi-step epics (create→rename→restore; export→import fresh library) | conflict review | isolation between libraries | albums epics/sagas; `stage7-command-pipeline.test.ts` |
| Schema validation | 7 document kinds validate | invalid documents rejected | Draft 2020-12 meta-schema | `schema-documents.test.ts` |
| Teardown | idempotent teardown | double-close safe | debounce cancel on teardown | `teardown-idempotency.test.ts`; `search-debounce.test.ts` |

Gaps (declared residuals): host/device runtime scenarios (NOT RUN, owner-waived); dedicated keyboard-walk
suite absent; CI-run evidence on the new SHA pending push.
