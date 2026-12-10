# STAGE 1–7 UI INTERACTION REGISTER — 2026-12-10

Every visible control/flow in the audited UI surface with its behavior and evidence
(`src/features/navigation/main-view-renderer.ts`, `src/features/navigation/register-actions.ts`,
`src/features/shared-ui/components.ts` at baseline `179475398...`, fixes at `bac89bd`).

## Main view shell

| Control / surface | Behavior | Evidence |
|---|---|---|
| Destination cards (Palette library, Background library, Favorites, Recent, Categories, Trash, Activity Log, Settings) | Navigation via dispatcher NAV actions; empty-is-not-error presentation for empty views | renderer destinations switch; `stage6-catalog-dom-bound.test.ts` |
| Search input | 200 ms debounced query; cancel-safe on redraw/teardown | `search-debounce.ts`; `tests/unit/search-debounce.test.ts` |
| Filter chips | Filter state change → state-change-snackbar profile; scrollable chip row | `chip-scroll-and-empty-state.test.ts` |
| Bottom navigation | Fixed, always present, outside scroll area (Samsung Gallery IA pattern) | renderer `renderBottomNav`; `bottom-nav-and-i18n.test.ts` |
| Density / view toggles | State change persisted via library preferences schema | `library-preferences.schema.json` + tests |
| Redraw | `owner.reset()` + `clearChildren` scope reset; focus restoration by element id | renderer `redraw()` 164–176 |

## Object / details surfaces

| Control | Behavior | Evidence |
|---|---|---|
| Применить (palette/background) | preview-capability availability; apply via dispatcher | renderer 1644–1653 |
| В избранное / Убрать из избранного | favorite toggle via dispatcher; persisted | renderer 1654–1667 |
| В корзину | `action.object.trash` with `confirmed: true` after explicit user intent; handler gate | renderer 1668–1675; gate `register-actions.ts:625` |
| Edit | opens editor session | renderer 1676–1683 |
| Metadata editor | labelled inputs + description draft; Отмена resets draft state; update via typed revision input | renderer 1722–1788 |
| Delete disposition panel (category) | explicit panel: «Удалить …?» + disposition buttons (uncategorized/block/move) → `action.category.trash` with `confirmed: true`; no direct repository mutation from renderer (P0 rule) | renderer 2085–2150; `deleteCategoryViaUi` test helper |
| Version history overlay | rows per version (revision/source/date/name); **two-step restore confirm added**: Восстановить эту версию → panel «Восстановить версию rN …?» → Восстановить (dispatch `confirmed: true`) / Отмена; Close resets pending state | renderer `renderVersionsOverlay` (modified in `bac89bd`); `aud006` + new gates test |
| Operation report overlay | single-summary-report presentation | `renderOperationReportOverlay`; `stage7-handler-wiring.test.ts` |

## Destructive / bulk / ops actions (Stage 7)

| Action | Confirmation | Undo | Cancel | Test |
|---|---|---|---|---|
| object.trash / selection.trash | handler-gate | snapshot if reversible | before-commit | albums-and-selection, stage7 suites |
| category.trash (dispositions) | handler-gate + UI panel | recovery point | before-commit | G13/G14/G15 suite |
| category.merge | handler-gate | recovery point | before-commit | stage7 suites |
| trash.empty | handler-gate | none (irreversible) | before-commit | albums-and-selection |
| trash.delete-permanently | **handler-gate (added `bac89bd`)** | none (irreversible) | before-commit | new gates test + albums suite |
| object.version.restore | **handler-gate + two-step UI (added `bac89bd`)** | recovery point | before-commit | new gates test, aud006, stage7-object-versions |
| backup.restore.commit | handler-gate + strategy replace | recovery point | before-commit | stage7-backup |
| settings.reset | handler-gate | settings snapshot | before-commit | settings suites |
| activity-log.clear | handler-gate | none | before-commit | stage7-activity-history |
| import/export/backup cancel | conditional (active operation only) | n/a | itself | aud006, albums |

## Feedback surfaces

| Surface | Behavior | Evidence |
|---|---|---|
| Inline messages | `createInlineMessage` with aria-live polite/assertive by tone | `components.ts` |
| Buttons | `createButton` sets aria-label (RU accessibleName), disabled state, destructive style via `applyDestructiveStyle` (version-guarded) | `components.ts`; `button-icon.test.ts` |
| Message keys | `ui.message.<stem>.<outcome>` derived from profile outcomes; deterministic | `listMessageKeys`; metadata tests |
| Empty/error states | empty-is-not-error for READ/VIEW profiles | stage6/aud007 tests |

No dead controls or fake-success paths were found in the scanned surfaces (§3 of the audit report).
