# 2ESDS — Palette Library UX, Preview, Rendering, Navigation and Starter Content
## Полное техническое задание и план исполнения

**Дата:** 2026-12-10  
**Приоритет:** P1 — основные пользовательские сценарии библиотеки  
**Целевая платформа:** Obsidian Android и Desktop  
**Продукт:** 2ESDS, installable line 0.1.3  
**Базовая линия для начала работ:** live-readback ветки `delivery/android-installable`; перед изменениями обязательно зафиксировать фактический HEAD и сверить его с официальным upstream.  
**Рабочая стратегия:** отдельная короткоживущая feature-ветка в форке владельца, PR в `delivery/android-installable`; никаких прямых изменений delivery/default и никаких самостоятельных merge/release/tag.

---

## 1. Цель

Устранить наблюдаемые владельцем дефекты Palette Library и довести её до согласованного, понятного и адаптивного пользовательского интерфейса. Работа включает не только исправление CSS: каждый сценарий должен пройти путь от пользовательского действия до фактического изменения состояния, отображения и сохранения.

По наблюдениям владельца на установленном Android-плагине:

1. пункт 2ESDS доступен в боковом меню Obsidian (меню «три полоски»), но нажатие не открывает интерфейс;
2. в библиотеке палитр карточка/мини-превью видна, но открытие полноценного большого предпросмотра не работает или неочевидно;
3. демонстрация палитры показывает один Callout вместо четырёх;
4. заголовки, текст и акценты в демонстрации имеют одинаковые/недостаточно различимые цвета;
5. нижняя панель «Палитры / Фоны / Избранное / Недавние / Меню» визуально не согласована с остальным интерфейсом;
6. режим сортировки/представления «Сетка» не отображает сетку;
7. доступны режимы плотности «Очень крупные / Крупные / Компактные», но их фактическое влияние требует проверки;
8. в текущем импортированном ZIP обнаружена одна палитра и один фон; владелец просит подготовить библиотеку из 15 согласованных палитр и фонов.

Скриншоты владельца — пользовательское свидетельство и входные данные, а не исчерпывающая техническая диагностика. Каждый дефект нужно воспроизвести на исходном коде и определить первопричину. Не объявлять предположение подтверждённым до проверки.

## 2. Главный принцип приёмки

**Зелёный CI, наличие обработчика и существование кнопки не равны рабочему сценарию.**

Каждый пункт закрывается только при наличии:
- воспроизводимого сценария;
- установленной первопричины;
- исправления;
- регрессионного теста на поведение;
- проверки состояния после перерисовки и повторной загрузки;
- доказательства на конкретном commit SHA.

Физическая проверка на реальном Obsidian Android/Desktop должна быть обозначена отдельно от CI. Не утверждать, что устройство проверено, если фактической проверки не было.

## 3. Обязательные ограничения проекта

1. Сохранить принятую архитектуру modular monolith с явными контрактами и адаптерами на границах.
2. Соблюдать направление зависимостей `main → app → features → core`; не вводить service locator, ненужный event sourcing или глобальное изменяемое состояние.
3. Core/domain остаются чистыми: без Obsidian API, DOM, Node и storage imports.
4. Не менять фиксированные 30 Semantic IDs, их определения и пять групп.
5. Не смешивать домены Palette и Background: палитра задаёт семантические цвета, фон — отдельный объект/ресурс.
6. Не менять принятую грамматику разметки и ADR; не вводить `:::` или новый production parser.
7. Не добавлять стилизацию фона ячеек/строк/колонок таблиц.
8. Не добавлять Light/Dark variants.
9. Android остаётся поддерживаемой платформой: `isDesktopOnly: false`; не импортировать Node/Electron/`fs` в runtime path.
10. Не изменять реальные заметки, frontmatter/Properties, настройки Obsidian, live vault или `data.json` владельца.
11. Не обновлять manifest/version, dist ZIP, release/tag без отдельного обоснования и согласованной package-процедуры.
12. Не выполнять merge самостоятельно. Создать рабочую ветку и PR, оставить его открытым для review.
13. Не заявлять, что все 121 Action ID или все Stage 1–7 сертифицированы этим UX-пакетом.
14. Не менять декоративные пользовательские Callouts, которые по ранее принятому scope исключены из проекта. Четыре Callout в этом задании — только примеры в preview-документе, не новые Semantic IDs.

