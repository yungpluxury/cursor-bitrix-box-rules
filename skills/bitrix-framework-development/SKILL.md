---
name: bitrix-framework-development
description: Develops modules, controllers, and routing for Bitrix Framework and Bitrix24. Use when creating or modifying Bitrix modules, controllers, routes, autoloading, or directory structure in /local/modules/ or /local/routes/.
---

# Bitrix Framework: модули, контроллеры, роутинг

Опирайся на документацию: https://docs.1c-bitrix.ru/ (разделы «Основы фреймворка», «С чего начать»). Локально: `.cursor/pages/` или `pages/` в корне — используй для деталей.

## Быстрые ориентиры

**Модули:** `/local/modules/<module.id>/`, идентификатор — lowercase, без `_`. Партнёрский: `partner.module`, namespace `Partner\Module`. Автозагрузка в `include.php`: `Loader::registerAutoLoadClasses()` или `Loader::registerNamespace()` (PSR-4). Подключение: `Loader::includeModule('module.id')`.

**Контроллеры:** действия — методы с суффиксом `Action`. Генерация: `php bitrix.php make:controller name -m module.id --actions=index,view` или `--actions=crud`. Наследование от `Bitrix\Main\Engine\Controller`.

**Роутинг:** маршруты только в `/local/routes/`, конфиг в `.settings.php` — `routing.config` = `['web.php']`. Входная точка — `routing_index.php`.

**Структура:** ядро — `/bitrix/`, каст — `/local/`. Не править файлы в `/bitrix/` при доработках.

## Когда нужны детали

Роутинг, контроллеры, модули, автозагрузка — docs.1c-bitrix.ru. Локально: `.cursor/pages/framework/`, `.cursor/pages/get-started/` или `pages/...` в корне.
