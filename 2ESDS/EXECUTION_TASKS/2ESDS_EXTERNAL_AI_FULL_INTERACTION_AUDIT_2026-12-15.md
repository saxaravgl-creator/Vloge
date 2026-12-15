# 2ESDS — Independent External AI Full Interaction Audit

**Status:** READY FOR EXTERNAL EXECUTION  
**Task type:** Independent QA / verification only  
**Intended executor:** Grok or another AI agent with GitHub access and the ability to run desktop/mobile test tooling  
**Created:** 2026-12-15

## 1. Objective

Perform an independent, evidence-backed end-to-end audit of the 2ESDS Obsidian plugin. The goal is to verify the actual user experience, not merely confirm that source handlers exist or that unit tests pass.

Enumerate and exercise every user-accessible interactive control and complete user journey: buttons, icons, tabs, menus, context menus, commands, settings, dialogs, modals, confirmations, notices/toasts, import/export flows, cancellation and error recovery. Include nested controls inside popups and modal windows.

Do not claim full verification unless the audit contains a control-by-control matrix and execution evidence.

## 2. Authoritative source

- Product repository: https://github.com/MyFajr/2esds
- Branch: `delivery/android-installable`
- Baseline source commit: `de67e31a849c3b300456ea8f4aa4dec323910466`
- Product version at baseline: `0.1.3`
- Minimum Obsidian version declared by manifest: `1.5.0`
- Current testing strategy: https://github.com/MyFajr/2esds/blob/delivery/android-installable/docs/testing/strategy.md

Before testing, fetch the branch and verify its current HEAD. Prefer the stated immutable SHA for reproducibility. If the branch has moved, record both the requested baseline and the tested SHA; do not silently substitute one for the other.

The existing project strategy explicitly distinguishes unit/integration/DOM tests from real Obsidian host integration and physical-device smoke tests. Existing Chromium browser E2E is not proof of native Obsidian behavior.

## 3. Mandatory safety and change-control rules

1. Use a disposable Obsidian profile and a newly created test vault. Never open, inspect, modify or upload the owner's personal vault, notes, settings, plugin data or device contents.
2. Do not request private vault data, passwords, tokens, account credentials or screenshots containing personal information.
3. This is a QA-only assignment. Do not change production behavior, version numbers, manifests, release tags or the canonical product branch. Do not merge or publish code.
4. If a test harness or test-only helper must be added, isolate it on a clearly named QA branch and report every changed file. Keep product-source changes out of that branch.
5. Never mark an unavailable surface as PASS. Use exactly one of: PASS, FAIL, BLOCKED, NOT TESTED, or NOT APPLICABLE, with a reason.
6. Do not rely on source inspection alone. A registered callback or visible button is not proof that the user journey works.
7. Do not ask the owner to perform a long manual checklist. Automate as much as possible and clearly isolate any steps that genuinely require a physical device or owner participation.

## 4. Tooling approach

First inspect the repository's existing tests and CI so that existing coverage is reused rather than duplicated.

**Preferred Obsidian-specific E2E option:** WebdriverIO's Obsidian Plugin Testing Service:
https://webdriver.io/docs/wdio-obsidian-service

Evaluate its current compatibility with this project's Electron/Obsidian versions and Android target. Its documented capabilities include launching Obsidian, working with isolated vaults, testing multiple Obsidian versions/platforms and running tests in CI. Confirm the actual supported configuration before relying on it.

**Android automation:** Use Appium (UiAutomator2 or another currently supported Android driver) where appropriate:
https://appium.io/docs/en/latest/

Appium Inspector/MCP may help inspect and automate mobile controls:
https://appium.io/docs/en/3.4/ecosystem/tools/

**Supplementary desktop automation:** Playwright has Electron automation support, but it is documented as experimental. Use it only where it adds value; do not confuse a generic Electron/Chromium run with a successful native Obsidian plugin integration test:
https://playwright.dev/docs/api/class-electron

Run the existing repository gates against the exact tested SHA where feasible: typecheck, lint, formatting, unit tests, production build, package validation and current browser E2E. These are supporting evidence, not substitutes for the host/device audit.

## 5. Required audit coverage

### A. Inventory every control

Build a complete inventory from both source and runtime. Include:

- Obsidian entry points: ribbon/launcher icon, command palette commands, workspace view opening/reopening and any registered menu actions.
- All plugin navigation tabs and navigation controls.
- Every visible button, icon button, clickable row/card, dropdown, selector, filter, sort option, toggle, input, context-menu item and keyboard action.
- All controls inside every modal, popup, confirmation dialog and nested dialog.
- Settings pages and every setting that changes behavior or presentation.
- Notices, status messages, notifications, error feedback and recovery actions.
- Import/export/backup/restore flows and every branch within them.

For each control, record: stable ID, visible label or description, screen/location, expected action, actual handler/use case, resulting state change, persistence/reload expectation and test case ID.

Trace representative end-to-end flows from UI entry point through handler/use case and persistence to authoritative reload and visible feedback.

### B. Exercise every control and user journey

