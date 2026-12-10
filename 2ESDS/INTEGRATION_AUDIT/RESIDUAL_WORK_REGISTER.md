# RESIDUAL WORK REGISTER — 2ESDS Stage 1–7 (создан 2026-12-10, UTC 04:49)

Append-only реестр честных остатков. Статусы: NOT_IMPLEMENTED / PARTIAL / BLOCKED / DEFERRED / ACCEPTED.

| ID | Источник | Остаток | Статус | Обоснование / условие снятия |
|---|---|---|---|---|
| RW-01 | RQ-SPEC57-127 (SPEC57:1483) | Дедупликация повторяющихся диалогов ошибок в одну сводку | NOT_IMPLEMENTED (P2) | Механизм coalescing/дедупликации в src/ не найден (grep dedup/coalesc/сводк — 0); отдельные ошибки честно показываются; снимается реализацией error-summary |
| RW-02 | RQ-SPEC57-239 (SPEC57:2802) | Desktop drag&drop карточки/выделения на категорию | NOT_IMPLEMENTED (Desktop) | Отсутствует в коде (grep drag/drop/dataTransfer — 0 продуктовых совпадений); Stage 1–7 — Android-объём; снимается в Desktop-цикле |
| RW-03 | RQ-SPEC57-003 (SPEC57:82) | Дизайн-референс Samsung Galaxy Themes: навигация/быстрый доступ/иконки | PARTIAL | Реализация есть (main-view-renderer.ts, stylesheet.ts); специализированного теста нет |
| RW-04 | RQ-SPEC57-046 (SPEC57:680) | isHiddenFromQuickBar | PARTIAL | Реализован (types.ts:109, migrations.ts:71-72, library-repository.ts:742); прямого теста имени нет, покрыто hidden-фильтрами |
| RW-05 | F-M6 | Физический QA на устройстве (Android/Desktop Obsidian) | DEFERRED_BY_OWNER | AWAITING_PLUGIN_INSTALLATION; ни один отчёт не делает runtime-заявку |
| RW-06 | F-M9 | Правка описания upstream PR #28 | BLOCKED (permission) | UpdatePullRequest denied для saxaravgl-creator; доказательства публикуются комментариями |
| RW-07 | F-M10 | Живой CI/артефакт Actions на форке | BLOCKED (fork Actions) | Fork: Actions включены, 0 зарегистрированных workflow; workflow_dispatch 404; доказательство — локальный `check:full` EXIT=0 на точном SHA |
| RW-08 | package.yml | Закоммиченный `dist/2esds/main.js` @ `1c3818b` устарел (`d0191143…` vs fresh `ba0b9d3c…`) | ACCEPTED (owner-authorized) | dist обновляется только на owner-authorized-ветке по package.yml; трогать committed dist запрещено |
| RW-09 | F-M4 | Per-action retry-семантика не продвигается | ACCEPTED (documented) | §8.4 запрещает массовое продвижение retry; контракты живут в 13 feedback-профилях |
| RW-10 | §3.6 | Локальное воспроизведение пакета — не Actions-артефакт | ACCEPTED (honest boundary) | ZIP SHA-256 `ead78bec…3582a7` подтверждён 3 методами; публикация релиза запрещена ТЗ |
