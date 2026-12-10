# STAGE 1–7 FINDINGS REGISTER — 2026-12-10

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M1 | P1 | `action.trash.delete-permanently` performed irreversible `permanentDelete` without a confirmation gate, contradicting the DESTRUCTIVE profile contract (`confirmation: "required"`) while sibling `action.trash.empty` is gated; metadata merely declared `confirm-title` (not proof per §8.4) | **CLOSED (FIXED)** | Handler gate + `HANDLER_CONFIRMATION_GATES` entry in commit `bac89bd` (branch `mistral/stage-1-7-completion`); regression tests: `tests/unit/actions/stage-1-7-confirmation-gates.test.ts` (unconfirmed → warning + record retained; confirmed → success), `albums-and-selection.test.ts` updated; all gates green (97 files / 1081 tests) |
| F-M2 | P1 | `action.object.version.restore` mutated without confirmation; RESTORE profile requires `confirmation: "required"`; versions overlay dispatched the action directly on click | **CLOSED (FIXED)** | Handler gate + policy entry + two-step confirmation panel in `renderVersionsOverlay` (Восстановить/Отмена) in `bac89bd`; UI-DOM coverage in new gates test and `aud006-open-actions-and-export.test.ts`; dispatcher coverage in `stage7-object-versions.test.ts` |
| F-M3 | P3 | `setWarning` deprecation warning at `src/platform/obsidian/persistence/package-file-io.ts:708` | **ACCEPTED** | Deliberate compatibility fallback for minAppVersion 1.5.0, guarded by `requireApiVersion("1.13.0")`; only lint warning (0 errors); decision D6 |
| F-M4 | Residual | Per-action retry semantics declared as `retry: "not-declared"`; real contracts live on the 13 feedback profiles | **OPEN (documented boundary)** | Task §8.4 forbids blanket retry promotion; recorded in decision log D7 and audit report §3 |
| F-M5 | Residual | Atomic matrix is requirement-set-based (execution task + master handoff + audit handoff), not a full row-per-paragraph expansion of all 236 archived documents | **OPEN (declared PARTIAL)** | Declared in traceability matrix header; no false completeness claim |
| F-M6 | Residual | Physical Android/Desktop Obsidian runtime QA | **NOT RUN (owner-waived, non-blocking)** | §16.15; no runtime claim made in any report |
| F-M7 | Process | CI run + installable artifact for the new exact SHA | **PENDING** | Local `check:full` + `validate` PASS at `bac89bd`; GitHub Actions run to be recorded after branch push |
| F-M8 | Info | Baseline F06 (schemas) and F07 (registry trace) residuals partially closed upstream | **VERIFIED** | `schemas/*.schema.json` + `schema-documents.test.ts`; `f07-registry-behavioral.test.ts` — all green at baseline |

No P0 findings. No open P1 findings. No fake-success path, dead control or misleading message remains in the
audited surface (the fix for F-M2 removed the one dispatch-without-confirmation dead-end).

