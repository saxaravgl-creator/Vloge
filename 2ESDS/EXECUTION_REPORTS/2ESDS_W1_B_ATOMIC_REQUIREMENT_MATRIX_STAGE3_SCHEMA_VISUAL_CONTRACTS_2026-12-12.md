# W1-B — Stage 3 schema and visual-system supporting contracts

**Pinned source:** `MyFajr/TZ:docs/phase-3-effects-builder-spec` @ `3f26ecb5358dcda1c16b8386def90830ef7dd0a4`
**Files:** 14; **atoms:** 349.

One row captures each normative list item/sub-item, table data row, or standalone normative line outside fenced examples. Source text and 1-based anchors are preserved. Legacy Palette Schema v1 is marked as a historical/migration source; v2 is the candidate current schema. All implementation and exact-SHA evidence mappings remain NOT VERIFIED.

## Source inventory

| Path | Blob SHA | Lines |
|---|---|---:|
| `docs/phase-3/accessibility-contrast-specification.md` | `e0c61f587ecb52fd94a03ba53cb9890d164f44a5` | 36 |
| `docs/phase-3/architecture-visual-system.md` | `d43846b020225652e54c2a77bedd02d25245fe8a` | 87 |
| `docs/phase-3/background-and-effects-constraints.md` | `3bf29a6a1100ce37effd1c04fe5b795af750250f` | 40 |
| `docs/phase-3/callout-mapping.md` | `5056031da198d023bf1b2e02632eee8e5db12259` | 33 |
| `docs/phase-3/code-styling-and-syntax-tokens.md` | `da6b91fab8e5bed350c331595e59b5897bb77d11` | 53 |
| `docs/phase-3/mermaid-styling-contract.md` | `c06df4430597c215cf466548203e7e380e38892b` | 33 |
| `docs/phase-3/semantic-visual-mapping-v1.md` | `2f80724d3aebbdb5cf213cdf04563efb2eeaf182` | 50 |
| `docs/phase-3/structural-slots-specification.md` | `f4a07c817e80e23ab7fd3ab8d97892d7c2cdeab8` | 52 |
| `docs/phase-3/token-dictionary.md` | `73a3132132ab0f7d0c6e9713f0ad829b4ee87a27` | 40 |
| `docs/phase-3/visual-requirements-catalogue.md` | `c64bcba312179b6688c297d49005b9cf35360cd7` | 35 |
| `docs/phase-3/palette-schema-v1.md` | `fc75db111221e55fe031d7de45dc6f0680edfeb2` | 130 |
| `docs/phase-3/schemas/palette-schema-v2.md` | `5487bb6b2cf80dc511020e52a1c4b6e94b6d443a` | 84 |
| `docs/phase-3/schemas/background-schema-v1.md` | `15b77fc227ae52ce2c6bcfad1fca4ab5566267b6` | 100 |
| `docs/phase-3/stage-4-adapter-contract.md` | `7c27d58adf7281ef8ba9b07e564d27f811757682` | 58 |

## Atomic rows

