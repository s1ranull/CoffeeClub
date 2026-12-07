# Размещение API в Azure

API: https://coffee-club-ilya-1207-etfub3btf2bydqaf.westus3-01.azurewebsites.net

## Настройки

| Параметр | Значение |
| --- | --- |
| Приложение | coffee-club-ilya-1207 |
| Группа ресурсов | coffee-club-demo |
| План | ASP-coffeeclubdemo-b3eb, Free F1 |
| Регион | West US 3 |
| Среда | Linux, Python 3.12 |
| Способ публикации | ZIP deployment |
| Команда запуска | `python /home/site/wwwroot/app.py` |
| PORT | `8000` |
| DB_PATH | `/home/coffee/app.db` |

`JWT_SECRET` хранится в переменных окружения App Service.
База находится в `/home`, чтобы данные сохранялись при перезапуске приложения.
Оставлен один экземпляр сервера. SQLite на сетевом хранилище имеет ограничения,
поэтому для масштабирования нужна клиент-серверная СУБД.

При создании Azure показывал для F1 цену 0 USD в месяц. У тарифа есть квоты,
первый запрос после простоя может выполняться долго. Container Registry и
Application Insights для этого приложения не создавались.

## Обновление сервера

В PowerShell из корня проекта собрать архив:

```powershell
Compress-Archive -Path server/app.py,server/auth.py,server/coffee.py,server/schema.sql -DestinationPath coffee-api.zip -Force
```

Загрузить архив в Azure Cloud Shell через «Управление файлами → Отправить».
В Bash выполнить:

```bash
az webapp deploy --resource-group coffee-club-demo --name coffee-club-ilya-1207 --src-path coffee-api.zip --type zip
```

Архив содержит только код и схему. Локальная база и секреты в него не входят.
`CREATE TABLE IF NOT EXISTS` создаёт отсутствующие таблицы, но не обновляет
структуру существующих: для изменения схемы потребуется миграция.

После публикации открыть `/health`, затем проверить вход и историю заказов.
Перезапуск доступен в обзоре приложения Azure через меню «Перезапуск».

## После сдачи

Если сервер больше не нужен, сохранить нужные данные и удалить группу ресурсов
`coffee-club-demo`. Удаление группы удалит приложение, план и его данные.

Документация: [App Service для Python](https://learn.microsoft.com/en-us/azure/app-service/configure-language-python),
[ограничения SQLite на сетевом хранилище](https://sqlite.org/useovernet.html).
