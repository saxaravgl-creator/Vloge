# 2ESDS — Галерея, предпросмотр, импорт, навигация и сквозной UI QA

**Task ID:** 2ESDS-GALLERY-UX-INTERACTION-IMPORT-LOCALIZATION-2026-12-11  
**Дата:** 11 декабря 2026  
**Статус:** OWNER-AUTHORIZED — самостоятельное выполнение технических решений и исправлений  
**Тип:** целевая follow-up задача по Stage 5–7; не Stage 8 и не релиз  
**Продукт:** Obsidian plugin 2ESDS 0.1.3  
**Кодовый репозиторий:** https://github.com/MyFajr/2esds  
**Каноническая продуктовая ветка:** delivery/android-installable  
**Документы и evidence:** https://github.com/saxaravgl-creator/Vloge/tree/coordination/2esds-stage1-7-30pct-2026-12-11  
**Предыдущая базовая задача:** https://github.com/saxaravgl-creator/Vloge/blob/main/2ESDS/EXECUTION_TASKS/2ESDS_STAGE_1_7_FULL_UI_INTERACTION_AUDIT_AND_RECURSIVE_COMPLETION_2026-12-10.md  
**Принятая UX/UI спецификация:** https://github.com/MyFajr/TZ/blob/main/2ESDS/STAGE_5_7_UX_UI_PRODUCT_SPEC.md

---

## 0. Цель и полномочия

Владелец передал конкретные проблемы, обнаруженные при ручном использовании 2ESDS 0.1.3, и разрешил исполнителю самостоятельно выбирать технические решения. Цель — довести Palette/Background library до предсказуемого поведения полноценной визуальной галереи, сделать большой предпросмотр основным сценарием работы с объектом, восстановить достоверность импорта, сортировки, выбора и навигации, устранить видимые английские UI-строки и доказать работу интерактивных путей автоматизированными тестами.

Это не задача «подправить CSS по скриншоту». Нужно проследить и исправить реальные цепочки:

**контрол пользователя → UI state → typed action → use case → repository → durable storage → authoritative reload → обновлённый каталог/preview → достоверная обратная связь.**

Исполнитель имеет полномочия самостоятельно:
1. Изучить первичные Stage 5–7 требования, текущие source files, схемы, ADR, тесты, предыдущие отчёты и фактическую реализацию.
2. Проверить каждую описанную проблему по исходному коду и воспроизводимому сценарию; отделить подтверждённую причину от гипотезы.
3. Выбрать современное, расширяемое и минимально сложное решение в рамках принятых продуктовых контрактов.
4. Исправить подтверждённые дефекты, изменить UI/архитектурные границы там, где это оправдано, добавить тесты, обновить installable package и документы.
5. Проверить не только наличие обработчика, но и фактический пользовательский путь с наблюдаемым результатом.
6. Продолжать до исчерпания доступных READY-задач; не останавливаться после одного отчёта, первого тестового запуска или промежуточного коммита.
7. Не спрашивать владельца о рядовом выборе реализации, тестового инструмента, компонента или стиля. Owner-only decision нужен только при изменении уже принятых данных, продуктовой семантики или нормативного контракта; независимые задачи при этом продолжаются.

**Граница физической проверки:** тестирование на реальном телефоне, реальном Android Obsidian, реальном Desktop Obsidian и в vault владельца сейчас полностью исключено из scope и не является блокером. Выполнять source-level, unit, integration, DOM/UI-harness, accessibility-structure, browser-like и responsive-viewport simulation тесты. Нельзя утверждать, что реальный host/device был проверен. Не запрашивать установку у владельца в рамках этой задачи.

---

## 1. Базовое состояние и факты

Live GitHub readback на момент подготовки задания подтвердил:

| Поле | Состояние |
|---|---|
| Официальный продукт | MyFajr/2esds |
| Установочная ветка | delivery/android-installable |
| Последний подтверждённый HEAD | 11b0c3b683bafc0e26bb9038f0539a0cc0334743 |
| Версия | 0.1.3 |
| CI на этом SHA | PASS — 98 test files / 1,103 tests |
| Package на этом SHA | PASS |
| PR #36 | MERGED |
| PR #37 | MERGED |
| Официальный install ZIP SHA-256 | e69b78c4b7c73f67f0e6fe691ecee8dbff473183c8ff3880f9d3490d345cc315 |

Доказательства базовой точки:
- CI: https://github.com/MyFajr/2esds/actions/runs/48545220330
- Package: https://github.com/MyFajr/2esds/actions/runs/48545220405
- PR #36: https://github.com/MyFajr/2esds/pull/36
- PR #37: https://github.com/MyFajr/2esds/pull/37
- Master handoff: https://github.com/saxaravgl-creator/Vloge/blob/main/2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md

Эти результаты относятся к указанному базовому SHA. Они не доказывают устранение новых проблем из этой задачи. Перед первым изменением повторно получить live HEAD и состояние ветки; все новые CI/Package результаты привязывать к одному exact SHA.

### 1.1. Наблюдения владельца

Наблюдения основаны на двух скриншотах текущей библиотеки/экрана details-preview и на описанном владельцем сценарии:

1. Компактный предпросмотр не демонстрирует Callouts и разнообразные цветовые/семантические акценты так, как ожидается от настоящей Palette.
2. Переводы и названия отдельных UI-элементов смешивают русский и английский: среди видимых примеров — “Palette Library”, “Edit”, “Version history”; после ZIP-импорта открывается англоязычный интерфейс импорта.
3. Сортировка и переключение Grid/List воспринимаются как ненадёжные: выбранные режимы не дают очевидного и корректного изменения содержимого/порядка либо трудно понять, что именно применено.
4. ZIP с Background был импортирован, но ожидаемый объект не появился в разделе Background.
5. Нажатие на Palette должно открывать большой визуальный preview, а не оставлять пользователя на компактной карточке/техническом details-экране.
6. В большом preview необходимы действия: Apply, Next, Previous, Favorite, Delete/Trash, Close. Дополнительное Edit может находиться в явной дополнительной группе.
7. Нижняя навигация самого 2ESDS (Палитры / Фоны / Избранное / Недавние / Меню) перегружена и визуально неудобна.
8. Кнопка/команда открытия 2ESDS из интерфейса Obsidian должна открывать рабочую область плагина как центральную вкладку/заметку, а не постоянно уводить её в правую боковую панель.
9. У каждой Palette и Background должен оставаться доступен отдельный checkbox выбора. Обычное нажатие по содержимому карточки открывает preview; checkbox только меняет состояние selection.
10. Библиотека Palette должна выглядеть как галерея: визуальные карточки категорий/папок и отдельные карточки Palette, в том числе объекты без категории. Внутри категории — карточки её элементов.

Не объявлять наблюдение доказанным дефектом до воспроизведения. Каждую проблему зафиксировать в issue/evidence register с шагами, фактическим результатом, root cause и regression test.

### 1.2. Подтверждённая причина открытия справа

В текущем product source, в функции ESDSPlugin.activateMainView() файла src/app/lifecycle/plugin.ts, новый leaf создаётся выражением:

workspace.getRightLeaf(false) ?? workspace.getLeaf(true)

Так как getRightLeaf(false) возвращает боковой leaf, root-вариант может вообще не использоваться. Это согласуется с жалобой, что команда открытия показывает плагин в правой панели.

Исправить путь открытия в центральной рабочей области. При этом сохранить reuse существующего leaf и защиту от повторного открытия нескольких экземпляров. Не переносить UI плагина в оболочку Obsidian и не пытаться вручную имитировать системную панель команд.

Официальная документация Obsidian Workspace различает root leaf и боковые панели: getLeaf(true) создаёт новый leaf в root split, а getLeftLeaf()/getRightLeaf() относятся к sidebars. Источник: https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Workspace.md

### 1.3. Исходный тестовый ZIP

Владелец приложил архив 2ESDS_English_Galaxy_Palette_and_Background.zip. Проверка структуры показала:
- 1 Palette;
- 1 Background;
- manifest.json и recents.json;
- контрольные SHA-256 исходных записей.

Одной Palette недостаточно для осмысленной проверки сортировки, плотности карточек, категорий, пустых категорий, отдельных объектов без категории, поиска, избранного и пагинации. Поэтому к задаче приложен расширенный тестовый пакет — см. §9.

---

## 2. Жёсткие продуктовые и архитектурные ограничения

Сохранять текущие принятые контракты Stage 5–7:

1. Palette и Background остаются двумя независимыми типами сущностей, с отдельными схемами, repositories/query scopes, actions, preview models, applied state и редакторами. Никакого неявного пересечения типов.
2. Существующие 30 Semantic IDs, определения и пять групп не менять.
3. Не добавлять Light/Dark variants. Фиксированный стиль оболочки 2ESDS не должен автоматически переключаться вслед за темой Obsidian или ОС.
4. Не задавать фон ячеек/строк/колонок таблицы.
5. Использовать только утверждённые стандартные Obsidian Callout families и принятый markup contract. Не добавлять 32 декоративных Callout.
6. Не вводить ::: syntax и не обходить статус/границы ADR-002.
7. Не менять реальные заметки, YAML/frontmatter/Properties или содержимое vault для предпросмотра.
8. Preview является read-only демонстрацией. Он не применяет Palette/Background к реальной заметке и не изменяет текущую применённую конфигурацию до явного Apply.
9. Apply Palette не меняет Background; Apply Background не меняет Palette. Снятие одного оформления не удаляет другое.
10. UI не пишет напрямую в plugin data или repository. Все mutations проходят через canonical Action Registry, dispatcher/use case и persistence adapter.
11. Не добавлять новый UI framework, тяжёлый DI container, микросервисы, event sourcing или глобальный service locator. Предпочтителен существующий framework-free renderer, typed state и feature-oriented modular monolith.
12. Не добавлять крупную runtime-зависимость ради сортировки, карточек, анимаций или одного экрана.
13. Не превращать архивный импорт в исполнение HTML, JS или произвольного кода. Оставить схемы, path validation, ZIP budgets, SHA-256, backup/recovery и существующие ограничения.
14. Не показывать fake-success. Сообщение об успехе допустимо только после подтверждённой операции и readback.
15. Не добавлять одновременно Palette и Background в одну типизированную библиотеку как неразличимые карточки.
16. Новые пользовательские команды должны иметь stable Action ID там, где действие относится к продуктовой команде; не создавать дублирующие ID для существующей семантики.
17. Физические Android/Desktop проверки владельца в эту задачу не входят. Не создавать для них обязательный acceptance gate.