## 4. Этап 0 — фиксация исходного состояния

До реализации:

- Прочитать актуальные README, AGENTS, Master Handoff, последний execution report, Stage 5–7 UX/UI product spec, релевантные ADR, navigation/gallery/preview specifications и текущие отчёты.
- Повторно прочитать live refs/PRs: не считать старые SHA, CI run IDs, ветки или тестовые числа актуальными без readback.
- Зафиксировать точный HEAD рабочей ветки и delivery base, состояние PR и доступность CI.
- Получить исходный ZIP и проверить его SHA-256; распаковать в изолированную временную папку, перечислить все entries и JSON-модели Palette/Background. Не редактировать пользовательский vault.
- Снять baseline: тесты, typecheck, lint, format, build, package validation. Записать команды, exit codes и SHA.
- Для каждого наблюдения владельца оформить reproduction record: устройство/host если известно, экран, шаги, ожидаемое и фактическое поведение, скриншот/лог если доступен.
- Определить фактическую реализацию: view registration, command registration, menu integration, route/state model, preview renderer, card renderer, layout mode, density preferences, CSS breakpoints и persistence.

Выход: baseline report и список подтверждённых/неподтверждённых дефектов.

## 5. Этап A — вход в плагин из меню Obsidian

### Требование

Пользователь должен иметь рабочую и предсказуемую точку входа в 2ESDS из интерфейса Obsidian.

### Проверить

- регистрацию команды Obsidian и её callback;
- регистрацию ribbon/menu item, если применимо;
- mobile menu integration и корректную подпись/иконку;
- создание/повторное использование view leaf;
- корректное открытие существующего view, а не создание неконтролируемых дубликатов;
- обработку случая, когда view ещё не зарегистрирован или plugin не готов;
- lifecycle: onload/onunload, очистку подписок, обработчиков и view;
- различия Android/Desktop API и минимальную версию Obsidian;
- отсутствие пустого действия, проглатывания ошибки и ложного success feedback.

### Acceptance

- Одно нажатие на пункт 2ESDS из меню открывает рабочий интерфейс.
- Повторное нажатие приводит к предсказуемому поведению (фокусирует существующий view или открывает согласованный экземпляр).
- Вложенные маршруты и выбранный раздел отображаются корректно.
- Ошибка открытия отображается пользователю понятным сообщением, а не молча.
- Есть тесты command/menu → view open, повторного открытия, отсутствующего/ошибочного состояния и teardown.
- Если конкретный тип меню не поддерживается API минимальной версии, выбрать совместимый documented API, не ломая Android.

## 6. Этап B — полноценный Preview палитры

### Требование

Выбор карточки палитры открывает отдельный полноценный экран/режим Preview, а не только остаётся на миниатюре или меняет выделение.

### Поведение

- Карточка/строка палитры имеет явную область открытия preview.
- Клавиатурный Enter/Space и touch activation ведут к одному и тому же действию.
- Кнопки действий карточки (favorite, select, context actions) не должны случайно открывать preview; propagation и hit targets должны быть проверены.
- Preview содержит имя, описание, категорию, теги/ID и визуальный пример всех предусмотренных семантических цветов.
- Кнопки «Назад», «Применить», «В избранное», «В корзину», «Edit», «Изменить описание и теги», «Version history», «Отчёт об операции» имеют чёткие независимые назначения.
- При возврате восстанавливаются query, category, sort, layout, density, page/scroll и selection там, где это предусмотрено спецификацией.
- При удалении/перемещении выбранного объекта состояние preview не должно ссылаться на устаревший объект.
- Для отсутствующей/повреждённой палитры показывается понятный empty/error state.

### Acceptance

- Tap по карточке открывает большой Preview на Android.
- Desktop pointer и клавиатура работают аналогично.
- Back возвращает в библиотеку с восстановлением состояния.
- Preview отображает выбранную палитру, а не фиксированный пример или предыдущую запись.
- Все действия имеют реальные обработчики и тесты; inert controls запрещены.
- Есть интеграционные тесты на open → preview content → back → state restore и на смену выбранной палитры.

