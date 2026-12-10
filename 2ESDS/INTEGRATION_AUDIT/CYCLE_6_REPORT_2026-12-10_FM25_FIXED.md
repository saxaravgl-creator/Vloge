# CYCLE 6 REPORT — F-M25 исправлен, пакет пересобран и окончательно проверен (2026-12-10)

**Stage 1–7 НЕ объявлены завершёнными.** Физический Android/Desktop QA — DEFERRED_BY_OWNER.

## 1. Исправление F-M25

Вложенный в установочный ZIP `SHA256SUMS.txt` теперь генерируется из файлов **актуальной сборки**
(вместо унаследованного от устаревшего `dist/`). Внутренняя проверка работает:
из `2ESDS-Android-install/2esds/` → `sha256sum -c ../SHA256SUMS.txt` → `main.js: OK`,
`manifest.json: OK`, `styles.css: OK`, `versions.json: OK`.

Попутно устранено связанное расхождение: раскладка архива приведена к **канонической** по
`package.yml` и вложенному `INSTALL-ANDROID.txt` — `2ESDS-Android-install/2esds/{4 файла}` +
`SHA256SUMS.txt` + `INSTALL-ANDROID.txt` (в цикле 5 четыре файла лежали в корне
`2ESDS-Android-install/`, что расходилось с вложенной инструкцией).

## 2. Пересборка пакета строго из HEAD `1a9504880944d7718c9dac8a5f2ab587855c758d`

- HEAD не изменился (`1a95048`), рабочее дерево чистое (0 незакоммиченных изменений)
- `node esbuild.config.mjs production` → свежий `main.js` `25aae629…c615b` == закоммиченному
- Упаковка: фиксированные метки 1980-01-01 00:00, отсортированный список, `zip -X -@`

## 3. Содержимое ZIP

```
2ESDS-Android-install/2esds/main.js               (551788 B)
2ESDS-Android-install/2esds/manifest.json         (377 B)
2ESDS-Android-install/2esds/styles.css            (16518 B)
2ESDS-Android-install/2esds/versions.json         (79 B)
2ESDS-Android-install/SHA256SUMS.txt              (311 B — свежий, F-M25 FIXED)
2ESDS-Android-install/INSTALL-ANDROID.txt         (1846 B)
```

- Ровно 6 записей, **мусорных записей нет** (все entry соответствуют ожидаемой раскладке)
- Все метки времени 1980-01-01 00:00 (воспроизводимость)
- Манифест: `id "2esds"`, `version "0.1.3"`, `minAppVersion "1.5.0"`, `isDesktopOnly false`, author `MyFajr`
- `unzip -t`: No errors detected

## 4. SHA-256 всех файлов пакета — 3 независимых метода (sha256sum / openssl / python hashlib), согласованы

| Файл | SHA-256 |
|---|---|
| **ZIP** | `322688ea32d6d1c06947f3e0a66a40379576e541769a2a4535179570b8c0423b` |
| `2esds/main.js` | `25aae6293782926e85087ce0154322b919d29c83ffa6667084693c5a399c615b` |
| `2esds/manifest.json` | `a2f404f662d61f802bc394ffda1e183f0d32a45562e84a6c38e0feb4d1a4c189` |
| `2esds/styles.css` | `524d99f2eb41ef6a728b833fae5f3dbc5e7b15059987779dc9b15f811761501a` |
| `2esds/versions.json` | `6574632dbe3c70dcd2a43d28ff0ecfde731806f931e5acf5882029481aad4108` |

## 5. Распаковка и сравнение с исходной сборкой

- `unzip` → `diff -r` против сборочного каталога: **идентично**
- `sha256sum -c ../SHA256SUMS.txt` из `2esds/`: **4× OK** (F-M25 закрыт)
- `main.js` пакета == корневому `main.js` HEAD `1a95048`

## 6. Публикация и совпадение с GitHub

- Опубликовано: [PACKAGE/2ESDS-Android-install-0.1.3.zip](../PACKAGE/2ESDS-Android-install-0.1.3.zip) (заменил архив цикла 5),
  [SHA256SUMS-CYCLE6.txt](../PACKAGE/SHA256SUMS-CYCLE6.txt) (SHA256SUMS-CYCLE5.txt помечен устаревшим),
  обновлённая [INSTALL-OWNER-2026-12-10.md](../PACKAGE/INSTALL-OWNER-2026-12-10.md)
- Обратное чтение: blob SHA всех опубликованных файлов совпал с локальными; **ZIP скачан обратно
  с GitHub** — его SHA-256 `322688ea…0423b` совпал с локальным

## 7. Повторная проверка инструкции установки

- [INSTALL-OWNER-2026-12-10.md](../PACKAGE/INSTALL-OWNER-2026-12-10.md) обновлён: новая сумма
  архива, ссылка на SHA256SUMS-CYCLE6, раскладка `2esds/`, встроенная проверка
  `sha256sum -c ../SHA256SUMS.txt`
- Предусловия (Obsidian ≥ 1.5.0), шаги установки, проверка работоспособности, порядок отката,
  явный дисклеймер «физическое тестирование НЕ выполнялось» — сохранены и согласованы с новой раскладкой
- Вложенный `INSTALL-ANDROID.txt` теперь согласован с фактической структурой архива

## 8. Регрессионный прогон и актуальность PR

- `npm run check:full` на HEAD `1a95048`: **EXIT=0, 98 файлов / 1093 теста**; рабочее дерево чистое
- [PR #2](https://github.com/saxaravgl-creator/2esds/pull/2): OPEN, head `1a95048` == HEAD ветки (синхронизирован)
- [PR #28](https://github.com/MyFajr/2esds/pull/28): OPEN, head `179475398da4…` (без изменений)

## 9. RW-06 / RW-07 — окончательные материалы для владельца

- [OWNER_ACTIONS_RW06_RW07_2026-12-10.md](OWNER_ACTIONS_RW06_RW07_2026-12-10.md):
  окончательный запрос по RW-06 (вставить блок в PR #28 или выдать роль `triage`; каких прав не
  хватает — указано точно) и короткая инструкция RW-07 (включить Actions на форке + первый запуск;
  CI не объявляется работающим до реального запуска). Обход ограничений не выполнялся.

## 10. Обновления реестров

- Findings Register — Amendment 7: **F-M25 → CLOSED (FIXED)** (детали §1–2)
- RESIDUAL_WORK_REGISTER — Amendment 5: RW-05 (пакет актуализирован), RW-06/RW-07 (материалы готовы)
- CURRENT_CONTEXT — секция 6; CONTEXT_CHANGELOG — запись цикла 6
- Статус Stage 1–7: **НЕ завершены** (RW-05/06/07 — действия владельца)
