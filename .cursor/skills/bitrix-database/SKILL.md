---
name: bitrix-database
description: Executes raw SQL, transactions, and query building with SqlHelper/SqlExpression in Bitrix. Use when writing direct database queries, transaction blocks, escaping values, or debugging SQL (sql-tracker). Prefer ORM when possible.
---

# База данных Bitrix: прямые запросы и транзакции

Опирайся на документацию: docs.1c-bitrix.ru, раздел «База данных». Локально: `.cursor/pages/database/` или `pages/database/`.

## Когда что использовать

- **ORM** (DataManager, getList, Entity\Query) — основной способ работы с таблицами. Прямые запросы — при необходимости сырого SQL, массовых вставок, отладки.
- **Connection**: `Application::getConnection()`; методы `query()`, `queryScalar()`, `queryExecute()`, `add()`, `addMulti()`. Параметр `binds` в query не защищает от инъекций — использовать SqlHelper или SqlExpression.
- **SqlHelper**: `getSqlHelper()` → `quote()`, `forSql()`, `convertToDb()`. Для сложных выражений — SqlExpression (плейсхолдеры).
- **Транзакции**: `startTransaction()`, `commitTransaction()`, `rollbackTransaction()` в try/catch. Короткие транзакции.
- **Отладка**: SQL Tracker — включение и просмотр запросов. Конфигурация БД, NoSQL, HandlerSocket — в разделе «База данных».

При неоднозначности — docs или `.cursor/pages/database/`, `pages/database/`.