## 7. Этап C — семантическая цветовая демонстрация и четыре Callout

### Требование

Preview обязан показывать различимые значения палитры, а не окрашивать все элементы одним цветом и не подменять палитру статическими цветами.

### Цветовая семантика

- Использовать существующие 30 Semantic IDs и их утверждённую семантику.
- Сопоставить каждый элемент preview с соответствующим Semantic ID/токеном через текущую модель и renderer.
- Убедиться, что заголовки H1/H2/H3, обычный текст, ссылки, inline code, code block, акцент, важное предупреждение и другие демонстрационные элементы берут правильные токены.
- Не назначать случайные цвета вручную в preview CSS, если источник истины должен быть Palette model/RenderPlan.
- Проверить contrast и читаемость; при недостаточном контрасте отметить проблему, не изменяя семантический контракт самовольно.
- Проверить отсутствие утечки preview-стилей в обычные заметки и соседние Obsidian views.

### Четыре Callout

В демонстрации Preview показать четыре разных примера, представляющих доступные утверждённые семантические назначения/стили Callout. Перед реализацией выяснить точный mapping из Stage 2/accepted spec/renderer. Не создавать новые Semantic IDs и не выдавать декоративные Callouts за новые семантические сущности.

Для каждого примера:
- отдельный визуально различимый тип/акцент, определённый существующим контрактом;
- заголовок и текст;
- семантически правильный цвет/рамка/иконка только если это предусмотрено текущей моделью;
- поведение в узком контейнере;
- доступное имя/роль и читаемый контраст.

Если продуктовая спецификация определяет меньше четырёх семантических Callout-классов, не изобретать четвёртый: документировать ограничение и согласовать демонстрационные четыре примера как четыре варианта примера на основе утверждённых типов, не меняя контракт.

### Acceptance

- H1/H2/H3, body, link, inline-code, code-block и акцентные элементы используют соответствующие значения palette model.
- Четыре Callout отображаются в preview согласно существующему контракту.
- Unit tests проверяют mapping Semantic ID → RenderPlan/token → rendered class/style.
- Integration/DOM tests проверяют, что все четыре примера присутствуют и не получают одинаковые значения из-за fallback/неподключённого RenderPlan.
- Есть regression test на проблему «30 цветов есть в модели, но не попадают в RenderPlan».
- Preview меняется при выборе другой палитры и не использует цвета предыдущей.

## 8. Этап D — нижняя навигационная панель

### Требование

Нижняя навигация выглядит частью единой дизайн-системы 2ESDS и остаётся удобной на Android.

### Элементы

- Палитры
- Фоны
- Избранное
- Недавние
- Меню

### Дизайн и поведение

- единая высота, радиусы, отступы, типографика, иконки и состояния;
- active state однозначен, но не чрезмерно яркий;
- inactive/hover/focus/pressed/disabled состояния;
- безопасные области Android (safe-area insets);
- достаточная touch target area (ориентир не менее 48 dp, с учётом Obsidian/CSS scale);
- подписи не обрезаются и не скачут при смене вкладки;
- адаптация к ширине панели и landscape;
- на более широком layout допускается согласованный rail/sidebar вместо сжатой нижней панели, если это следует из текущего UX spec;
- одинаковая навигационная модель для мыши, touch и клавиатуры;
- правильное выделение текущего вложенного route;
- нижняя панель не перекрывает контент, dialogs или системные controls.

### Acceptance

- Скриншоты/DOM snapshots для узкого Android viewport, landscape и Desktop.
- Нет горизонтального переполнения, наложения на системную навигацию и обрезанных подписей.
- Активный раздел соответствует фактическому маршруту.
- Все пять пунктов открывают соответствующие разделы.
- Accessibility: nav landmark, корректные accessible names и current state; не использовать tablist roles без полного tablist поведения.

## 9. Этап E — режим «Сетка» и плотность карточек

### Важное правило

