# W1-B — Stage 3 master specification atomic source matrix

**Date:** 2026-12-12  
**Source:** `MyFajr/TZ/2ESDS_ТЗ_Этап_3_Архитектура_палитр_и_визуальная_модель.md`  
**Source ref:** `docs/phase-3-effects-builder-spec`  
**Source blob SHA:** `89925399d323b4823778b47f092ade481e7b1dc2`  
**Source line count:** 1688  
**Extracted source atoms:** 899  
**Authority treatment:** Project specification; branch-pinned; explicit owner approval status retained separately.

## Method and evidence boundary

One row is emitted for each normative list item/sub-item, table data row, or standalone normative line outside fenced examples. Section headings and code-fence contents are not requirements and are not counted. Source text is preserved verbatim with its exact 1-based line anchor. This is an auditable source-atomization shard, not an implementation PASS.

All implementation and test verdicts start as `NOT VERIFIED`. Source acceptance, executor adoption, implementation conformance, host runtime and performance remain separate statuses.

## Atomic source rows

| Requirement ID | Source line | Atom kind | Source atom (verbatim) | Implementation mapping | Test / exact evidence | Status |
|---|---:|---|---|---|---|---|
| S3-MAIN-0001 | 22 | NORMATIVE_LINE | **Обязательный регламент автономного выполнения:** [Дополнение — автономное выполнение и экономия токенов](2ESDS_ТЗ_Этап_3_Дополнение_Автономное_выполнение_и_экономия_токенов.md). Исполнитель обязан применять его вместе с настоящим ТЗ: продолжать 3.0–3.9 без необязательных пауз, фиксировать прогресс в WORKLOG, не повторять работу и останавливаться только по Definition of Done или реальному документированному блокеру. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0002 | 26 | TABLE_ROW | \\| Репозиторий \\| Назначение \\| Что разрешено в рамках этого ТЗ \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0003 | 28 | TABLE_ROW | \\| https://github.com/MyFajr/TZ \\| Технические задания, спецификации, ADR, архитектурные документы, матрицы и инструкции \\| Размещать и обновлять документацию Этапа 3 \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0004 | 29 | TABLE_ROW | \\| https://github.com/MyFajr/2esds \\| Исходный код Obsidian-плагина 2ESDS \\| Только читать для анализа совместимости и архитектурных ограничений; не менять код в рамках подготовки/согласования этого ТЗ \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0005 | 37 | LIST_ATOM | 1. Последние явные решения владельца проекта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0006 | 38 | LIST_ATOM | 2. Это ТЗ — границы и объём Этапа 3. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0007 | 39 | LIST_ATOM | 3. Принятая спецификация продукта 2ESDS версии 1.1 и каталог семантических классов v1.1. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0008 | 40 | LIST_ATOM | 4. Принятые результаты Этапов 1 и 2, фактический код и публичные API. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0009 | 41 | LIST_ATOM | 5. Официальная документация Obsidian, CodeMirror и Mermaid — для технических возможностей и совместимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0010 | 42 | LIST_ATOM | 6. Обоснованные инженерные предложения исполнителя. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0011 | 50 | LIST_ATOM | - архитектура независимой палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0012 | 51 | LIST_ATOM | - схема данных палитры с версиями схемы и правилами валидации; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0013 | 52 | LIST_ATOM | - каталог визуальных токенов и ролей; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0014 | 53 | LIST_ATOM | - карта соответствия всех 30 семантических классов визуальным слотам; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0015 | 54 | LIST_ATOM | - полный перечень структурных слотов Markdown/Obsidian; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0016 | 55 | LIST_ATOM | - спецификация типографики, поверхностей, фонов, блоков, границ и эффектов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0017 | 56 | LIST_ATOM | - отдельная спецификация inline code, fenced/indented code и токенов подсветки синтаксиса; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0018 | 57 | LIST_ATOM | - отдельная спецификация Mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0019 | 58 | LIST_ATOM | - отдельная спецификация стандартных Obsidian Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0020 | 59 | LIST_ATOM | - требования к контрасту, доступности, мобильной ширине и производительности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0021 | 60 | LIST_ATOM | - архитектурные контракты для Этапа 4; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0022 | 61 | LIST_ATOM | - тестовые fixtures, визуальная тестовая матрица и критерии приёмки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0023 | 62 | LIST_ATOM | - документированные ADR для значимых технических решений; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0024 | 63 | LIST_ATOM | - подробный WORKLOG и передача следующему этапу. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0025 | 65 | NORMATIVE_LINE | Этап 3 — в первую очередь архитектура и спецификация. Он не должен превращаться в преждевременную реализацию всего продукта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0026 | 75 | TABLE_ROW | \\| № \\| Этап \\| Ответственность \\| Результат \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0027 | 77 | TABLE_ROW | \\| 1 \\| Фундамент проекта \\| Инфраструктура, архитектура, TypeScript, сборка, CI \\| Принятый технический фундамент \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0028 | 78 | TABLE_ROW | \\| 2 \\| Система 30 семантических классов \\| Каталог, определения, реестр, API, валидатор, правила и матрица \\| Принятый семантический контракт \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0029 | 79 | TABLE_ROW | \\| 3 \\| Архитектура палитр и визуальная модель \\| Модель палитры, токены, роли, дизайн-контракт, структурные слоты и спецификации визуальных элементов \\| Полная спецификация, схемы, fixtures и архитектурные решения \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0030 | 80 | TABLE_ROW | \\| 4 \\| Движок оформления \\| Подключение визуальной модели к Reading View и Live Preview, жизненный цикл, CSS/DOM адаптеры и изоляция \\| Реально работающий движок \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0031 | 81 | TABLE_ROW | \\| 5 \\| Интерфейс \\| Выбор палитр, каталог, редактор, предпросмотр, настройки и состояния интерфейса \\| Рабочий пользовательский интерфейс \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0032 | 82 | TABLE_ROW | \\| 6 \\| Хранение и обмен \\| Сохранение, миграции, версии, импорт, экспорт, резервирование и защита данных \\| Надёжная библиотека палитр и обмен \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0033 | 83 | TABLE_ROW | \\| 7 \\| Финальная проверка и выпуск \\| Desktop/Android, регрессии, производительность, доступность, документация и выпуск \\| Проверенный релиз \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0034 | 88 | LIST_ATOM | - Какие данные описывают палитру? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0035 | 89 | LIST_ATOM | - Какие визуальные роли существуют? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0036 | 90 | LIST_ATOM | - Какие токены нужны и как они связаны? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0037 | 91 | LIST_ATOM | - Как палитра описывает фон, поверхности, текст, блоки, код, Mermaid, таблицы и Callouts? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0038 | 92 | LIST_ATOM | - Как 30 семантических классов отображаются в визуальные роли? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0039 | 93 | LIST_ATOM | - Как валидировать палитру и гарантировать читаемость? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0040 | 94 | LIST_ATOM | - Какие контракты должен реализовать движок? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0041 | 97 | LIST_ATOM | - Как движок получает активную палитру? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0042 | 98 | LIST_ATOM | - Как безопасно применяет её в Reading View? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0043 | 99 | LIST_ATOM | - Как синхронизирует визуальное оформление с Live Preview? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0044 | 100 | LIST_ATOM | - Как подключается к штатному рендерингу Obsidian? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0045 | 101 | LIST_ATOM | - Как обновляет и очищает стили при смене палитры и выгрузке плагина? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0046 | 102 | LIST_ATOM | - Как изолирует обычные заметки от оформления 2ESDS? | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0047 | 104 | NORMATIVE_LINE | **Этап 5** не должен определять архитектуру данных задним числом. UI использует уже утверждённые типы и сервисные контракты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0048 | 106 | NORMATIVE_LINE | **Этап 6** не должен менять визуальный смысл полей палитры. Он обеспечивает хранение и перенос уже определённой схемы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0049 | 114 | LIST_ATOM | - В проекте ровно 30 семантических классов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0050 | 115 | LIST_ATOM | - Сохраняются их ID, значения, определения и группы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0051 | 116 | LIST_ATOM | - Группы: 6 + 8 + 4 + 5 + 7. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0052 | 117 | LIST_ATOM | - Семантический реестр остаётся источником истины для смысловой системы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0053 | 118 | LIST_ATOM | - Этап 3 не добавляет новые ID и не переименовывает существующие. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0054 | 119 | LIST_ATOM | - Визуальная модель строится поверх принятого семантического контракта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0055 | 121 | NORMATIVE_LINE | Запрещено создавать `st-h1`, `st-h2`, `st-code`, `st-inline-code`, `st-mermaid`, `st-callout`, `st-table` и любые другие искусственные семантические классы для структурных элементов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0056 | 127 | NORMATIVE_LINE | Семантический реестр не должен получать поля цвета, CSS, шрифта, размера, фона, тени, рамки или визуального приоритета. Визуальная модель не должна менять смысл ID. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0057 | 132 | LIST_ATOM | - не анализирует текст с целью самостоятельной семантической классификации; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0058 | 133 | LIST_ATOM | - не назначает, не исправляет и не удаляет классы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0059 | 134 | LIST_ATOM | - не генерирует учебные конспекты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0060 | 135 | LIST_ATOM | - не переписывает Markdown; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0061 | 136 | LIST_ATOM | - не меняет текст при смене палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0062 | 137 | LIST_ATOM | - не вставляет HTML-разметку в файл заметки ради отображения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0063 | 138 | LIST_ATOM | - не меняет Properties/frontmatter и пользовательские данные. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0064 | 140 | NORMATIVE_LINE | Разрешено читать уже отрендеренную структуру настолько, насколько это необходимо движку для отображения. Это не даёт права менять исходное содержимое. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0065 | 152 | NORMATIVE_LINE | Запрещено: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0066 | 153 | LIST_ATOM | - создавать обязательные пары Light/Dark для одной палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0067 | 154 | LIST_ATOM | - автоматически менять палитру при смене темы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0068 | 155 | LIST_ATOM | - использовать тему Obsidian как источник цветов палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0069 | 156 | LIST_ATOM | - полагаться на `.theme-light` / `.theme-dark` для изменения визуальных значений 2ESDS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0070 | 157 | LIST_ATOM | - вводить настройку «следовать теме Obsidian». | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0071 | 163 | LIST_ATOM | - Не задавать отдельные фоновые цвета ячеек, строк или столбцов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0072 | 164 | LIST_ATOM | - Не создавать цветные полосы/заливки по столбцам. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0073 | 165 | LIST_ATOM | - Различать заголовки и смысловые роли столбцов типографикой, цветом текста и допустимыми не-фоновыми акцентами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0074 | 166 | LIST_ATOM | - Учитывать горизонтальную прокрутку и узкий экран Android. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0075 | 167 | LIST_ATOM | - Не ломать штатную структуру таблицы Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0076 | 179 | LIST_ATOM | 1. **Semantic contract** — принятые ID и определения; не содержит визуальных данных. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0077 | 180 | LIST_ATOM | 2. **Visual model** — визуальные роли и структурные слоты, независимые от конкретной палитры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0078 | 181 | LIST_ATOM | 3. **Palette data** — конкретные значения одной палитры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0079 | 182 | LIST_ATOM | 4. **Palette validation** — проверка схемы, значений, ссылок на токены и ограничений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0080 | 183 | LIST_ATOM | 5. **Appearance adapter / renderer** — будущий слой Этапа 4, который преобразует визуальную модель в реальные стили Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0081 | 184 | LIST_ATOM | 6. **UI** — будущий Этап 5. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0082 | 185 | LIST_ATOM | 7. **Storage and exchange** — будущий Этап 6. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0083 | 187 | NORMATIVE_LINE | Не объединять эти слои в один класс, один файл или один объект с неразличимыми обязанностями. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0084 | 199 | NORMATIVE_LINE | Сохранять существующий modular monolith проекта. Не вводить микросервисы, контейнеры, сетевые API, базу данных, тяжёлый UI-фреймворк или дополнительный runtime без измеримой необходимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0085 | 206 | LIST_ATOM | - спецификации; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0086 | 207 | LIST_ATOM | - диаграммы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0087 | 208 | LIST_ATOM | - типы и схемы как проектные артефакты, если это прямо разрешено отдельным заданием реализации; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0088 | 209 | LIST_ATOM | - JSON fixtures; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0089 | 210 | LIST_ATOM | - таблицы соответствия; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0090 | 211 | LIST_ATOM | - ADR; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0091 | 212 | LIST_ATOM | - прототипы для проверки спорных технических предположений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0092 | 214 | NORMATIVE_LINE | Нельзя создавать пустые папки, заглушки сервисов, неиспользуемые интерфейсы «на будущее» и фиктивные тесты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0093 | 222 | NORMATIVE_LINE | Смена палитры должна означать полную замену визуального набора. Значения старой палитры не должны протекать в новую. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0094 | 228 | LIST_ATOM | 1. **Metadata:** стабильный ID палитры, название, описание, автор/источник при необходимости, версия схемы, версия самой палитры, дата/совместимость при необходимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0095 | 229 | LIST_ATOM | 2. **Canvas/background:** базовый фон заметки, дополнительные фоновые области, декоративные слои, градиенты и эффекты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0096 | 230 | LIST_ATOM | 3. **Typography:** основной и вторичный текст, заголовки H1–H6, размеры, начертания, высота строки, семейства шрифтов и иерархия. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0097 | 231 | LIST_ATOM | 4. **Semantic roles:** визуальные параметры для всех 30 классов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0098 | 232 | LIST_ATOM | 5. **Surfaces:** поверхности карточек/учебных блоков/вложенных областей и их состояния. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0099 | 233 | LIST_ATOM | 6. **Borders and shapes:** границы, толщина, стиль, радиус, акцентные стороны, допустимые тени. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0100 | 234 | LIST_ATOM | 7. **Markdown structures:** списки, задачи, цитаты, ссылки, таблицы, формулы, изображения и другие включённые структуры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0101 | 235 | LIST_ATOM | 8. **Code:** inline code, fenced code, indented code, блок без языка, подпись/метаданные при наличии, прокрутка и токены синтаксиса. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0102 | 236 | LIST_ATOM | 9. **Mermaid:** визуальные роли диаграмм, узлов, текста, линий, связей, стрелок, групп и подписей в рамках технически доступного рендеринга. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0103 | 237 | LIST_ATOM | 10. **Callouts:** параметры стандартных типов Obsidian Callouts. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0104 | 238 | LIST_ATOM | 11. **Accessibility/readability:** обязательные контрастные пары, минимальные размеры и состояния. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0105 | 239 | LIST_ATOM | 12. **Effects:** градиенты, свечение, прозрачность, декоративные слои и другие эффекты с безопасными ограничениями. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0106 | 241 | NORMATIVE_LINE | Не обязательно превращать каждую группу в отдельную вложенность JSON. Структура выбирается по принципу простоты, типобезопасности, валидируемости и удобства миграций. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0107 | 246 | LIST_ATOM | - ID палитры — стабильный машинный идентификатор; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0108 | 247 | LIST_ATOM | - имя палитры — отображаемое название, допускающее переименование; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0109 | 248 | LIST_ATOM | - версию формата — структура JSON; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0110 | 249 | LIST_ATOM | - версию самой палитры — редакция конкретного дизайна. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0111 | 255 | NORMATIVE_LINE | Для одного и того же файла палитры результат проверки должен быть одинаковым. Не использовать случайность, текущее время, системную тему, сетевые ресурсы или состояние предыдущей палитры для расчёта значений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0112 | 260 | LIST_ATOM | - тип; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0113 | 261 | LIST_ATOM | - единицы измерения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0114 | 262 | LIST_ATOM | - допустимый диапазон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0115 | 263 | LIST_ATOM | - обязательность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0116 | 264 | LIST_ATOM | - default/fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0117 | 265 | LIST_ATOM | - правила наследования; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0118 | 266 | LIST_ATOM | - ограничения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0119 | 267 | LIST_ATOM | - влияние на доступность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0120 | 268 | LIST_ATOM | - возможность отсутствия; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0121 | 269 | LIST_ATOM | - поведение при неизвестном значении. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0122 | 275 | NORMATIVE_LINE | Не допускать сложной цепочки неявного наследования. Для каждого поля определить: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0123 | 276 | LIST_ATOM | - обязательное значение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0124 | 277 | LIST_ATOM | - наследование от базового токена; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0125 | 278 | LIST_ATOM | - default при отсутствии; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0126 | 279 | LIST_ATOM | - запрет наследования; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0127 | 280 | LIST_ATOM | - приоритет локального значения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0128 | 292 | LIST_ATOM | - color tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0129 | 293 | LIST_ATOM | - typography tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0130 | 294 | LIST_ATOM | - spacing tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0131 | 295 | LIST_ATOM | - surface tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0132 | 296 | LIST_ATOM | - border tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0133 | 297 | LIST_ATOM | - radius tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0134 | 298 | LIST_ATOM | - shadow/elevation tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0135 | 299 | LIST_ATOM | - opacity tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0136 | 300 | LIST_ATOM | - motion/transition tokens — только если анимации действительно нужны и не вредят доступности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0137 | 301 | LIST_ATOM | - code syntax tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0138 | 302 | LIST_ATOM | - Mermaid tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0139 | 303 | LIST_ATOM | - Callout tokens. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0140 | 308 | LIST_ATOM | - **primitive tokens** — исходные значения палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0141 | 309 | LIST_ATOM | - **semantic/design tokens** — назначение значения, например основной текст, вторичный текст, фон заметки, поверхность блока, предупреждение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0142 | 310 | LIST_ATOM | - **component/slot tokens** — параметры конкретной роли, например inline code или заголовок H2. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0143 | 317 | LIST_ATOM | - namespace переменных 2ESDS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0144 | 318 | LIST_ATOM | - соглашения именования; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0145 | 319 | LIST_ATOM | - какие токены превращаются в CSS custom properties; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0146 | 320 | LIST_ATOM | - область действия переменных; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0147 | 321 | LIST_ATOM | - какие значения доступны на уровне заметки, блока и элемента; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0148 | 322 | LIST_ATOM | - как избежать утечки в обычные заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0149 | 323 | LIST_ATOM | - какие переменные принадлежат только renderer-адаптеру. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0150 | 329 | NORMATIVE_LINE | Будущий движок должен применять оформление только к заметкам/элементам, которые принадлежат области 2ESDS. В ТЗ зафиксировать: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0151 | 330 | LIST_ATOM | - единый корневой scope; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0152 | 331 | LIST_ATOM | - правила вложенности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0153 | 332 | LIST_ATOM | - запрет глобальных селекторов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0154 | 333 | LIST_ATOM | - запрет переопределения общих Obsidian переменных, влияющих на весь интерфейс; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0155 | 334 | LIST_ATOM | - запрет изменения CSS для обычных заметок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0156 | 335 | LIST_ATOM | - правила взаимодействия с темами и CSS snippets; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0157 | 336 | LIST_ATOM | - минимальную специфичность селекторов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0158 | 337 | LIST_ATOM | - стратегию против конфликтов с другими плагинами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0159 | 339 | NORMATIVE_LINE | Не использовать `:root`, `body`, `.theme-light`, `.theme-dark` или глобальные селекторы как область изменения палитры. Допустимые технические исключения должны быть обоснованы и доказаны прототипом. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0160 | 349 | NORMATIVE_LINE | Все 30 ID должны иметь явное отображение в визуальной модели. Нельзя оставлять часть классов без контракта или назначать им одинаковый стиль по умолчанию без обоснования. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0161 | 352 | LIST_ATOM | - базовый цвет текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0162 | 353 | LIST_ATOM | - фон или отсутствие фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0163 | 354 | LIST_ATOM | - рамку/маркер при необходимости; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0164 | 355 | LIST_ATOM | - начертание; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0165 | 356 | LIST_ATOM | - дополнительный визуальный маркер при необходимости; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0166 | 357 | LIST_ATOM | - поведение при вложенности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0167 | 358 | LIST_ATOM | - поведение при сочетании с другим классом; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0168 | 359 | LIST_ATOM | - fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0169 | 360 | LIST_ATOM | - требования к контрасту. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0170 | 362 | NORMATIVE_LINE | Не обязательно каждому классу назначать отдельную заливку или уникальный цвет. Система должна быть различимой, но не превращать заметку в пёструю раскраску. Важна визуальная иерархия и читаемость. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0171 | 368 | TABLE_ROW | \\| ID \\| Группа \\| Смысл (из каталога) \\| Visual role key \\| Базовый токен \\| Дополнительные свойства \\| Fallback \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0172 | 384 | LIST_ATOM | - как объединяются свойства; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0173 | 385 | LIST_ATOM | - что происходит при нескольких цветовых ролях; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0174 | 386 | LIST_ATOM | - как избегать конфликтов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0175 | 387 | LIST_ATOM | - что делать при вложенных элементах; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0176 | 388 | LIST_ATOM | - какие свойства наследуются; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0177 | 389 | LIST_ATOM | - как вести себя при неизвестной/неподдержанной комбинации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0178 | 391 | NORMATIVE_LINE | Визуальная система не должна превращать статус `UNDECIDED` в разрешение на семантическое сочетание. Если сочетание семантически не определено, renderer обязан придерживаться безопасного поведения, указанного контрактом Этапа 2, а не придумывать новую семантику. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0179 | 402 | LIST_ATOM | - основной текст и абзацы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0180 | 403 | LIST_ATOM | - H1–H6; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0181 | 404 | LIST_ATOM | - inline code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0182 | 405 | LIST_ATOM | - fenced code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0183 | 406 | LIST_ATOM | - indented code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0184 | 407 | LIST_ATOM | - код без указанного языка; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0185 | 408 | LIST_ATOM | - синтаксические токены; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0186 | 409 | LIST_ATOM | - Mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0187 | 410 | LIST_ATOM | - таблицы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0188 | 411 | LIST_ATOM | - списки и вложенные списки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0189 | 412 | LIST_ATOM | - задачи/checkbox в состояниях checked и unchecked; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0190 | 413 | LIST_ATOM | - blockquote; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0191 | 414 | LIST_ATOM | - ссылки и состояния ссылок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0192 | 415 | LIST_ATOM | - встроенные и блочные формулы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0193 | 416 | LIST_ATOM | - изображения и подписи; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0194 | 417 | LIST_ATOM | - горизонтальные разделители; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0195 | 418 | LIST_ATOM | - стандартные Obsidian Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0196 | 419 | LIST_ATOM | - вложенные структуры и элементы внутри Callout. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0197 | 428 | LIST_ATOM | - размер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0198 | 429 | LIST_ATOM | - вес; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0199 | 430 | LIST_ATOM | - line-height; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0200 | 431 | LIST_ATOM | - цвет; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0201 | 432 | LIST_ATOM | - верхний/нижний интервал; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0202 | 433 | LIST_ATOM | - декоративный маркер/линию, если применимо; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0203 | 434 | LIST_ATOM | - перенос длинного заголовка; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0204 | 435 | LIST_ATOM | - поведение на узком экране. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0205 | 437 | NORMATIVE_LINE | Иерархия должна быть визуально понятной. Не полагаться только на цвет. Заголовки должны оставаться доступными для навигации Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0206 | 442 | LIST_ATOM | - основной и вторичный текст; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0207 | 443 | LIST_ATOM | - muted/disabled состояния; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0208 | 444 | LIST_ATOM | - ссылки внутри текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0209 | 445 | LIST_ATOM | - выделение жирным/курсивом; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0210 | 446 | LIST_ATOM | - подчёркивание; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0211 | 447 | LIST_ATOM | - inline highlight; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0212 | 448 | LIST_ATOM | - читаемую ширину строки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0213 | 449 | LIST_ATOM | - межстрочный интервал; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0214 | 450 | LIST_ATOM | - поведение длинных слов и ссылок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0215 | 461 | LIST_ATOM | - отличается от обычного текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0216 | 462 | LIST_ATOM | - остаётся внутри строки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0217 | 463 | LIST_ATOM | - не превращается в отдельную карточку; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0218 | 464 | LIST_ATOM | - не ломает высоту строки и переносы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0219 | 465 | LIST_ATOM | - имеет собственные фон, цвет текста, рамку/радиус и типографику; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0220 | 466 | LIST_ATOM | - сохраняет читаемость внутри заголовков, ссылок, списков, таблиц и Callouts. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0221 | 471 | LIST_ATOM | - фон/поверхность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0222 | 472 | LIST_ATOM | - цвет текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0223 | 473 | LIST_ATOM | - шрифт и размер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0224 | 474 | LIST_ATOM | - межстрочный интервал; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0225 | 475 | LIST_ATOM | - padding; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0226 | 476 | LIST_ATOM | - границы и радиус; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0227 | 477 | LIST_ATOM | - поведение длинных строк; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0228 | 478 | LIST_ATOM | - горизонтальную прокрутку; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0229 | 479 | LIST_ATOM | - сохранение пробелов и табуляции; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0230 | 480 | LIST_ATOM | - пустой блок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0231 | 481 | LIST_ATOM | - очень длинный блок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0232 | 482 | LIST_ATOM | - блок без языка; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0233 | 483 | LIST_ATOM | - подпись/имя языка, если она доступна штатным DOM; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0234 | 484 | LIST_ATOM | - поведение на мобильном экране. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0235 | 486 | NORMATIVE_LINE | Не допускать, чтобы длинная строка ломала ширину всей заметки. Не обрезать содержимое незаметно. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0236 | 494 | NORMATIVE_LINE | Визуальная система обязана отличать inline code от блочного кода. Это два самостоятельных слота и разные токены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0237 | 507 | LIST_ATOM | 1. подсветку в Live Preview/редакторе; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0238 | 508 | LIST_ATOM | 2. подсветку в Reading View; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0239 | 509 | LIST_ATOM | 3. блоки, для которых язык неизвестен или не поддерживается; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0240 | 510 | LIST_ATOM | 4. блоки без language fence; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0241 | 511 | LIST_ATOM | 5. fallback plain text; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0242 | 512 | LIST_ATOM | 6. взаимодействие с темами и другими плагинами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0243 | 519 | LIST_ATOM | - plain/default; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0244 | 520 | LIST_ATOM | - comment; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0245 | 521 | LIST_ATOM | - keyword; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0246 | 522 | LIST_ATOM | - string; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0247 | 523 | LIST_ATOM | - number; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0248 | 524 | LIST_ATOM | - boolean/null; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0249 | 525 | LIST_ATOM | - function; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0250 | 526 | LIST_ATOM | - method; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0251 | 527 | LIST_ATOM | - variable/identifier; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0252 | 528 | LIST_ATOM | - property/attribute; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0253 | 529 | LIST_ATOM | - type/class/interface; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0254 | 530 | LIST_ATOM | - operator; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0255 | 531 | LIST_ATOM | - punctuation; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0256 | 532 | LIST_ATOM | - tag; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0257 | 533 | LIST_ATOM | - attribute value; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0258 | 534 | LIST_ATOM | - regexp; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0259 | 535 | LIST_ATOM | - macro/decorator; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0260 | 536 | LIST_ATOM | - heading/markup; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0261 | 537 | LIST_ATOM | - link; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0262 | 538 | LIST_ATOM | - invalid/error; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0263 | 539 | LIST_ATOM | - inserted/deleted/diff — если применимо и доступно. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0264 | 546 | LIST_ATOM | - Python; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0265 | 547 | LIST_ATOM | - JavaScript; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0266 | 548 | LIST_ATOM | - TypeScript; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0267 | 549 | LIST_ATOM | - HTML; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0268 | 550 | LIST_ATOM | - CSS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0269 | 551 | LIST_ATOM | - JSON; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0270 | 552 | LIST_ATOM | - YAML; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0271 | 553 | LIST_ATOM | - Bash/Shell; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0272 | 554 | LIST_ATOM | - SQL; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0273 | 555 | LIST_ATOM | - Markdown. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0274 | 557 | NORMATIVE_LINE | Дополнительно — язык, который реально важен проекту, если его поддерживает используемая версия Obsidian. Не добавлять десятки языковых зависимостей без необходимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0275 | 562 | LIST_ATOM | - код остаётся полностью читаемым; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0276 | 563 | LIST_ATOM | - используется цвет обычного кода; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0277 | 564 | LIST_ATOM | - текст не скрывается; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0278 | 565 | LIST_ATOM | - ошибки подсветки не ломают заметку; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0279 | 566 | LIST_ATOM | - плагин не загружает код/парсер из сети. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0280 | 570 | LIST_ATOM | - Не выполнять код из заметок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0281 | 571 | LIST_ATOM | - Не интерпретировать пользовательский code block как HTML. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0282 | 572 | LIST_ATOM | - Не загружать языковые пакеты динамически из сети. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0283 | 573 | LIST_ATOM | - Не сканировать весь Vault ради подсветки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0284 | 574 | LIST_ATOM | - Не запускать повторный полный парсинг без необходимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0285 | 575 | LIST_ATOM | - Не блокировать ввод в редакторе. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0286 | 576 | LIST_ATOM | - Не внедрять обработчики на каждый символ, если задача решается штатным механизмом. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0287 | 577 | LIST_ATOM | - Не изменять исходный текст code block. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0288 | 583 | NORMATIVE_LINE | Mermaid — штатный структурный формат диаграмм Obsidian. 2ESDS должен оформлять результат штатного renderer, а не заменять его. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0289 | 585 | NORMATIVE_LINE | Запрещено: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0290 | 586 | LIST_ATOM | - регистрировать конкурирующий Markdown processor для `mermaid`; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0291 | 587 | LIST_ATOM | - подменять встроенный Mermaid renderer; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0292 | 588 | LIST_ATOM | - вызывать глобальную повторную инициализацию Mermaid без доказанной необходимости и явного решения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0293 | 589 | LIST_ATOM | - переписывать исходный Mermaid-код; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0294 | 590 | LIST_ATOM | - добавлять отдельный тяжёлый Mermaid runtime, если Obsidian уже предоставляет renderer; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0295 | 591 | LIST_ATOM | - менять поведение диаграмм ради визуального эффекта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0296 | 596 | LIST_ATOM | - контейнера диаграммы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0297 | 597 | LIST_ATOM | - фона/поверхности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0298 | 598 | LIST_ATOM | - текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0299 | 599 | LIST_ATOM | - узлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0300 | 600 | LIST_ATOM | - текста узлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0301 | 601 | LIST_ATOM | - границ узлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0302 | 602 | LIST_ATOM | - основных/вторичных линий; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0303 | 603 | LIST_ATOM | - стрелок/направлений; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0304 | 604 | LIST_ATOM | - подписей на рёбрах; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0305 | 605 | LIST_ATOM | - групп/subgraphs; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0306 | 606 | LIST_ATOM | - кластеров; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0307 | 607 | LIST_ATOM | - акцентов и состояний, если они доступны; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0308 | 608 | LIST_ATOM | - внешнего отступа и переполнения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0309 | 613 | LIST_ATOM | - flowchart; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0310 | 614 | LIST_ATOM | - sequence diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0311 | 615 | LIST_ATOM | - class diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0312 | 616 | LIST_ATOM | - state diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0313 | 617 | LIST_ATOM | - ER diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0314 | 618 | LIST_ATOM | - gantt; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0315 | 619 | LIST_ATOM | - pie; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0316 | 620 | LIST_ATOM | - mindmap — если доступен в версии Mermaid, встроенной в целевую Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0317 | 627 | LIST_ATOM | - DOM-структуру результата штатного renderer; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0318 | 628 | LIST_ATOM | - SVG и его ограничения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0319 | 629 | LIST_ATOM | - inline styles/attributes, которые могут иметь приоритет над CSS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0320 | 630 | LIST_ATOM | - доступные CSS custom properties; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0321 | 631 | LIST_ATOM | - возможность безопасного оформления через обёртку и селекторы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0322 | 632 | LIST_ATOM | - поведение при повторном рендеринге; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0323 | 633 | LIST_ATOM | - ошибки синтаксиса Mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0324 | 634 | LIST_ATOM | - масштабирование и горизонтальное/вертикальное переполнение на Android. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0325 | 636 | NORMATIVE_LINE | Если часть визуальных параметров нельзя безопасно изменить CSS-ом, явно обозначить это как ограничение. Не обходить ограничение заменой штатного renderer. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0326 | 640 | NORMATIVE_LINE | Не полагаться на глобальный `mermaid.initialize()`. В первую очередь исследовать возможности CSS-оформления готового SVG и поддерживаемые Obsidian механизмы. Если для изменения Mermaid theme variables требуется настройка до рендеринга, определить, доступен ли такой безопасный локальный механизм в Obsidian. Если нет — зафиксировать ограничение и согласовать допустимый уровень стилизации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0327 | 651 | LIST_ATOM | - тип; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0328 | 652 | LIST_ATOM | - официальное назначение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0329 | 653 | LIST_ATOM | - alias, если он существует; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0330 | 654 | LIST_ATOM | - icon/marker, если он предоставляется Obsidian; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0331 | 655 | LIST_ATOM | - CSS hook/атрибуты, фактически доступные; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0332 | 656 | LIST_ATOM | - возможность безопасного оформления; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0333 | 657 | LIST_ATOM | - fallback для неизвестного типа. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0334 | 659 | NORMATIVE_LINE | Не зашивать список типов без проверки актуальной документации. Базовые стандартные типы, которые должны быть включены в исследование: note, abstract/summary, info, todo, tip, success, question, warning, failure/danger, bug, example, quote/cite. Точная нормализация типов и alias фиксируется по официальному источнику. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0335 | 664 | LIST_ATOM | - поверхность/фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0336 | 665 | LIST_ATOM | - текст заголовка; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0337 | 666 | LIST_ATOM | - основной текст; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0338 | 667 | LIST_ATOM | - акцентный цвет; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0339 | 668 | LIST_ATOM | - границу или боковой маркер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0340 | 669 | LIST_ATOM | - иконку/маркер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0341 | 670 | LIST_ATOM | - отступы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0342 | 671 | LIST_ATOM | - радиус; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0343 | 672 | LIST_ATOM | - вложенность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0344 | 673 | LIST_ATOM | - содержимое внутри блока: обычный текст, списки, таблицы, inline code, fenced code, ссылки и другие Callouts. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0345 | 675 | NORMATIVE_LINE | Callout должен быть читаемым на фоне заметки и отличаться от соседних учебных блоков. Текст не должен сливаться с поверхностью. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0346 | 680 | LIST_ATOM | - синтаксис `> [!type]`; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0347 | 681 | LIST_ATOM | - штатный механизм раскрытия/сворачивания; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0348 | 682 | LIST_ATOM | - заголовок и содержимое; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0349 | 683 | LIST_ATOM | - fold state; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0350 | 684 | LIST_ATOM | - штатную семантику типа; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0351 | 685 | LIST_ATOM | - иконку или её смысл без отдельного решения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0352 | 697 | NORMATIVE_LINE | Категория и индивидуальность палитры должны быть заметны прежде всего по фону заметки, а не только по цвету акцентов или заголовков. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0353 | 699 | NORMATIVE_LINE | Палитры не должны выглядеть как один и тот же плоский кремовый/слоновая кость фон с незначительно изменённым акцентом. Нужны действительно разные визуальные концепции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0354 | 704 | LIST_ATOM | - solid color; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0355 | 705 | LIST_ATOM | - linear/radial gradients; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0356 | 706 | LIST_ATOM | - несколько цветовых слоёв; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0357 | 707 | LIST_ATOM | - мягкие световые пятна; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0358 | 708 | LIST_ATOM | - геометрические/текстурные эффекты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0359 | 709 | LIST_ATOM | - локальные декоративные области; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0360 | 710 | LIST_ATOM | - controlled noise/texture, только если она реализуема без тяжёлых внешних ресурсов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0361 | 711 | LIST_ATOM | - фоновые поверхности и разделение зон. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0362 | 717 | LIST_ATOM | - Не использовать большие base64-картинки как замену CSS без доказанной пользы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0363 | 718 | LIST_ATOM | - Не загружать фоновые изображения из сети. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0364 | 719 | LIST_ATOM | - Не создавать тяжёлые анимированные эффекты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0365 | 720 | LIST_ATOM | - Не применять фильтры и тени к большим областям без проверки Android. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0366 | 721 | LIST_ATOM | - Ограничить число градиентных слоёв и параметров. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0367 | 722 | LIST_ATOM | - Предусмотреть простой fallback для слабых устройств. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0368 | 723 | LIST_ATOM | - Не использовать случайную генерацию текстур, из-за которой фон меняется при перерисовке. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0369 | 728 | LIST_ATOM | - фон заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0370 | 729 | LIST_ATOM | - вторичная поверхность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0371 | 730 | LIST_ATOM | - учебный блок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0372 | 731 | LIST_ATOM | - вложенный блок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0373 | 732 | LIST_ATOM | - поверхность кода; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0374 | 733 | LIST_ATOM | - поверхность Callout; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0375 | 734 | LIST_ATOM | - поверхность таблицы (если применима только к общей области, но не к отдельным ячейкам/строкам/столбцам); | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0376 | 735 | LIST_ATOM | - нейтральная область; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0377 | 736 | LIST_ATOM | - поверхность выделения/акцента. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0378 | 745 | LIST_ATOM | - основной текст / фон заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0379 | 746 | LIST_ATOM | - вторичный текст / фон заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0380 | 747 | LIST_ATOM | - текст / поверхность каждого типа блока; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0381 | 748 | LIST_ATOM | - заголовок / фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0382 | 749 | LIST_ATOM | - inline code / окружающий текст и его поверхность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0383 | 750 | LIST_ATOM | - code token / фон code block; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0384 | 751 | LIST_ATOM | - Callout title/body / поверхность каждого типа; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0385 | 752 | LIST_ATOM | - текст Mermaid / фон диаграммы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0386 | 753 | LIST_ATOM | - текст узлов Mermaid / фон узлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0387 | 754 | LIST_ATOM | - текст таблицы / фон общей области; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0388 | 755 | LIST_ATOM | - ссылки / окружающий текст; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0389 | 756 | LIST_ATOM | - выделенный текст / выделение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0390 | 761 | LIST_ATOM | - обычный текст: контраст не ниже 4.5:1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0391 | 762 | LIST_ATOM | - крупный текст: не ниже 3:1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0392 | 763 | LIST_ATOM | - значимые графические элементы и границы управления: не ниже 3:1 к соседнему цвету, где применимо. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0393 | 765 | NORMATIVE_LINE | Для декоративных эффектов не допускать снижения читаемости. Если есть осознанное исключение, оно должно быть указано в матрице с причиной и альтернативным визуальным сигналом. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0394 | 770 | LIST_ATOM | - различимость без опоры только на цвет; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0395 | 771 | LIST_ATOM | - достаточный размер текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0396 | 772 | LIST_ATOM | - читаемость при увеличении; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0397 | 773 | LIST_ATOM | - длинные строки и длинные слова; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0398 | 774 | LIST_ATOM | - цветовую слепоту на типовых сценариях; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0399 | 775 | LIST_ATOM | - фокус/выделение/курсор в редакторе; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0400 | 776 | LIST_ATOM | - prefers-reduced-motion, если есть движение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0401 | 777 | LIST_ATOM | - прозрачность и наложение нескольких фонов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0402 | 778 | LIST_ATOM | - режимы высокой контрастности ОС, если совместимы с фиксированной палитрой. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0403 | 792 | LIST_ATOM | - CSS должен быть scoped и namespaced. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0404 | 793 | LIST_ATOM | - Не использовать глобальные селекторы для заметок вне области 2ESDS. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0405 | 794 | LIST_ATOM | - Избегать чрезмерной специфичности. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0406 | 795 | LIST_ATOM | - Не полагаться на случайные внутренние DOM-классы без проверки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0407 | 796 | LIST_ATOM | - Не использовать `!important` массово; каждое применение требует доказанного конфликта и комментария. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0408 | 797 | LIST_ATOM | - Не переопределять глобальные CSS variables Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0409 | 798 | LIST_ATOM | - Не ломать пользовательские темы и snippets. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0410 | 799 | LIST_ATOM | - Не использовать CSS, зависящий от viewport desktop-only. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0411 | 800 | LIST_ATOM | - Учитывать RTL/Unicode и длинные слова. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0412 | 801 | LIST_ATOM | - Не использовать экспериментальные CSS features без fallback и обоснования. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0413 | 814 | LIST_ATOM | - активация плагина; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0414 | 815 | LIST_ATOM | - загрузка/выбор палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0415 | 816 | LIST_ATOM | - применение к открытой заметке; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0416 | 817 | LIST_ATOM | - открытие новой заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0417 | 818 | LIST_ATOM | - смена активной заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0418 | 819 | LIST_ATOM | - смена палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0419 | 820 | LIST_ATOM | - смена режима просмотра; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0420 | 821 | LIST_ATOM | - повторный рендеринг; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0421 | 822 | LIST_ATOM | - закрытие вкладки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0422 | 823 | LIST_ATOM | - отключение плагина; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0423 | 824 | LIST_ATOM | - очистка listeners/observers/styles; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0424 | 825 | LIST_ATOM | - восстановление штатного отображения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0425 | 827 | NORMATIVE_LINE | Реализация lifecycle относится к Этапу 4, но требования к нему должны быть определены сейчас. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0426 | 832 | LIST_ATOM | - узкого viewport; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0427 | 833 | LIST_ATOM | - touch interaction; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0428 | 834 | LIST_ATOM | - отсутствия desktop DevTools; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0429 | 835 | LIST_ATOM | - ограниченной памяти и производительности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0430 | 836 | LIST_ATOM | - особенностей системных шрифтов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0431 | 837 | LIST_ATOM | - прокрутки таблиц и кода; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0432 | 838 | LIST_ATOM | - SVG диаграмм; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0433 | 839 | LIST_ATOM | - длинных заголовков и URL; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0434 | 840 | LIST_ATOM | - открытия/закрытия заметок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0435 | 841 | LIST_ATOM | - переключения режимов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0436 | 842 | LIST_ATOM | - восстановления после повторного запуска. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0437 | 855 | LIST_ATOM | - Obsidian Developer Documentation; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0438 | 856 | LIST_ATOM | - Obsidian Plugin API и официальные типы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0439 | 857 | LIST_ATOM | - Obsidian Developer Docs: Editor extensions; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0440 | 858 | LIST_ATOM | - Obsidian Developer Docs: Markdown post processing; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0441 | 859 | LIST_ATOM | - Obsidian CSS variables / styling guidance; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0442 | 860 | LIST_ATOM | - CodeMirror 6 Reference Manual; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0443 | 861 | LIST_ATOM | - Mermaid configuration/theming/security documentation; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0444 | 862 | LIST_ATOM | - WCAG 2.2; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0445 | 863 | LIST_ATOM | - OpenAI Prompt Engineering / prompting guides; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0446 | 864 | LIST_ATOM | - GitHub Copilot agent task best practices; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0447 | 865 | LIST_ATOM | - архитектурные ADR guidance. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0448 | 871 | NORMATIVE_LINE | Прототипы — исследовательские, не production-реализация. Каждый прототип должен отвечать на конкретный вопрос и иметь критерий удаления/сохранения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0449 | 874 | LIST_ATOM | - Минимальная тестовая заметка с областью ESDS и контрольная обычная заметка. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0450 | 875 | LIST_ATOM | - Проверить изоляцию. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0451 | 876 | LIST_ATOM | - Переключить тему Obsidian и системную тему. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0452 | 877 | LIST_ATOM | - Подтвердить, что фиксированные значения палитры не изменились. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0453 | 878 | LIST_ATOM | - Проверить конфликт с одним стандартным CSS snippet/темой, если доступно. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0454 | 881 | LIST_ATOM | - Использовать штатный Markdown post processor или другой подтверждённый официальный механизм. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0455 | 882 | LIST_ATOM | - Проверить структуру классов, inline code, code block, таблицу и Callout. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0456 | 883 | LIST_ATOM | - Не менять Markdown source. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0457 | 884 | LIST_ATOM | - Проверить повторный render и очистку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0458 | 887 | LIST_ATOM | - Проверить возможность безопасно оформить inline/fenced code и синтаксические токены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0459 | 888 | LIST_ATOM | - Использовать существующие расширения/механизмы Obsidian, если доступны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0460 | 889 | LIST_ATOM | - Не подменять или дублировать внутренний редактор. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0461 | 890 | LIST_ATOM | - Проверить производительность на длинном документе. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0462 | 893 | LIST_ATOM | - Проверить штатный Mermaid renderer Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0463 | 894 | LIST_ATOM | - Зафиксировать фактическую версию и DOM/SVG. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0464 | 895 | LIST_ATOM | - Проверить безопасную CSS-стилизацию без повторной инициализации/подмены renderer. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0465 | 896 | LIST_ATOM | - Проверить минимум flowchart и sequence diagram. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0466 | 897 | LIST_ATOM | - Проверить масштабирование Android. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0467 | 900 | LIST_ATOM | - Проверить стандартные типы и aliases. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0468 | 901 | LIST_ATOM | - Проверить вложенный текст, списки, code block и таблицы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0469 | 902 | LIST_ATOM | - Убедиться, что заголовок, иконка и fold state не ломаются. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0470 | 905 | LIST_ATOM | - Подготовить минимальные JSON fixtures: валидная палитра, отсутствующее обязательное поле, неизвестное поле, неверный цвет, некорректный градиент, неизвестная major schema. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0471 | 906 | LIST_ATOM | - Проверить детерминированность валидатора. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0472 | 907 | LIST_ATOM | - Не создавать storage/import/export. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0473 | 911 | LIST_ATOM | - Не переносить POC в production автоматически. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0474 | 912 | LIST_ATOM | - Не добавлять временные зависимости в package.json без необходимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0475 | 913 | LIST_ATOM | - Не коммитить экспериментальный код в основную ветку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0476 | 914 | LIST_ATOM | - Не менять PR #10 и принятый semantic core. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0477 | 915 | LIST_ATOM | - Прототипировать в отдельной ветке/папке/тестовом vault с явной изоляцией. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0478 | 916 | LIST_ATOM | - Не создавать тестовые заметки в пользовательском основном Vault. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0479 | 917 | LIST_ATOM | - Не оставлять неиспользуемые эксперименты в релизной сборке. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0480 | 925 | NORMATIVE_LINE | Подэтапы должны быть достаточно крупными, чтобы не требовать бесконечного перезапуска ИИ, но иметь отдельные проверяемые результаты и контрольные точки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0481 | 932 | LIST_ATOM | 1. Проверить обе ссылки и права доступа. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0482 | 933 | LIST_ATOM | 2. Проверить актуальные default branches, HEAD SHA и состояние репозиториев. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0483 | 934 | LIST_ATOM | 3. Прочитать текущие `AGENTS.md`, architecture overview, semantic catalog, Stage 2 docs, ADR-002 и актуальную спецификацию v1.1. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0484 | 935 | LIST_ATOM | 4. Принять решение владельца о завершении Этапа 2 как окончательное; не переоткрывать приёмку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0485 | 936 | LIST_ATOM | 5. Сверить фактический semantic registry с каталогом только в объёме, необходимом для построения визуальной карты; не повторять полный аудит. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0486 | 937 | LIST_ATOM | 6. Составить traceability matrix: требование → источник → подэтап → артефакт → критерий проверки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0487 | 938 | LIST_ATOM | 7. Создать WORKLOG Этапа 3 с исходным SHA и статусами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0488 | 941 | LIST_ATOM | - baseline report; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0489 | 942 | LIST_ATOM | - список authoritative sources; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0490 | 943 | LIST_ATOM | - traceability matrix; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0491 | 944 | LIST_ATOM | - WORKLOG. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0492 | 953 | LIST_ATOM | 1. Собрать все требования к палитре из утверждённой спецификации v1.1 и решений владельца. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0493 | 954 | LIST_ATOM | 2. Разделить семантические роли и структурные слоты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0494 | 955 | LIST_ATOM | 3. Составить полный список элементов заметки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0495 | 956 | LIST_ATOM | 4. Составить карту 30 ID → visual roles. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0496 | 957 | LIST_ATOM | 5. Зафиксировать требования к фону, типографике, поверхностям, блокам, коду, Mermaid, Callouts и таблицам. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0497 | 958 | LIST_ATOM | 6. Устранить дублирование терминов и полей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0498 | 959 | LIST_ATOM | 7. Создать traceability matrix и acceptance IDs. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0499 | 962 | LIST_ATOM | - visual requirements catalogue; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0500 | 963 | LIST_ATOM | - semantic-to-visual mapping; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0501 | 964 | LIST_ATOM | - structural slots inventory; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0502 | 965 | LIST_ATOM | - список открытых решений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0503 | 974 | LIST_ATOM | 1. Описать зависимости модулей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0504 | 975 | LIST_ATOM | 2. Описать границу между чистыми типами и Obsidian adapter. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0505 | 976 | LIST_ATOM | 3. Определить namespace и scope CSS variables. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0506 | 977 | LIST_ATOM | 4. Определить стратегию фиксированной темы палитры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0507 | 978 | LIST_ATOM | 5. Определить Reading View vs Live Preview responsibilities. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0508 | 979 | LIST_ATOM | 6. Определить стратегию CodeMirror и синтаксической подсветки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0509 | 980 | LIST_ATOM | 7. Определить Mermaid integration boundary. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0510 | 981 | LIST_ATOM | 8. Определить стандартные Callouts mapping. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0511 | 982 | LIST_ATOM | 9. Создать ADR только для решений, имеющих существенные архитектурные последствия. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0512 | 983 | LIST_ATOM | 10. Не создавать ADR ради каждого CSS-свойства. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0513 | 986 | LIST_ATOM | - architecture overview for visual system; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0514 | 987 | LIST_ATOM | - dependency diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0515 | 988 | LIST_ATOM | - ADR records; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0516 | 989 | LIST_ATOM | - list of constraints for Stage 4. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0517 | 998 | LIST_ATOM | 1. Определить metadata и version fields. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0518 | 999 | LIST_ATOM | 2. Определить структуру primitive, semantic и slot tokens. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0519 | 1000 | LIST_ATOM | 3. Определить color representation и validation. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0520 | 1001 | LIST_ATOM | 4. Определить background model: solid/gradients/layers/effects. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0521 | 1002 | LIST_ATOM | 5. Определить typography tokens. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0522 | 1003 | LIST_ATOM | 6. Определить surfaces, borders, radii, shadows, spacing. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0523 | 1004 | LIST_ATOM | 7. Определить semantic roles. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0524 | 1005 | LIST_ATOM | 8. Определить structural slots. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0525 | 1006 | LIST_ATOM | 9. Определить code syntax token map. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0526 | 1007 | LIST_ATOM | 10. Определить Mermaid slots. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0527 | 1008 | LIST_ATOM | 11. Определить Callout slots. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0528 | 1009 | LIST_ATOM | 12. Определить defaults, inheritance, fallback и precedence. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0529 | 1010 | LIST_ATOM | 13. Определить неизвестные поля и major/minor compatibility. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0530 | 1011 | LIST_ATOM | 14. Создать JSON Schema или эквивалентный формальный контракт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0531 | 1012 | LIST_ATOM | 15. Создать valid/invalid fixtures. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0532 | 1013 | LIST_ATOM | 16. Проверить отсутствие произвольных CSS injection vectors. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0533 | 1016 | LIST_ATOM | - Palette Schema v1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0534 | 1017 | LIST_ATOM | - token dictionary; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0535 | 1018 | LIST_ATOM | - field reference; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0536 | 1019 | LIST_ATOM | - validation rules; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0537 | 1020 | LIST_ATOM | - sample palette fixture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0538 | 1021 | LIST_ATOM | - negative fixtures. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0539 | 1030 | LIST_ATOM | 1. Сверить точные 30 ID и группы с каталогом v1.1. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0540 | 1031 | LIST_ATOM | 2. Для каждого ID определить visual role. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0541 | 1032 | LIST_ATOM | 3. Определить токены текста, поверхности, акцента и маркера. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0542 | 1033 | LIST_ATOM | 4. Определить поведение при вложенности. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0543 | 1034 | LIST_ATOM | 5. Определить объединение визуальных свойств для разрешённых сочетаний. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0544 | 1035 | LIST_ATOM | 6. Определить fallback и поведение неизвестного ID. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0545 | 1036 | LIST_ATOM | 7. Проверить, что классы не стали синонимами одного стиля без обоснования. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0546 | 1037 | LIST_ATOM | 8. Проверить, что семантические данные не получили визуальных полей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0547 | 1038 | LIST_ATOM | 9. Создать таблицу coverage 30/30. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0548 | 1041 | LIST_ATOM | - semantic visual mapping v1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0549 | 1042 | LIST_ATOM | - mapping fixtures; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0550 | 1043 | LIST_ATOM | - правила визуального объединения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0551 | 1044 | LIST_ATOM | - coverage report. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0552 | 1053 | LIST_ATOM | 1. H1–H6 и типографика. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0553 | 1054 | LIST_ATOM | 2. Paragraph/body/muted text. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0554 | 1055 | LIST_ATOM | 3. Inline code. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0555 | 1056 | LIST_ATOM | 4. Fenced/indented code blocks. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0556 | 1057 | LIST_ATOM | 5. Syntax tokens. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0557 | 1058 | LIST_ATOM | 6. Mermaid. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0558 | 1059 | LIST_ATOM | 7. Tables — без фонового различия ячеек/строк/столбцов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0559 | 1060 | LIST_ATOM | 8. Lists/tasks/checkbox. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0560 | 1061 | LIST_ATOM | 9. Blockquote. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0561 | 1062 | LIST_ATOM | 10. Links/states. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0562 | 1063 | LIST_ATOM | 11. Inline/block math. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0563 | 1064 | LIST_ATOM | 12. Images/captions. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0564 | 1065 | LIST_ATOM | 13. Standard Callouts. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0565 | 1066 | LIST_ATOM | 14. Nested combinations. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0566 | 1067 | LIST_ATOM | 15. Unknown/unsupported structures. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0567 | 1070 | LIST_ATOM | - structural slots specification; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0568 | 1071 | LIST_ATOM | - code styling specification; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0569 | 1072 | LIST_ATOM | - syntax token taxonomy; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0570 | 1073 | LIST_ATOM | - Mermaid styling contract; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0571 | 1074 | LIST_ATOM | - Callout mapping; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0572 | 1075 | LIST_ATOM | - table/list/math/media rules. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0573 | 1084 | LIST_ATOM | 1. Определить измеримые контрастные пары. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0574 | 1085 | LIST_ATOM | 2. Определить WCAG 2.2 AA acceptance baseline. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0575 | 1086 | LIST_ATOM | 3. Определить требования к цветным поверхностям и учебным блокам. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0576 | 1087 | LIST_ATOM | 4. Определить требования к различию палитр через фон. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0577 | 1088 | LIST_ATOM | 5. Определить ограничения градиентов/слоёв/эффектов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0578 | 1089 | LIST_ATOM | 6. Определить узкий viewport и мобильные сценарии. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0579 | 1090 | LIST_ATOM | 7. Определить длинные строки, таблицы, код и SVG overflow. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0580 | 1091 | LIST_ATOM | 8. Определить prefers-reduced-motion. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0581 | 1092 | LIST_ATOM | 9. Определить неизменность палитры при смене темы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0582 | 1093 | LIST_ATOM | 10. Создать contrast matrix и representative test palettes. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0583 | 1096 | LIST_ATOM | - accessibility/contrast specification; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0584 | 1097 | LIST_ATOM | - background/effects constraints; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0585 | 1098 | LIST_ATOM | - responsive rules; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0586 | 1099 | LIST_ATOM | - contrast test data. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0587 | 1110 | LIST_ATOM | - вопрос; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0588 | 1111 | LIST_ATOM | - версия Obsidian/CodeMirror/Mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0589 | 1112 | LIST_ATOM | - среда Desktop/Android; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0590 | 1113 | LIST_ATOM | - способ проверки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0591 | 1114 | LIST_ATOM | - минимальный код/fixture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0592 | 1115 | LIST_ATOM | - результат PASS/FAIL/PARTIAL/NOT VERIFIED; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0593 | 1116 | LIST_ATOM | - вывод; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0594 | 1117 | LIST_ATOM | - влияние на архитектуру; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0595 | 1118 | LIST_ATOM | - решение: сохранить, изменить или отклонить подход. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0596 | 1121 | LIST_ATOM | - POC report; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0597 | 1122 | LIST_ATOM | - compatibility matrix; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0598 | 1123 | LIST_ATOM | - ADR updates, если требуется; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0599 | 1124 | LIST_ATOM | - список известных ограничений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0600 | 1133 | LIST_ATOM | 1. Описать вход renderer: active palette + semantic markup + structural DOM context. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0601 | 1134 | LIST_ATOM | 2. Описать выход: scoped CSS variables/classes/decorations, без изменения исходного Markdown. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0602 | 1135 | LIST_ATOM | 3. Описать lifecycle и cleanup. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0603 | 1136 | LIST_ATOM | 4. Описать переключение палитры без протекания старых стилей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0604 | 1137 | LIST_ATOM | 5. Описать Reading View adapter. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0605 | 1138 | LIST_ATOM | 6. Описать Live Preview/CodeMirror adapter. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0606 | 1139 | LIST_ATOM | 7. Описать Mermaid/Callout integration. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0607 | 1140 | LIST_ATOM | 8. Описать fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0608 | 1141 | LIST_ATOM | 9. Описать diagnostics. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0609 | 1142 | LIST_ATOM | 10. Описать performance budgets и измерения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0610 | 1143 | LIST_ATOM | 11. Составить Stage 4 implementation backlog с зависимостями и acceptance criteria. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0611 | 1146 | LIST_ATOM | - Stage 4 API/adapter contract; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0612 | 1147 | LIST_ATOM | - lifecycle diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0613 | 1148 | LIST_ATOM | - implementation backlog; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0614 | 1149 | LIST_ATOM | - test strategy. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0615 | 1151 | NORMATIVE_LINE | Gate 3.8: разработчик Этапа 4 может начать реализацию без необходимости самостоятельно проектировать палитру или угадывать поведение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0616 | 1158 | LIST_ATOM | - соответствие продуктовой спецификации v1.1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0617 | 1159 | LIST_ATOM | - соответствие принятым 30 классам; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0618 | 1160 | LIST_ATOM | - отсутствие новых семантических ID; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0619 | 1161 | LIST_ATOM | - отсутствие 32 декоративных Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0620 | 1162 | LIST_ATOM | - разделение Stage 3/4/5/6/7; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0621 | 1163 | LIST_ATOM | - полноту схемы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0622 | 1164 | LIST_ATOM | - полноту visual roles; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0623 | 1165 | LIST_ATOM | - полноту structural slots; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0624 | 1166 | LIST_ATOM | - безопасность CSS scope; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0625 | 1167 | LIST_ATOM | - theme invariance; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0626 | 1168 | LIST_ATOM | - Android; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0627 | 1169 | LIST_ATOM | - contrast/accessibility; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0628 | 1170 | LIST_ATOM | - Mermaid renderer boundary; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0629 | 1171 | LIST_ATOM | - CodeMirror/Obsidian compatibility; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0630 | 1172 | LIST_ATOM | - полноту fixtures; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0631 | 1173 | LIST_ATOM | - согласованность ADR/WORKLOG; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0632 | 1174 | LIST_ATOM | - отсутствие реализации следующего этапа. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0633 | 1177 | LIST_ATOM | - independent review report; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0634 | 1178 | LIST_ATOM | - final traceability matrix; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0635 | 1179 | LIST_ATOM | - final Stage 3 WORKLOG; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0636 | 1180 | LIST_ATOM | - Stage 4 handoff; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0637 | 1181 | LIST_ATOM | - acceptance recommendation. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0638 | 1194 | LIST_ATOM | - все 30 ID перечислены ровно один раз в mapping; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0639 | 1195 | LIST_ATOM | - все структурные слоты перечислены; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0640 | 1196 | LIST_ATOM | - схема согласована с token dictionary; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0641 | 1197 | LIST_ATOM | - все поля имеют тип/обязательность/default/fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0642 | 1198 | LIST_ATOM | - все решения имеют источник и статус; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0643 | 1199 | LIST_ATOM | - нет запрещённых классов и Callouts. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0644 | 1202 | LIST_ATOM | - корректная полная палитра; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0645 | 1203 | LIST_ATOM | - минимально допустимая палитра; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0646 | 1204 | LIST_ATOM | - отсутствующее обязательное поле; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0647 | 1205 | LIST_ATOM | - неизвестное поле; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0648 | 1206 | LIST_ATOM | - неверный цвет; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0649 | 1207 | LIST_ATOM | - неверная прозрачность; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0650 | 1208 | LIST_ATOM | - неверный размер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0651 | 1209 | LIST_ATOM | - некорректный градиент; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0652 | 1210 | LIST_ATOM | - слишком большое число слоёв; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0653 | 1211 | LIST_ATOM | - неизвестная major schema; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0654 | 1212 | LIST_ATOM | - поддерживаемое неизвестное optional поле; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0655 | 1213 | LIST_ATOM | - недопустимый CSS fragment; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0656 | 1214 | LIST_ATOM | - некорректная ссылка на token. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0657 | 1217 | LIST_ATOM | - точный набор из 30 ID; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0658 | 1218 | LIST_ATOM | - 30/30 visual coverage; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0659 | 1219 | LIST_ATOM | - отсутствие новых ID; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0660 | 1220 | LIST_ATOM | - корректное соответствие группы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0661 | 1221 | LIST_ATOM | - неизвестный ID; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0662 | 1222 | LIST_ATOM | - правила визуального объединения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0663 | 1223 | LIST_ATOM | - безопасный fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0664 | 1226 | NORMATIVE_LINE | Одна или несколько тестовых заметок должны включать: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0665 | 1227 | LIST_ATOM | - все 30 классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0666 | 1228 | LIST_ATOM | - H1–H6; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0667 | 1229 | LIST_ATOM | - обычные абзацы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0668 | 1230 | LIST_ATOM | - inline code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0669 | 1231 | LIST_ATOM | - fenced code на всех обязательных языках; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0670 | 1232 | LIST_ATOM | - code без языка; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0671 | 1233 | LIST_ATOM | - indented code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0672 | 1234 | LIST_ATOM | - длинные строки, табы и пробелы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0673 | 1235 | LIST_ATOM | - Mermaid flowchart и sequence diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0674 | 1236 | LIST_ATOM | - таблицы с разными ролями столбцов без заливок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0675 | 1237 | LIST_ATOM | - списки и вложенные списки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0676 | 1238 | LIST_ATOM | - checked/unchecked tasks; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0677 | 1239 | LIST_ATOM | - цитаты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0678 | 1240 | LIST_ATOM | - все проверяемые стандартные Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0679 | 1241 | LIST_ATOM | - вложенные Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0680 | 1242 | LIST_ATOM | - код внутри Callout; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0681 | 1243 | LIST_ATOM | - ссылки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0682 | 1244 | LIST_ATOM | - формулы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0683 | 1245 | LIST_ATOM | - изображения/подписи; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0684 | 1246 | LIST_ATOM | - длинные URL и заголовки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0685 | 1247 | LIST_ATOM | - неизвестные/неподдерживаемые элементы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0686 | 1254 | LIST_ATOM | - фон явно отличается; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0687 | 1255 | LIST_ATOM | - все роли читаемы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0688 | 1256 | LIST_ATOM | - Callout/код/таблицы не сливаются с фоном; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0689 | 1257 | LIST_ATOM | - смена палитры полностью заменяет визуальные параметры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0690 | 1258 | LIST_ATOM | - тема Obsidian/ОС не меняет внешний вид; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0691 | 1259 | LIST_ATOM | - обычная заметка не затрагивается. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0692 | 1263 | TABLE_ROW | \\| Среда \\| Reading View \\| Live Preview \\| Theme invariance \\| Narrow screen \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0693 | 1265 | TABLE_ROW | \\| Desktop \\| Проверить \\| Проверить \\| Проверить \\| Эмуляция + реальное окно \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0694 | 1266 | TABLE_ROW | \\| Android \\| Проверить \\| Проверить \\| Проверить \\| Реальное устройство \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0695 | 1273 | LIST_ATOM | - contrast ratios; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0696 | 1274 | LIST_ATOM | - schema validity; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0697 | 1275 | LIST_ATOM | - coverage 30/30; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0698 | 1276 | LIST_ATOM | - число непокрытых slots = 0; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0699 | 1277 | LIST_ATOM | - отсутствие глобальных CSS selectors; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0700 | 1278 | LIST_ATOM | - отсутствие внешних сетевых ресурсов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0701 | 1279 | LIST_ATOM | - отсутствие mutation of note source; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0702 | 1280 | LIST_ATOM | - время/объём обновления стилей — бюджет должен быть определён на основании измерений, не выдумывать цифры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0703 | 1281 | LIST_ATOM | - размер CSS/fixtures — фиксировать и контролировать после прототипа; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0704 | 1282 | LIST_ATOM | - отсутствие повторных observers/listeners после переключений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0705 | 1294 | LIST_ATOM | 1. `2ESDS_ТЗ_Этап_3_Архитектура_палитр_и_визуальная_модель.md` — основной документ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0706 | 1295 | LIST_ATOM | 2. `2ESDS_Этап_3_WORKLOG.md` — статус подэтапов, SHA, решения, доказательства и handoff. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0707 | 1296 | LIST_ATOM | 3. `2ESDS_Этап_3_Матрица_визуальных_ролей.md` — mapping 30 ID → visual roles. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0708 | 1297 | LIST_ATOM | 4. `2ESDS_Этап_3_Схема_палитры_v1.md` — JSON/schema reference. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0709 | 1298 | LIST_ATOM | 5. `2ESDS_Этап_3_Структурные_слоты.md` — H1–H6, code, Mermaid, Callouts, tables и прочее. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0710 | 1299 | LIST_ATOM | 6. `2ESDS_Этап_3_Контраст_и_доступность.md` — contrast pairs и accessibility criteria. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0711 | 1300 | LIST_ATOM | 7. `2ESDS_Этап_3_Прототипы_и_совместимость.md` — POC evidence. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0712 | 1301 | LIST_ATOM | 8. `2ESDS_ТЗ_Этап_4_Движок_оформления.md` — только после утверждения Stage 3; Stage 3 передаёт для него контракт, но не подменяет его. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0713 | 1307 | NORMATIVE_LINE | В основном ТЗ обязательно сослаться на: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0714 | 1308 | LIST_ATOM | - продуктовую спецификацию 2ESDS v1.1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0715 | 1309 | LIST_ATOM | - каталог 30 семантических классов v1.1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0716 | 1310 | LIST_ATOM | - ТЗ Этапа 2; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0717 | 1311 | LIST_ATOM | - независимый аудит Этапа 2; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0718 | 1312 | LIST_ATOM | - актуальный `AGENTS.md`; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0719 | 1313 | LIST_ATOM | - архитектурный overview плагина; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0720 | 1314 | LIST_ATOM | - ADR-002 и принятый владельцем результат проверки разметки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0721 | 1326 | NORMATIVE_LINE | ИИ должен: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0722 | 1327 | LIST_ATOM | - сначала определить конечный результат и критерии; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0723 | 1328 | LIST_ATOM | - прочитать источники один раз и зафиксировать краткую карту; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0724 | 1329 | LIST_ATOM | - открывать только релевантные файлы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0725 | 1330 | LIST_ATOM | - использовать точные поиски по символам/заголовкам; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0726 | 1331 | LIST_ATOM | - не перечитывать неизменённые файлы без причины; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0727 | 1332 | LIST_ATOM | - не повторять уже подтверждённые проверки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0728 | 1333 | LIST_ATOM | - объединять связанные изменения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0729 | 1334 | LIST_ATOM | - сохранять WORKLOG после завершённых логических блоков; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0730 | 1335 | LIST_ATOM | - продолжать независимую работу, если один пункт заблокирован; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0731 | 1336 | LIST_ATOM | - выдавать пользователю краткий итог, а не поток внутренних рассуждений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0732 | 1343 | LIST_ATOM | 1. Сформулировать конечный результат. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0733 | 1344 | LIST_ATOM | 2. Проверить репозитории, ветки и SHA. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0734 | 1345 | LIST_ATOM | 3. Прочитать постоянные инструкции и актуальное ТЗ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0735 | 1346 | LIST_ATOM | 4. Восстановить уже выполненную работу. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0736 | 1347 | LIST_ATOM | 5. Составить внутренний checklist подэтапов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0737 | 1348 | LIST_ATOM | 6. Составить список зависимостей и блокеров. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0738 | 1349 | LIST_ATOM | 7. Начать выполнять работу, а не останавливаться на плане. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0739 | 1352 | LIST_ATOM | - Выполнять подэтапы последовательно, независимые исследования — параллельно, если это не создаёт конфликтов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0740 | 1353 | LIST_ATOM | - После каждого логического блока обновлять WORKLOG. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0741 | 1354 | LIST_ATOM | - При обнаружении ошибки сначала локализовать её, затем исправить минимально. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0742 | 1355 | LIST_ATOM | - Не запускать весь набор тестов после каждой мелкой правки; выбирать релевантные проверки, а полный quality gate запускать после завершения интеграционного блока. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0743 | 1356 | LIST_ATOM | - Не запускать одну и ту же команду повторно, если код/окружение не менялись и нет причины. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0744 | 1357 | LIST_ATOM | - Не ждать подтверждения владельца для обратимых и безопасных решений, которые уже входят в ТЗ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0745 | 1358 | LIST_ATOM | - Не останавливаться из-за необязательного вопроса: принять наиболее безопасное решение, записать допущение и продолжить. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0746 | 1359 | LIST_ATOM | - Если один пункт зависит от ответа владельца, продолжить все остальные независимые пункты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0747 | 1363 | LIST_ATOM | - одного аудита; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0748 | 1364 | LIST_ATOM | - одного плана; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0749 | 1365 | LIST_ATOM | - первой найденной ошибки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0750 | 1366 | LIST_ATOM | - одного созданного файла; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0751 | 1367 | LIST_ATOM | - первого прототипа; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0752 | 1368 | LIST_ATOM | - первого неудачного теста, если ошибку можно локализовать и исправить. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0753 | 1374 | LIST_ATOM | - отсутствуют права/доступ; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0754 | 1375 | LIST_ATOM | - требуется секрет или действие, доступное только владельцу; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0755 | 1376 | LIST_ATOM | - действие необратимо или выходит за пределы полномочий; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0756 | 1377 | LIST_ATOM | - требования действительно противоречат друг другу и владелец должен выбрать; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0757 | 1378 | LIST_ATOM | - недоступно обязательное физическое устройство/среда; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0758 | 1379 | LIST_ATOM | - лимит инструмента/среды объективно не позволяет продолжить. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0759 | 1382 | LIST_ATOM | 1. зафиксировать конкретную причину и доказательство; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0760 | 1383 | LIST_ATOM | 2. обозначить, что именно заблокировано; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0761 | 1384 | LIST_ATOM | 3. продолжить все независимые части; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0762 | 1385 | LIST_ATOM | 4. не выдавать блокер за успешное выполнение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0763 | 1386 | LIST_ATOM | 5. запросить только одно минимально необходимое действие владельца. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0764 | 1388 | NORMATIVE_LINE | Не обещать работу в фоне, бесконечный цикл или продолжение после завершения сеанса, если используемая платформа этого не поддерживает. Требование «не останавливаться» означает не делать произвольных пауз и не бросать доступную работу, а не игнорировать реальные ограничения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0765 | 1391 | NORMATIVE_LINE | WORKLOG должен содержать: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0766 | 1392 | LIST_ATOM | - цель и scope; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0767 | 1393 | LIST_ATOM | - branch/ref и исходный SHA; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0768 | 1394 | LIST_ATOM | - последний проверенный SHA; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0769 | 1395 | LIST_ATOM | - завершённые подэтапы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0770 | 1396 | LIST_ATOM | - фактически изменённые файлы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0771 | 1397 | LIST_ATOM | - решения/ADR; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0772 | 1398 | LIST_ATOM | - команды и результаты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0773 | 1399 | LIST_ATOM | - открытые риски; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0774 | 1400 | LIST_ATOM | - точный следующий шаг; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0775 | 1401 | LIST_ATOM | - ссылки на доказательства. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0776 | 1407 | LIST_ATOM | - Не выводить chain-of-thought. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0777 | 1408 | LIST_ATOM | - Не печатать длинные логи, если достаточно ошибок и итогов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0778 | 1409 | LIST_ATOM | - Не повторять ТЗ в каждом ответе. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0779 | 1410 | LIST_ATOM | - Не создавать огромные дублирующие документы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0780 | 1411 | LIST_ATOM | - Не генерировать сотни мелких файлов/коммитов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0781 | 1412 | LIST_ATOM | - Не создавать абстракции без реального использования. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0782 | 1413 | LIST_ATOM | - Не добавлять зависимости «на всякий случай». | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0783 | 1414 | LIST_ATOM | - Не менять файлы вне scope. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0784 | 1415 | LIST_ATOM | - Не менять main напрямую. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0785 | 1416 | LIST_ATOM | - Не выполнять merge без явного разрешения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0786 | 1417 | LIST_ATOM | - Не выдавать предположение за факт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0787 | 1418 | LIST_ATOM | - Не заявлять PASS без фактической проверки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0788 | 1419 | LIST_ATOM | - Не удалять существующие решения без доказанной причины. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0789 | 1420 | LIST_ATOM | - Не переписывать весь файл, если достаточно локального изменения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0790 | 1421 | LIST_ATOM | - Не спрашивать пользователя о том, что можно достоверно определить из репозитория и официальной документации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0791 | 1515 | LIST_ATOM | - [ ] Слои Semantic Contract, Visual Model, Palette Data, Validation и будущий Renderer разделены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0792 | 1516 | LIST_ATOM | - [ ] Зависимости описаны и не нарушают Stage 1/2 architecture. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0793 | 1517 | LIST_ATOM | - [ ] Нет цветов и визуальных полей в semantic registry. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0794 | 1518 | LIST_ATOM | - [ ] Есть архитектурная диаграмма и ADR по значимым решениям. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0795 | 1521 | LIST_ATOM | - [ ] Формат палитры версионирован. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0796 | 1522 | LIST_ATOM | - [ ] Все группы данных описаны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0797 | 1523 | LIST_ATOM | - [ ] Primitive/semantic/slot tokens определены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0798 | 1524 | LIST_ATOM | - [ ] Defaults, inheritance, fallback и precedence однозначны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0799 | 1525 | LIST_ATOM | - [ ] Значения валидируются. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0800 | 1526 | LIST_ATOM | - [ ] Произвольный CSS не принимается. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0801 | 1527 | LIST_ATOM | - [ ] Неизвестные поля и major schema имеют описанное поведение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0802 | 1530 | LIST_ATOM | - [ ] Все 30 классов присутствуют в visual mapping. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0803 | 1531 | LIST_ATOM | - [ ] ID и группы не изменены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0804 | 1532 | LIST_ATOM | - [ ] Нет новых st-*. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0805 | 1533 | LIST_ATOM | - [ ] Визуальные роли не смешивают разные смыслы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0806 | 1534 | LIST_ATOM | - [ ] Визуальные сочетания соответствуют ограничениям принятой матрицы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0807 | 1537 | LIST_ATOM | - [ ] H1–H6 описаны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0808 | 1538 | LIST_ATOM | - [ ] Inline code и block code описаны отдельно. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0809 | 1539 | LIST_ATOM | - [ ] Syntax token taxonomy описана. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0810 | 1540 | LIST_ATOM | - [ ] Mermaid integration contract описан. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0811 | 1541 | LIST_ATOM | - [ ] Standard Callouts mapping описан. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0812 | 1542 | LIST_ATOM | - [ ] Tables/list/tasks/quotes/links/math/media описаны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0813 | 1543 | LIST_ATOM | - [ ] Fallback для неизвестных/неподдерживаемых элементов определён. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0814 | 1546 | LIST_ATOM | - [ ] Фон является важной частью идентичности палитры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0815 | 1547 | LIST_ATOM | - [ ] Поверхности различимы от фона. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0816 | 1548 | LIST_ATOM | - [ ] Текст внутри блоков читаем. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0817 | 1549 | LIST_ATOM | - [ ] Контрастные пары и критерии определены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0818 | 1550 | LIST_ATOM | - [ ] Theme invariance определена и тестируема. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0819 | 1551 | LIST_ATOM | - [ ] Таблицы не используют отдельные заливки ячеек/строк/столбцов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0820 | 1552 | LIST_ATOM | - [ ] Android/narrow viewport учтены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0821 | 1555 | LIST_ATOM | - [ ] Reading View и Live Preview имеют отдельные технические контракты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0822 | 1556 | LIST_ATOM | - [ ] CodeMirror не дублируется и не подменяется. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0823 | 1557 | LIST_ATOM | - [ ] Mermaid renderer Obsidian сохраняется. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0824 | 1558 | LIST_ATOM | - [ ] CSS изолирован и не влияет на обычные заметки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0825 | 1559 | LIST_ATOM | - [ ] Нет внешних сетевых ресурсов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0826 | 1560 | LIST_ATOM | - [ ] Markdown source не меняется. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0827 | 1561 | LIST_ATOM | - [ ] 32 декоративных Callout отсутствуют. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0828 | 1564 | LIST_ATOM | - [ ] Traceability matrix заполнена. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0829 | 1565 | LIST_ATOM | - [ ] Schema fixtures созданы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0830 | 1566 | LIST_ATOM | - [ ] Visual fixtures созданы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0831 | 1567 | LIST_ATOM | - [ ] POC report содержит реальные результаты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0832 | 1568 | LIST_ATOM | - [ ] Compatibility matrix заполнена. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0833 | 1569 | LIST_ATOM | - [ ] WORKLOG отражает реальное состояние. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0834 | 1570 | LIST_ATOM | - [ ] Независимый review выполнен. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0835 | 1571 | LIST_ATOM | - [ ] Подготовлен handoff для Этапа 4. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0836 | 1572 | LIST_ATOM | - [ ] В репозитории плагина не было преждевременной реализации Этапов 4–6. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0837 | 1584 | LIST_ATOM | 1. Developer Documentation — https://docs.obsidian.md/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0838 | 1585 | LIST_ATOM | 2. Plugin development — https://docs.obsidian.md/Plugins | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0839 | 1586 | LIST_ATOM | 3. Editor extensions (CodeMirror 6) — https://docs.obsidian.md/Plugins/Editor/Editor%20extensions | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0840 | 1587 | LIST_ATOM | 4. Markdown post processing — https://docs.obsidian.md/Plugins/Editor/Markdown%20post%20processing | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0841 | 1588 | LIST_ATOM | 5. Editor API — https://docs.obsidian.md/Plugins/Editor/Editor | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0842 | 1589 | LIST_ATOM | 6. CSS variables / styling — https://docs.obsidian.md/Reference/CSS%20variables/About%20styling | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0843 | 1590 | LIST_ATOM | 7. Theme guidelines — https://docs.obsidian.md/Themes/App%20themes/Theme%20guidelines | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0844 | 1591 | LIST_ATOM | 8. CSS snippets help — https://obsidian.md/help/snippets | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0845 | 1592 | LIST_ATOM | 9. Obsidian API types — https://github.com/obsidianmd/obsidian-api | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0846 | 1593 | LIST_ATOM | 10. Official sample plugin — https://github.com/obsidianmd/obsidian-sample-plugin | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0847 | 1597 | LIST_ATOM | 1. CodeMirror 6 Reference — https://codemirror.net/docs/ref/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0848 | 1598 | LIST_ATOM | 2. CodeMirror guide — https://codemirror.net/docs/guide/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0849 | 1599 | LIST_ATOM | 3. CodeMirror language packages — https://github.com/codemirror/language | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0850 | 1605 | LIST_ATOM | 1. Mermaid documentation — https://mermaid.js.org/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0851 | 1606 | LIST_ATOM | 2. Theme configuration — https://mermaid.js.org/config/theming.html | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0852 | 1607 | LIST_ATOM | 3. Security configuration — https://mermaid.js.org/config/usage.html | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0853 | 1613 | LIST_ATOM | 1. WCAG 2.2 — https://www.w3.org/TR/WCAG22/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0854 | 1614 | LIST_ATOM | 2. Understanding contrast minimum — https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0855 | 1618 | LIST_ATOM | 1. OpenAI Prompt Engineering — https://developers.openai.com/api/docs/guides/prompt-engineering | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0856 | 1619 | LIST_ATOM | 2. OpenAI prompting guide — https://developers.openai.com/api/docs/guides/prompting | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0857 | 1620 | LIST_ATOM | 3. OpenAI practical guide for GPT-6 — https://openai.com/index/practical-guide-building-gpt-6/ | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0858 | 1621 | LIST_ATOM | 4. GitHub Copilot task best practices — https://docs.github.com/en/enterprise-cloud@latest/copilot/tutorials/cloud-agent/get-the-best-results | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0859 | 1622 | LIST_ATOM | 5. GitHub Copilot autonomous workflows — https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/autopilot | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0860 | 1623 | LIST_ATOM | 6. AWS ADR process — https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0861 | 1627 | LIST_ATOM | - Чётко задавать конечный результат, контекст, scope и критерии приёмки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0862 | 1628 | LIST_ATOM | - Постоянные инструкции держать в AGENTS.md; изменяемый контекст — в ТЗ и WORKLOG. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0863 | 1629 | LIST_ATOM | - Использовать короткие задачи с ясными границами и доказательствами, но не дробить до десятков бессмысленных запусков. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0864 | 1630 | LIST_ATOM | - Использовать планирование и контрольный список для длинной работы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0865 | 1631 | LIST_ATOM | - Проверять результат конкретными тестами и визуальными доказательствами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0866 | 1632 | LIST_ATOM | - Сохранять прогресс между сессиями. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0867 | 1633 | LIST_ATOM | - Не требовать бесконечного выполнения и не обещать невозможную работу в фоне. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0868 | 1634 | LIST_ATOM | - Не скрывать реальные блокеры; продолжать независимую работу. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0869 | 1642 | NORMATIVE_LINE | Этап 4 не должен самостоятельно придумывать: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0870 | 1643 | LIST_ATOM | - структуру палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0871 | 1644 | LIST_ATOM | - названия и назначение токенов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0872 | 1645 | LIST_ATOM | - mapping 30 классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0873 | 1646 | LIST_ATOM | - стили заголовков; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0874 | 1647 | LIST_ATOM | - стили кода и синтаксических токенов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0875 | 1648 | LIST_ATOM | - Mermaid contract; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0876 | 1649 | LIST_ATOM | - Callout mapping; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0877 | 1650 | LIST_ATOM | - CSS namespace/scope; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0878 | 1651 | LIST_ATOM | - defaults/fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0879 | 1652 | LIST_ATOM | - требования контраста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0880 | 1653 | LIST_ATOM | - правила theme invariance. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0881 | 1655 | NORMATIVE_LINE | Он должен получить: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0882 | 1656 | LIST_ATOM | 1. утверждённую Palette Schema v1; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0883 | 1657 | LIST_ATOM | 2. token dictionary; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0884 | 1658 | LIST_ATOM | 3. semantic visual mapping 30/30; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0885 | 1659 | LIST_ATOM | 4. structural slots specification; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0886 | 1660 | LIST_ATOM | 5. code/syntax specification; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0887 | 1661 | LIST_ATOM | 6. Mermaid contract; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0888 | 1662 | LIST_ATOM | 7. Callout mapping; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0889 | 1663 | LIST_ATOM | 8. CSS scoping contract; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0890 | 1664 | LIST_ATOM | 9. lifecycle diagram; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0891 | 1665 | LIST_ATOM | 10. POC/compatibility report; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0892 | 1666 | LIST_ATOM | 11. test fixtures и acceptance matrix; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0893 | 1667 | LIST_ATOM | 12. WORKLOG и список известных ограничений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0894 | 1672 | LIST_ATOM | - палитры уже применяются к заметкам; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0895 | 1673 | LIST_ATOM | - движок Reading View/Live Preview реализован; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0896 | 1674 | LIST_ATOM | - UI редактора палитр готов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0897 | 1675 | LIST_ATOM | - палитры сохраняются в пользовательской библиотеке; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0898 | 1676 | LIST_ATOM | - импорт/экспорт реализован; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-MAIN-0899 | 1677 | LIST_ATOM | - все устройства прошли финальную продуктовую проверку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |

## Shard accounting

- Extracted atoms: **899**.
- No product code was changed by this atomization.
- No implementation tests were run by this atomization.
- Do not treat source presence or source acceptance as implementation verification.