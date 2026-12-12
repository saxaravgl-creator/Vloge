# Feedback profiles + confirmation gates — snapshot
**Date:** 2026-12-12  
**Baseline:** `11b0c3b683ba`

## Feedback profiles (13)

From `canonical-registry.ts` `feedbackProfile` field:

| Profile | Count (approx) |
|---------|----------------|
| VIEW | 21 |
| READ | 15 |
| EDIT | 15 |
| DESTRUCTIVE | 14 |
| NAV | 14 |
| TOGGLE | 13 |
| BULK | 8 |
| IMPORT | 5 |
| EXPORT | 4 |
| LONG | 4 |
| SETTINGS | 4 |
| RESTORE | 3 |
| CONFLICT | 1 |

Matches the normative “13 feedback profiles” figure from Stage 5/6 docs.

## Interaction policy

`action-interaction-policy.ts` defines:
- ConfirmationRule: `required-handler-gate` | `prompt-key-declared-no-handler-gate` | `not-declared`
- Undo/Retry/Cancel rules
- FeedbackPresentationRule and FeedbackConfirmationContract unions (rich)

## Confirmation gates already tested

`tests/unit/actions/stage-1-7-confirmation-gates.test.ts` asserts policy marks as `required-handler-gate`:
- action.trash.delete-permanently
- action.object.version.restore
- action.object.trash
- action.selection.trash
- action.category.merge
- action.category.trash
- action.backup.restore.commit
- action.settings.reset
- action.trash.empty
- action.activity-log.clear

And behavioral tests that unconfirmed destructive actions do not mutate (trash permanent delete, version restore, two-step UI overlay).

## Feedback coalescer

`FeedbackCoalescer` unit tests cover:
- first failure passthrough
- identical message merge with ×N
- different messages not merged
- window expiry reset

Referenced as RQ-SPEC57-127.

## Status

| Item | Status |
|------|--------|
| 13 profiles present in registry | PASS |
| Policy module present | PASS |
| Handler-gate list + non-mutation tests | PASS (unit + ui-harness) |
| Every profile’s presentation contract vs real DOM | NOT VERIFIED / browser-spike |
| Owner-host confirmation UX | OWNER-HOST-DEFERRED |

No new defect opened. Confirmation/feedback layer is one of the better-tested cross-cutting concerns in the baseline.