Недостаток элементов не является допустимым объяснением отсутствия grid layout. При одном объекте режим «Сетка» должен менять layout-контейнер и показывать одну карточку в grid. При двух объектах — две карточки в grid, если ширина позволяет. Пустое состояние должно быть отдельным empty state.

### Проверить режимы

- Список (List)
- Сетка (Grid)
- Очень крупные
- Крупные
- Компактные

Выяснить, являются ли layout mode и density двумя независимыми настройками или один контрол сейчас совмещает несколько режимов. Сохранить утверждённую модель настроек; не смешивать сортировку по дате/имени с layout mode.

### Реализация

- переключатель должен менять реальный layout state и соответствующий renderer/CSS class;
- Grid использует адаптивные колонки (CSS Grid или эквивалент), а не flex wrap, имитирующий grid без определённых правил;
- minimum card width, gap, minmax и breakpoint выбираются по содержимому и ширине контейнера;
- не фиксировать количество колонок на все устройства;
- List сохраняет одноколоночное представление;
- density влияет на размеры/внутренние отступы/высоту карточек в рамках спецификации, но не ломает Grid;
- сортировка остаётся независимой от способа отображения;
- состояние сохраняется в утверждённом Preferences persistence;
- при загрузке некорректное/старое значение мигрирует к безопасному default;
- динамическая смена viewport пересчитывает колонки без потери selection/scroll.

### Матрица тестирования

Для layout:
- 0 объектов;
- 1 объект;
- 2 объекта;
- 3–4 объекта;
- 15 объектов;
- 30+ объектов.

Для density:
- очень крупные;
- крупные;
- компактные.

Для viewport:
- узкий Android portrait;
- Android landscape;
- средняя боковая панель;
- широкий Desktop.

Для сортировки:
- modified recent;
- name ascending/descending (если предусмотрено);
- category/order (если предусмотрено текущей спецификацией).

### Acceptance

- При выборе Grid реальный DOM/layout становится grid.
- При одном объекте карточка занимает одну grid cell; при нескольких появляются несколько колонок по доступной ширине.
- List гарантированно возвращает одну колонку.
- Density изменяет измеримые свойства карточек и сохраняется после перезапуска.
- Sort меняет порядок, но не сбрасывает Grid/List.
- Grid/List и density не конфликтуют и не перезаписывают друг друга.
- Тесты покрывают все combinations без snapshot-only assertions: проверять layout state, computed classes/structure, item count, order и persistence.
- Если jsdom не рассчитывает реальные CSS layout metrics, DOM контракт тестируется в unit/integration, а визуальная геометрия — в browser/visual test runner или ручном host QA; не подменять её фиктивными числовыми assertions.

## 10. Этап F — библиотека из 15 согласованных Palette + Background комплектов

### Цель

Подготовить 15 качественных комплектов для демонстрации и реального использования. Комплект состоит из отдельной сущности Palette и отдельной сущности Background, связанных только через пакет/manifest или явную связь, разрешённую моделью. Не объединять их в один объект и не менять доменные контракты.

### Предлагаемые визуальные направления

1. English Galaxy / Atlantic Aurora — navy, teal, cyan, restrained violet.
2. Midnight Graphite — graphite, cool blue, silver.
3. Emerald Forest — forest green, mint, warm neutral.
4. Violet Cosmos — deep violet, lavender, cool blue.
5. Arctic Glass — ice blue, slate, white accents.
6. Ocean Depth — deep ocean blue, turquoise, aqua.
7. Solar Amber — dark warm slate, amber, soft cream.
8. Rose Quartz — muted rose, plum, warm gray.
9. Copper Workshop — copper, dark brown, sand.
10. Sage Minimal — sage, olive, warm ivory.
11. Nordic Frost — blue-gray, pale cyan, clean neutral.
12. Obsidian Mono — near-black, graphite, silver, one restrained accent.
13. Burgundy Library — wine, dusty rose, parchment.
14. Sandstone — sand, clay, terracotta, dark umber.
15. Neon Circuit — midnight, electric cyan, controlled magenta.

Названия и направления — рабочая концепция. Перед созданием убедиться, что каждый комплект отличается по семантической палитре, а не только названием/фоном.

### Требования к каждой Palette