Если изменение нарушает owner-approved контракт, сначала зафиксировать точный конфликт и выбрать безопасное решение, которое сохраняет контракт. Не менять product semantics молча.

---

## 3. Направление UX: библиотека как Gallery

### 3.1. Основной каталог Palette и Background

Реализовать единый визуальный паттерн каталога с раздельными typed scopes.

Внутри выбранной библиотеки показывать два вида содержимого:
- **Категории (папки/альбомы):** визуальные category tiles с обложкой/образцом, названием и реальным количеством элементов.
- **Отдельные элементы:** карточки Palette или Background, не относящиеся к категории, в отдельной секции «Без категории» либо в общем режиме «Все элементы» согласно текущему route/query contract.

Категории должны открываться как самостоятельные экраны. В них показывается содержимое только выбранной категории; возврат восстанавливает выбранный вид, sort, filter, search query, scroll anchor и selection в соответствии с контрактом.

Для каждой Palette-карточки:
- визуальный мини-preview реальных цветов семантических ролей;
- название;
- категория/«Без категории»;
- favorite state;
- applied state, если объект применён;
- доступный checkbox;
- дополнительная метаинформация, если она реально хранится;
- контекстное меню без дублирования основных действий.

Для каждой Background-карточки:
- реальный образец Background с результатом композиции поддерживаемых слоёв;
- название, категория, favorite/applied state;
- доступный checkbox;
- никаких подмен Background образцом Palette.

Не показывать искусственные даты, фальшивые количества, фиктивные обложки или технические IDs вместо пользовательского имени. Если значение неизвестно — явно опустить или показать нейтральное «Неизвестно» по принятому контракту.

### 3.2. Сетка / список / плотность

Развести три независимых настройки:

- **Вид:** Сетка или Список.
- **Плотность:** Крупная / Средняя / Компактная.
- **Сортировка:** порядок элементов.

Смена Grid/List обязана менять реальную структуру/компоновку карточек, а не только подсветку кнопки. Смена density должна заметно менять размер и/или число колонок карточек, не ломая текст, checkbox и действия.

Поведение:
- телефоно-подобная узкая ширина: 1–2 колонки в зависимости от доступного content width и минимального размера карточки;
- средняя ширина: адаптивная сетка с несколькими колонками;
- широкая панель: 3–4 колонки или список, выбранный пользователем;
- в List — реальный вертикальный ряд с компактным образцом, названием и действиями;
- в Grid — карточка с заметным визуальным preview.

Не переносить в DOM всю библиотеку разом. Сохранять lazy/paged rendering, stable selection model и ограничения по нагрузке.

Состояния Palette и Background для view/density сохранять раздельно, если так определено текущими LibraryPreferences. Переход между Grid/List не должен сбрасывать сортировку, фильтры, query или выбранные элементы.

### 3.3. Организация контролов

Перестроить визуально тесную группу чипов/кнопок на скриншоте. Не показывать одновременно все возможные настройки как длинный набор одинаковых pills.

Предлагаемая структура:
- компактная верхняя зона с названием текущего раздела и ключевыми действиями;
- поиск;
- активные категории/фильтры в отдельной полосе;
- понятная группа «Вид» (Сетка/Список);
- отдельное меню/контрол «Сортировка»;
- отдельный контрол «Плотность»;
- карточки галереи;
- при selection — отдельная контекстная toolbar с количеством и массовыми действиями.

Сортировка и View не должны визуально выглядеть как один переключатель. Выбранные значения должны быть явно видны. Не прятать checkbox выбора в overflow. Кнопки должны иметь понятные русские подписи/accessibility names.

### 3.4. Внутренняя нижняя навигация 2ESDS

Обновить bottom navigation самого плагина:
- Палитры;
- Фоны;
- Избранное;
- Недавние;
- Меню.

Сохранить функциональность пяти destinations и их canonical actions. Улучшить иерархию: ясный active state, узнаваемые иконки, короткие подписи, согласованные touch targets, отсутствие визуально одинаковых конкурирующих рамок/свечений и разумная плотность.

Адаптировать по ширине контейнера:
- узкая область — компактная нижняя панель с пятью понятными destination labels/icons;
- средняя/широкая область — допустима навигационная rail/side navigation в пределах области 2ESDS, если это улучшает читаемость;
- не перекрывать контент, системный интерфейс Obsidian или safe-area;
- не создавать вторую «нижнюю панель Obsidian» внутри приложения;
- не убирать доступ к любой из пяти destinations.

Не копировать Samsung Gallery буквально. Использовать принципы её галерейной навигации, но сохранить собственный фиксированный AMOLED Neon Gradient Outline и product identity 2ESDS. Не добавлять градиентную обводку каждому элементу подряд.

---

## 4. Полноценный большой предпросмотр Palette и Background

### 4.1. Вход в preview

Нажатие на основную область Palette или Background card открывает большой, отдельный экран предпросмотра текущего объекта. Checkbox, favorite и другие явно отдельные controls не должны открывать preview.

Большой preview — основной сценарий просмотра элемента и должен выглядеть как демонстрация оформления заметки, а не как техническая карточка с кратким описанием.

### 4.2. Обязательное содержимое

