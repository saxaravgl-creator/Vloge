# Запрос владельцу: RW-06 (разрешения) и RW-07 (включение Actions) — 2026-12-10, цикл 6

Оба пункта не могут быть выполнены агентом — требуются действия владельца. Обход ограничений доступа не выполнялся и не выполняется.

## RW-06 — правка описания PR [MyFajr/2esds#28](https://github.com/MyFajr/2esds/pull/28)

**Окончательный запрос.** Прошу выполнить одно из:

1. **Предпочтительно**: владелец `MyFajr` добавляет в конец описания PR #28 блок
   «Stage 1–7 continuation» из
   [RW06_PROPOSED_PR28_DESCRIPTION_2026-12-10.md](RW06_PROPOSED_PR28_DESCRIPTION_2026-12-10.md) (§3).
2. Либо выдать токену `saxaravgl-creator` роль **`triage`** или выше в репозитории
   `MyFajr/2esds` (Settings → Collaborators and teams → добавить с ролью Triage) —
   тогда агент внесёт изменение сам.

**Каких именно разрешений не хватает** (live-проверка циклов 4–6):
`GET /repos/MyFajr/2esds → permissions` для токена `saxaravgl-creator` =
`{pull: true, push: false, triage: false, maintain: false, admin: false}`.
Редактирование описания чужого PR требует минимум `triage`. У токена только `pull`.
PR #28 создан автором `MyFajr`, поэтому право автора также недоступно.

## RW-07 — включение GitHub Actions на форке [saxaravgl-creator/2esds](https://github.com/saxaravgl-creator/2esds)

**Короткая инструкция владельцу:**

1. Открыть https://github.com/saxaravgl-creator/2esds/settings/actions
2. В разделе «Actions permissions» выбрать **«Allow all actions and reusable workflows»** → Save.
   (Причина: у форков Actions отключены по умолчанию; поэтому `actions/workflows` = 0 и
   `actions/runs` = 0, хотя файлы `ci.yml` / `package.yml` / `release.yml` лежат даже на
   дефолтной ветке `foundation/phase-1-project-foundation`.)
3. Первый запуск — любой из вариантов:
   - вкладка **Actions** → слева выбрать **CI** → включить («I understand my workflows, go ahead and enable them») → выбрать `ci.yml` → **Run workflow** → ветка `mistral/stage-1-7-completion`;
   - или просто сделать любой push в любую ветку с workflow-файлами.
4. Проверка: на вкладке Actions появится первый workflow-run (сейчас их 0 — CI не объявляется работающим до реального запуска).

После первого зелёного запуска `ci.yml` на SHA `1a95048…` появится Actions-доказательство,
эквивалентное локальному гейту `check:full` EXIT=0 (98 файлов / 1093 теста).

**Напоминание про безопасность**: оба утёкших в чат токена (`ghp_0j7n…`, `ghp_47UG…`) необходимо
отозвать (GitHub → Settings → Developer settings → Personal access tokens).