- валидный текущий schema version;
- стабильный уникальный ID;
- название, описание, категория, теги;
- все обязательные поля по действующей schema;
- 30 Semantic IDs заполнены допустимыми значениями в корректном формате;
- контрастные пары проверены на типичных preview поверхностях;
- без новых Semantic IDs и без неразрешённых комбинаций;
- никакого Light/Dark variant;
- корректные defaults/fallbacks;
- отображение корректно в Preview и в применённом renderer.

### Требования к каждому Background

- валидный текущий schema version и отдельный уникальный ID;
- допустимые тип/ресурс/параметры согласно действующей Background schema;
- адаптивность к mobile/Desktop;
- читаемость поверхностей текста;
- ограниченный размер ресурсов и оптимизированный формат;
- отсутствие внешних сетевых зависимостей, если пакет должен работать offline;
- не использовать пользовательские/чужие изображения без права распространения;
- не включать скрипты, HTML, remote executable content или небезопасные CSS payloads;
- отдельный preview и возможность импортировать Background отдельно.

### ZIP пакет

- следовать существующему формату и package manifest contract;
- импортировать 15 Palette и 15 Background как 30 отдельных сущностей;
- сохранять разделение типов;
- не заменять существующие записи молча;
- поддерживать review/merge/skip/replace согласно существующему import flow;
- проверять дубликаты ID, повреждённые записи, превышение лимитов, неизвестные поля и некорректные ссылки;
- ZIP integrity и per-entry hashes по действующему формату;
- воспроизводимая сборка и итоговый SHA-256;
- не перезаписывать официальный installable ZIP без package workflow.

### Acceptance

- В архиве ровно 15 валидных Palette и 15 валидных Background (если каждый комплект действительно включает оба объекта).
- Все 30 сущностей проходят schema validation и round-trip export/import.
- Нет повторяющихся IDs.
- Preview каждого Palette различим и корректен.
- Каждый Background открывается и применяется в тестовой среде.
- Import preview показывает точные counts и типы.
- Импорт → reload → экспорт повторно сохраняет все объекты без потери полей.
- Владелец получает отдельный ZIP библиотеки, отличающийся от installable plugin ZIP.

## 11. Этап G — единая визуальная система и accessibility

- Использовать существующие design tokens/shared UI components, а не отдельные локальные стили для каждой страницы.
- Цвета состояний: default, hover, pressed, selected, focus-visible, disabled, warning, destructive.
- Согласовать border, radius, elevation, spacing, typography, icon sizes.
- Уважать `prefers-reduced-motion`.
- Проверить contrast текста, controls, selected state и focus indicators.
- Все интерактивные элементы доступны с клавиатуры и touch.
- Иконки не заменяют accessible name.
- Объявления состояния/ошибки доступны через корректные live regions.
- Не создавать ARIA tablist без реализации keyboard tab interaction.
- Проверить порядок фокуса, возврат фокуса после dialog/preview, отсутствие focus trap bugs.
- Проверить русский язык и отсутствие обрезанных строк; не вводить новые untranslated strings.

## 12. Этап H — регрессионная и сквозная проверка

Обязательные end-to-end сценарии:

1. Obsidian menu → open 2ESDS → Palette Library.
2. Palette card → large Preview → Back → прежний search/filter/scroll.
3. Preview Palette A → Preview Palette B → цвета и данные B.
4. Preview: H1/H2/H3/body/link/code/accent + четыре Callout.
5. Grid с 0/1/2/4/15/30 объектами.
6. List ↔ Grid с сохранением сортировки и selection.
7. Density very-large/large/compact в List и Grid.
8. Сохранение layout/density/sort/search scope → закрытие/reopen → значения восстановлены.
9. Переход Palette → Background → Favorites → Recent → Menu → возврат.
10. Favorite/unfavorite, trash/restore, edit metadata, version history и operation report из preview.
11. Import отдельной Palette, отдельного Background и смешанного ZIP.
12. Import 15+15 → reload → counts и contents совпадают.
13. Ошибка/отмена import не оставляет частично изменённые данные.
14. Нет durable storage → write action блокируется с понятным feedback.
15. Android narrow portrait/landscape и Desktop wide/narrow.
16. Teardown/reload не оставляет event listeners, stale views или duplicate commands.

