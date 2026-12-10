# STAGE 1–7 DECISION RESEARCH LOG — 2026-12-10

Log of engineering decisions made during this cycle, each with alternatives considered and the KEEP/FIX/ADD
decision per the task's decision vocabulary (§14). No owner-only product semantics were changed; per §27
(§1.8) ordinary engineering decisions were taken autonomously.

| # | Question | Alternatives | Decision | Rationale |
|---|---|---|---|---|
| D1 | `action.trash.delete-permanently` (DESTRUCTIVE, irreversible) declares confirm-title but has no handler gate while sibling `trash.empty` is gated | (a) FIX: add gate; (b) KEEP: argue it is UI-unreachable; (c) REMOVE metadata | **FIX** | Profile contract requires confirmation for irreversible deletion; dispatcher is a callable boundary regardless of current UI wiring; §8.4 explicitly forbids treating confirm-title as proof; minimal one-gate change, no product semantics change |
| D2 | `action.object.version.restore` (RESTORE, contract `confirmation: required`) dispatched directly by overlay button | (a) FIX: handler gate only; (b) FIX: gate + two-step UI panel; (c) KEEP: restore is "safe" because versions are kept | **FIX (b)** | Handler-only gate would leave a dead button (warn on every click) — a dead control violates §16.6; two-step panel follows the existing delete-disposition pattern; current object state is replaced, so confirmation matches the contract |
| D3 | Where to enforce gating in the handler order | (a) after stage check; (b) after input validation | **(a) after stage check, before input validation** | Consistent with existing gates (e.g. trash.empty); confirmation precedes any mutation path |
| D4 | Policy representation of the two new gates | (a) leave policy as `prompt-key-declared-no-handler-gate`; (b) add to `HANDLER_CONFIRMATION_GATES` | **(b)** | Policy must describe actual handler behavior; keeps `getActionInteractionPolicy` truthful for all consumers |
| D5 | RU-language regression test scope | (a) accessibleName only; (b) label + accessibleName | **(b)** | §312 forbids random English UI strings; script verification showed all 121 already compliant — the test pins it |
| D6 | `setWarning` deprecation warning (P3) | (a) migrate to `setDestructive`; (b) keep guarded fallback | **KEEP (b)** | `setDestructive` requires API 1.13.0; plugin minAppVersion is 1.5.0; the existing `requireApiVersion("1.13.0")` guard is the documented compatibility fallback |
| D7 | Per-action retry semantics (`retry: "not-declared"`) | (a) expand per-action retry now; (b) document as boundary | **(b)** | §8.4 forbids blanket retry; retry contracts remain at profile level; expansion would need reconciliation evidence per action |
| D8 | Reports publication location | (a) MyFajr/TZ (no write access); (b) Vloge main under §15 paths | **(b)** | Master handoff §269: publish to Vloge where write access is available; §15 links already point at Vloge main |
| D9 | Merge PR / release | merge now? tag? Stage 8? | **None** | Merge rule §16 not satisfied (CI on new SHA pending; device QA waived-not-run); PR stays OPEN; no tag, no Stage 8 |

Owner-only questions: none blocking. No product-format or semantic-rule change was proposed or made.
