# Стартовая инструкция для нового чата 2ESDS

Я передаю тебе проект Obsidian-плагина 2ESDS. Прочитай этот handoff-пакет, затем открой актуальный MASTER HANDOFF и активное master task на GitHub. Не начинай с нуля и не теряй предыдущую работу.

**Первые обязательные действия**
1. Выполни W0 live re-fetch: проверь текущие HEAD канонической ветки продукта и ветки Vloge, все открытые/слитые PR, ancestry/dependencies, reviews, CI/Package runs и логи. Не копируй SHA или PASS из архивов как текущие факты.
2. Рабочая продуктовая база на последнем snapshot: `MyFajr/2esds:delivery/android-installable@293ced4f1cf1ab6b0ee4b30b332e98ddd5d39c0a`.
3. Главная текущая ветка работы — PR #51, head `b524df0168e8add13b4e1e2ef6f54f8b44da81a5`. Последние CI и Package упали на Prettier в `src/features/navigation/register-actions.ts`; typecheck и lint прошли, а tests/build/package integrity checks пропущены. Сначала исправь formatting, просмотри diff, затем прогони все проверки. CI + Package должны пройти на одном exact SHA.
4. Не принимай artifact #16820007215 за готовый installer: он создан при failed Package job и не прошёл integrity gates.
5. Сверь #39 и #43 по commit/file-level с уже слитыми #46/#47/#48/#49/#50/#41/#44. #39 сейчас open и mergeable=false; #43 open и mergeable=true. Не сливай старые ветки целиком; выделяй только уникальную работу. Не повторяй уже слитые PR.
6. Продолжай полное owner-authorized master task 12/12 W0–W10. Stage 1–7 не сертифицированы. Проверь каждую видимую кнопку, 121 Action IDs, 13 feedback profiles, durable read-back, Gallery/Preview, import/export/backup/restore, accessibility, localization и реальные UI сценарии.
7. Выполняй Obsidian Desktop E2E только в disposable profile/vault; не трогай личный профиль, заметки, настройки, телефон или реальные данные владельца.
8. После каждого блока обновляй GitHub MASTER HANDOFF append-only, добавляй execution report с точными SHA, командами, результатами и доказательствами. Не заявляй PASS без evidence.
9. Работай автономно по независимым READY-задачам, не ожидай подтверждения между этапами. В чате — короткие статусы и существенные результаты без длинных логов.

Stage 8, release, tags и Community Plugins publication строго вне scope. Главная цель — проверенные изменения на GitHub, CI + Package и валидированный Android install ZIP, а не очередной план.