Для каждого сценария фиксировать preconditions, steps, expected, actual, test ID, result, evidence URL и commit SHA.

## 13. Современные технические решения и выбор подхода

Перед выбором реализации проверить актуальные официальные источники:
- Obsidian Plugin API и mobile compatibility documentation;
- Obsidian developer docs по Views, Commands, Workspace, menus и lifecycle;
- W3C WCAG 2.2 и WAI-ARIA Authoring Practices для navigation, buttons, dialogs и keyboard interaction;
- MDN CSS Grid и responsive layout guidance;
- текущие поддерживаемые версии Node/TypeScript/Vitest и проектные package constraints.

Предпочтения:
- CSS Grid с `repeat(auto-fit, minmax(...))` или эквивалентным responsive rule для карточной сетки;
- явные независимые state fields для layout mode, density, sort и filters;
- единая typed view-model для Preview;
- один источник семантической правды: Palette schema → semantic mapping → RenderPlan → preview renderer;
- порты/адаптеры для Obsidian UI и persistence;
- тесты поведения и контракта, а не тесты только текста кнопки;
- минимальные изменения, согласованные с существующей архитектурой.

Не переписывать библиотеку целиком, если локальное исправление с ясным контрактом решает проблему. Любое архитектурное изменение должно быть обосновано ADR/decision log.

## 14. Definition of Done

Работа считается завершённой только если:

- [ ] все наблюдения владельца воспроизведены и классифицированы;
- [ ] вход из меню Obsidian реально открывает view;
- [ ] карточка открывает большой Preview;
- [ ] Preview показывает данные выбранной палитры;
- [ ] семантические цвета проходят до RenderPlan/DOM без одноцветного fallback;
- [ ] четыре Callout-примера соответствуют принятой семантике;
- [ ] нижняя навигация визуально и функционально согласована;
- [ ] Grid работает даже при одном объекте;
- [ ] List/Grid и density независимы и сохраняются;
- [ ] 15 Palette и 15 Background валидны и импортируются;
- [ ] все сценарии E2E и регрессии имеют доказательства;
- [ ] typecheck, lint, format, unit/integration tests, build и Package пройдены;
- [ ] CI и Package относятся к одному и тому же exact HEAD;
- [ ] SHA-256 ZIP и содержимого зафиксированы;
- [ ] отчет содержит известные ограничения и NOT RUN/BLOCKED;
- [ ] PR открыт, не слит самостоятельно;
- [ ] нет изменений Stage 8, release/tag или пользовательского vault.

## 15. Обязательные deliverables

В репозитории продукта:
- implementation branch;
- production code;
- tests;
- новая/обновлённая library package, если готова;
- PR с описанием, рисками, точным base/head SHA и CI evidence.

В документационном репозитории Vloge:
- этот task;
- baseline/reproduction report;
- root-cause and defect register;
- test matrix;
- visual QA evidence (только реальные скриншоты/результаты);
- research/decision log;
- execution report;
- exact-SHA CI/Package links;
- финальный handoff/resume point.

Не придумывать скриншоты, результаты физического тестирования, CI, тестовые числа или SHA. Если инструмент/среда не позволяет выполнить действие, пометить BLOCKED и назвать точное препятствие.

## 16. Порядок исполнения и контрольные точки

1. Revalidate source, refs, branch, CI and package.
2. Read product specifications and inspect current source.
3. Reproduce and classify defects.
4. Fix menu entry and Preview navigation.
5. Fix semantic RenderPlan/preview and four Callout examples.
6. Fix bottom navigation visual system.
7. Fix Grid/List and density state/layout/persistence.
8. Build and validate the 15+15 content pack.
9. Run unit/integration/E2E/accessibility/responsive checks.
10. Run exact-SHA CI and Package.
11. Publish report, library ZIP, hashes and PR.
12. Keep PR open; no merge/tag/release.
13. If one item is blocked, continue independent READY items and publish a checkpoint.

**Stop rule:** do not call the work complete merely because the task file exists, a PR exists, or CI is green. Completion requires the Definition of Done and honest reporting of all blocked/owner-only runtime checks.