Для Palette:
- название и category;
- ясно обозначенный тип Palette;
- большой реалистичный образец учебной заметки;
- заголовки H1–H3 и другие поддерживаемые уровни;
- обычный текст;
- разные семантические роли текста/акцентов с визуально отличимыми цветовыми значениями;
- термин/иностранное слово, перевод, транскрипция/IPA, пример;
- bold/italic/inline code/code block;
- таблица без фонов ячеек, строк и колонок;
- все применимые стандартные Obsidian Callouts, включая note/info/tip/warning/danger/success/question/example/quote/abstract/bug/todo в пределах принятого Callout v1.2 контракта;
- Callout preview использует actual Palette semantic colors и правильные role mappings, а не только нейтральную рамку;
- preview показывает достаточно ролей/примеров для визуальной проверки полного набора; разрешено несколько демонстрационных секций/переключаемых neutral sample layouts, но не один крошечный набор из шести случайных чипов вместо полного preview.

Для Background:
- крупный preview реального composite результата из поддерживаемых layers;
- базовый цвет, opacity, blend/gradient/radial layers с применением текущего renderer capability;
- если текущая surface не может показать слой, вывести честную диагностику с кодом/причиной; не рисовать выдуманное свечение;
- Palette не подставляется как Background.

При демонстрации Palette + Background вместе явно показать, какая Palette и какой Background используются в demo; пользователь должен иметь возможность отключить один из них для изолированной проверки. Никакое действие preview не меняет реальную заметку.

### 4.3. Панель действий preview

В большом preview должны быть доступны:
1. **Предыдущая** — предыдущий объект в текущей отсортированной/отфильтрованной последовательности.
2. **Следующая** — следующий объект в той же последовательности.
3. **Применить** — применяет только текущий объект, не закрывает preview.
4. **В избранное / Убрать из избранного** — немедленно отражает состояние после подтверждённой операции.
5. **В корзину** — перемещает объект в Trash по действующему безопасному контракту; destructive confirmation обязателен там, где требует профиль.
6. **Закрыть / Назад** — возвращает в каталог, сохраняя поисковый запрос, сортировку, фильтры, категорию, позицию прокрутки и применимый selection state.

Дополнительно:
- **Редактировать** — доступная команда, но не должна конкурировать визуально с Apply/Next/Previous;
- overflow «Ещё» может содержать дублировать, переместить, экспортировать и сведения;
- индикатор позиции, например «7 из 15»;
- на первом объекте «Предыдущая» disabled; на последнем «Следующая» disabled;
- не использовать неожиданный циклический переход;
- swipe gestures могут быть дополнительным способом, но никогда не заменяют видимые кнопки.

Для всех кнопок обеспечить точный feedback: успех только после результата; отказ/конфликт/отмена явно отражаются; нельзя отображать выбранное значение, если action не завершился.

### 4.4. Изоляция предпросмотра

Проверить, что preview:
- не вызывает apply/unapply автоматически;
- не пишет в real vault;
- не меняет YAML/frontmatter;
- не мутирует сохранённую Palette/Background;
- при смене sample не теряет навигационный объект;
- при ошибке рендера оставляет экран доступным и предлагает безопасный возврат;
- корректно переключается между Palette и Background preview;
- повторно использует существующие renderer/RenderPlan/adapter capabilities, не вводит параллельный renderer.

---

## 5. Checkbox и сквозная модель выделения

Checkbox должен быть доступен у каждой Palette и Background card всегда, а не появляться только после входа в особый режим.

Правила:
- checkbox выбирает/снимает только соответствующий объект;
- обычное нажатие по содержимому карточки открывает большой preview;
- checkbox не открывает preview;
- long-press на мобильной модели остаётся дополнительным способом включить/изменить selection, но не единственным способом выбора;
- выбор обозначается checkmark и ясной рамкой/состоянием; цвет не единственный сигнал;
- счётчик «Выбрано: N» видим в selection toolbar;
- selection сохраняется при сортировке, фильтрах, paging и re-render в соответствии с snapshot semantics;
- selection model не зависит от того, какие DOM nodes сейчас смонтированы;
- смена Grid/List/density не очищает выбор;
- действия bulk применяются только к валидному selected snapshot и не смешивают Palette/Background;
- Apply нескольких Palette одновременно или нескольких Background одновременно не предлагается, если это не предусмотрено контрактом;
- bulk move/favorite/export/trash сохраняют текущие confirmation, per-item outcome и typed-scope restrictions.

Accessibility:
- native checkbox или семантически эквивалентный контрол;
- доступное имя включает название и тип объекта;
- выбранное состояние читается screen reader;
- focus не теряется после re-render.

---

## 6. Сортировка, фильтры, поиск и категории

### 6.1. Сортировка элементов

Сопоставить UI controls с фактическим CatalogQuery и repository result. Проверить полный список поддерживаемых вариантов Stage 5:

- По умолчанию / порядок в категории;
- Название А–Я;
- Название Я–А;
- Изменены недавно;
- Изменены давно;
- Созданы недавно;
- Созданы давно;
- Использовались недавно;
- Использовались давно.

Если конкретное поле отсутствует или неизвестно для объекта, не подменять его текущей датой. Не показывать неподдерживаемую сортировку. Неизвестные даты должны иметь стабильную политику, предпочтительно после известных значений, с явно зафиксированным поведением в тестах.

