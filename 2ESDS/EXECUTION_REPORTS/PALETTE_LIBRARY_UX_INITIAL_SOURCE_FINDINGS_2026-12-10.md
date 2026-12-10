# 2ESDS Palette Library UX — initial source inspection
**Date:** 2026-12-10  
**Inspected repository:** `saxaravgl-creator/2esds`  
**Inspected ref:** `delivery/android-installable`  
**Status:** source inspection only; no code changes or tests claimed in this note.

## Confirmed findings

### F-UX-01 — Catalog cards are not rendered inside a layout-specific collection container
In `src/features/navigation/main-view-renderer.ts` the gallery shell is created with `esds-ui-responsive-grid esds-gallery-content` (around line 188). Catalog toolbar controls, headings, pagination and cards are appended directly to the same parent. The card loop ends with `parent.appendChild(card)` (around lines 1080–1124). The selected `state.layout` only changes the active chip and navigation state; the catalog item collection is not wrapped in a dedicated grid/list container. The CSS responsive rule forces the generic responsive grid to one column below 480px. This is a strong source-level explanation for why selecting Grid does not visibly switch the cards into a real grid on narrow Android screens.
**Required fix:** remove grid semantics from the entire gallery shell; create a dedicated catalog-items container whose class is derived from `state.layout`; append category headers and item cards into that container; keep toolbar, summary, pagination and empty state outside it. Test 0/1/2/4/15/30 items and narrow/medium/wide viewports.

### F-UX-02 — Layout and density are collapsed into one persisted preference
`hydrateViewPreferences()` maps the persisted `prefs.density` value `list` to layout=list and density=comfortable, while `large`, `compact` and `medium` imply grid. `syncViewPreferences()` writes `list` instead of density whenever layout=list. Therefore layout and density cannot be independently preserved: choosing List overwrites density, and choosing a density implicitly forces Grid on next hydration. The task must inspect the current preference schema and migrate compatibly to independent layout/density fields (or a backward-compatible extension) rather than silently overloading one field.

### F-UX-03 — Design-system preview creates exactly one Callout
`renderDesignSystemPreview()` in `src/features/navigation/main-view-renderer.ts` creates one `div.callout` with `data-callout="note"`, then appends that single element to the sample. This matches the owner's report of seeing one Callout. The four-example requirement must use the existing accepted semantic contract and must not invent new Semantic IDs.

### F-UX-04 — Preview colors need source-to-render trace
The preview builds a style session from a palette payload and injects its stylesheet, then adds semantic classes to selected spans. The fallback path renders role swatches instead of a full document preview. CSS also contains fixed UI accent declarations for several sample classes. The implementation audit must determine which colors come from the selected PaletteV2 payload, which come from fixed UI tokens, and whether every preview element is covered by the RenderPlan. Do not patch by simply hardcoding four colors.

### F-UX-05 — Bottom navigation uses tablist/tab roles without demonstrated tab keyboard model
The bottom nav sets `role="tablist"` and each button `role="tab"` with `aria-selected`; the inspected render path shows click handlers but no roving tabindex/arrow-key behavior in this component. Verify whether the full APG tab pattern is implemented elsewhere. If not, replace the roles with a semantic navigation landmark and `aria-current="page"` rather than claiming tab semantics.

## Not yet confirmed

- The exact cause of the Obsidian three-line menu entry failing to open the view. Inspect command/view registration, leaf activation and mobile menu integration.
- Whether the user's large preview failure is a navigation failure, preview rendering failure, clipping/scroll issue or a mismatch between installed ZIP and source ref.
- Whether bottom navigation visual mismatch is primarily CSS, host theme inheritance, viewport sizing or all three.
- Whether the 15+15 library content exists in another archive; current chat context reports only one palette and one background in the supplied ZIP, but this note has not independently unpacked the archive.

## Execution boundary

No source files were changed in this inspection. No tests, build, package, Android host test or Desktop host test were run. These findings are source-level and must be revalidated against the exact implementation branch and tests before closure.
