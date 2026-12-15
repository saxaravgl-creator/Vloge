# 2ESDS Block 12 — Desktop viewport and keyboard UI E2E

**Date:** 2026-12-15  
**Status:** CLOSED — PR, exact-head gates and canonical post-merge gates PASS  
**Product repository:** [MyFajr/2esds](https://github.com/MyFajr/2esds)  
**Work branch:** work/stage1-7-block12-desktop-viewport-keyboard-e2e-2026-12-15  
**PR:** [#60](https://github.com/MyFajr/2esds/pull/60)  
**Final PR head:** 26333d403aa5117ddba7436f60743baa973629d9  
**Canonical merge SHA:** b8dae84acb56746017a3b6bf2d3a879f20883ab3

## 1. Objective

Extend the browser E2E matrix from the existing mobile-width scenario to tablet and desktop-sized viewports, and exercise bottom-navigation keyboard behavior through Chrome DevTools input events. Keep desktop-sized Chromium evidence strictly separate from native Obsidian Desktop testing.

## 2. Changes

Three files changed in PR #60; no production plugin runtime, host adapter or installed-package source behavior changed.

- tests/browser/e2e-entry.ts: apply the same UI_ROOT_CLASS and data-esds-ui root marker that EsdsMainView.onOpen applies, so the renderer is exercised with the production ItemView root contract.
- scripts/browser-e2e.mjs: add viewport assertions, screenshots, structured JSON evidence and Tab / Shift+Tab / Enter CDP keyboard events.
- docs/testing/strategy.md: document the matrix and its evidence boundary.

## 3. Viewport results

All three viewport contracts PASS. Each verifies the expected viewport dimensions, exactly five bottom-navigation controls, no root or navigation horizontal overflow, buttons contained within navigation, navigation inside the viewport and a minimum target height of at least 44 px.

| Viewport | Root width / scroll width | Nav width / scroll width | Minimum button height | Nav bottom | Result |
|---|---:|---:|---:|---:|---|
| Tablet portrait 768×1024 | 737 / 737 px | 737 / 737 px | 52.9375 px | 1009 px | PASS |
| Compact desktop 1024×768 | 993 / 993 px | 993 / 993 px | 52.9375 px | 753 px | PASS |
| Wide desktop 1440×900 | 1409 / 1409 px | 1409 / 1409 px | 52.9375 px | 885 px | PASS |

## 4. Keyboard results

- Tab moved focus from Palettes to Backgrounds: PASS.
- The focused navigation control matched :focus-visible: PASS.
- Computed visible outline width: 2 px.
- Shift+Tab returned focus to Palettes: PASS.
- Enter activated Backgrounds: PASS.

The CDP Enter keyDown event includes the Enter character payload. The first run exposed a missing activation and was corrected before the final exact-SHA validation.

## 5. Browser E2E

The full Chromium browser E2E result contains 54 successful check entries and errors=[]. This includes the existing mobile-width journey plus the new desktop viewport and keyboard matrix. The canonical post-merge browser artifact was downloaded and inspected; it includes the main screenshot, one screenshot for each of the three viewports, and the structured result JSON.

## 6. CI and Package gates

### PR-head exact SHA 26333d403aa5117ddba7436f60743baa973629d9

- CI [#1316](https://github.com/MyFajr/2esds/actions/runs/49610405953): PASS — TypeScript, ESLint, Prettier, 105/105 test files, 1177/1177 tests, production build, package validation and Chromium browser UI E2E.
- Package [#594](https://github.com/MyFajr/2esds/actions/runs/49610405983): PASS — quality gate, manifest/version consistency, exact four-file plugin inventory, reproducible build, SHA-256, ZIP structure/integrity and package artifact.
- Browser evidence artifact [16912103682](https://github.com/MyFajr/2esds/actions/runs/49610405953/artifacts/16912103682).

### Canonical post-merge SHA b8dae84acb56746017a3b6bf2d3a879f20883ab3

- CI [#1317](https://github.com/MyFajr/2esds/actions/runs/49610750670): PASS — TypeScript, ESLint, Prettier, 105/105 test files, 1177/1177 tests, production build, package validation and Chromium browser UI E2E.
- Package [#595](https://github.com/MyFajr/2esds/actions/runs/49610750726): PASS — quality gate, manifest/version, exact inventory, source/build reproducibility, SHA-256, ZIP structure and ZIP entry comparison.
- Canonical browser evidence artifact [16912448403](https://github.com/MyFajr/2esds/actions/runs/49610750670/artifacts/16912448403), 895,954 bytes.
- Canonical package artifact [16914765480](https://github.com/MyFajr/2esds/actions/runs/49610750726/artifacts/16914765480), 465,033 bytes.
- Extracted installable file: [2ESDS-Android-install-0.1.3.zip](sandbox:/mnt/data/2ESDS-Android-install-0.1.3.zip); ZIP integrity check PASS, six entries verified; SHA-256: 4c3dbbbb75429dbf5f8907aa6ee7fd5053ade11256aa7553044c80451e1946e3.
- The package validation log reports 2esds@0.1.3 and minApp 1.5.0. Plugin version remains 0.1.3.

## 7. Merge and canonical branch reconciliation

PR #60 was marked ready and squash-merged. GitHub reports the PR closed/merged with merge SHA b8dae84acb56746017a3b6bf2d3a879f20883ab3. A post-merge comparison of that SHA with delivery/android-installable returned identical, ahead_by=0 and behind_by=0.

## 8. Evidence limits / not verified

This block proves desktop-sized Chromium rendering and CDP keyboard input only. It does not launch Obsidian Desktop and does not verify native Obsidian ItemView lifecycle, native Modal/file picker behavior, actual Obsidian focus/keyboard handling, physical keyboard behavior, or Android device runtime. Those remain NOT VERIFIED. Stage 1–7 remains NOT CERTIFIED overall.

## 9. Final disposition

**Block 12 CLOSED.** PR #60 merged; PR-head and canonical post-merge CI/Package all PASS on the exact respective SHAs. The canonical branch is identical to merge SHA b8dae84acb56746017a3b6bf2d3a879f20883ab3. No product runtime changes and no version increment were made.