Обязательные свойства:
- реальная смена результата и последовательности карточек после выбора сортировки;
- deterministic ordering и стабильный tie-break (updatedAt, normalized name, stable ID — в зависимости от базового sort contract);
- повторный выбор текущей сортировки не портит selection/navigation;
- сортировка не меняет category order;
- category sort отдельно от item sort;
- состояние sort visible/persisted;
- при возврате из preview восстанавливается та же сортировка;
- search ranking соблюдает Stage 5 §8 и D2; выбранная сортировка применяется как tie-breaker, если query активен.

### 6.2. Сортировка категорий

Отдельно проверять:
- ручной порядок;
- название А–Я / Я–А;
- количество элементов (включая корректную работу с пустой категорией);
- дату изменения, если поле реально имеется в category model.

Sort categories никогда не изменяет порядок Palette внутри категории и наоборот.

### 6.3. Фильтры и поиск

Проверить:
- поиск внутри текущей категории и во всей текущей библиотеке;
- отдельные typed queries Palette и Background;
- точное ранжирование по Stage 5;
- сохранение query и filter state при open/close preview;
- Reset filters не очищает query;
- active filter chips соответствуют реальным применённым фильтрам;
- stale query responses не перезаписывают более новые результаты;
- категория/поиск/фильтр не приводят к тихой потере выделения;
- empty search, filtered empty, empty category и loading/error states различимы.

### 6.4. Категории

Проверить и довести:
- отдельный экран категорий с preview/обложкой и точным count;
- открытие категории показывает все её объекты данного ownerKind;
- uncategorized objects доступны из «Все элементы»/«Без категории»;
- пустые категории видимы в общем списке категорий и пригодны как destination для move;
- Palette category никогда не принимает Background, и наоборот;
- pin/hide affects quick strip only, not full catalog;
- category sort и item sort independent;
- category count обновляется после import, move, trash, restore и reload;
- после импорта категории и принадлежность объектов сохраняются.

---

## 7. ZIP import: Background не должен пропадать после успешного импорта

Это критический сценарий, поскольку пользователь сообщил, что Background загрузил через ZIP, но в библиотеке объект не появился.

Не ограничиваться тестом парсера. Проследить import path от UI entry point до authoritative reload.

Обязательный сценарий для каждого import scope:
1. UI открывает соответствующий file picker.
2. ZIP читается, manifest и все entries проверяются.
3. Preflight показывает фактические типы и число объектов.
4. Выбор объекта/категории/конфликтов работает с правильным typed scope.
5. Commit imports exactly requested records.
6. Library repository сохраняет Palette, Background и Category records.
7. Persisted state прошёл write/readback проверку.
8. Catalog query для Palette и Background получает свежие записи после commit и reload.
9. Импортированный Background появляется в Background library сразу после подтверждённого commit или после предусмотренного refresh; нет необходимости вручную перезапускать Obsidian.
10. Повторный запуск приложения/повторная загрузка state не теряет Background.
11. Result report точно показывает imported/updated/skipped/conflict/failed.

Проверить три entry points отдельно:
- import Palette ZIP;
- import Background ZIP;
- import full mixed bundle ZIP.

Обязательные regression cases:
- один Palette;
- один Background;
- mixed archive (Palette + Background + Categories);
- 15 Palette test fixture из §9 + Background;
- archive with duplicate record IDs / category IDs;
- wrong typed category owner;
- corrupted payload/hash/size/manifest;
- unsupported schema version;
- cancel before commit;
- durable storage unavailable;
- failed write/readback and rollback;
- import partial failure and truthful per-item outcome;
- duplicate re-import/idempotent conflict path.

Нельзя показывать success toast до authoritative repository update и подтверждённого persistence result. При failed commit не добавлять карточку оптимистично так, будто объект сохранён.

---

## 8. Русская локализация: полный пользовательский UI

Владение языком UI — русский. Требуется не точечный перевод двух кнопок, а source-wide аудит всех пользовательских строк.

Обязательно пройти:
- все route names и page headers;
- top bars, bottom navigation, side navigation;
- карточки, категории, empty states;
- preview, editor, selection toolbar;
- сортировку, фильтры, поиск, density labels;
- context menus и overflow;
- Obsidian commands, ribbon tooltip/title и custom view display text;
- dialogs/modals/confirmations;
- ZIP import inspector, nested ZIP browser, conflict resolver, preview, progress, cancel, report and error messages;
- backup/restore, Trash, activity log, operation report, diagnostics;
- notices, validation errors, warnings, success/failure/partial/cancelled/outcome-unknown;
- accessibility labels, aria-label/title/tooltip и screen-reader announcements.

Известные видимые примеры для проверки: “Palette Library”, “Edit”, “Version history”, “Inspect nested ZIP archives”, “Open”, “Back”, “Use this archive”, “Cancel”, а также англоязычные сообщения после ZIP import.

Текущая RU dictionary уже содержит часть ключей (например Palette Library / Edit equivalents, sort labels), поэтому:
1. повторно использовать существующие ключи, где семантика совпадает;
2. добавить недостающие ключи в единый typed locale module;
3. не создавать дублирующие словари в разных UI modules;
4. не оставлять пользовательские строки захардкоженными в platform adapters;
5. не заменять тексты механическим автопереводом, если это ломает контекст.

