---
name: bitrix-security
description: Applies Bitrix security practices for SQL injection, XSS, CSRF. Use when handling user input, building SQL, outputting to HTML/JS, or reviewing security in Bitrix/Bitrix24 code.
---

# Безопасность в Bitrix

Опирайся на документацию: docs.1c-bitrix.ru, раздел «Безопасность». Локально: `.cursor/pages/security/` или `pages/security/`.

## SQL

- Предпочитать ORM (getList, Entity\Query, add/update/delete) — данные обрабатываются фреймворком.
- Прямые запросы: числа — приведение типа (например `intval`); строки — `$DB->ForSql()` или `$connection->getSqlHelper()->forSql()`, значение в кавычках. Вставка/обновление — `PrepareInsert` / `PrepareUpdate`. Не подставлять пользовательский ввод в ключи с префиксом `~`.

## XSS

- Перед выводом в HTML: `\Bitrix\Main\Text\HtmlFilter::encode($str)` или `htmlspecialcharsbx($str)`. Не использовать `htmlspecialcharsEx`. В JS (main.core): `BX.Text.encode()` / `Text.encode`. Атрибуты — в двойных кавычках.

## Дополнительно

CSRF, JWT, санитайзер, права — docs.1c-bitrix.ru или `.cursor/pages/security/`, `pages/security/`.