## Amendment (2026-12-10, later same day)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M9 | Process | PR #28 (upstream MyFajr/2esds, author MyFajr) description update per §15.12 | **BLOCKED (permission)** | `UpdatePullRequest` denied for saxaravgl-creator; evidence recorded as a PR comment instead: [PR #28 comment](https://github.com/MyFajr/2esds/pull/28#issuecomment-7575030259) |
| F-M10 | Process | Live CI/Package on `bac89bd` | **BLOCKED (fork Actions)** | Fork `saxaravgl-creator/2esds` has Actions enabled but zero registered workflow runs; workflow_dispatch 404 (workflows not registered on the fork), synchronize push `1c3818b` did not register/run any workflow. Local `npm run check:full` + `validate` PASS at `bac89bd` remain the exact-SHA evidence; CI will be meaningful on the upstream repo where Actions is active |
| F-M11 | Info | Implementation PR published | **DONE** | [saxaravgl-creator/2esds#2](https://github.com/saxaravgl-creator/2esds/pull/2) — draft, base `delivery/android-installable`, head `mistral/stage-1-7-completion` (`bac89bd` + empty `1c3818b` re-trigger attempt); OPEN, not merged |

| F-M12 | Residual closed | Full atomic enumeration of the TZ source archive (F-M5 closure) | **CLOSED** | [Traceability matrix Part 2](STAGE_1_7_FULL_ATOMIC_TRACEABILITY_MATRIX_2026-12-10.md): all **237 markdown documents + 6 non-document artifacts** of `MyFajr/TZ` enumerated by script with category, structure, domain, verdict and per-domain evidence mapping @ `bac89bd` |
| F-M13 | Residual closed | Per-action full trace (registry → handler → use case → UI → persistence/feedback → tests) | **CLOSED** | [121 behavior matrix Part 2](STAGE_1_7_ACTION_121_BEHAVIOR_MATRIX_2026-12-10.md): all 121 rows generated from a live vitest policy dump + handler-body extraction + literal UI/test search; `action.library.open.trash` documented as deprecated alias of `action.trash.open` |
| F-M14 | Info | Installable package integrity (§16.12) | **RECORDED (local reproduction)** | Package reproduced locally at `bac89bd` per the `package.yml` procedure (fixed timestamps, sorted entries): ZIP `2ESDS-Android-install-0.1.3.zip` SHA-256 `a38f589ca353a7b2fa92d7a676b55cc8197308e6585e2a5feba39fcd3b85a16c`; `main.js` SHA-256 `ba0b9d3c3d31a4e466c4307696b7b8293199c00b412def471c6426192cf7a26d`; `manifest.json` `a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189`; `styles.css` `524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a`; `versions.json` `6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108`. Committed `dist/` remains intentionally stale on this branch (package outputs refresh only on the owner-authorized `feature/android-gallery-ux` branch per `package.yml`); this is a local reproduction, not an Actions artifact |

## Amendment 2 (2026-12-10, UTC 04:49 — автономный рекурсивный цикл 1)

Deep-audit G01–G23 (первоисточник: STAGE_1_7_DEEP_AUDIT_AND_RESIDUAL_CLOSURE_AFTER_AD655DE_2026-12-08.md) — все 23 вывода независимо реверифицированы на живом HEAD `1c3818b6e74f33d740173806f8e9df8e4084cf17` и подтверждены ЗАКРЫТЫМИ. Полная таблица доказательств file:line — в [CHECKPOINT 2026-12-10, §2](CHECKPOINT_2026-12-10_AUTONOMOUS_RECURSIVE_CYCLE_1.md). Выборочно: G01 `types.ts:4` (pageSize 50); G02 `main-view-renderer.ts:140-141,522-572` (курсор); G13/G22 `albums-and-selection.test.ts:141,149-153` (граница корзины); G20 `register-actions.ts:726` (await); G21 `note-styling-service.ts:144+` (rollback).

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M15 | Closure | Атомарная матрица требований (§3.5) | **CLOSED** | [Матрица 285 строк](STAGE_1_7_REQUIREMENT_ATOMIC_MATRIX_285_2026-12-10.md): 10 приоритетных документов ТЗ; VERIFIED 272 / PARTIAL 2 / NOT_IMPLEMENTED 2 / OUT_OF_SCOPE 8 / ARCHIVAL 1; каждая нераспознанная строка (24+5) верифицирована индивидуально целевыми grep-ами; сводные счётчики вычислены из строк |
| F-M16 | Closure | Индивидуальная верификация 121 действия (§3.4) | **CLOSED** | [121 individual verification](STAGE_1_7_ACTION_121_INDIVIDUAL_VERIFICATION_2026-12-10.md): TESTED 120 / DEPRECATED_ALIAS 1 / NO_HANDLER_FOUND 0; алиас доказан register-actions.ts:1606-1607 |
| F-M17 | Info | Воспроизведение пакета на `1c3818b` (§3.6) | **RECORDED** | ZIP SHA-256 `ead78bec07f05fa3350aa6d4e1307ea1a03081d563a03f5b4fde5a5dc43582a7` — согласован 3 независимыми методами (sha256sum / openssl / hashlib); unzip -t 0 ошибок; diff -r идентично; fresh main.js `ba0b9d3c…`; committed dist устарел намеренно (RW-08); не является Actions-артефактом/релизом |

## Amendment 3 (2026-12-10, UTC 04:56 — цикл 2: код-фиксы RW-01/RW-04)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M18 | Residual closed (P2) | Повторяющиеся идентичные сбои не объединялись в одну сводку (RQ-SPEC57-127 / RW-01) | **CLOSED (FIXED)** | `FeedbackCoalescer` в коммите `01ac75ff` (+6 unit-тестов); подключён в `main-view-renderer.ts:1263`; гейт EXIT=0 (98 файлов / 1088 тестов) |
| F-M19 | Defect found & fixed | `isHiddenFromQuickBar` персистился, но не читался ни одним UI-путём — быстрая полоса игнорировала флаг (RQ-SPEC57-046 / RW-04) | **CLOSED (FIXED)** | Сеттер `setCategoryHiddenFromQuickBar` (`library-repository.ts:1560`) + фильтр чипов (`main-view-renderer.ts:817-829`) + регрессионный тест в коммите `4b686f5c`; гейт EXIT=0 |

## Amendment 4 (2026-12-10 — цикл 3: RW-02 реализован)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M20 | Residual closed (Desktop) | Desktop drag&drop карточки/выделения на категорию отсутствовал в коде (RQ-SPEC57-239 / RW-02); ранее отложен в Desktop-цикл по возражению владельца «отложенное тестирование ≠ нельзя реализовать» | **CLOSED (IMPLEMENTED)** | Коммит `b81a1ef`: dragstart на карточках (`main-view-renderer.ts:1076`) с payload = активное выделение или одиночный id; чипы категорий — drop-цели (`main-view-renderer.ts:844-865`); dispatch тех же канонических команд (`action.object.move-category` расширен явным input `register-actions.ts:451-462`, `action.selection.move-category` для bulk); +4 теста через реальный DOM-поток харнесса (`albums-and-selection.test.ts:3375`); гейт EXIT=0 (98/1092); DnD не в `HANDLER_CONFIRMATION_GATES` — без лишнего confirmation-гейта |

## Amendment 5 (2026-12-10 — цикл 4: полная перепроверка на HEAD `1a95048`)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M21 | Defect found & fixed | Select массового переноса в режиме выделения показывал сырые id категорий (`cat-g0shdddz (1)`) вместо имён и включал только категории с элементами — пустые категории были недоступны как цель массового переноса (тот же паттерн, что RW-04: данные в репозитории есть, UI-путь их не использует) | **CLOSED (FIXED)** | Коммит `1a95048`: опции строятся из `listCategoriesOrdered(kind)` с именами `CategoryRecord.name` и счётчиками summaries (0 для пустых); регрессионный тест «bulk move select shows category names and includes empty categories (F-M21)» (`albums-and-selection.test.ts:3473`); гейт EXIT=0 (98/1093) |
| F-M22 | Info | Чипы быстрой полосы строятся из `listCategorySummaries` → пустые категории не отображаются как drop-цели DnD (существующее поведение отображения полосы; перенос в пустую категорию доступен через bulk-move select после F-M21) | **RECORDED** | Изменение правил отображения полосы — продуктовое решение владельца; см. [CYCLE_4_REPORT, §8](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md) |
| F-M23 | Info | eslint-предупреждение `setWarning` deprecated (`package-file-io.ts:708`) — намеренный fallback для minAppVersion 1.5.0 под guard `requireApiVersion("1.13.0")`, задокументирован в коде | **RECORDED (не дефект)** | [CYCLE_4_REPORT, §2](CYCLE_4_REPORT_2026-12-10_FM21_REAUDIT.md) |

## Amendment 6 (2026-12-10 — цикл 5: финальная подготовка)

| ID | Severity | Finding | Status | Fix / closure evidence |
|---|---|---|---|---|
| F-M24 | Error found & corrected | В циклах 4–5(начало) локальная упаковка выполнялась командой `zip -X -q <zip> -` вместо `zip -X -q <zip> -@` (как в package.yml) → деформированный архив с единственным мусорным entry `-`; `unzip -t` дефект не ловил; ZIP-хэш `91ef0eac…` из CYCLE_4_REPORT §6 недействителен как хэш установочного пакета (воспроизведено: хэш деформированного архива меняется при каждом запуске) | **CORRECTED (цикл 5)** | Пересборка с `zip -X -@`: ZIP SHA-256 `fa8dee2b7d20615846c6a0ac7de1078e720eeec7ca081baa4c5e15bb018f4559` (3 метода), структура 6 файлов проверена `unzip -l`, `unzip -t` 0 ошибок, `diff -r` идентично; пакет опубликован в [PACKAGE/](../PACKAGE/SHA256SUMS-CYCLE5.txt); файловые SHA-256 цикла 4 оставались действительными; [CYCLE_5_REPORT, §2](CYCLE_5_REPORT_2026-12-10_FINAL_HANDOFF.md) |
| F-M25 | Info | Вложенный в пакет `SHA256SUMS.txt` унаследован от устаревшего `dist/` (описывает `d0191143…`, пути `2esds/…`) и не соответствует свежему пакету; замена требует правки генерации на owner-authorized ветке (RW-08) | **CLOSED (FIXED, цикл 6)** | Пакет пересобран из HEAD `1a95048` со свежим `SHA256SUMS.txt` (генерируется из файлов сборки; `sha256sum -c` → 4× OK) и канонической раскладкой `2esds/` (устранено расхождение с INSTALL-ANDROID.txt); ZIP `322688ea32d6d1c06947f3e0a66a40379576e541769a2a4535179570b8c0423b` (3 метода), структура/unzip -t/diff -r проверены, опубликован и сверен с GitHub обратным чтением; [CYCLE_6_REPORT](CYCLE_6_REPORT_2026-12-10_FM25_FIXED.md) |