Проверять строки в UI по реальным rendered screens и imported workflows. Внутренние API/enum/technical identifiers могут оставаться английскими, если не видны пользователю. Названия продукта и Palette могут сохранять brand English только когда это часть имени собственного; названия controls и действий — русские.

Автоматические проверки:
- scan новых/изменённых UI modules на непереведённые literals;
- locale key parity / typed compile checks;
- test rendered Russian labels для ключевых routes, dialogs и ZIP wizard;
- проверка accessibility name/tooltip совпадает по смыслу с русским действием;
- exact UI strings in notices/results, including failures.

---

## 9. Тестовый пакет: 15 Palette + Background

Создан отдельный ZIP для воспроизводимой проверки каталога и импортируемых типов:

**Файл:** 2ESDS_15_Palettes_and_Background_Test_Pack.zip  
**SHA-256:** 98d8f279ed15040494b297a0584fc15c5167e6859d52f30b90109c2ba1118635  
**Состав:** 15 разных Palette, 3 Palette-category records (две непустые категории и одна пустая) и 1 Background из исходного ZIP.

Пакет построен по действующему формату 2ESDS ZIP:
- format 2esds-zip / version 1;
- package schemaVersion 2;
- SHA-256 manifest entries, byteSize и stateIntegrity;
- recents.json;
- Palette payload сохраняет все 30 утверждённых Semantic IDs;
- Background сохраняется отдельно как самостоятельная сущность;
- типы и связи categoryId не смешиваются.

Назначение набора:
- 15 объектов дают разнообразную сортировку;
- категории и пустая категория проверяют album/category screens и bulk move destination;
- объекты без категории проверяют «Без категории»;
- favorite flags тестируют фильтр/избранное;
- даты создания/обновления позволяют проверить сортировку;
- Background проверяет импорт и его появление в своей библиотеке.

Архив ZIP integrity, SHA-256 каждой записи и SHA-256 package manifest сверены при генерации. После импорта исполнителю необходимо повторить эти проверки средствами самого 2ESDS parser/import pipeline, а не считать генерацию архива доказательством работы импорта.

**Ожидаемая ручная последовательность владельца после завершения кода не требуется в рамках этой задачи.** Пакет остаётся доступным владельцу как отдельный fixture для последующей собственной проверки.

---

## 10. Сквозной QA: все кнопки и видимые элементы

### 10.1. Обязательный метод

Для каждого canonical Action ID и каждого видимого control связать:
- requirement/Action ID;
- конкретный UI entrypoint/route;
- accessible role/name;
- rendered enabled/disabled/hidden state и reason;
- typed dispatcher input;
- handler;
- use case;
- repository/persistence mutation или read operation;
- authoritative resulting state;
- displayed feedback;
- confirmation/cancel/undo/retry behavior, где применимо;
- regression test ID и evidence.

Не засчитывать как E2E:
- только наличие ID в registry;
- только наличие handler;
- только прямой вызов handler без UI entrypoint;
- только поиск строки или наличие DOM label;
- тест, который нажимает кнопку, но не проверяет observed state/result;
- зелёный CI сам по себе.

### 10.2. Тестирование реальных интеракций

Использовать существующий UI harness и framework-free DOM renderer. Писать tests в стиле поведения пользователя, предпочитать queries по role + accessible name вместо CSS selector там, где это возможно.

Клик/нажатие/checkbox/menu control должен:
- вызвать ожидаемую typed action ровно один раз;
- передать корректный target/input;
- изменить только ожидаемый domain state;
- обновить UI;
- показать подтверждённый outcome;
- пережить re-render;
- сохраниться при authoritative reload, если это mutation;
- отменяться безопасно, если пользователь выбирает Cancel.

Использовать integration tests UI → dispatcher → use case → repository/persistence → presenter. Добавить fault injection на критичных persistence/import paths. Keyboard activation, focus, focus return и accessibility labels проверить для ключевых control/dialog flows. Для DOM harness отличать simulation evidence от реального Obsidian host.

### 10.3. Инвентарь элементов

Сделать актуальный inventory как минимум для:
- всех пяти bottom-nav destinations и команд открытия;
- всех category tiles, chips, rows и overflow controls;
- Palette/Background cards, card body и checkbox;
- Grid/List, density и sort controls;
- search/filter controls и reset/apply;
- preview Previous/Next/Apply/Favorite/Trash/Close/Edit/More;
- import file selection, inspect/nested archive, selection, conflict resolution, commit, progress, cancel/report;
- background/palette apply/unapply;
- bulk select/clear/move/favorite/trash/export;
- dialogs, confirmation controls, notices, error/empty/loading states;
- Menu import/export/backup/restore/Trash/activity/diagnostics/settings.

Каждый отображённый control должен иметь рабочую функцию либо быть скрыт/disabled с честной причиной. No-op controls запрещены.

### 10.4. Регрессия предыдущих action paths

Не ухудшить остальные 121 canonical actions. Пересчитать live registry count. Обновить 121-action matrix:
- tested from UI end-to-end;
- covered by integration/DOM scenario but no dedicated individual UI path;
- handler-only/unit-only;
- deprecated alias;
- intentionally unavailable/hidden by stage/capability;
- not applicable with explicit reason.