| Requirement ID | Source line | Atom kind | Source atom (verbatim) | Implementation / test mapping | Status |
|---|---:|---|---|---|---|
| S3-SCHEMA-0001 | `docs/phase-3/accessibility-contrast-specification.md#L6` | LIST_ATOM | - Normal text ≥ 4.5 : 1 | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0002 | `docs/phase-3/accessibility-contrast-specification.md#L7` | LIST_ATOM | - Large text (≥ 18 pt / 14 pt bold) ≥ 3 : 1 | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0003 | `docs/phase-3/accessibility-contrast-specification.md#L8` | LIST_ATOM | - UI components & graphical objects ≥ 3 : 1 where meaningful | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0004 | `docs/phase-3/accessibility-contrast-specification.md#L12` | LIST_ATOM | - primary text / note background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0005 | `docs/phase-3/accessibility-contrast-specification.md#L13` | LIST_ATOM | - secondary text / note background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0006 | `docs/phase-3/accessibility-contrast-specification.md#L14` | LIST_ATOM | - muted text / note background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0007 | `docs/phase-3/accessibility-contrast-specification.md#L15` | LIST_ATOM | - heading / note background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0008 | `docs/phase-3/accessibility-contrast-specification.md#L16` | LIST_ATOM | - text on each surface role (block, code, callout, …) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0009 | `docs/phase-3/accessibility-contrast-specification.md#L17` | LIST_ATOM | - inline code text / inline code surface | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0010 | `docs/phase-3/accessibility-contrast-specification.md#L18` | LIST_ATOM | - each syntax token / code block surface | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0011 | `docs/phase-3/accessibility-contrast-specification.md#L19` | LIST_ATOM | - Callout title & body / Callout surface (per type) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0012 | `docs/phase-3/accessibility-contrast-specification.md#L20` | LIST_ATOM | - Mermaid node text / node fill | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0013 | `docs/phase-3/accessibility-contrast-specification.md#L21` | LIST_ATOM | - Mermaid edge labels / diagram background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0014 | `docs/phase-3/accessibility-contrast-specification.md#L22` | LIST_ATOM | - link text / surrounding background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0015 | `docs/phase-3/accessibility-contrast-specification.md#L23` | LIST_ATOM | - table header & body text / table area | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0016 | `docs/phase-3/accessibility-contrast-specification.md#L27` | LIST_ATOM | - Information must not rely on color alone. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0017 | `docs/phase-3/accessibility-contrast-specification.md#L28` | LIST_ATOM | - Sufficient text size and line-height. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0018 | `docs/phase-3/accessibility-contrast-specification.md#L29` | LIST_ATOM | - Long words / URLs wrap or scroll safely. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0019 | `docs/phase-3/accessibility-contrast-specification.md#L30` | LIST_ATOM | - `prefers-reduced-motion` respected if any motion is introduced. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0020 | `docs/phase-3/accessibility-contrast-specification.md#L31` | LIST_ATOM | - Theme invariance: switching Obsidian/OS theme does not alter palette colors or break contrast. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0021 | `docs/phase-3/accessibility-contrast-specification.md#L32` | LIST_ATOM | - High-contrast OS modes: palette remains usable; documented limitations allowed if absolute colors conflict with OS forcing. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0022 | `docs/phase-3/accessibility-contrast-specification.md#L36` | NORMATIVE_LINE | Representative palettes (see fixtures) must ship with a computed contrast matrix for the pairs above. Failures require either redesign or an explicit, justified exception. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0023 | `docs/phase-3/architecture-visual-system.md#L29` | NORMATIVE_LINE | **Forbidden directions:** Visual model must not modify semantic registry. Palette and Background must not embed arbitrary CSS or executable code. Renderer must not rewrite Markdown source. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0024 | `docs/phase-3/architecture-visual-system.md#L33` | LIST_ATOM | - **Palette System** owns colours and visual parameters of content (text, 30 semantic classes, typography, surfaces, borders, standard Callouts, code, structural slots). It MUST NOT contain note background layers or a mandatory link to a specific background. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0025 | `docs/phase-3/architecture-visual-system.md#L34` | LIST_ATOM | - **Background System** owns only the note canvas (baseColor, composition of layers/effects, fallback, capabilities). It MUST NOT contain semanticRoles, typography or callout styles. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0026 | `docs/phase-3/architecture-visual-system.md#L35` | LIST_ATOM | - Selection, versioning, catalogues and lifecycle are independent. Changing one MUST NOT reset the other. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0027 | `docs/phase-3/architecture-visual-system.md#L39` | LIST_ATOM | - `core/visual-model/` (future pure types & contracts) — no Obsidian imports | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0028 | `docs/phase-3/architecture-visual-system.md#L40` | LIST_ATOM | - `core/palette/` (schema types, validation pure functions) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0029 | `docs/phase-3/architecture-visual-system.md#L41` | LIST_ATOM | - `core/background/` (background schema, composition validation) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0030 | `docs/phase-3/architecture-visual-system.md#L42` | LIST_ATOM | - `core/effects/` (Effect Registry, providers, render-plan) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0031 | `docs/phase-3/architecture-visual-system.md#L43` | LIST_ATOM | - `platform/obsidian/` (adapters only in Stage 4) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0032 | `docs/phase-3/architecture-visual-system.md#L44` | LIST_ATOM | - Features remain vertical; no circular deps | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0033 | `docs/phase-3/architecture-visual-system.md#L48` | LIST_ATOM | - Namespace: `--esds-*` custom properties | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0034 | `docs/phase-3/architecture-visual-system.md#L49` | LIST_ATOM | - Scope: applied only inside notes that are under ESDS control | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0035 | `docs/phase-3/architecture-visual-system.md#L50` | LIST_ATOM | - No global selectors that affect ordinary notes | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0036 | `docs/phase-3/architecture-visual-system.md#L51` | LIST_ATOM | - No reliance on `.theme-light` / `.theme-dark` for palette or background values | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0037 | `docs/phase-3/architecture-visual-system.md#L52` | LIST_ATOM | - Variables set at note or container level; components consume them | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0038 | `docs/phase-3/architecture-visual-system.md#L56` | NORMATIVE_LINE | Palette and Background values are absolute. Changing Obsidian theme or OS theme must leave the rendered note visually identical. This is an acceptance criterion. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0039 | `docs/phase-3/architecture-visual-system.md#L60` | LIST_ATOM | - Background is an independent object (`esds-background`). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0040 | `docs/phase-3/architecture-visual-system.md#L61` | LIST_ATOM | - Composition is an ordered list of LayerDescriptors supplied by the Effect Registry (ADR-008). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0041 | `docs/phase-3/architecture-visual-system.md#L62` | LIST_ATOM | - Core primitives: solid, linear, radial, conic (+ repeating variants). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0042 | `docs/phase-3/architecture-visual-system.md#L63` | LIST_ATOM | - Higher-level compositions (Mesh, Aurora, Nebula, …) are built from primitives/providers; they are not new CSS primitives. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0043 | `docs/phase-3/architecture-visual-system.md#L64` | LIST_ATOM | - Complexity is controlled by a **runtime budget** and progressive simplification (ADR-009), not by a schema hard limit of four layers. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0044 | `docs/phase-3/architecture-visual-system.md#L65` | LIST_ATOM | - Mandatory `fallback` (solid or simple gradient) that preserves contrast with the active palette. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0045 | `docs/phase-3/architecture-visual-system.md#L69` | LIST_ATOM | - Reading View: post-processor / DOM decoration after Markdown render | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0046 | `docs/phase-3/architecture-visual-system.md#L70` | LIST_ATOM | - Live Preview: CodeMirror 6 decorations / editor extensions (Stage 4) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0047 | `docs/phase-3/architecture-visual-system.md#L71` | LIST_ATOM | - Same visual model; different adapters. Specs do not assume identical DOM. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0048 | `docs/phase-3/architecture-visual-system.md#L75` | LIST_ATOM | - Mermaid: style the output of the built-in renderer only. No replacement, no re-init. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0049 | `docs/phase-3/architecture-visual-system.md#L76` | LIST_ATOM | - Callouts: only standard Obsidian types + aliases. No custom decorative system of 32 types. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0050 | `docs/phase-3/architecture-visual-system.md#L80` | LIST_ATOM | - ADR-003: Palette independence & theme invariance | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0051 | `docs/phase-3/architecture-visual-system.md#L81` | LIST_ATOM | - ADR-004: Four-layer background model — **Superseded** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0052 | `docs/phase-3/architecture-visual-system.md#L82` | LIST_ATOM | - ADR-005: CSS namespace & scoping | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0053 | `docs/phase-3/architecture-visual-system.md#L83` | LIST_ATOM | - ADR-006: Reading View / Live Preview boundary | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0054 | `docs/phase-3/architecture-visual-system.md#L84` | LIST_ATOM | - ADR-007: Independent Palette System and Background System | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0055 | `docs/phase-3/architecture-visual-system.md#L85` | LIST_ATOM | - ADR-008: Extensible Effect Registry | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0056 | `docs/phase-3/architecture-visual-system.md#L86` | LIST_ATOM | - ADR-009: Runtime Budget and Progressive Enhancement | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0057 | `docs/phase-3/background-and-effects-constraints.md#L8` | LIST_ATOM | - Background is an independent `esds-background` object. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0058 | `docs/phase-3/background-and-effects-constraints.md#L9` | LIST_ATOM | - Composition is an ordered list of LayerDescriptors from the Effect Registry. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0059 | `docs/phase-3/background-and-effects-constraints.md#L10` | LIST_ATOM | - Core effect types (provider `esds.core`): solid, linear, radial, conic, and their repeating variants. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0060 | `docs/phase-3/background-and-effects-constraints.md#L11` | LIST_ATOM | - Higher-level compositions (Mesh, Aurora, Nebula, Prism, …) are assembled from primitives; they are not new CSS primitives and are not hard-coded into the core schema. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0061 | `docs/phase-3/background-and-effects-constraints.md#L12` | LIST_ATOM | - Each layer has: stable id, providerId, effectType, structured params, opacity, blendMode, order, priority, optional fallback. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0062 | `docs/phase-3/background-and-effects-constraints.md#L13` | LIST_ATOM | - Mandatory top-level `fallback` (solid or simple gradient). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0063 | `docs/phase-3/background-and-effects-constraints.md#L17` | LIST_ATOM | - No schema-level hard maximum of four layers. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0064 | `docs/phase-3/background-and-effects-constraints.md#L18` | LIST_ATOM | - Complexity is controlled at runtime by an adaptive budget (layer cost, stop count, blend complexity, device class). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0065 | `docs/phase-3/background-and-effects-constraints.md#L19` | LIST_ATOM | - On budget excess the engine simplifies deterministically (lowest priority first) while preserving contrast with the active palette. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0066 | `docs/phase-3/background-and-effects-constraints.md#L20` | LIST_ATOM | - Desktop and Android may use different default budgets; the same composition data is used. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0067 | `docs/phase-3/background-and-effects-constraints.md#L24` | LIST_ATOM | - No large base64 images as background. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0068 | `docs/phase-3/background-and-effects-constraints.md#L25` | LIST_ATOM | - No network-loaded background assets. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0069 | `docs/phase-3/background-and-effects-constraints.md#L26` | LIST_ATOM | - No heavy continuous animation. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0070 | `docs/phase-3/background-and-effects-constraints.md#L27` | LIST_ATOM | - Limit filter/shadow application on large areas (especially Android). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0071 | `docs/phase-3/background-and-effects-constraints.md#L28` | LIST_ATOM | - Deterministic: no random noise that changes on re-render. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0072 | `docs/phase-3/background-and-effects-constraints.md#L29` | LIST_ATOM | - No raw CSS strings or executable code from imported data (Effect Registry security contract). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0073 | `docs/phase-3/callout-mapping.md#L10` | TABLE_ROW | \\| Type \\| Common aliases \\| Visual intent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0074 | `docs/phase-3/callout-mapping.md#L12` | TABLE_ROW | \\| note \\| \\| neutral information \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0075 | `docs/phase-3/callout-mapping.md#L13` | TABLE_ROW | \\| abstract / summary \\| \\| summary \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0076 | `docs/phase-3/callout-mapping.md#L14` | TABLE_ROW | \\| info \\| \\| informational \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0077 | `docs/phase-3/callout-mapping.md#L15` | TABLE_ROW | \\| todo \\| \\| task \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0078 | `docs/phase-3/callout-mapping.md#L16` | TABLE_ROW | \\| tip / hint \\| \\| helpful tip \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0079 | `docs/phase-3/callout-mapping.md#L17` | TABLE_ROW | \\| success / check / done \\| \\| positive \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0080 | `docs/phase-3/callout-mapping.md#L18` | TABLE_ROW | \\| question / help / faq \\| \\| question \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0081 | `docs/phase-3/callout-mapping.md#L19` | TABLE_ROW | \\| warning / caution / attention \\| \\| warning \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0082 | `docs/phase-3/callout-mapping.md#L20` | TABLE_ROW | \\| failure / fail / missing \\| \\| negative \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0083 | `docs/phase-3/callout-mapping.md#L21` | TABLE_ROW | \\| danger / error \\| \\| strong negative \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0084 | `docs/phase-3/callout-mapping.md#L22` | TABLE_ROW | \\| bug \\| \\| defect \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0085 | `docs/phase-3/callout-mapping.md#L23` | TABLE_ROW | \\| example \\| \\| example \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0086 | `docs/phase-3/callout-mapping.md#L24` | TABLE_ROW | \\| quote / cite \\| \\| quotation \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0087 | `docs/phase-3/callout-mapping.md#L30` | LIST_ATOM | - Title color, body text color, surface background, optional left accent border. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0088 | `docs/phase-3/callout-mapping.md#L31` | LIST_ATOM | - Icon / fold state left intact (do not remove or replace Obsidian’s marker unless a safe CSS-only enhancement is proven). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0089 | `docs/phase-3/callout-mapping.md#L32` | LIST_ATOM | - Nested content (lists, code, tables) must remain readable and inherit correctly. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0090 | `docs/phase-3/callout-mapping.md#L33` | LIST_ATOM | - No Markdown rewriting. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0091 | `docs/phase-3/code-styling-and-syntax-tokens.md#L5` | LIST_ATOM | - Do not implement a custom language parser. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0092 | `docs/phase-3/code-styling-and-syntax-tokens.md#L6` | LIST_ATOM | - Prefer Obsidian / CodeMirror 6 built-in highlighting. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0093 | `docs/phase-3/code-styling-and-syntax-tokens.md#L7` | LIST_ATOM | - Reading View and Live Preview may differ in available tokens; document actual support. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0094 | `docs/phase-3/code-styling-and-syntax-tokens.md#L8` | LIST_ATOM | - Fallback: plain code colors if a token is unavailable. Content must never be hidden. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0095 | `docs/phase-3/code-styling-and-syntax-tokens.md#L13` | LIST_ATOM | - Distinct background, text color, optional border/radius. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0096 | `docs/phase-3/code-styling-and-syntax-tokens.md#L14` | LIST_ATOM | - Must not break line-height or wrapping. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0097 | `docs/phase-3/code-styling-and-syntax-tokens.md#L15` | LIST_ATOM | - Works inside headings, lists, tables, Callouts. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0098 | `docs/phase-3/code-styling-and-syntax-tokens.md#L18` | LIST_ATOM | - Surface, padding, radius, font, line-height. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0099 | `docs/phase-3/code-styling-and-syntax-tokens.md#L19` | LIST_ATOM | - Long-line horizontal scroll (never expand page width). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0100 | `docs/phase-3/code-styling-and-syntax-tokens.md#L20` | LIST_ATOM | - Language label (if present in DOM) styled consistently. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0101 | `docs/phase-3/code-styling-and-syntax-tokens.md#L21` | LIST_ATOM | - Empty and very long blocks handled. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0102 | `docs/phase-3/code-styling-and-syntax-tokens.md#L26` | LIST_ATOM | - default / plain | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0103 | `docs/phase-3/code-styling-and-syntax-tokens.md#L27` | LIST_ATOM | - comment | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0104 | `docs/phase-3/code-styling-and-syntax-tokens.md#L28` | LIST_ATOM | - keyword | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0105 | `docs/phase-3/code-styling-and-syntax-tokens.md#L29` | LIST_ATOM | - string | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0106 | `docs/phase-3/code-styling-and-syntax-tokens.md#L30` | LIST_ATOM | - number | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0107 | `docs/phase-3/code-styling-and-syntax-tokens.md#L31` | LIST_ATOM | - boolean / null | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0108 | `docs/phase-3/code-styling-and-syntax-tokens.md#L32` | LIST_ATOM | - function | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0109 | `docs/phase-3/code-styling-and-syntax-tokens.md#L33` | LIST_ATOM | - method | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0110 | `docs/phase-3/code-styling-and-syntax-tokens.md#L34` | LIST_ATOM | - variable / identifier | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0111 | `docs/phase-3/code-styling-and-syntax-tokens.md#L35` | LIST_ATOM | - property / attribute | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0112 | `docs/phase-3/code-styling-and-syntax-tokens.md#L36` | LIST_ATOM | - type / class / interface | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0113 | `docs/phase-3/code-styling-and-syntax-tokens.md#L37` | LIST_ATOM | - operator | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0114 | `docs/phase-3/code-styling-and-syntax-tokens.md#L38` | LIST_ATOM | - punctuation | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0115 | `docs/phase-3/code-styling-and-syntax-tokens.md#L39` | LIST_ATOM | - tag | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0116 | `docs/phase-3/code-styling-and-syntax-tokens.md#L40` | LIST_ATOM | - attribute-value | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0117 | `docs/phase-3/code-styling-and-syntax-tokens.md#L41` | LIST_ATOM | - regexp | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0118 | `docs/phase-3/code-styling-and-syntax-tokens.md#L42` | LIST_ATOM | - macro / decorator | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0119 | `docs/phase-3/code-styling-and-syntax-tokens.md#L43` | LIST_ATOM | - invalid / error | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0120 | `docs/phase-3/code-styling-and-syntax-tokens.md#L51` | LIST_ATOM | - Never execute note content. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0121 | `docs/phase-3/code-styling-and-syntax-tokens.md#L52` | LIST_ATOM | - Never fetch language packs from network. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0122 | `docs/phase-3/code-styling-and-syntax-tokens.md#L53` | LIST_ATOM | - No per-keystroke heavy work beyond what CodeMirror already does. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0123 | `docs/phase-3/mermaid-styling-contract.md#L5` | LIST_ATOM | - Style only the SVG/HTML produced by Obsidian’s built-in Mermaid renderer. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0124 | `docs/phase-3/mermaid-styling-contract.md#L6` | LIST_ATOM | - Do **not** register a competing Markdown processor for `mermaid`. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0125 | `docs/phase-3/mermaid-styling-contract.md#L7` | LIST_ATOM | - Do **not** call global `mermaid.initialize()` or replace the renderer. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0126 | `docs/phase-3/mermaid-styling-contract.md#L8` | LIST_ATOM | - Do **not** rewrite the source Mermaid code inside the note. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0127 | `docs/phase-3/mermaid-styling-contract.md#L12` | LIST_ATOM | - Diagram container / surface | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0128 | `docs/phase-3/mermaid-styling-contract.md#L13` | LIST_ATOM | - Background | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0129 | `docs/phase-3/mermaid-styling-contract.md#L14` | LIST_ATOM | - Text (general) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0130 | `docs/phase-3/mermaid-styling-contract.md#L15` | LIST_ATOM | - Node fill, node text, node border | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0131 | `docs/phase-3/mermaid-styling-contract.md#L16` | LIST_ATOM | - Edge / line (primary & secondary) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0132 | `docs/phase-3/mermaid-styling-contract.md#L17` | LIST_ATOM | - Arrow heads | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0133 | `docs/phase-3/mermaid-styling-contract.md#L18` | LIST_ATOM | - Edge labels | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0134 | `docs/phase-3/mermaid-styling-contract.md#L19` | LIST_ATOM | - Subgraph / cluster | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0135 | `docs/phase-3/mermaid-styling-contract.md#L20` | LIST_ATOM | - Accent / state (if exposed) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0136 | `docs/phase-3/mermaid-styling-contract.md#L27` | LIST_ATOM | - Prefer CSS custom properties and selectors on the rendered SVG. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0137 | `docs/phase-3/mermaid-styling-contract.md#L28` | LIST_ATOM | - Inline styles set by Mermaid may have higher specificity; document limitations. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0138 | `docs/phase-3/mermaid-styling-contract.md#L29` | LIST_ATOM | - Overflow and scaling on Android must remain usable. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0139 | `docs/phase-3/mermaid-styling-contract.md#L30` | LIST_ATOM | - Syntax errors in Mermaid source must not crash the note or the plugin. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0140 | `docs/phase-3/semantic-visual-mapping-v1.md#L9` | TABLE_ROW | \\| ID \\| Group \\| Approved semantic role \\| Visual intent / typical token direction \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0141 | `docs/phase-3/semantic-visual-mapping-v1.md#L11` | TABLE_ROW | \\| st-le \\| A — Language, lexicon, phonetics \\| Studied lexical unit \\| Distinct vocabulary accent; strong text emphasis \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0142 | `docs/phase-3/semantic-visual-mapping-v1.md#L12` | TABLE_ROW | \\| st-fo \\| A — Language, lexicon, phonetics \\| Foreign-language fragment \\| Distinct language-material text color \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0143 | `docs/phase-3/semantic-visual-mapping-v1.md#L13` | TABLE_ROW | \\| st-lt \\| A — Language, lexicon, phonetics \\| Letter, grapheme, or letter combination \\| High-visibility orthographic accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0144 | `docs/phase-3/semantic-visual-mapping-v1.md#L14` | TABLE_ROW | \\| st-so \\| A — Language, lexicon, phonetics \\| Sound or phonetic phenomenon \\| Phonetic/articulation accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0145 | `docs/phase-3/semantic-visual-mapping-v1.md#L15` | TABLE_ROW | \\| st-pr \\| A — Language, lexicon, phonetics \\| Pronunciation and phonetic transcription \\| IPA/pronunciation accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0146 | `docs/phase-3/semantic-visual-mapping-v1.md#L16` | TABLE_ROW | \\| st-tr \\| A — Language, lexicon, phonetics \\| Translation \\| Translation text accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0147 | `docs/phase-3/semantic-visual-mapping-v1.md#L17` | TABLE_ROW | \\| st-te \\| B — Terms, meaning, emphasis \\| Term \\| Terminology accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0148 | `docs/phase-3/semantic-visual-mapping-v1.md#L18` | TABLE_ROW | \\| st-mi \\| B — Terms, meaning, emphasis \\| Meaning and nuance \\| Meaning/interpretation accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0149 | `docs/phase-3/semantic-visual-mapping-v1.md#L19` | TABLE_ROW | \\| st-de \\| B — Terms, meaning, emphasis \\| Definition \\| Clear definition styling \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0150 | `docs/phase-3/semantic-visual-mapping-v1.md#L20` | TABLE_ROW | \\| st-fa \\| B — Terms, meaning, emphasis \\| Factual statement \\| Factual emphasis \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0151 | `docs/phase-3/semantic-visual-mapping-v1.md#L21` | TABLE_ROW | \\| st-im \\| B — Terms, meaning, emphasis \\| Critical information \\| Strong attention emphasis, not an error warning \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0152 | `docs/phase-3/semantic-visual-mapping-v1.md#L22` | TABLE_ROW | \\| st-no \\| B — Terms, meaning, emphasis \\| Note \\| Secondary/muted note styling \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0153 | `docs/phase-3/semantic-visual-mapping-v1.md#L23` | TABLE_ROW | \\| st-ac \\| B — Terms, meaning, emphasis \\| Semantic emphasis \\| High-visibility accent for a key fragment \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0154 | `docs/phase-3/semantic-visual-mapping-v1.md#L24` | TABLE_ROW | \\| st-qt \\| B — Terms, meaning, emphasis \\| Quoted fragment \\| Quote-specific accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0155 | `docs/phase-3/semantic-visual-mapping-v1.md#L25` | TABLE_ROW | \\| st-ar \\| C — Grammar and language forms \\| Article and related form \\| Article-specific grammar accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0156 | `docs/phase-3/semantic-visual-mapping-v1.md#L26` | TABLE_ROW | \\| st-ct \\| C — Grammar and language forms \\| Grammatical category \\| Grammar-category accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0157 | `docs/phase-3/semantic-visual-mapping-v1.md#L27` | TABLE_ROW | \\| st-pe \\| C — Grammar and language forms \\| Personal pronoun and its form \\| Pronoun-specific accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0158 | `docs/phase-3/semantic-visual-mapping-v1.md#L28` | TABLE_ROW | \\| st-ri \\| C — Grammar and language forms \\| Rule or regularity \\| Rule/grammar principle accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0159 | `docs/phase-3/semantic-visual-mapping-v1.md#L29` | TABLE_ROW | \\| st-co \\| D — Structure, relations, data \\| Comparison and contrast \\| Comparison accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0160 | `docs/phase-3/semantic-visual-mapping-v1.md#L30` | TABLE_ROW | \\| st-sc \\| D — Structure, relations, data \\| Schema or structural model \\| Structural/model accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0161 | `docs/phase-3/semantic-visual-mapping-v1.md#L31` | TABLE_ROW | \\| st-ca \\| D — Structure, relations, data \\| Classification of objects \\| Classification/category accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0162 | `docs/phase-3/semantic-visual-mapping-v1.md#L32` | TABLE_ROW | \\| st-nu \\| D — Structure, relations, data \\| Numeric value or data \\| Numeric accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0163 | `docs/phase-3/semantic-visual-mapping-v1.md#L33` | TABLE_ROW | \\| st-da \\| D — Structure, relations, data \\| Date and time \\| Temporal accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0164 | `docs/phase-3/semantic-visual-mapping-v1.md#L34` | TABLE_ROW | \\| st-ex \\| E — Learning, practice, feedback \\| Example \\| Example accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0165 | `docs/phase-3/semantic-visual-mapping-v1.md#L35` | TABLE_ROW | \\| st-wa \\| E — Learning, practice, feedback \\| Warning and typical mistake \\| Warning/error-prevention accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0166 | `docs/phase-3/semantic-visual-mapping-v1.md#L36` | TABLE_ROW | \\| st-qu \\| E — Learning, practice, feedback \\| Question \\| Question/prompt accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0167 | `docs/phase-3/semantic-visual-mapping-v1.md#L37` | TABLE_ROW | \\| st-td \\| E — Learning, practice, feedback \\| Task or learning action \\| Task/action accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0168 | `docs/phase-3/semantic-visual-mapping-v1.md#L38` | TABLE_ROW | \\| st-rs \\| E — Learning, practice, feedback \\| Result or answer \\| Result/answer accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0169 | `docs/phase-3/semantic-visual-mapping-v1.md#L39` | TABLE_ROW | \\| st-ev \\| E — Learning, practice, feedback \\| Evaluation or checking criterion \\| Evaluation/feedback accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0170 | `docs/phase-3/semantic-visual-mapping-v1.md#L40` | TABLE_ROW | \\| st-su \\| E — Learning, practice, feedback \\| Final conclusion and summary \\| Summary/conclusion accent \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0171 | `docs/phase-3/semantic-visual-mapping-v1.md#L44` | LIST_ATOM | - Use the approved Stage-2 definitions and exclusions when deciding whether a fragment receives an ID. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0172 | `docs/phase-3/semantic-visual-mapping-v1.md#L45` | LIST_ATOM | - Prefer the most specific role; do not assign multiple IDs merely to intensify appearance. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0173 | `docs/phase-3/semantic-visual-mapping-v1.md#L46` | LIST_ATOM | - st-qt is a semantic quoted fragment; Markdown blockquote is a structural element. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0174 | `docs/phase-3/semantic-visual-mapping-v1.md#L47` | LIST_ATOM | - Headings, code, tables, lists, links, and standard Obsidian Callouts are structural slots, not additional semantic IDs. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0175 | `docs/phase-3/semantic-visual-mapping-v1.md#L48` | LIST_ATOM | - The old IDs st-df, st-sy, st-ph, st-gr, and st-an are not part of the current catalog and must not appear in valid palettes or implementation contracts. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0176 | `docs/phase-3/semantic-visual-mapping-v1.md#L49` | LIST_ATOM | - Exact colors remain palette-specific. Contrast is checked against the paired independent Background object. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0177 | `docs/phase-3/semantic-visual-mapping-v1.md#L50` | LIST_ATOM | - Unknown IDs must be rejected by palette validation; they must never be silently remapped. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0178 | `docs/phase-3/structural-slots-specification.md#L7` | LIST_ATOM | 1. **Typography** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0179 | `docs/phase-3/structural-slots-specification.md#L8` | LIST_ATOM | - Paragraph / body text | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0180 | `docs/phase-3/structural-slots-specification.md#L9` | LIST_ATOM | - Muted / secondary text | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0181 | `docs/phase-3/structural-slots-specification.md#L10` | LIST_ATOM | - H1–H6 (size, weight, color, spacing, wrap behavior) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0182 | `docs/phase-3/structural-slots-specification.md#L12` | LIST_ATOM | 2. **Code** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0183 | `docs/phase-3/structural-slots-specification.md#L13` | LIST_ATOM | - Inline code | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0184 | `docs/phase-3/structural-slots-specification.md#L14` | LIST_ATOM | - Fenced code blocks (with/without language) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0185 | `docs/phase-3/structural-slots-specification.md#L15` | LIST_ATOM | - Indented code blocks | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0186 | `docs/phase-3/structural-slots-specification.md#L16` | LIST_ATOM | - Syntax token roles (see dedicated document) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0187 | `docs/phase-3/structural-slots-specification.md#L18` | LIST_ATOM | 3. **Mermaid** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0188 | `docs/phase-3/structural-slots-specification.md#L19` | LIST_ATOM | - Container, nodes, edges, labels, subgraphs (see mermaid-styling-contract.md) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0189 | `docs/phase-3/structural-slots-specification.md#L21` | LIST_ATOM | 4. **Tables** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0190 | `docs/phase-3/structural-slots-specification.md#L22` | LIST_ATOM | - Overall table surface (transparent or subtle) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0191 | `docs/phase-3/structural-slots-specification.md#L23` | LIST_ATOM | - Header text vs body text | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0192 | `docs/phase-3/structural-slots-specification.md#L24` | LIST_ATOM | - **Prohibited:** background fill of individual cells, rows or columns | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0193 | `docs/phase-3/structural-slots-specification.md#L25` | LIST_ATOM | - Horizontal scroll on narrow viewports | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0194 | `docs/phase-3/structural-slots-specification.md#L27` | LIST_ATOM | 5. **Lists & tasks** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0195 | `docs/phase-3/structural-slots-specification.md#L28` | LIST_ATOM | - Unordered / ordered / nested | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0196 | `docs/phase-3/structural-slots-specification.md#L29` | LIST_ATOM | - Checkbox checked / unchecked | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0197 | `docs/phase-3/structural-slots-specification.md#L31` | LIST_ATOM | 6. **Blockquote** (Markdown) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0198 | `docs/phase-3/structural-slots-specification.md#L32` | LIST_ATOM | - Distinct from semantic `st-qt` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0199 | `docs/phase-3/structural-slots-specification.md#L34` | LIST_ATOM | 7. **Links** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0200 | `docs/phase-3/structural-slots-specification.md#L35` | LIST_ATOM | - Default, visited (if detectable), hover/focus states | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0201 | `docs/phase-3/structural-slots-specification.md#L37` | LIST_ATOM | 8. **Math** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0202 | `docs/phase-3/structural-slots-specification.md#L38` | LIST_ATOM | - Inline and block (KaTeX/MathJax output styling within safe limits) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0203 | `docs/phase-3/structural-slots-specification.md#L40` | LIST_ATOM | 9. **Images & captions** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0204 | `docs/phase-3/structural-slots-specification.md#L42` | LIST_ATOM | 10. **Horizontal rules** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0205 | `docs/phase-3/structural-slots-specification.md#L44` | LIST_ATOM | 11. **Standard Obsidian Callouts** (see callout-mapping.md) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0206 | `docs/phase-3/structural-slots-specification.md#L46` | LIST_ATOM | 12. **Nested combinations** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0207 | `docs/phase-3/structural-slots-specification.md#L47` | LIST_ATOM | - Code inside Callout, list inside Callout, table inside Callout, etc. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0208 | `docs/phase-3/structural-slots-specification.md#L49` | LIST_ATOM | 13. **Unknown / unsupported** | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0209 | `docs/phase-3/structural-slots-specification.md#L50` | LIST_ATOM | - Graceful degradation; content remains readable. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0210 | `docs/phase-3/token-dictionary.md#L9` | LIST_ATOM | - `color.text.primary` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0211 | `docs/phase-3/token-dictionary.md#L10` | LIST_ATOM | - `color.text.secondary` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0212 | `docs/phase-3/token-dictionary.md#L11` | LIST_ATOM | - `color.text.muted` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0213 | `docs/phase-3/token-dictionary.md#L12` | LIST_ATOM | - `color.bg.note` (resolved from the active independent Background object; not from the palette) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0214 | `docs/phase-3/token-dictionary.md#L13` | LIST_ATOM | - `color.surface.block` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0215 | `docs/phase-3/token-dictionary.md#L14` | LIST_ATOM | - `color.surface.code` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0216 | `docs/phase-3/token-dictionary.md#L15` | LIST_ATOM | - `color.surface.callout` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0217 | `docs/phase-3/token-dictionary.md#L16` | LIST_ATOM | - `color.border.default` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0218 | `docs/phase-3/token-dictionary.md#L17` | LIST_ATOM | - `color.accent.warning` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0219 | `docs/phase-3/token-dictionary.md#L18` | LIST_ATOM | - `color.accent.success` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0220 | `docs/phase-3/token-dictionary.md#L19` | LIST_ATOM | - … (full set in schema) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0221 | `docs/phase-3/token-dictionary.md#L22` | LIST_ATOM | - `slot.heading.h1.size` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0222 | `docs/phase-3/token-dictionary.md#L23` | LIST_ATOM | - `slot.heading.h1.weight` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0223 | `docs/phase-3/token-dictionary.md#L24` | LIST_ATOM | - `slot.code.inline.bg` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0224 | `docs/phase-3/token-dictionary.md#L25` | LIST_ATOM | - `slot.code.syntax.keyword` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0225 | `docs/phase-3/token-dictionary.md#L26` | LIST_ATOM | - `slot.mermaid.node.fill` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0226 | `docs/phase-3/token-dictionary.md#L27` | LIST_ATOM | - `slot.callout.note.bg` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0227 | `docs/phase-3/token-dictionary.md#L28` | LIST_ATOM | - etc. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0228 | `docs/phase-3/token-dictionary.md#L32` | TABLE_ROW | \\| Token path \\| CSS custom property \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0229 | `docs/phase-3/token-dictionary.md#L34` | TABLE_ROW | \\| color.text.primary \\| `--esds-text-primary` \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0230 | `docs/phase-3/token-dictionary.md#L35` | TABLE_ROW | \\| color.bg.note \\| `--esds-bg-note` \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0231 | `docs/phase-3/token-dictionary.md#L36` | TABLE_ROW | \\| color.surface.block \\| `--esds-surface-block` \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0232 | `docs/phase-3/token-dictionary.md#L37` | TABLE_ROW | \\| slot.code.syntax.keyword \\| `--esds-code-keyword` \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0233 | `docs/phase-3/token-dictionary.md#L38` | TABLE_ROW | \\| … \\| `--esds-*` \\| | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0234 | `docs/phase-3/visual-requirements-catalogue.md#L6` | NORMATIVE_LINE | All 30 approved IDs must have a visual role (text, surface, accent, marker). See semantic-visual-mapping-v1.md. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0235 | `docs/phase-3/visual-requirements-catalogue.md#L9` | LIST_ATOM | - H1–H6, body, muted | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0236 | `docs/phase-3/visual-requirements-catalogue.md#L10` | LIST_ATOM | - Inline code, fenced code, indented code, syntax tokens | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0237 | `docs/phase-3/visual-requirements-catalogue.md#L11` | LIST_ATOM | - Mermaid diagrams | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0238 | `docs/phase-3/visual-requirements-catalogue.md#L12` | LIST_ATOM | - Tables (no cell fills) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0239 | `docs/phase-3/visual-requirements-catalogue.md#L13` | LIST_ATOM | - Lists, tasks/checkboxes | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0240 | `docs/phase-3/visual-requirements-catalogue.md#L14` | LIST_ATOM | - Blockquote | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0241 | `docs/phase-3/visual-requirements-catalogue.md#L15` | LIST_ATOM | - Links | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0242 | `docs/phase-3/visual-requirements-catalogue.md#L16` | LIST_ATOM | - Math (inline/block) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0243 | `docs/phase-3/visual-requirements-catalogue.md#L17` | LIST_ATOM | - Images + captions | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0244 | `docs/phase-3/visual-requirements-catalogue.md#L18` | LIST_ATOM | - Horizontal rules | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0245 | `docs/phase-3/visual-requirements-catalogue.md#L19` | LIST_ATOM | - Standard Callouts | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0246 | `docs/phase-3/visual-requirements-catalogue.md#L20` | LIST_ATOM | - Nested combinations | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0247 | `docs/phase-3/visual-requirements-catalogue.md#L23` | LIST_ATOM | - Four color layers + mandatory fallback | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0248 | `docs/phase-3/visual-requirements-catalogue.md#L24` | LIST_ATOM | - Distinct identity per palette | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0249 | `docs/phase-3/visual-requirements-catalogue.md#L25` | LIST_ATOM | - Android simplified fallback | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0250 | `docs/phase-3/visual-requirements-catalogue.md#L28` | LIST_ATOM | - Theme invariance | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0251 | `docs/phase-3/visual-requirements-catalogue.md#L29` | LIST_ATOM | - WCAG 2.2 AA contrast | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0252 | `docs/phase-3/visual-requirements-catalogue.md#L30` | LIST_ATOM | - Scoped CSS | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0253 | `docs/phase-3/visual-requirements-catalogue.md#L31` | LIST_ATOM | - No Markdown mutation | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0254 | `docs/phase-3/visual-requirements-catalogue.md#L32` | LIST_ATOM | - Performance on Android | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0255 | `docs/phase-3/visual-requirements-catalogue.md#L33` | LIST_ATOM | - Safe Mermaid and Callout integration | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0256 | `docs/phase-3/palette-schema-v1.md#L39` | LIST_ATOM | - `#RRGGBB` or `#RRGGBBAA` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0257 | `docs/phase-3/palette-schema-v1.md#L40` | LIST_ATOM | - `rgba(r,g,b,a)` with r/g/b 0-255, a 0-1 | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0258 | `docs/phase-3/palette-schema-v1.md#L41` | LIST_ATOM | - named token reference `"$token.path"` (resolved inside the same palette) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0259 | `docs/phase-3/palette-schema-v1.md#L61` | LIST_ATOM | - `layers` length 1–4, ordered back → front. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0260 | `docs/phase-3/palette-schema-v1.md#L62` | LIST_ATOM | - `fallback` mandatory; used on constrained devices or when layers cannot be rendered. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0261 | `docs/phase-3/palette-schema-v1.md#L66` | LIST_ATOM | - `text.primary`, `text.secondary`, `text.muted` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0262 | `docs/phase-3/palette-schema-v1.md#L67` | LIST_ATOM | - `heading.h1` … `heading.h6` (size, weight, lineHeight, color, margin) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0263 | `docs/phase-3/palette-schema-v1.md#L68` | LIST_ATOM | - Font family stacks must include system fallbacks; no remote font loading. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0264 | `docs/phase-3/palette-schema-v1.md#L80` | LIST_ATOM | - `textColor` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0265 | `docs/phase-3/palette-schema-v1.md#L81` | LIST_ATOM | - `surface` (reference or inline) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0266 | `docs/phase-3/palette-schema-v1.md#L82` | LIST_ATOM | - `accent` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0267 | `docs/phase-3/palette-schema-v1.md#L83` | LIST_ATOM | - `marker` (optional decorative cue) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0268 | `docs/phase-3/palette-schema-v1.md#L84` | LIST_ATOM | - inheritance from a base role is explicit, never magical. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0269 | `docs/phase-3/palette-schema-v1.md#L116` | LIST_ATOM | - Required fields present. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0270 | `docs/phase-3/palette-schema-v1.md#L117` | LIST_ATOM | - Colors parseable and within allowed formats. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0271 | `docs/phase-3/palette-schema-v1.md#L118` | LIST_ATOM | - Layer count between 1 and 4 inclusive (0 and >4 rejected). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0272 | `docs/phase-3/palette-schema-v1.md#L119` | LIST_ATOM | - All 30 semantic IDs present or explicitly inherit. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0273 | `docs/phase-3/palette-schema-v1.md#L120` | LIST_ATOM | - Contrast pairs (defined in accessibility section) meet WCAG 2.2 AA or documented exception. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0274 | `docs/phase-3/palette-schema-v1.md#L121` | LIST_ATOM | - No raw CSS strings that could inject selectors or properties outside the token model. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0275 | `docs/phase-3/palette-schema-v1.md#L126` | LIST_ATOM | - `valid-minimal.json` (1 layer) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0276 | `docs/phase-3/palette-schema-v1.md#L127` | LIST_ATOM | - `valid-four-layers.json` (4 layers) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0277 | `docs/phase-3/palette-schema-v1.md#L128` | LIST_ATOM | - `invalid-zero-layers.json` (0 layers — rejected) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0278 | `docs/phase-3/palette-schema-v1.md#L129` | LIST_ATOM | - `invalid-too-many-layers.json` (>4 layers — rejected) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0279 | `docs/phase-3/palette-schema-v1.md#L130` | LIST_ATOM | - `invalid-bad-color.json` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0280 | `docs/phase-3/schemas/palette-schema-v2.md#L41` | LIST_ATOM | - `background` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0281 | `docs/phase-3/schemas/palette-schema-v2.md#L42` | LIST_ATOM | - `background.layers` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0282 | `docs/phase-3/schemas/palette-schema-v2.md#L43` | LIST_ATOM | - `backgroundId` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0283 | `docs/phase-3/schemas/palette-schema-v2.md#L44` | LIST_ATOM | - any field that makes the palette depend on a concrete background object | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0284 | `docs/phase-3/schemas/palette-schema-v2.md#L49` | LIST_ATOM | - `#RRGGBB` / `#RRGGBBAA` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0285 | `docs/phase-3/schemas/palette-schema-v2.md#L50` | LIST_ATOM | - `rgba(r,g,b,a)` with numeric channels | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0286 | `docs/phase-3/schemas/palette-schema-v2.md#L51` | LIST_ATOM | - internal token reference `"$token.path"` resolved inside the same palette | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0287 | `docs/phase-3/schemas/palette-schema-v2.md#L54` | LIST_ATOM | - arbitrary CSS colour functions | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0288 | `docs/phase-3/schemas/palette-schema-v2.md#L55` | LIST_ATOM | - `var(--obsidian-*)` or any theme CSS variable | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0289 | `docs/phase-3/schemas/palette-schema-v2.md#L56` | LIST_ATOM | - raw CSS fragments | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0290 | `docs/phase-3/schemas/palette-schema-v2.md#L72` | LIST_ATOM | - Unknown major schemaVersion → reject | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0291 | `docs/phase-3/schemas/palette-schema-v2.md#L73` | LIST_ATOM | - Unknown optional fields of compatible minor → ignore with warning | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0292 | `docs/phase-3/schemas/palette-schema-v2.md#L74` | LIST_ATOM | - Presence of any forbidden background-related field → reject (or migrate via migration tool) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0293 | `docs/phase-3/schemas/palette-schema-v2.md#L75` | LIST_ATOM | - All colours must pass contrast rules against the *paired* background (checked at composition time, not inside the palette alone) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0294 | `docs/phase-3/schemas/palette-schema-v2.md#L79` | NORMATIVE_LINE | Legacy palettes that contain `background` MUST be processed by the migrator: | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0295 | `docs/phase-3/schemas/palette-schema-v2.md#L80` | LIST_ATOM | 1. Extract `background` into a new standalone `esds-background` object. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0296 | `docs/phase-3/schemas/palette-schema-v2.md#L81` | LIST_ATOM | 2. Remove the field from the palette. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0297 | `docs/phase-3/schemas/palette-schema-v2.md#L82` | LIST_ATOM | 3. Raise schemaVersion to 2.0. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0298 | `docs/phase-3/schemas/palette-schema-v2.md#L83` | LIST_ATOM | 4. Preserve original id / name where possible; assign new background id. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0299 | `docs/phase-3/schemas/background-schema-v1.md#L54` | LIST_ATOM | - `order` defines paint order (higher = closer to user, matching CSS multiple-background convention). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0300 | `docs/phase-3/schemas/background-schema-v1.md#L55` | LIST_ATOM | - `priority` is used by the runtime budget simplifier (lower priority dropped first). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0301 | `docs/phase-3/schemas/background-schema-v1.md#L56` | LIST_ATOM | - No raw CSS strings. No executable code. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0302 | `docs/phase-3/schemas/background-schema-v1.md#L62` | LIST_ATOM | - linear / repeating-linear | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0303 | `docs/phase-3/schemas/background-schema-v1.md#L63` | LIST_ATOM | - radial / repeating-radial | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0304 | `docs/phase-3/schemas/background-schema-v1.md#L64` | LIST_ATOM | - conic / repeating-conic | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0305 | `docs/phase-3/schemas/background-schema-v1.md#L65` | LIST_ATOM | - solid | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0306 | `docs/phase-3/schemas/background-schema-v1.md#L68` | LIST_ATOM | - stops: array of `{ "color": "...", "position": number }` | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0307 | `docs/phase-3/schemas/background-schema-v1.md#L69` | LIST_ATOM | - angleDeg / fromAngleDeg | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0308 | `docs/phase-3/schemas/background-schema-v1.md#L70` | LIST_ATOM | - position (normalized x/y) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0309 | `docs/phase-3/schemas/background-schema-v1.md#L71` | LIST_ATOM | - shape (circle \\| ellipse) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0310 | `docs/phase-3/schemas/background-schema-v1.md#L72` | LIST_ATOM | - opacity, blendMode, order, priority, fallback | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0311 | `docs/phase-3/schemas/background-schema-v1.md#L83` | NORMATIVE_LINE | Background MUST NOT contain: | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0312 | `docs/phase-3/schemas/background-schema-v1.md#L84` | LIST_ATOM | - semanticRoles | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0313 | `docs/phase-3/schemas/background-schema-v1.md#L85` | LIST_ATOM | - typography | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0314 | `docs/phase-3/schemas/background-schema-v1.md#L86` | LIST_ATOM | - callout styles | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0315 | `docs/phase-3/schemas/background-schema-v1.md#L87` | LIST_ATOM | - table cell/row/column fills | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0316 | `docs/phase-3/schemas/background-schema-v1.md#L88` | LIST_ATOM | - any dependency on a concrete palette id (pairing is done at application time) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0317 | `docs/phase-3/schemas/background-schema-v1.md#L92` | LIST_ATOM | - Unknown major schemaVersion → reject | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0318 | `docs/phase-3/schemas/background-schema-v1.md#L93` | LIST_ATOM | - Unknown providerId / major apiVersion → mark composition unsupported or apply fallback | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0319 | `docs/phase-3/schemas/background-schema-v1.md#L94` | LIST_ATOM | - Missing fallback → reject | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0320 | `docs/phase-3/schemas/background-schema-v1.md#L95` | LIST_ATOM | - Raw CSS or script → reject (security) | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0321 | `docs/phase-3/schemas/background-schema-v1.md#L99` | NORMATIVE_LINE | Renderer applies adaptive budget (ADR-009). Same data may render differently on Desktop vs Android; visual identity and contrast with the active palette must be preserved as far as the budget allows. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0322 | `docs/phase-3/stage-4-adapter-contract.md#L9` | LIST_ATOM | 1. Active palette object (validated against schema v1). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0323 | `docs/phase-3/stage-4-adapter-contract.md#L10` | LIST_ATOM | 2. Semantic markup already present in the note (the 30 class IDs). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0324 | `docs/phase-3/stage-4-adapter-contract.md#L11` | LIST_ATOM | 3. Structural DOM context (Reading View HTML or Live Preview CodeMirror state). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0325 | `docs/phase-3/stage-4-adapter-contract.md#L15` | LIST_ATOM | - Scoped CSS custom properties (`--esds-*`) and/or CSS classes applied only inside ESDS-managed containers. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0326 | `docs/phase-3/stage-4-adapter-contract.md#L16` | LIST_ATOM | - Optional CodeMirror decorations for Live Preview. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0327 | `docs/phase-3/stage-4-adapter-contract.md#L17` | LIST_ATOM | - **Never** modification of the underlying Markdown source or frontmatter. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0328 | `docs/phase-3/stage-4-adapter-contract.md#L21` | LIST_ATOM | 1. Plugin load → prepare adapters. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0329 | `docs/phase-3/stage-4-adapter-contract.md#L22` | LIST_ATOM | 2. Palette activation / change → compute token values → apply to open notes → clear previous values. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0330 | `docs/phase-3/stage-4-adapter-contract.md#L23` | LIST_ATOM | 3. Note open / become active → apply current palette. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0331 | `docs/phase-3/stage-4-adapter-contract.md#L24` | LIST_ATOM | 4. View mode switch (Reading ↔ Live Preview) → re-apply via correct adapter. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0332 | `docs/phase-3/stage-4-adapter-contract.md#L25` | LIST_ATOM | 5. Note close / plugin unload → full cleanup of styles, listeners, decorations. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0333 | `docs/phase-3/stage-4-adapter-contract.md#L26` | LIST_ATOM | 6. Failure / invalid palette → safe fallback (readable default, no crash). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0334 | `docs/phase-3/stage-4-adapter-contract.md#L30` | LIST_ATOM | - **ReadingViewAdapter**: post-processor or equivalent official API. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0335 | `docs/phase-3/stage-4-adapter-contract.md#L31` | LIST_ATOM | - **LivePreviewAdapter**: CodeMirror 6 extension / decoration set. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0336 | `docs/phase-3/stage-4-adapter-contract.md#L32` | LIST_ATOM | - Shared pure functions: palette → token map, token map → CSS variable declarations. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0337 | `docs/phase-3/stage-4-adapter-contract.md#L36` | LIST_ATOM | - Palette switch on a typical educational note < 100 ms perceived. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0338 | `docs/phase-3/stage-4-adapter-contract.md#L37` | LIST_ATOM | - No jank while typing in Live Preview. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0339 | `docs/phase-3/stage-4-adapter-contract.md#L38` | LIST_ATOM | - Memory: no unbounded accumulation of style elements or observers. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0340 | `docs/phase-3/stage-4-adapter-contract.md#L42` | LIST_ATOM | - Optional debug flag to log applied palette id, schema version, and any fallback activations. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0341 | `docs/phase-3/stage-4-adapter-contract.md#L43` | LIST_ATOM | - Never log note content. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0342 | `docs/phase-3/stage-4-adapter-contract.md#L47` | LIST_ATOM | 1. Pure palette validator + token resolver (unit-testable). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0343 | `docs/phase-3/stage-4-adapter-contract.md#L48` | LIST_ATOM | 2. CSS variable applicator with clean remove. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0344 | `docs/phase-3/stage-4-adapter-contract.md#L49` | LIST_ATOM | 3. Reading View adapter. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0345 | `docs/phase-3/stage-4-adapter-contract.md#L50` | LIST_ATOM | 4. Live Preview adapter. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0346 | `docs/phase-3/stage-4-adapter-contract.md#L51` | LIST_ATOM | 5. Mermaid & Callout post-style hooks (within safe CSS). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0347 | `docs/phase-3/stage-4-adapter-contract.md#L52` | LIST_ATOM | 6. Theme-invariance automated or manual test suite. | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0348 | `docs/phase-3/stage-4-adapter-contract.md#L53` | LIST_ATOM | 7. Android performance pass with runtime-budget simplification and mandatory fallback (ADR-009). | PENDING W1-B trace | NOT VERIFIED |
| S3-SCHEMA-0349 | `docs/phase-3/stage-4-adapter-contract.md#L54` | LIST_ATOM | 8. Integration tests against the visual fixtures produced in Stage 3. | PENDING W1-B trace | NOT VERIFIED |

Source presence and schema approval do not prove implementation conformance. No product code or data was changed; no tests/builds were run.