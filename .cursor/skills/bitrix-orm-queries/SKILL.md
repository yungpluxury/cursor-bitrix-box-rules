---
name: bitrix-orm-queries
description: Writes and optimizes ORM queries for Bitrix Framework (DataManager, Entity\Query, getList). Use when selecting, filtering, or modifying data via Bitrix ORM, when writing *Table classes, or when debugging ORM queries.
---

# Bitrix ORM: выборка и запросы

Опирайся на документацию: https://docs.1c-bitrix.ru/pages/orm/query-builder.html и раздел ORM на docs.1c-bitrix.ru. Локально: `.cursor/pages/orm/` или `pages/orm/` в корне.

## Когда что использовать

- **getList** — когда параметры известны: `select`, `filter`, `order`, `limit`, `offset`, `runtime`. Результат: `fetch()` / `fetchAll()`.
- **Entity\Query** — когда параметры собираются динамически или нужен подзапрос / только текст запроса: `setSelect`/`addSelect`, `setFilter`/`addFilter`, `setOrder`/`addOrder`, `setLimit`/`setOffset`, `exec()` или `getQuery()`.

## Сущности

- Класс — наследник `\Bitrix\Main\Entity\DataManager`, имя оканчивается на `Table`. `getTableName()`, `getMap()` — поля типа `IntegerField`, `StringField`, `DateField`, `DateTimeField` и т.д. Для дат — `Type\Date`, `Type\DateTime`.

## Операторы фильтра (getList / Query)

`=`, `!=`, `>`, `<`, `>=`, `<=`; `%` (подстрока); `%=`, `=%` (LIKE); `@` (IN), `!@` (NOT IN); `><` (between), `!><`; `'==FIELD' => null` (IS NULL), `'!==FIELD' => null` (IS NOT NULL). Логика: `'LOGIC' => 'OR'` с вложенными массивами.

## CRUD

- `add([])` → проверять `isSuccess()`, `getId()`.
- `update($id, [])` → `isSuccess()`, `getAffectedRowsCount()`, `getErrorMessages()`.
- `delete($id)` или массив для составного ключа.

## Детали и граничные случаи

Детали: filter, runtime, связи, события, аннотации — docs.1c-bitrix.ru или локально `.cursor/pages/orm/`, `pages/orm/`.