Цель — закрыть все применимые пользовательские пути, а не получить искусственный отчёт «121/121 PASS» за счёт наличия обработчика.

---

## 11. Технический план и правила реализации

### W01 — Reproduce and map
- Re-fetch exact delivery HEAD.
- Read current implementation for catalog render, sorting, category queries, details/preview navigation, selection, bottom nav, import flow and Obsidian view activation.
- Reproduce issues using uploaded test ZIP and fixture suite.
- Produce root-cause table: symptom / reproduction / source path / actual cause / severity / acceptance test.

### W02 — Gallery information architecture and UI state
- Define a typed, explicit view model for category tiles, unassigned objects and item cards.
- Separate view, density, item sort, category sort, query and filter state.
- Preserve state across preview/details and back navigation.
- Avoid duplicating state between renderer, controller and repository.
- Keep Palette/Background typed scope boundaries.

### W03 — Large preview
- Implement full-size preview as the default object-open path.
- Add navigation sequence and all required controls.
- Ensure semantic color roles and Callout mapping appear correctly in preview.
- Preserve non-mutation guarantee.

### W04 — Selection and catalog controls
- Always-visible checkbox and stable selection snapshot.
- Real Grid/List difference.
- Real density change.
- Complete item and category sorting with deterministic tie-breaks.
- Add category folders/uncategorized items and correct counts.

### W05 — ZIP import and durable readback
- Diagnose why imported Background fails to appear.
- Make the correct data mutation visible in Background query after successful commit.
- Verify package and typed data integrity.
- Update the UI after commit through authoritative state, not a local fake cache.
- Cover single-type and mixed bundle import.

### W06 — Obsidian central workspace opening
- Replace the right-sidebar-first activation path with a root/central tab path.
- Reuse an existing appropriate 2ESDS root leaf; avoid duplicate tabs.
- Ensure both Obsidian command palette and ribbon/icon entry points activate the central plugin tab.
- Re-check lifecycle and view registration, focus/active leaf and repeated invocation.
- Do not use getRightLeaf() for the default central-open command.

### W07 — Russian localization
- Audit every visible user-facing string.
- Consolidate strings in typed RU locale.
- Translate nested ZIP import wizard, view labels, controls, diagnostics and feedback.
- Add translation regression tests.

### W08 — Visual polish and accessibility
- Refine bottom nav and Gallery card hierarchy.
- Responsive layout simulation for narrow/medium/wide panes and content widths.
- Ensure keyboard focus, accessible name/role/state, selected state beyond color, status announcements and product touch target.
- Keep fixed AMOLED visual identity and use neon accent sparingly.

### W09 — Full regression and evidence
- Run targeted tests per workstream.
- Run full check:full and Package on same exact new product HEAD.
- Read raw Actions logs and confirm actual job results.
- Independently verify ZIP archive entries, manifest, inner SHA-256 and exact package artifact.
- Publish complete report, updated matrices and resume checkpoint.
- Re-audit READY backlog and continue until no useful in-scope READY work remains.

Технический принцип:
- малые typed modules и единый источник presentation state;
- существующий framework-free renderer и feature-oriented modular monolith;
- единый переиспользуемый gallery presentation с discriminated Palette/Background view models;
- UI components остаются тестируемыми, без бизнес-логики в click handlers;
- новую зависимость добавлять только при доказанной необходимости и с оценкой maintenance cost.

---

## 12. Acceptance criteria

Workstream можно считать PASS только с кодовым доказательством и повторяемым тестом. Вся задача завершена только после закрытия P0/P1 и явного описания оставшихся P2.

| ID | Приоритет | Критерий приёмки |
|---|---:|---|
| GUX-001 | P1 | Palette и Background catalogs показывают category tiles и individual item cards; uncategorized items остаются доступны. |
| GUX-002 | P1 | У каждой карточки доступен checkbox; tap по телу открывает preview; checkbox не открывает preview. |
| GUX-003 | P1 | Grid/List реально меняет layout; density реально меняет размер/колонки и сохраняется отдельно для каждой библиотеки. |
| GUX-004 | P1 | Каждый поддерживаемый sort option меняет наблюдаемый порядок корректно; category sort независим. |
| GUX-005 | P1 | Query, filters, sort, layout, density и scroll context сохраняются после preview open/close и возврата. |
| GUX-006 | P1 | Нажатие на Palette/Background открывает большой preview с Previous, Next, Apply, Favorite, Trash и Close. |
| GUX-007 | P1 | Previous/Next проходят текущую filtered/sorted sequence и отключаются на границах без wrap. |
| GUX-008 | P1 | Palette preview показывает semantic role colors и стандартные approved Callouts с правильным mapping. |
| GUX-009 | P1 | Background preview отображает реальный composite поддерживаемых layers и честно показывает omissions. |
| GUX-010 | P0 | Импортированный Background появляется в Background catalog после commit/readback и остаётся после reload. |
| GUX-011 | P1 | Palette и Background preview/apply/selection не влияют друг на друга. |
| GUX-012 | P1 | Внутренняя bottom nav 2ESDS стала ясной, адаптивной и сохраняет все пять destinations. |
| GUX-013 | P1 | Obsidian command/ribbon launch открывает 2ESDS в центральном/root workspace; repeated launch не создаёт дубликаты. |
| GUX-014 | P1 | Все user-facing UI strings в проверенных маршрутах и ZIP workflows на русском; незамеченных английских controls нет. |
| GUX-015 | P1 | ZIP wizard, nested ZIP browser, ошибки, progress, cancel и report локализованы и показывают truthful state. |
| GUX-016 | P1 | Проверяемые actions изменяют ожидаемое domain state ровно один раз; UI отражает authoritative result. |
| GUX-017 | P1 | Destructive actions, cancel и conflict paths соблюдают confirmation и no-mutation-on-cancel. |
| GUX-018 | P1 | Fixture из 15 Palette + 3 categories + 1 Background импортируется и позволяет тестировать каталог, сортировку, selection и оба типа. |
| GUX-019 | P1 | В проверенных Gallery/preview/import/navigation surfaces нет fake-success и no-op controls. |
| GUX-020 | P1 | Все проверенные controls имеют accessible names/roles/states; keyboard activation и focus корректны в UI harness. |
| GUX-021 | P1 | Большие каталоги остаются paged/lazy; DOM не растёт без ограничения. |
| GUX-022 | P1 | Схемы, package integrity и Palette/Background category type isolation не регрессировали. |
| GUX-023 | P1 | Full CI и Package PASS на одном exact final product SHA; raw logs и artifact сверены. |
| GUX-024 | P2 | Spacing, card hierarchy, active indicators и responsive simulations соответствуют Stage 5 visual system. |
| GUX-025 | P2 | Acceptance/evidence matrices и HANDOFF обновлены exact SHA и остатками. |

