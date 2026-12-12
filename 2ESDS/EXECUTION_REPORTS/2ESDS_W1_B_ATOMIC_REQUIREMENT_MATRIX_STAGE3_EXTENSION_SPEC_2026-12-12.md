# W1-B — Stage 3 Extension atomic source matrix

**Date:** 2026-12-12  
**Source:** `MyFajr/TZ/docs/phase-3/palette-background-effects-builder-spec.md`  
**Source ref:** `docs/phase-3-effects-builder-spec`  
**Source blob SHA:** `c27c3f15caa23918e7ccc8ec532bfb25eb317b68`  
**Source line count:** 1298  
**Extracted source atoms:** 624  
**Authority treatment:** Accepted-for-extension source on pinned branch; full-extension owner acceptance not separately evidenced.

## Method and evidence boundary

One row is emitted for each normative list item/sub-item, table data row, or standalone normative line outside fenced examples. Section headings and code-fence contents are not requirements and are not counted. Source text is preserved verbatim with its exact 1-based line anchor. This is an auditable source-atomization shard, not an implementation PASS.

All implementation and test verdicts start as `NOT VERIFIED`. Source acceptance, executor adoption, implementation conformance, host runtime and performance remain separate statuses.

## Atomic source rows

| Requirement ID | Source line | Atom kind | Source atom (verbatim) | Implementation mapping | Test / exact evidence | Status |
|---|---:|---|---|---|---|---|
| S3-EXT-0001 | 8 | NORMATIVE_LINE | **Статус:** обязательное расширение технической спецификации Stage 3; требуется интеграция, проверка согласованности и повторное принятие владельцем | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0002 | 16 | NORMATIVE_LINE | В Stage 3 необходимо спроектировать не одну смешанную сущность «палитра с фоном», а **две самостоятельные визуальные системы**, использующие общий расширяемый механизм эффектов: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0003 | 18 | LIST_ATOM | 1. **Система палитр ESDS** отвечает за цвета и визуальные параметры текста, 30 семантических классов, типографику, структурные элементы, поверхности, рамки, стандартные Obsidian Callouts, код и прочие разрешённые элементы оформления. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0004 | 19 | LIST_ATOM | 2. **Система фонов ESDS** отвечает только за визуальное оформление холста заметки: базовый цвет, градиенты, композиции, узоры, текстуры и слои фона. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0005 | 20 | LIST_ATOM | 3. **Конструктор эффектов ESDS** предоставляет общие безопасные механизмы построения визуальных эффектов. Он должен расширяться новыми типами эффектов и поставщиками эффектов без переписывания основной модели палитр и фонов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0006 | 24 | NORMATIVE_LINE | **Ни количество палитр, ни количество фонов, ни число категорий, ни каталог эффектов не ограничиваются произвольными числами вроде 25 или 50.** Механизм должен быть расширяемым. При этом производительность и безопасность обязательны: вместо искусственного запрета новых эффектов применяется измеряемый бюджет рендеринга и постепенное упрощение композиции на слабых устройствах. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0007 | 26 | NORMATIVE_LINE | Это техническое задание устраняет прежнюю архитектурную связь «фон — часть палитры» и заменяет закрытую модель из 1–4 слоёв расширяемой моделью композиции. Исторические документы и решения Stage 3 должны быть помечены как superseded там, где они противоречат этому заданию. Нельзя одновременно считать истинными старую и новую схемы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0008 | 30 | NORMATIVE_LINE | Требования с формулировками **MUST / ОБЯЗАТЕЛЬНО**, **MUST NOT / ЗАПРЕЩЕНО**, **SHOULD / РЕКОМЕНДУЕТСЯ** и **MAY / ДОПУСКАЕТСЯ** являются нормативными. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0009 | 34 | LIST_ATOM | 1. Это дополнение Stage 3 — в части разделения палитр и фонов, расширяемости эффектов и модели композиции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0010 | 35 | LIST_ATOM | 2. Подтверждённые решения Stage 2 — в части 30 семантических классов и запретов на изменение заметок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0011 | 36 | LIST_ATOM | 3. Остальные документы Stage 3 — если не противоречат этому дополнению. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0012 | 37 | LIST_ATOM | 4. Stage 1 — архитектурный фундамент, структура модульного монолита и инженерные ограничения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0013 | 45 | LIST_ATOM | - независимо применяет выбранную палитру и выбранный фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0014 | 46 | LIST_ATOM | - поддерживает большой набор градиентных примитивов и визуальных композиций; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0015 | 47 | LIST_ATOM | - допускает добавление новых эффектов без изменения базовой схемы каждой палитры или фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0016 | 48 | LIST_ATOM | - безопасно преобразует структурированные данные эффекта в CSS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0017 | 49 | LIST_ATOM | - работает в Obsidian Desktop и Obsidian Android с проверяемыми fallback-режимами; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0018 | 50 | LIST_ATOM | - не зависит от активной темы Obsidian или темы операционной системы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0019 | 51 | LIST_ATOM | - не меняет содержимое заметок, Markdown, Properties, YAML или frontmatter; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0020 | 52 | LIST_ATOM | - сохраняет исходную семантику ровно 30 классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0021 | 53 | LIST_ATOM | - не создаёт визуальные эффекты, которые ухудшают читаемость учебного материала; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0022 | 54 | LIST_ATOM | - не загружает сетевые ресурсы и не исполняет код из импортированных файлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0023 | 55 | LIST_ATOM | - выдерживает расширение каталога данных без переписывания архитектуры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0024 | 63 | LIST_ATOM | 1. Существует ровно 30 утверждённых семантических классов ESDS. Их ID, названия и смыслы не меняются. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0025 | 64 | LIST_ATOM | 2. Семантический класс определяет смысл фрагмента, палитра — его внешний вид, фон — внешний вид холста заметки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0026 | 65 | LIST_ATOM | 3. Ядро не анализирует естественный язык, не назначает классы автоматически и не переписывает пользовательскую заметку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0027 | 66 | LIST_ATOM | 4. Запрещено изменять Markdown source, YAML, Properties и frontmatter ради применения палитры или фона. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0028 | 67 | LIST_ATOM | 5. Нельзя создавать новые семантические ID для заголовков, кода, таблиц, callout или декоративных элементов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0029 | 68 | LIST_ATOM | 6. 32 декоративных пользовательских Callout полностью исключены из проекта. Использовать только штатные Callout Obsidian в пределах уже утверждённого контракта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0030 | 69 | LIST_ATOM | 7. Для таблиц сохраняется действующее решение Stage 3: не задавать заливки фона ячеек, строк и отдельных столбцов. Не вводить это через новую систему фонов или эффектов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0031 | 70 | LIST_ATOM | 8. CSS должен быть строго ограничен ESDS-контейнерами и собственным пространством имён. Никаких глобальных сбросов оформления Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0032 | 71 | LIST_ATOM | 9. Цвета и внешний вид фиксированы. Изменение темы Obsidian, системной темы устройства или системного режима оформления не должно менять ни палитру, ни выбранный фон, ни внешний вид заметки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0033 | 72 | LIST_ATOM | 10. Нельзя использовать значения CSS-переменных темы Obsidian как источник цветов палитры или фона. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0034 | 73 | LIST_ATOM | 11. Нет отдельных альтернативных наборов значений палитры, зависящих от темы. В данных не должно быть веток оформления, которые переключаются по теме устройства или Obsidian. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0035 | 74 | LIST_ATOM | 12. Android — обязательная целевая среда, а не второстепенный вариант. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0036 | 75 | LIST_ATOM | 13. Нельзя заявлять о реальной совместимости Desktop/Android без фактических проверок в соответствующей среде. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0037 | 76 | LIST_ATOM | 14. Stage 3 описывает спецификации, архитектурные контракты, тестовые данные и доказательства. Production-реализация остаётся Stage 4. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0038 | 77 | LIST_ATOM | 15. Нельзя затрагивать код репозитория 2ESDS во время выполнения этой документационной задачи. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0039 | 87 | LIST_ATOM | - цвета основного, вторичного и вспомогательного текста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0040 | 88 | LIST_ATOM | - заголовки H1–H6; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0041 | 89 | LIST_ATOM | - типографику, насыщенность шрифта, размеры и интервалы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0042 | 90 | LIST_ATOM | - визуальное представление всех 30 семантических классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0043 | 91 | LIST_ATOM | - поверхности смысловых блоков и вложенных областей; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0044 | 92 | LIST_ATOM | - границы, маркеры и разрешённые декоративные свойства; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0045 | 93 | LIST_ATOM | - штатные Obsidian Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0046 | 94 | LIST_ATOM | - встроенный код, блоки кода и синтаксические роли; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0047 | 95 | LIST_ATOM | - таблицы в рамках утверждённого ограничения без заливок отдельных ячеек, строк и столбцов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0048 | 96 | LIST_ATOM | - другие структурные слоты, перечисленные в действующей спецификации Stage 3. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0049 | 100 | LIST_ATOM | - объект note background; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0050 | 101 | LIST_ATOM | - список фоновых слоёв; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0051 | 102 | LIST_ATOM | - градиенты холста заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0052 | 103 | LIST_ATOM | - настройки выбора фонового дизайна; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0053 | 104 | LIST_ATOM | - ссылку, обязательную для применения конкретного фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0054 | 105 | LIST_ATOM | - собственную копию фонового каталога. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0055 | 115 | LIST_ATOM | - базовый цвет холста; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0056 | 116 | LIST_ATOM | - линейные, радиальные и конические градиенты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0057 | 117 | LIST_ATOM | - повторяющиеся градиенты; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0058 | 118 | LIST_ATOM | - сложные композиции из нескольких градиентных слоёв; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0059 | 119 | LIST_ATOM | - визуальные эффекты Mesh, Aurora, Nebula, Prism, Holographic и другие композиции; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0060 | 120 | LIST_ATOM | - допустимые узоры и статические текстуры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0061 | 121 | LIST_ATOM | - прозрачность, позиционирование, размеры и порядок слоёв; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0062 | 122 | LIST_ATOM | - смешивание слоёв, если соответствующий CSS-механизм поддерживается; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0063 | 123 | LIST_ATOM | - упрощённые варианты и обязательный резервный вид для ограниченной среды. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0064 | 125 | NORMATIVE_LINE | Фон **не должен** содержать: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0065 | 127 | LIST_ATOM | - цвета 30 семантических классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0066 | 128 | LIST_ATOM | - типографику; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0067 | 129 | LIST_ATOM | - цвета заголовков; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0068 | 130 | LIST_ATOM | - стили Callout; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0069 | 131 | LIST_ATOM | - правила оформления таблиц; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0070 | 132 | LIST_ATOM | - CSS-селекторы или стили внутренних компонентов заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0071 | 133 | LIST_ATOM | - данные палитры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0072 | 135 | NORMATIVE_LINE | Один объект фона должен быть применим с несколькими разными палитрами, а одна палитра — с несколькими разными фонами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0073 | 139 | NORMATIVE_LINE | В пользовательской модели и будущих настройках Stage 4/5 должны быть два независимых значения: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0074 | 141 | LIST_ATOM | - activePaletteId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0075 | 142 | LIST_ATOM | - activeBackgroundId. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0076 | 146 | LIST_ATOM | - смена activePaletteId не изменяет activeBackgroundId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0077 | 147 | LIST_ATOM | - смена activeBackgroundId не изменяет activePaletteId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0078 | 148 | LIST_ATOM | - импорт или удаление палитры не удаляет фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0079 | 149 | LIST_ATOM | - импорт или удаление фона не изменяет палитру; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0080 | 150 | LIST_ATOM | - ошибка валидации фона не должна сбрасывать выбранную палитру; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0081 | 151 | LIST_ATOM | - ошибка валидации палитры не должна сбрасывать выбранный фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0082 | 152 | LIST_ATOM | - сброс одной системы не сбрасывает другую; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0083 | 153 | LIST_ATOM | - каталог палитр и каталог фонов независимы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0084 | 154 | LIST_ATOM | - категории, избранное, история использования и будущие функции библиотеки не должны объединять две сущности в один неделимый объект. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0085 | 156 | NORMATIVE_LINE | На Stage 3 требуется определить контракт независимости. Реальный экран выбора, библиотека, хранение пользовательских коллекций и управление файлами не реализуются на этом этапе. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0086 | 166 | NORMATIVE_LINE | Оба рендерера должны работать в общем ESDS-контейнере, но иметь раздельные переменные, состояния и процедуры очистки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0087 | 170 | LIST_ATOM | - --esds-bg-* — значения фоновой системы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0088 | 171 | LIST_ATOM | - --esds-pal-* — значения системы палитр; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0089 | 172 | LIST_ATOM | - --esds-effect-* — общие диагностические или вспомогательные значения конструктора, только если они действительно нужны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0090 | 174 | NORMATIVE_LINE | Допускается сохранить общий корневой префикс --esds-, но переменные двух систем не должны конфликтовать или переопределять друг друга. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0091 | 178 | NORMATIVE_LINE | Текущая Palette Schema v1.0 содержит объект background внутри палитры. Это противоречит новому решению. Требуется подготовить новую модель и миграционный контракт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0092 | 188 | LIST_ATOM | - schemaVersion; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0093 | 189 | LIST_ATOM | - type; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0094 | 190 | LIST_ATOM | - id; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0095 | 191 | LIST_ATOM | - name; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0096 | 192 | LIST_ATOM | - description; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0097 | 193 | LIST_ATOM | - author; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0098 | 194 | LIST_ATOM | - paletteVersion; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0099 | 195 | LIST_ATOM | - metadata; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0100 | 196 | LIST_ATOM | - typography; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0101 | 197 | LIST_ATOM | - surfaces; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0102 | 198 | LIST_ATOM | - borders; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0103 | 199 | LIST_ATOM | - spacing; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0104 | 200 | LIST_ATOM | - semanticRoles; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0105 | 201 | LIST_ATOM | - structural; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0106 | 202 | LIST_ATOM | - code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0107 | 203 | LIST_ATOM | - mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0108 | 204 | LIST_ATOM | - callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0109 | 205 | LIST_ATOM | - paletteEffects; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0110 | 206 | LIST_ATOM | - accessibility. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0111 | 208 | NORMATIVE_LINE | В новой схеме запрещено поле background, объект background.layers, backgroundId и любое поле, которое делает палитру зависимой от конкретного фона. Если в предыдущем формате были значения фона, они должны быть перенесены в отдельный объект esds-background мигратором. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0112 | 218 | LIST_ATOM | - schemaVersion; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0113 | 219 | LIST_ATOM | - type; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0114 | 220 | LIST_ATOM | - id; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0115 | 221 | LIST_ATOM | - name; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0116 | 222 | LIST_ATOM | - description; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0117 | 223 | LIST_ATOM | - author; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0118 | 224 | LIST_ATOM | - backgroundVersion; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0119 | 225 | LIST_ATOM | - metadata; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0120 | 226 | LIST_ATOM | - baseColor; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0121 | 227 | LIST_ATOM | - composition; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0122 | 228 | LIST_ATOM | - fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0123 | 229 | LIST_ATOM | - capabilities; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0124 | 230 | LIST_ATOM | - accessibilityProfile — если нужен для проверки сочетания с палитрой; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0125 | 231 | LIST_ATOM | - migration — необязательная служебная информация происхождения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0126 | 239 | LIST_ATOM | - schemaVersion обозначает формат данных и правила интерпретации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0127 | 240 | LIST_ATOM | - paletteVersion/backgroundVersion обозначает версию конкретного дизайн-объекта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0128 | 241 | LIST_ATOM | - version API поставщика эффекта обозначает совместимость расширения с движком эффектов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0129 | 245 | NORMATIVE_LINE | Неизвестная major-версия схемы не должна интерпретироваться догадками. Она получает понятную диагностику и не применяется. Неизвестные необязательные поля совместимой minor-версии могут игнорироваться с предупреждением. Неизвестный обязательный эффект должен включать предусмотренный fallback или давать статус неподдерживаемой композиции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0130 | 249 | NORMATIVE_LINE | Конструктор не должен ограничиваться несколькими заранее записанными CSS-шаблонами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0131 | 253 | LIST_ATOM | 1. **Примитив** — базовая операция построения визуального изображения: linear, radial, conic, повторяющийся градиент, однотонная заливка. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0132 | 254 | LIST_ATOM | 2. **Параметры примитива** — цветовые остановки, угол, центр, форма, размер, прозрачность, позиция, порядок и другие значения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0133 | 255 | LIST_ATOM | 3. **Композиция** — сочетание нескольких примитивов и дополнительных слоёв: mesh, aurora, nebula, цветовые лучи, орнаменты, призмы, световые ленты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0134 | 256 | LIST_ATOM | 4. **Модификатор** — изменение уже сформированного слоя или композиции: opacity, blend mode, маска, безопасная коррекция интенсивности, приоритет, fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0135 | 266 | LIST_ATOM | - linear; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0136 | 267 | LIST_ATOM | - radial; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0137 | 268 | LIST_ATOM | - conic. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0138 | 272 | LIST_ATOM | - repeating-linear; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0139 | 273 | LIST_ATOM | - repeating-radial; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0140 | 274 | LIST_ATOM | - repeating-conic. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0141 | 282 | NORMATIVE_LINE | Каждый градиент должен поддерживать, где это применимо: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0142 | 284 | LIST_ATOM | - уникальный стабильный ID слоя; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0143 | 285 | LIST_ATOM | - семейство градиента; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0144 | 286 | LIST_ATOM | - режим повторения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0145 | 287 | LIST_ATOM | - список цветовых остановок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0146 | 288 | LIST_ATOM | - положение каждой остановки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0147 | 289 | LIST_ATOM | - возможность одинаковых позиций для жёсткой границы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0148 | 290 | LIST_ATOM | - прозрачные остановки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0149 | 291 | LIST_ATOM | - угол или направление; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0150 | 292 | LIST_ATOM | - положение центра; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0151 | 293 | LIST_ATOM | - форму и размер; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0152 | 294 | LIST_ATOM | - opacity всего слоя; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0153 | 295 | LIST_ATOM | - blend mode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0154 | 296 | LIST_ATOM | - порядок отрисовки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0155 | 297 | LIST_ATOM | - priority для выбора при упрощении; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0156 | 298 | LIST_ATOM | - fallback; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0157 | 299 | LIST_ATOM | - метаданные используемых возможностей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0158 | 301 | NORMATIVE_LINE | Цветовые остановки должны быть отдельными типизированными объектами, а не строками с произвольным CSS. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0159 | 312 | NORMATIVE_LINE | Позиция задаётся числом в согласованной системе процентов/углов. Значения должны проверяться на конечность и допустимый диапазон. Равные позиции разрешены, поскольку они могут обозначать жёсткую границу между цветами. Порядок остановок не должен самовольно переставляться нормализатором. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0160 | 318 | LIST_ATOM | - angleDeg; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0161 | 319 | LIST_ATOM | - stops; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0162 | 320 | LIST_ATOM | - repeating; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0163 | 321 | LIST_ATOM | - opacity; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0164 | 322 | LIST_ATOM | - blendMode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0165 | 323 | LIST_ATOM | - backgroundSize или repeatPeriod, если требуется повторение; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0166 | 324 | LIST_ATOM | - fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0167 | 326 | NORMATIVE_LINE | Угол должен нормализоваться к диапазону 0–360. Направление и система отсчёта должны быть одинаково описаны в schema и в renderer. Не допускать, чтобы UI показывал одно направление, а CSS рисовал другое. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0168 | 332 | LIST_ATOM | - shape: circle или ellipse; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0169 | 333 | LIST_ATOM | - extent: closest-side, farthest-side, closest-corner или farthest-corner — только если поддержка проверена; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0170 | 334 | LIST_ATOM | - position: нормализованные координаты X/Y; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0171 | 335 | LIST_ATOM | - размер и радиус; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0172 | 336 | LIST_ATOM | - stops; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0173 | 337 | LIST_ATOM | - repeating; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0174 | 338 | LIST_ATOM | - opacity; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0175 | 339 | LIST_ATOM | - blendMode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0176 | 340 | LIST_ATOM | - fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0177 | 342 | NORMATIVE_LINE | Радиальный примитив должен поддерживать несколько смещённых источников света за счёт нескольких слоёв, а не искусственного ограничения одним центром на весь фон. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0178 | 348 | LIST_ATOM | - fromAngleDeg; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0179 | 349 | LIST_ATOM | - position; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0180 | 350 | LIST_ATOM | - stops; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0181 | 351 | LIST_ATOM | - repeating; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0182 | 352 | LIST_ATOM | - opacity; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0183 | 353 | LIST_ATOM | - blendMode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0184 | 354 | LIST_ATOM | - fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0185 | 356 | NORMATIVE_LINE | Conic должен поддерживать полный круг, цветовые сектора, плавные переходы, равные позиции остановок и смещённый центр. Если среда не поддерживает конкретный вариант, использовать предусмотренный fallback, а не оставлять пустой фон. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0186 | 364 | LIST_ATOM | - HEX RGB; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0187 | 365 | LIST_ATOM | - HEX RGBA; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0188 | 366 | LIST_ATOM | - rgba с проверяемыми числовыми параметрами; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0189 | 367 | LIST_ATOM | - специальное значение transparent, если оно представлено как нормализованный токен, а не произвольный CSS-фрагмент. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0190 | 373 | NORMATIVE_LINE | Ниже приведён стартовый каталог идей. Он нужен для спецификации возможностей, примеров и тестовых fixtures. Он **не закрывает** развитие конструктора и не означает, что пользователь ограничен этими вариантами. Все композиции должны собираться из параметров, слоёв и расширяемых поставщиков. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0191 | 377 | LIST_ATOM | 1. **Horizontal Flow** — горизонтальный плавный переход. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0192 | 378 | LIST_ATOM | 2. **Vertical Flow** — вертикальный переход сверху вниз или снизу вверх. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0193 | 379 | LIST_ATOM | 3. **Diagonal Flow** — основной диагональный поток. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0194 | 380 | LIST_ATOM | 4. **Reverse Diagonal** — диагональный поток в противоположном направлении. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0195 | 381 | LIST_ATOM | 5. **Multi-stop Spectrum** — многоцветный переход с несколькими остановками. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0196 | 382 | LIST_ATOM | 6. **Hard-stop Bands** — отчётливые цветовые зоны с жёсткими границами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0197 | 383 | LIST_ATOM | 7. **Soft Color Fields** — широкие плавные цветовые поля. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0198 | 384 | LIST_ATOM | 8. **Crossed Beams** — пересекающиеся линейные лучи из нескольких слоёв. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0199 | 385 | LIST_ATOM | 9. **Parallel Ribbons** — параллельные широкие цветовые ленты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0200 | 386 | LIST_ATOM | 10. **Transparent Edge Fade** — плавный уход слоя в прозрачность. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0201 | 387 | LIST_ATOM | 11. **Central Light Beam** — световой луч через область холста. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0202 | 388 | LIST_ATOM | 12. **Ribbon Sweep** — широкая лента, проходящая по диагонали. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0203 | 389 | LIST_ATOM | 13. **Neon Edge Lines** — тонкие яркие линейные акценты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0204 | 390 | LIST_ATOM | 14. **Sunset Bands** — несколько атмосферных цветовых полос. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0205 | 391 | LIST_ATOM | 15. **Multi-axis Intersection** — композиция из двух или более линейных направлений. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0206 | 395 | LIST_ATOM | 1. **Center Glow** — центральное свечение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0207 | 396 | LIST_ATOM | 2. **Corner Glow** — свечение из угла. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0208 | 397 | LIST_ATOM | 3. **Opposite Corner Glows** — два контрастных свечения в противоположных углах. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0209 | 398 | LIST_ATOM | 4. **Off-center Cloud** — смещённое мягкое цветовое облако. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0210 | 399 | LIST_ATOM | 5. **Multi-spot Mesh** — несколько радиальных пятен, формирующих mesh-композицию. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0211 | 400 | LIST_ATOM | 6. **Concentric Rings** — концентрические кольца. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0212 | 401 | LIST_ATOM | 7. **Soft Halo** — широкое кольцевое свечение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0213 | 402 | LIST_ATOM | 8. **Vignette** — затемнение или окрашивание краёв. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0214 | 403 | LIST_ATOM | 9. **Double Lens** — перекрывающиеся два радиальных источника. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0215 | 404 | LIST_ATOM | 10. **Overlapping Spheres** — пересекающиеся цветовые сферы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0216 | 405 | LIST_ATOM | 11. **Liquid Fields** — несколько мягких текучих областей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0217 | 406 | LIST_ATOM | 12. **Nebula Clouds** — многослойные облака с цветовой глубиной. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0218 | 407 | LIST_ATOM | 13. **Bokeh Circles** — радиальные точки или круги поверх фоновой композиции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0219 | 408 | LIST_ATOM | 14. **Gradient Bloom** — область интенсивного цветового свечения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0220 | 409 | LIST_ATOM | 15. **Edge Pools** — отдельные радиальные источники вдоль краёв. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0221 | 413 | LIST_ATOM | 1. **Spectrum Wheel** — полный цветовой круг. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0222 | 414 | LIST_ATOM | 2. **Monochrome Wheel** — вращение оттенков одного цветового семейства. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0223 | 415 | LIST_ATOM | 3. **Segmented Color Wheel** — резко разделённые цветовые сектора. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0224 | 416 | LIST_ATOM | 4. **Sunburst** — расходящиеся от центра цветовые лучи. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0225 | 417 | LIST_ATOM | 5. **Pinwheel** — вращающаяся по цвету геометрическая композиция. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0226 | 418 | LIST_ATOM | 6. **Multi-stop Rotation** — плавное многоцветное вращение. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0227 | 419 | LIST_ATOM | 7. **Offset Sweep** — смещённый относительно холста центр. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0228 | 420 | LIST_ATOM | 8. **Dual Vortex** — два несовпадающих conic-слоя. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0229 | 421 | LIST_ATOM | 9. **Prism Arcs** — призматические угловые переходы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0230 | 422 | LIST_ATOM | 10. **Holographic Rotation** — многослойная спектральная композиция. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0231 | 423 | LIST_ATOM | 11. **Halo + Conic** — угловая окраска поверх радиального кольца. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0232 | 424 | LIST_ATOM | 12. **Kaleidoscope Sectors** — повторяющиеся геометрические сектора. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0233 | 425 | LIST_ATOM | 13. **Partial Fan** — веер из ограниченного набора угловых цветов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0234 | 426 | LIST_ATOM | 14. **Circular Ribbon** — кольцевая цветовая лента. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0235 | 427 | LIST_ATOM | 15. **Angular Mosaic** — несколько цветовых областей с разными угловыми интервалами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0236 | 431 | LIST_ATOM | 1. **Diagonal Stripes** — диагональные полосы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0237 | 432 | LIST_ATOM | 2. **Horizontal Stripes** — горизонтальные полосы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0238 | 433 | LIST_ATOM | 3. **Vertical Stripes** — вертикальные полосы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0239 | 434 | LIST_ATOM | 4. **Crosshatch** — перекрёстная штриховка из нескольких слоёв. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0240 | 435 | LIST_ATOM | 5. **Technical Grid** — тонкая техническая сетка. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0241 | 436 | LIST_ATOM | 6. **Wide Bands** — широкие повторяющиеся полосы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0242 | 437 | LIST_ATOM | 7. **Pinstripe** — тонкие частые линии. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0243 | 438 | LIST_ATOM | 8. **Chevron / Zigzag** — шеврон или зигзаг из повторяющихся геометрических полос. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0244 | 439 | LIST_ATOM | 9. **Diagonal Hatch** — диагональная штриховка с прозрачностью. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0245 | 440 | LIST_ATOM | 10. **Color Spectrum Stripes** — повторение цветового спектра. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0246 | 441 | LIST_ATOM | 11. **Hard-stop Tiles** — прямоугольные цветовые участки с чёткими границами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0247 | 442 | LIST_ATOM | 12. **Concentric Ripple** — повторяющиеся радиальные волны. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0248 | 443 | LIST_ATOM | 13. **Target Rings** — концентрические кольца-мишени. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0249 | 444 | LIST_ATOM | 14. **Radial Rays** — повторяющиеся угловые лучи. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0250 | 445 | LIST_ATOM | 15. **Circular Segments** — повторяющиеся conic-сектора. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0251 | 447 | NORMATIVE_LINE | Не все геометрические узоры обязаны быть самостоятельными CSS-функциями. Часть строится наложением повторяющихся градиентов. Это должно быть явно обозначено в документации конструктора. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0252 | 451 | NORMATIVE_LINE | Конструктор должен архитектурно различать эффекты, которые являются композицией стандартных градиентов, и эффекты, требующие отдельного поставщика. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0253 | 457 | LIST_ATOM | - Mesh Gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0254 | 458 | LIST_ATOM | - Aurora; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0255 | 459 | LIST_ATOM | - Nebula; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0256 | 460 | LIST_ATOM | - Prism; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0257 | 461 | LIST_ATOM | - Holographic; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0258 | 462 | LIST_ATOM | - Chromatic; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0259 | 463 | LIST_ATOM | - Neon Glow; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0260 | 464 | LIST_ATOM | - Soft Glow; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0261 | 465 | LIST_ATOM | - Light Leaks; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0262 | 466 | LIST_ATOM | - Liquid Fields; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0263 | 467 | LIST_ATOM | - Multi-spot; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0264 | 468 | LIST_ATOM | - Multi-ribbon; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0265 | 469 | LIST_ATOM | - Layered Halo; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0266 | 470 | LIST_ATOM | - Sunburst; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0267 | 471 | LIST_ATOM | - Abstract Geometry; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0268 | 472 | LIST_ATOM | - Soft Bokeh; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0269 | 473 | LIST_ATOM | - Glass-like Color Fields. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0270 | 475 | NORMATIVE_LINE | Такие названия обозначают композиции/пресеты, а не новые фундаментальные типы CSS. Они должны быть реализуемы как деревья или списки типизированных слоёв с известными параметрами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0271 | 481 | LIST_ATOM | - deterministic grain; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0272 | 482 | LIST_ATOM | - noise; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0273 | 483 | LIST_ATOM | - bokeh texture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0274 | 484 | LIST_ATOM | - star field; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0275 | 485 | LIST_ATOM | - dots; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0276 | 486 | LIST_ATOM | - grid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0277 | 487 | LIST_ATOM | - crosshatch; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0278 | 488 | LIST_ATOM | - paper-like texture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0279 | 489 | LIST_ATOM | - frost-like texture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0280 | 490 | LIST_ATOM | - metallic/holographic texture. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0281 | 514 | LIST_ATOM | - normal; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0282 | 515 | LIST_ATOM | - multiply; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0283 | 516 | LIST_ATOM | - screen; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0284 | 517 | LIST_ATOM | - overlay; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0285 | 518 | LIST_ATOM | - darken; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0286 | 519 | LIST_ATOM | - lighten; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0287 | 520 | LIST_ATOM | - color-dodge; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0288 | 521 | LIST_ATOM | - color-burn; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0289 | 522 | LIST_ATOM | - hard-light; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0290 | 523 | LIST_ATOM | - soft-light; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0291 | 524 | LIST_ATOM | - difference; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0292 | 525 | LIST_ATOM | - exclusion. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0293 | 529 | NORMATIVE_LINE | Режим смешивания должен иметь fallback normal. Недоступный или неподдерживаемый режим не должен скрывать базовый фон. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0294 | 537 | NORMATIVE_LINE | Они не должны быть обязательными для отображения фона. Должен быть вариант композиции без фильтров и масок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0295 | 539 | NORMATIVE_LINE | Не применять дорогой blur к огромной области заметки без измерения. Эффект, который работает на Desktop, но даёт прокрутку с рывками на Android, должен иметь упрощённую версию. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0296 | 547 | NORMATIVE_LINE | Нельзя реализовывать эффекты так, чтобы весь перечень возможных эффектов был навсегда зафиксирован в одном закрытом enum, а добавление нового вида требовало переписывания Palette Schema, Background Schema и всех существующих файлов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0297 | 549 | NORMATIVE_LINE | Базовые встроенные провайдеры должны быть зарегистрированы в ядре. Новые провайдеры должны добавляться через расширяемый контракт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0298 | 557 | LIST_ATOM | - esds.gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0299 | 558 | LIST_ATOM | - esds.pattern; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0300 | 559 | LIST_ATOM | - esds.mesh; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0301 | 560 | LIST_ATOM | - esds.composition; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0302 | 561 | LIST_ATOM | - esds.texture; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0303 | 562 | LIST_ATOM | - vendor.example.custom-effect. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0304 | 568 | LIST_ATOM | - providerId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0305 | 569 | LIST_ATOM | - providerApiVersion; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0306 | 570 | LIST_ATOM | - список поддерживаемых effectId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0307 | 571 | LIST_ATOM | - версию контракта параметров; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0308 | 572 | LIST_ATOM | - валидатор параметров или эквивалентную схему; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0309 | 573 | LIST_ATOM | - необходимые capabilities; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0310 | 574 | LIST_ATOM | - оценку вычислительной стоимости; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0311 | 575 | LIST_ATOM | - fallback или стратегию упрощения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0312 | 576 | LIST_ATOM | - детерминированный render-plan; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0313 | 577 | LIST_ATOM | - статус поддержки и диагностические сообщения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0314 | 604 | NORMATIVE_LINE | Provider не должен возвращать произвольный CSS, произвольные селекторы, script, HTML, URL или произвольные имена CSS-свойств. Он возвращает структурированный RenderPlan/AST из разрешённых узлов: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0315 | 606 | LIST_ATOM | - solid color; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0316 | 607 | LIST_ATOM | - linear gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0317 | 608 | LIST_ATOM | - radial gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0318 | 609 | LIST_ATOM | - conic gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0319 | 610 | LIST_ATOM | - repeating gradient; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0320 | 611 | LIST_ATOM | - typed pattern; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0321 | 612 | LIST_ATOM | - nested composition; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0322 | 613 | LIST_ATOM | - allowed opacity; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0323 | 614 | LIST_ATOM | - allowed blend mode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0324 | 615 | LIST_ATOM | - allowed geometry; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0325 | 616 | LIST_ATOM | - declared fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0326 | 624 | LIST_ATOM | 1. Создать новый provider или расширить существующий provider. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0327 | 625 | LIST_ATOM | 2. Определить уникальный providerId и effectId. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0328 | 626 | LIST_ATOM | 3. Описать типизированную схему параметров. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0329 | 627 | LIST_ATOM | 4. Указать необходимые возможности рендерера. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0330 | 628 | LIST_ATOM | 5. Предусмотреть простой fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0331 | 629 | LIST_ATOM | 6. Определить стоимость и стратегию упрощения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0332 | 630 | LIST_ATOM | 7. Добавить fixtures: корректные, граничные и некорректные данные. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0333 | 631 | LIST_ATOM | 8. Добавить рендер-тесты и тесты совместимости. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0334 | 632 | LIST_ATOM | 9. Зарегистрировать provider в реестре. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0335 | 633 | LIST_ATOM | 10. Проверить, что существующие палитры и фоны продолжают проходить тесты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0336 | 639 | NORMATIVE_LINE | Архитектура должна предусматривать расширение в будущем, но импортированный JSON не должен уметь доставлять и исполнять код. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0337 | 641 | NORMATIVE_LINE | Данные могут ссылаться только на уже зарегистрированный provider. Загрузка исполняемых модулей из сети, выполнение кода из JSON, eval, Function, script URLs и динамический импорт из файла фона запрещены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0338 | 653 | NORMATIVE_LINE | Каждый эффект/узел композиции должен иметь: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0339 | 655 | LIST_ATOM | - id — уникальный в пределах композиции; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0340 | 656 | LIST_ATOM | - provider — namespaced providerId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0341 | 657 | LIST_ATOM | - effect — effectId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0342 | 658 | LIST_ATOM | - providerApiVersion или совместимый диапазон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0343 | 659 | LIST_ATOM | - parameters — структурированный объект provider-specific параметров; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0344 | 660 | LIST_ATOM | - enabled — возможность отключить узел; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0345 | 661 | LIST_ATOM | - priority — значение для сохранения при упрощении; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0346 | 662 | LIST_ATOM | - compositing — opacity и blendMode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0347 | 663 | LIST_ATOM | - fallback — простой безопасный способ отобразить близкий результат; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0348 | 664 | LIST_ATOM | - requiredCapabilities — необязательный список необходимых возможностей. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0349 | 670 | NORMATIVE_LINE | У композиции должен быть один явно документированный порядок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0350 | 674 | NORMATIVE_LINE | Важно: CSS background-image рисует первый элемент списка поверх следующих, а последний — внизу. Поэтому CSS serializer обязан преобразовать внутренний back-to-front порядок в требуемый CSS-порядок. Это должно быть покрыто unit-тестом, иначе слои будут отображаться в обратной последовательности. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0351 | 676 | NORMATIVE_LINE | Нельзя оставлять порядок слоёв на усмотрение реализации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0352 | 777 | LIST_ATOM | - общего числа палитр; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0353 | 778 | LIST_ATOM | - общего числа фонов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0354 | 779 | LIST_ATOM | - числа категорий; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0355 | 780 | LIST_ATOM | - числа пресетов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0356 | 781 | LIST_ATOM | - числа зарегистрированных effect providers; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0357 | 782 | LIST_ATOM | - количества новых effectId; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0358 | 783 | LIST_ATOM | - числа композиций, созданных на основе имеющихся примитивов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0359 | 787 | NORMATIVE_LINE | Хранилище/библиотека и производительность интерфейса будут спроектированы отдельно на последующем этапе. Там нужно использовать ленивую загрузку, пагинацию/виртуализацию по необходимости, индексы и отложенные превью, а не ограничивать количество файлов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0360 | 791 | NORMATIVE_LINE | Прежнее правило «от 1 до 4 фоновых слоёв» не должно оставаться жёстким ограничением схемы. Новый контракт должен допускать расширяемую последовательность узлов композиции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0361 | 793 | NORMATIVE_LINE | При этом нельзя обещать буквально бесконечную вычислительную сложность. Для защиты Android и стабильности Obsidian необходимы измеряемые бюджеты рендеринга: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0362 | 795 | LIST_ATOM | - full — полная композиция, если она укладывается в возможности среды; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0363 | 796 | LIST_ATOM | - balanced — отключение низкоприоритетных дорогих модификаторов и текстур; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0364 | 797 | LIST_ATOM | - minimal — baseColor и наиболее важные простые слои; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0365 | 798 | LIST_ATOM | - fallback — только резервный базовый цвет или другой безопасный минимальный вариант. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0366 | 810 | LIST_ATOM | 1. Сохранить baseColor. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0367 | 811 | LIST_ATOM | 2. Сохранить самые приоритетные и визуально значимые слои. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0368 | 812 | LIST_ATOM | 3. Удалить/упростить сначала дорогие фильтры, маски и текстуры. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0369 | 813 | LIST_ATOM | 4. Уменьшить число сложных сочетаний или заменить композиционный provider его упрощённым RenderPlan. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0370 | 814 | LIST_ATOM | 5. Сохранить общий цветовой характер и достаточную читаемость. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0371 | 815 | LIST_ATOM | 6. Если безопасный рендер невозможен, использовать обязательный fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0372 | 816 | LIST_ATOM | 7. Сообщить о снижении качества через диагностику, не создавать бесконечные циклы повторных попыток. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0373 | 824 | NORMATIVE_LINE | Renderer должен использовать базовый безопасный результат, а дополнительные свойства подключать только при поддержке. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0374 | 828 | NORMATIVE_LINE | Нельзя определять поддержку по названию устройства или одной только версии Android. Проверять нужные свойства отдельно: например, conic-gradient, repeating-conic-gradient, background-blend-mode, filters и masks. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0375 | 834 | LIST_ATOM | 1. полный вариант; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0376 | 835 | LIST_ATOM | 2. упрощённый вариант того же эффекта; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0377 | 836 | LIST_ATOM | 3. композиция из более базовых поддерживаемых примитивов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0378 | 837 | LIST_ATOM | 4. безопасный общий фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0379 | 838 | LIST_ATOM | 5. baseColor. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0380 | 844 | NORMATIVE_LINE | Stage 3 должен описать проверку как минимум для: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0381 | 846 | LIST_ATOM | - Obsidian Desktop — Reading View; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0382 | 847 | LIST_ATOM | - Obsidian Desktop — Live Preview; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0383 | 848 | LIST_ATOM | - Obsidian Android — Reading View; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0384 | 849 | LIST_ATOM | - Obsidian Android — Live Preview. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0385 | 851 | NORMATIVE_LINE | Возможности CSS могут отличаться в реальном WebView/окружении Obsidian. Нельзя подменять реальные результаты общим утверждением о поддержке CSS браузерами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0386 | 857 | NORMATIVE_LINE | Если среда не поддерживает advanced effect, фон не должен пропадать. Старые простые градиенты и baseColor остаются основой. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0387 | 859 | NORMATIVE_LINE | Не использовать обязательный CSS-функционал, пока не проверена поддержка в целевых версиях Obsidian Android. Для optional features требуется безопасный fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0388 | 867 | NORMATIVE_LINE | Не принимать произвольную CSS-функцию как сырую строку из JSON. Если потребуется расширить цветовые пространства CSS Color 4, задавать их структурированно и предусматривать fallback на базовый формат интерполяции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0389 | 873 | NORMATIVE_LINE | Если конкретное пространство не поддерживается в текущей среде, использовать определённый fallback. Нельзя требовать от Android advanced-режим только потому, что он доступен в одном Desktop-браузере. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0390 | 879 | NORMATIVE_LINE | Одна и та же палитра может быть отлично читаема на одном фоне и плохо — на другом. Поэтому Stage 3 должен определить **Palette × Background Compatibility Check** как отдельную чистую функцию/контракт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0391 | 883 | LIST_ATOM | - валидированная палитра; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0392 | 884 | LIST_ATOM | - валидированный фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0393 | 885 | LIST_ATOM | - итоговая композиция с opacity и blend mode; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0394 | 886 | LIST_ATOM | - утверждённые контрастные пары и структурные слоты. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0395 | 890 | LIST_ATOM | - PASS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0396 | 891 | LIST_ATOM | - WARNING; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0397 | 892 | LIST_ATOM | - FAIL; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0398 | 893 | LIST_ATOM | - NOT VERIFIED. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0399 | 897 | NORMATIVE_LINE | Для градиентного фона нельзя брать только один удобный цветовой стоп. В тестах необходимо учитывать крайние и промежуточные участки, прозрачность и результат смешивания слоёв. Для сложных композиций использовать реальные рендер-снимки/пиксельную проверку или доказуемый эквивалентный метод. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0400 | 901 | LIST_ATOM | - не менять автоматически содержимое палитры или фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0401 | 902 | LIST_ATOM | - не переписывать note; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0402 | 903 | LIST_ATOM | - не маскировать проблему условным PASS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0403 | 904 | LIST_ATOM | - сообщать точные роли/участки и результаты проверки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0404 | 905 | LIST_ATOM | - использовать предусмотренный читаемый fallback либо зафиксировать, что сочетание нельзя считать принятым. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0405 | 907 | NORMATIVE_LINE | Если поверх сложного фона требуется отдельная непрозрачная поверхность для контента, она относится к системе палитр/структурных поверхностей, а не к фоновому файлу. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0406 | 913 | LIST_ATOM | - не сканировать всё хранилище при каждом открытии заметки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0407 | 914 | LIST_ATOM | - не создавать отдельный DOM-элемент на каждый градиент, если достаточно одной композиции CSS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0408 | 915 | LIST_ATOM | - не пересоздавать стили без необходимости; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0409 | 916 | LIST_ATOM | - не запускать бесконечные анимации; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0410 | 917 | LIST_ATOM | - не генерировать случайную текстуру заново при каждом перерисовывании; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0411 | 918 | LIST_ATOM | - не применять большое количество дорогостоящих filters/blur к области всего редактора; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0412 | 919 | LIST_ATOM | - не загружать фоновые изображения из сети; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0413 | 920 | LIST_ATOM | - не накапливать старые style elements, listeners, decorations и observers; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0414 | 921 | LIST_ATOM | - использовать кэш RenderPlan, ключом которого являются версия схемы, ID/версия данных, версии providers и профиль возможностей; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0415 | 922 | LIST_ATOM | - корректно инвалидировать кэш при изменении фона, палитры, реестра providers или возможностей среды; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0416 | 923 | LIST_ATOM | - очищать рендер при закрытии заметки, смене состояния и выгрузке плагина. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0417 | 925 | NORMATIVE_LINE | Stage 3 должен описать измеримые метрики для Stage 4: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0418 | 927 | LIST_ATOM | - время применения палитры; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0419 | 928 | LIST_ATOM | - время применения фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0420 | 929 | LIST_ATOM | - время комбинированного применения; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0421 | 930 | LIST_ATOM | - время смены фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0422 | 931 | LIST_ATOM | - отсутствие jank в Live Preview; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0423 | 932 | LIST_ATOM | - память/число активных style elements; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0424 | 933 | LIST_ATOM | - частоту повторных рендеров; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0425 | 934 | LIST_ATOM | - время восстановления после fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0426 | 942 | NORMATIVE_LINE | Запрещено: | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0427 | 944 | LIST_ATOM | - вставлять импортированный raw CSS в документ; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0428 | 945 | LIST_ATOM | - принимать произвольные селекторы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0429 | 946 | LIST_ATOM | - разрешать произвольные CSS-свойства; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0430 | 947 | LIST_ATOM | - принимать url() из пользовательского JSON; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0431 | 948 | LIST_ATOM | - загружать внешние фоновые ресурсы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0432 | 949 | LIST_ATOM | - исполнять HTML/JS; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0433 | 950 | LIST_ATOM | - использовать eval или Function; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0434 | 951 | LIST_ATOM | - загружать provider-код из файла палитры/фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0435 | 952 | LIST_ATOM | - строить небезопасные CSS-строки из непроверенных параметров. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0436 | 956 | LIST_ATOM | - строгая JSON-десериализация; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0437 | 957 | LIST_ATOM | - валидация версии схемы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0438 | 958 | LIST_ATOM | - валидация каждого effect descriptor по зарегистрированному provider; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0439 | 959 | LIST_ATOM | - проверка цветов, чисел, координат, углов, opacity, blend modes и остановок; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0440 | 960 | LIST_ATOM | - запрет NaN, Infinity и неограниченных числовых значений; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0441 | 961 | LIST_ATOM | - проверка уникальности ID узлов в одной композиции; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0442 | 962 | LIST_ATOM | - защита от слишком глубокой вложенности; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0443 | 963 | LIST_ATOM | - защита от огромных массивов и чрезмерного размера файла; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0444 | 964 | LIST_ATOM | - диагностические сообщения без вывода пользовательского содержимого заметок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0445 | 966 | NORMATIVE_LINE | Размерные и вычислительные ограничения, необходимые для защиты, должны быть обоснованы тестами и измерениями. Не выдавать их за ограничение числа поддерживаемых дизайнов или эффектов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0446 | 974 | LIST_ATOM | 1. Прочитать старую палитру v1.0. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0447 | 975 | LIST_ATOM | 2. Проверить её старые palette-поля. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0448 | 976 | LIST_ATOM | 3. Извлечь объект background в отдельный объект типа esds-background. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0449 | 977 | LIST_ATOM | 4. Создать новую палитру без background. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0450 | 978 | LIST_ATOM | 5. Сохранить исходные ID, название, описание, автора, версии и прочие данные там, где они имеют смысл. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0451 | 979 | LIST_ATOM | 6. Сохранить происхождение нового фонового объекта через migration metadata, чтобы можно было понять, из какого старого файла он получен. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0452 | 980 | LIST_ATOM | 7. Не перезаписывать старый файл без явного действия пользователя. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0453 | 981 | LIST_ATOM | 8. Не менять текущую активную палитру или фон автоматически без контракта операции импорта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0454 | 982 | LIST_ATOM | 9. Если извлечённый фон повреждён, не терять корректную часть палитры; выдать отдельную диагностику по фону. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0455 | 983 | LIST_ATOM | 10. Если новая версия импортера встретила неизвестную major-версию старой схемы, остановить миграцию и показать статус, а не гадать. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0456 | 985 | NORMATIVE_LINE | Поскольку библиотека и импорт/экспорт относятся к последующим этапам, Stage 3 должен определить формат и алгоритм миграции, а не реализовывать экран импорта. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0457 | 989 | NORMATIVE_LINE | В Stage 3 требуется зафиксировать следующий целевой контракт. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0458 | 995 | LIST_ATOM | - core/visual-model — общие чистые визуальные типы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0459 | 996 | LIST_ATOM | - core/palette — schema, validation, token resolution; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0460 | 997 | LIST_ATOM | - core/background — schema, validation, composition model; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0461 | 998 | LIST_ATOM | - core/effects — registry, provider contracts, capabilities, render planning; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0462 | 999 | LIST_ATOM | - platform/obsidian — Obsidian adapters; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0463 | 1000 | LIST_ATOM | - features — взаимодействия и пользовательские сценарии только на тех этапах, где они разрешены. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0464 | 1002 | NORMATIVE_LINE | Имена каталогов — предложение. Окончательные пути должны соответствовать реальной структуре репозитория. Не создавать пустые папки и фиктивные модули в Stage 3. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0465 | 1010 | NORMATIVE_LINE | Оба используют Effect Engine, но не должны смешивать свои data models. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0466 | 1018 | LIST_ATOM | - plugin load — подготовить adapters и providers; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0467 | 1019 | LIST_ATOM | - palette activation/change — пересчитать и применить только palette tokens; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0468 | 1020 | LIST_ATOM | - background activation/change — пересчитать и применить только background composition; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0469 | 1021 | LIST_ATOM | - note open/active — применить оба текущих независимых выбора; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0470 | 1022 | LIST_ATOM | - Reading View ↔ Live Preview — применить соответствующие adapters; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0471 | 1023 | LIST_ATOM | - note close — очистить связанные view-specific ресурсы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0472 | 1024 | LIST_ATOM | - plugin unload — полностью очистить оба renderer, effect engine subscriptions, observers и decorations; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0473 | 1025 | LIST_ATOM | - invalid palette — безопасный fallback palette без сброса background; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0474 | 1026 | LIST_ATOM | - invalid background — безопасный fallback background без сброса palette; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0475 | 1027 | LIST_ATOM | - unsupported effect — локальный fallback эффекта, если это разрешено provider contract. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0476 | 1031 | NORMATIVE_LINE | Рендереры должны работать только через DOM/CodeMirror адаптеры и scoped CSS. Не добавлять frontmatter, не менять текст Markdown и не сохранять CSS-классы в заметку автоматически. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0477 | 1035 | NORMATIVE_LINE | Нельзя ограничиться описанием архитектуры. Grok должен подготовить тестовые данные и traceability, достаточные для реализации и проверки Stage 4. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0478 | 1041 | LIST_ATOM | - валидную минимальную палитру нового формата без фона; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0479 | 1042 | LIST_ATOM | - полноценную палитру с 30/30 утверждёнными semantic roles; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0480 | 1043 | LIST_ATOM | - палитру с effects на разрешённых surfaces; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0481 | 1044 | LIST_ATOM | - палитру с неизвестным необязательным полем minor-версии; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0482 | 1045 | LIST_ATOM | - невалидную палитру с запрещённым полем background; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0483 | 1046 | LIST_ATOM | - невалидные цвета; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0484 | 1047 | LIST_ATOM | - неизвестную major-версию. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0485 | 1055 | LIST_ATOM | - solid-only фон; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0486 | 1056 | LIST_ATOM | - linear; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0487 | 1057 | LIST_ATOM | - radial; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0488 | 1058 | LIST_ATOM | - conic; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0489 | 1059 | LIST_ATOM | - repeating-linear; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0490 | 1060 | LIST_ATOM | - repeating-radial; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0491 | 1061 | LIST_ATOM | - repeating-conic; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0492 | 1062 | LIST_ATOM | - прозрачные color stops; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0493 | 1063 | LIST_ATOM | - hard stops с одинаковой позицией; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0494 | 1064 | LIST_ATOM | - несколько независимых радиальных источников; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0495 | 1065 | LIST_ATOM | - multi-layer composition; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0496 | 1066 | LIST_ATOM | - композицию более чем из четырёх узлов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0497 | 1067 | LIST_ATOM | - mesh-подобную композицию; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0498 | 1068 | LIST_ATOM | - aurora-подобную композицию; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0499 | 1069 | LIST_ATOM | - узор/texture provider; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0500 | 1070 | LIST_ATOM | - несколько blend modes; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0501 | 1071 | LIST_ATOM | - fallback при неизвестном optional effect; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0502 | 1072 | LIST_ATOM | - unsupported required effect; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0503 | 1073 | LIST_ATOM | - invalid provider ID; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0504 | 1074 | LIST_ATOM | - invalid numeric values; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0505 | 1075 | LIST_ATOM | - duplicate layer IDs; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0506 | 1076 | LIST_ATOM | - excessive nesting / oversized document. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0507 | 1084 | LIST_ATOM | - заведомо совместимое сочетание; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0508 | 1085 | LIST_ATOM | - сочетание с недостаточным контрастом; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0509 | 1086 | LIST_ATOM | - фон с прозрачными зонами и несколькими цветами; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0510 | 1087 | LIST_ATOM | - сочетание, требующее упрощения на Android; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0511 | 1088 | LIST_ATOM | - фон с неподдерживаемым optional effect; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0512 | 1089 | LIST_ATOM | - palette и background с несовпадающими major versions. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0513 | 1091 | NORMATIVE_LINE | Результат пары должен быть отдельной диагностикой и не менять исходные файлы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0514 | 1097 | LIST_ATOM | - старая v1.0 palette с простым solid-фоном; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0515 | 1098 | LIST_ATOM | - старая v1.0 palette с несколькими градиентами; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0516 | 1099 | LIST_ATOM | - старая v1.0 palette с прозрачностью; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0517 | 1100 | LIST_ATOM | - старая v1.0 palette с некорректным background, но корректными palette fields; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0518 | 1101 | LIST_ATOM | - старая палитра с несовместимой/неизвестной версией; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0519 | 1102 | LIST_ATOM | - ожидаемый результат: новый esds-palette и отдельный esds-background. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0520 | 1108 | LIST_ATOM | - все 30 semantic classes; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0521 | 1109 | LIST_ATOM | - сочетания разрешённых классов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0522 | 1110 | LIST_ATOM | - H1–H6; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0523 | 1111 | LIST_ATOM | - inline code и fenced code; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0524 | 1112 | LIST_ATOM | - обычные абзацы и ссылки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0525 | 1113 | LIST_ATOM | - стандартные Callouts; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0526 | 1114 | LIST_ATOM | - списки и задачи; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0527 | 1115 | LIST_ATOM | - Mermaid; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0528 | 1116 | LIST_ATOM | - таблица без заливок ячеек/строк/столбцов; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0529 | 1117 | LIST_ATOM | - вложенные блоки; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0530 | 1118 | LIST_ATOM | - длинные строки и переносы; | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0531 | 1119 | LIST_ATOM | - большой документ с несколькими композициями. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0532 | 1125 | NORMATIVE_LINE | Grok должен сначала прочитать актуальные файлы целевой ветки и затем внести минимальные, но полные согласованные изменения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0533 | 1129 | LIST_ATOM | 1. docs/phase-3/README.md — добавить новое техническое задание, новые схемы/fixtures и обновить порядок чтения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0534 | 1130 | LIST_ATOM | 2. docs/phase-3/WORKLOG.md — зафиксировать дополнение, исходную ветку/commit, выполненные действия, проверки и открытые вопросы. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0535 | 1131 | LIST_ATOM | 3. docs/phase-3/architecture-visual-system.md — полностью отразить разделение Palette System / Background System / Effect Engine. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0536 | 1132 | LIST_ATOM | 4. docs/phase-3/palette-schema-v1.md — пометить как legacy/superseded и подготовить новую palette schema без background. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0537 | 1133 | LIST_ATOM | 5. Новый документ независимой Background Schema. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0538 | 1134 | LIST_ATOM | 6. Новый документ Effect Registry / Provider Contract. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0539 | 1135 | LIST_ATOM | 7. docs/phase-3/background-and-effects-constraints.md — убрать закрытый перечень из четырёх типов и жёсткий предел 1–4; заменить на композиционную модель, capabilities, бюджеты и fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0540 | 1136 | LIST_ATOM | 8. ADR-004 — не удалять историю, а пометить старое решение 1–4 как superseded; создать новое ADR для расширяемого фона и бюджета. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0541 | 1137 | LIST_ATOM | 9. Создать ADR о независимости палитр и фонов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0542 | 1138 | LIST_ATOM | 10. Создать ADR о расширяемом Effect Registry. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0543 | 1139 | LIST_ATOM | 11. docs/phase-3/stage-4-adapter-contract.md — разделить входы, состояния и процедуры применения двух renderer; определить общий effect engine. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0544 | 1140 | LIST_ATOM | 12. docs/phase-3/stage-4-handoff.md — обновить точку входа Stage 4. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0545 | 1141 | LIST_ATOM | 13. docs/phase-3/acceptance-checklist.md — добавить отдельные критерии нового конструктора, разделения систем, migration, расширяемости и безопасности. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0546 | 1142 | LIST_ATOM | 14. docs/phase-3/traceability-matrix.md и/или final-traceability-matrix.md — каждое требование этого задания должно ссылаться на документ, fixture и проверку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0547 | 1143 | LIST_ATOM | 15. fixtures — разнести fixtures палитр и фонов по независимым каталогам и добавить тесты совместимости/миграции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0548 | 1145 | NORMATIVE_LINE | Если точный путь отличается, найти существующий файл в репозитории. Не создавать дубликат документа под другим именем. Не менять Stage 2 или Stage 1, если это не требуется для корректной ссылки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0549 | 1147 | NORMATIVE_LINE | README, WORKLOG, ADR, schema, fixtures, acceptance checklist и handoff не должны противоречить друг другу. Простого добавления этого файла в Contents недостаточно: нужно привести все связанные документы к одному согласованному контракту. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0550 | 1155 | LIST_ATOM | 1. Открой TZ repository и проверь целевую ветку. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0551 | 1156 | LIST_ATOM | 2. Подтверди актуальный HEAD SHA и базовый commit. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0552 | 1157 | LIST_ATOM | 3. Проверь Git status и изменения, которые не принадлежат этой задаче. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0553 | 1158 | LIST_ATOM | 4. Прочитай только связанные документы Stage 3, Stage 2 source of truth и архитектурные инструкции. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0554 | 1159 | LIST_ATOM | 5. Зафиксируй фактические пути файлов — не полагайся только на названия из этого ТЗ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0555 | 1160 | LIST_ATOM | 6. Не перечитывай полностью весь репозиторий, если достаточно целевых файлов и ссылок. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0556 | 1161 | LIST_ATOM | 7. Не изменяй plugin repository MyFajr/2esds. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0557 | 1187 | LIST_ATOM | - Сначала изучай текущие документы и только потом редактируй. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0558 | 1188 | LIST_ATOM | - Не генерируй повторно целые документы, если можно сделать точечные согласованные изменения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0559 | 1189 | LIST_ATOM | - Не копируй один и тот же длинный контекст в каждый рабочий шаг. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0560 | 1190 | LIST_ATOM | - Не пересказывай пользователю каждый вызов инструмента. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0561 | 1191 | LIST_ATOM | - Не создавай дублирующие схемы, реестры и каталоги требований. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0562 | 1192 | LIST_ATOM | - Не проводи повторный аудит Stage 2, если не выявлено конкретное противоречие. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0563 | 1193 | LIST_ATOM | - Не запускай одни и те же тяжёлые проверки после каждого текстового изменения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0564 | 1194 | LIST_ATOM | - Проверяй изменённые документы и fixtures целевыми средствами, затем проведи одну итоговую полную проверку согласованности. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0565 | 1195 | LIST_ATOM | - Не трать время на production-код, интерфейс, библиотеку или визуальную реализацию — они не входят в это задание. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0566 | 1197 | NORMATIVE_LINE | Не следует имитировать бесконечное выполнение. Никакой промт не может отменить лимиты платформы, недоступность GitHub или ограничения контекста. Если выполнение прерывается по внешней причине, сохрани точный checkpoint в WORKLOG: готовые пункты, изменённые файлы, проверки и следующий конкретный шаг. После возобновления продолжай от checkpoint, а не повторяй выполненную работу. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0567 | 1201 | LIST_ATOM | - Работай только в TZ repository. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0568 | 1202 | LIST_ATOM | - Используй целевую ветку этого задания или её безопасный successor branch. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0569 | 1203 | LIST_ATOM | - Не делай force push. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0570 | 1204 | LIST_ATOM | - Не удаляй старые ADR и документы; помечай устаревшие решения как superseded. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0571 | 1205 | LIST_ATOM | - Не изменяй чужие незавершённые правки. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0572 | 1206 | LIST_ATOM | - Делай понятные, небольшие commits с предметными сообщениями. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0573 | 1207 | LIST_ATOM | - Не утверждай, что push/commit прошёл, пока не получен результат GitHub и не проверен файл по URL. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0574 | 1208 | LIST_ATOM | - Не вноси production-изменения в 2ESDS. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0575 | 1209 | LIST_ATOM | - В конце предоставь ссылки на branch, commit и главный документ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0576 | 1215 | TABLE_ROW | \\| ID \\| Критерий \\| Обязательное доказательство \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0577 | 1217 | TABLE_ROW | \\| PBE-01 \\| Палитра и фон описаны как отдельные системы \\| Architecture + ADR \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0578 | 1218 | TABLE_ROW | \\| PBE-02 \\| Палитра не содержит background и backgroundId \\| Новая palette schema + negative fixture \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0579 | 1219 | TABLE_ROW | \\| PBE-03 \\| Фон имеет отдельный type/schema/id/version \\| Background schema + valid fixture \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0580 | 1220 | TABLE_ROW | \\| PBE-04 \\| Выбор палитры и фона независим \\| State/lifecycle contract + tests/fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0581 | 1221 | TABLE_ROW | \\| PBE-05 \\| Нет зависимости от темы Obsidian/OS \\| ADR + запрет theme selectors + invariance tests \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0582 | 1222 | TABLE_ROW | \\| PBE-06 \\| Linear/Radial/Conic поддерживаются \\| Schema + fixtures каждого типа \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0583 | 1223 | TABLE_ROW | \\| PBE-07 \\| Все три repeating-варианта предусмотрены \\| Schema + fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0584 | 1224 | TABLE_ROW | \\| PBE-08 \\| Описаны 15 стартовых композиций каждого семейства \\| Каталог в документации \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0585 | 1225 | TABLE_ROW | \\| PBE-09 \\| Композиции Mesh/Aurora/Nebula и подобные не выданы за новые CSS-примитивы \\| Модель composition/preset \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0586 | 1226 | TABLE_ROW | \\| PBE-10 \\| Эффекты добавляются через расширяемый Effect Registry \\| Provider contract + пример нового provider \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0587 | 1227 | TABLE_ROW | \\| PBE-11 \\| Нет требования менять core palette/background schema при каждом новом preset \\| ADR + compatibility contract \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0588 | 1228 | TABLE_ROW | \\| PBE-12 \\| Нет raw CSS и исполнения кода из импортируемых файлов \\| Security contract + negative fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0589 | 1229 | TABLE_ROW | \\| PBE-13 \\| Старое ограничение 1–4 слоя устранено из действующей схемы \\| Superseded ADR-004 + multi-layer fixture \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0590 | 1230 | TABLE_ROW | \\| PBE-14 \\| Каталоги палитр/фонов/категорий не ограничены продуктовым фиксированным числом \\| Requirements + architecture \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0591 | 1231 | TABLE_ROW | \\| PBE-15 \\| Производительность регулируется runtime budget и fallback \\| Budget contract + profile fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0592 | 1232 | TABLE_ROW | \\| PBE-16 \\| Порядок слоёв формально задан и покрыт тестом \\| Schema + render-order fixture \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0593 | 1233 | TABLE_ROW | \\| PBE-17 \\| Контраст проверяется для итоговой пары Palette × Background \\| Compatibility contract + pass/fail fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0594 | 1234 | TABLE_ROW | \\| PBE-18 \\| Есть migration path со старой Palette Schema v1.0 \\| Migration spec + fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0595 | 1235 | TABLE_ROW | \\| PBE-19 \\| Desktop/Android и оба режима Obsidian учтены \\| Compatibility matrix; непроверенное помечено NOT VERIFIED \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0596 | 1236 | TABLE_ROW | \\| PBE-20 \\| Все существующие 30 semantic IDs сохранены \\| Traceability, без изменений Stage 2 \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0597 | 1237 | TABLE_ROW | \\| PBE-21 \\| Нет новых semantic IDs и 32 декоративных Callout \\| Поиск по документам/fixtures \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0598 | 1238 | TABLE_ROW | \\| PBE-22 \\| Таблицы по-прежнему без фона отдельных ячеек/строк/столбцов \\| Structural contract \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0599 | 1239 | TABLE_ROW | \\| PBE-23 \\| README, WORKLOG, ADR, schema, fixtures и handoff согласованы \\| Cross-document review \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0600 | 1240 | TABLE_ROW | \\| PBE-24 \\| Stage 4 handoff использует две независимые системы и общий Effect Engine \\| Updated handoff \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0601 | 1241 | TABLE_ROW | \\| PBE-25 \\| Никакие production-файлы 2ESDS не менялись \\| Git diff / commit scope \\| | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0602 | 1243 | NORMATIVE_LINE | Каждый пункт получает один из статусов PASS, FAIL, PARTIAL, BLOCKED или NOT VERIFIED. PASS без ссылки на конкретное доказательство запрещён. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0603 | 1245 | NORMATIVE_LINE | **Stage 3 не получает финальный статус COMPLETE, пока владелец не рассмотрел и не принял новые архитектурные решения.** Реальные проверки Obsidian Desktop/Android, если среда исполнения Grok их не предоставляет, должны остаться NOT VERIFIED. Не подменять их чтением документации или успешной проверкой JSON. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0604 | 1251 | LIST_ATOM | 1. Итоговый статус Stage 3 Extension. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0605 | 1252 | LIST_ATOM | 2. Точный branch и HEAD SHA. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0606 | 1253 | LIST_ATOM | 3. Ссылку на главный документ этого ТЗ. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0607 | 1254 | LIST_ATOM | 4. Ссылки на новые/обновлённые схемы и ADR. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0608 | 1255 | LIST_ATOM | 5. Количество добавленных и обновлённых fixtures. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0609 | 1256 | LIST_ATOM | 6. Список выполненных проверок с командами и кодами завершения. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0610 | 1257 | LIST_ATOM | 7. Таблицу PBE-01…PBE-25 со статусами и ссылками на доказательства. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0611 | 1258 | LIST_ATOM | 8. Отдельный список PARTIAL / BLOCKED / NOT VERIFIED с причинами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0612 | 1259 | LIST_ATOM | 9. Подтверждение, что код MyFajr/2esds не менялся. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0613 | 1260 | LIST_ATOM | 10. Следующий разрешённый шаг: только owner review и принятие Stage 3 Extension. Не начинать Stage 4 без отдельного подтверждения владельца. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0614 | 1268 | LIST_ATOM | 1. **MDN — Using CSS gradients.** Описывает linear, radial, conic и их repeating-варианты, цветовые остановки и сочетание нескольких градиентов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0615 | 1271 | LIST_ATOM | 2. **MDN — Using multiple backgrounds.** Подтверждает возможность сочетать несколько фоновых изображений/градиентов и объясняет порядок отрисовки: первый фон ближе к пользователю, последующие ниже. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0616 | 1274 | LIST_ATOM | 3. **MDN — background-blend-mode.** Описывает смешивание фоновых слоёв и порядок значений в соответствии с background-image. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0617 | 1277 | LIST_ATOM | 4. **MDN — CSS feature queries (@supports).** Объясняет progressive enhancement и ограничения feature queries: проверка парсинга не гарантирует отсутствия багов реализации. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0618 | 1280 | LIST_ATOM | 5. **MDN — CSS.supports().** Описывает проверку фактической поддержки конкретного CSS property/value. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0619 | 1283 | LIST_ATOM | 6. **W3C — CSS Color Module Level 4.** Описывает цветовую интерполяцию градиентов и пространства интерполяции; advanced-пространства следует использовать с progressive enhancement и fallback. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0620 | 1286 | LIST_ATOM | 7. **Obsidian — CSS snippets.** Официальная документация по CSS, CSS-классам, настройке и поддержке snippets на мобильных устройствах. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0621 | 1289 | LIST_ATOM | 8. **Obsidian Developer Documentation — About styling.** Описывает работу CSS в Obsidian и использование CSS-переменных; для 2ESDS общие переменные тем не должны становиться источником значений палитры/фона. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0622 | 1292 | LIST_ATOM | 9. **OpenAI — Prompt engineering.** Рекомендации по структуре инструкций, стабильному повторно используемому контексту, разделителям, фикстурам и проверкам промтов. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0623 | 1295 | LIST_ATOM | 10. **OpenAI — A practical guide to building AI agents.** Рекомендации использовать существующие документы, разбивать сложные задачи на конкретные действия и явно фиксировать edge cases. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |
| S3-EXT-0624 | 1298 | NORMATIVE_LINE | **Дата проверки веб-источников:** 2026-12-02. Перед реализацией Stage 4 разработчик должен повторно проверить compatibility data и реальные версии WebView/Obsidian, используемые целевыми средами. | PENDING W1-B code trace | PENDING exact-SHA evidence | NOT VERIFIED |

## Shard accounting

- Extracted atoms: **624**.
- No product code was changed by this atomization.
- No implementation tests were run by this atomization.
- Do not treat source presence or source acceptance as implementation verification.