For every inventory item, test the normal path plus relevant edge cases:

- first use and repeated use;
- empty state, populated state and large lists;
- cancel, close, reopen and retry;
- invalid/missing/duplicate data;
- rejected promises and simulated I/O failures;
- persistence after reload and plugin disable/re-enable;
- keyboard operation and visible focus where relevant;
- touch operation, hit targets, orientation and safe areas on Android.

Do not count a click event alone as success. Verify the resulting UI/data state and truthful feedback.

### C. Explicit regression targets from prior user reports

These items are mandatory even if a generic control inventory appears to cover them:

1. **Grid/list and sorting:** selecting grid/list must visibly change the layout; each sort mode must produce the expected order, update the displayed state and remain responsive.
2. **Palette preview:** selecting a palette must open a usable large preview; inspect accent/callout colors and other color tokens. Verify Apply, Next, Previous, Favorite, Delete and Close, including correct state updates and cancellation/confirmation behavior.
3. **Background ZIP import:** import a valid background ZIP and verify that the imported background actually appears in the correct list after authoritative reload. Also test invalid ZIP, missing/duplicate entries, cancellation and failure recovery.
4. **Obsidian launcher entry point:** verify that the plugin can be opened from the Obsidian host entry point/launcher and from the command palette, not only from an already-open plugin view or an unrelated side-menu path.
5. **In-plugin bottom navigation:** verify all tabs, active selection, visible labels/icons, responsive layout, touch targets, keyboard focus and absence of clipping/overlap at relevant viewport sizes.
6. **Nested ZIP/modal lifecycle:** verify rejection recovery, retry, close-during-operation and absence of stale UI updates or unhandled promise rejections.

For each target, include exact reproducible steps, result, screenshots/logs and a defect record if it fails.

### D. Real host and device matrix

At minimum, attempt:

- Obsidian Desktop with a disposable profile/vault, using a currently supported desktop environment.
- A current Android environment with a disposable vault, preferably an emulator for repeatable automation.
- A physical Android device if one is available to the executor. If unavailable, explicitly leave physical-device verification as NOT TESTED; an emulator is not a physical-device PASS.

Record operating system, device/emulator model, Android version, Obsidian version, plugin build/source SHA, viewport/resolution, automation tool and driver versions.

Verify host lifecycle: install, enable, open, close, disable/unload, re-enable, reopen and reload. Check for duplicate listeners, stale views, console errors, unhandled rejections, persistence failures and unexpected state loss.

If the claimed minimum supported Obsidian version can be installed with the selected harness, test it as a separate compatibility case. Also test a current stable Obsidian version and report the exact versions.

## 6. Evidence and defect reporting

Produce a control-by-control matrix with, at minimum:

| ID | Surface/control | Scenario | Expected result | Actual result | Status | Evidence |
|---|---|---|---|---|---|---|

Every PASS/FAIL must point to a real run, screenshot, trace, log or other reproducible evidence. Keep desktop, emulator and physical-device results separate.

For every defect, record:
- severity (Blocker / Critical / Major / Minor / Cosmetic);
- environment and exact source SHA;
- reproducible steps;
- expected vs actual behavior;
- screenshot/video/trace/log evidence;
- likely subsystem/file only when supported by evidence;
- whether it is reproducible and whether it is a regression.

Report coverage numerically only when the denominator comes from the complete inventory. Do not say “all buttons passed” if any control or relevant nested path was omitted.

## 7. Required deliverables

Create a concise audit report in the handoff repository under:

`2ESDS/EXECUTION_REPORTS/2ESDS_EXTERNAL_AI_FULL_INTERACTION_AUDIT_2026-12-15.md`

The report must contain:

1. Executive verdict: PASS / PASS WITH DEFECTS / FAIL / BLOCKED.
2. Exact tested product SHA, plugin version, Obsidian versions and environments.
3. Complete control inventory and execution matrix.
4. Defects grouped by severity, with reproduction evidence.
5. Evidence links/attachments (screenshots, videos, traces, console logs and machine-readable test results).
6. Explicit list of untested and blocked surfaces, with reasons.
7. Whether the test harness is repeatable in CI and exact instructions to rerun it.
8. A clear distinction between automated evidence, emulator evidence and physical-device evidence.

Do not modify the product branch. Do not attempt fixes as part of this audit. Submit findings and test-only tooling separately for owner review. Any implementation/remediation must be a separate authorized task.

## 8. Completion criteria

The audit is complete only when:

- the inventory accounts for every discovered user-accessible control, including nested modal/popup controls;
- every control has an explicit status and evidence or a clear NOT TESTED/BLOCKED reason;
- all six regression targets above have been attempted;
- native Obsidian Desktop and Android emulator/device outcomes are reported separately;
- defects are reproducible and prioritized;
- the report and supporting artifacts are committed to the handoff repository;
- no product code, release or canonical branch was changed.

If the executor cannot provision Obsidian or Android, complete the source/control inventory and all runnable automated checks, then report the runtime portions as BLOCKED. Do not represent a partial audit as full certification.