Численные performance thresholds не придумывать. Зафиксировать fixture size, команду, повторы, environment и наблюдаемые timings; предлагать budget только при наличии product requirement или измеримых target-device данных.

---

## 13. Обязательные deliverables

Публиковать в Vloge append-only, если canonical file уже существует:

1. 2ESDS/EXECUTION_REPORTS/GALLERY_UX_INTERACTION_REMEDIATION_REPORT_2026-12-11.md — root causes, changes, exact commits, tests, results and residuals.
2. 2ESDS/INTEGRATION_AUDIT/GALLERY_UX_ACCEPTANCE_MATRIX_2026-12-11.md — GUX-001…GUX-025 with evidence.
3. 2ESDS/INTEGRATION_AUDIT/GALLERY_UI_CONTROL_E2E_MATRIX_2026-12-11.md — visible control → action → use case → persistence/readback → feedback → test.
4. 2ESDS/INTEGRATION_AUDIT/GALLERY_SORTING_AND_SELECTION_TEST_MATRIX_2026-12-11.md.
5. 2ESDS/INTEGRATION_AUDIT/GALLERY_PREVIEW_CALLOUT_COLOR_TEST_MATRIX_2026-12-11.md.
6. 2ESDS/INTEGRATION_AUDIT/GALLERY_IMPORT_LOCALIZATION_MATRIX_2026-12-11.md.
7. Обновить 2ESDS/MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md append-only: task, fixture, latest state and exact resume point.
8. Product code/tests передать через focused implementation branch и PR в MyFajr/2esds:delivery/android-installable.
9. Повторяемый fixture package с verified SHA-256 и inventory.

Если выполнение прервано tooling limits, опубликовать точный checkpoint: completed, exact SHA, pending actions, blockers и следующий READY task. Не объявлять completion до прохождения gates.

---

## 14. Research references and rationale

Перепроверить официальную документацию перед окончательным выбором реализации. Записать дату, relevant section, design implication и соответствующие code/test paths.

- Obsidian Workspace API — root leaf vs side leaves: https://github.com/obsidianmd/obsidian-developer-docs/blob/main/en/Plugins/User%20interface/Workspace.md
- Obsidian deferred views and revealing a view: https://docs.obsidian.md/plugins/guides/defer-views
- Obsidian plugin lifecycle: https://docs.obsidian.md/plugins/guides/lifecycle-management
- Obsidian plugin UI/release guidelines: https://docs.obsidian.md/plugins/releasing/guidelines
- Android adaptive layout and navigation patterns: https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns
- Android accessibility guidance (48dp touch target): https://developer.android.com/guide/topics/ui/accessibility/apps
- WCAG 2.2 Recommendation: https://www.w3.org/TR/WCAG22/
- WCAG 2.2 target-size and focus criteria must be treated in their own CSS px / exception rules, not confused with Android dp.

Текущий вектор: один product view/controller, clear typed scopes, central workspace opening, независимые библиотеки, визуальная gallery и детерминированное поведение. Не создавать новый framework или overengineering.

---

## 15. Completion and reporting rules

Владелец ожидает implementation и evidence, а не ещё один предварительный план. Сначала воспроизвести сценарии, затем реализовать и тестировать циклом. Не останавливаться после аудита.

В финальном ответе сообщить:
- ссылки на task и implementation report;
- PR и exact-SHA CI/Package evidence;
- fixture ZIP и SHA;
- оставшиеся ограничения без преувеличений.

**Physical Android/Desktop Obsidian host QA explicitly OUT OF SCOPE and must not be used as a completion blocker.** Automated simulation evidence must be labelled accurately; it is not host/device evidence.

Эта задача не разрешает Stage 8, публикацию release или создание version tag.
