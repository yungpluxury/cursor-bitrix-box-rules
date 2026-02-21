# Cursor: правила и скиллы по Bitrix Framework

Сформированы по документации Bitrix Framework / Bitrix24. Можно переносить папку `.cursor` в любой проект — правила и скиллы будут работать там без доработок.

## Перенос в другой проект

Скопируй или перемести папку **`.cursor`** в корень своего проекта (сайт на Bitrix, приложение и т.п.). Все правила включены с `alwaysApply: true` — они действуют в каждом чате в этом проекте, без привязки к открытым файлам. Скиллы подхватываются Cursor по описанию. Ссылки ведут на docs.1c-bitrix.ru; при наличии локальной документации используется она (см. ниже).

**Документация внутри .cursor:** можно положить папку **`pages`** в `.cursor` — получится `.cursor/pages/` (get-started, framework, orm, database и т.д.). Тогда при переносе `.cursor` в другой проект документация поедет вместе с правилами и скиллами. Ищем её в `.cursor/pages/` или в `pages/` в корне проекта.

## Правила (`.cursor/rules/`)

| Файл | Назначение |
|------|------------|
| `bitrix-orm.mdc` | ORM: сущности, getList, Entity\Query, фильтры, CRUD, объекты/коллекции, связи |
| `bitrix-framework.mdc` | Модули, контроллеры, роутинг, автозагрузка, события, сессии, агенты, консоль |
| `bitrix-security.mdc` | SQL, XSS, CSRF, права доступа, JWT, санитайзер, cookie, 2FA |
| `bitrix-php-standards.mdc` | PHP: PSR, SOLID, ссылки на официальную документацию |
| `php-clean-code.mdc` | Чистый код, поддерживаемость, архитектура, PHPDoc |
| `agent-workflow.mdc` | План до реализации, уточняющие вопросы, ссылки на документацию |
| `bitrix-database.mdc` | Прямые запросы, Connection, SqlHelper, транзакции, отладка SQL |
| `bitrix-cms-basics.mdc` | Сайты, шаблоны, пользователи, группы, меню, userfields, админка |
| `bitrix-performance.mdc` | Кеширование (Cache), оптимизация запросов, композит, шардинг |
| `bitrix-iblocks.mdc` | Инфоблоки: D7 и классический API, когда что использовать |

Все правила с `alwaysApply: true` — действуют всегда в проекте, где лежит эта папка `.cursor`.

## Скиллы (`.cursor/skills/`)

| Скилл | Когда использовать |
|-------|---------------------|
| `bitrix-framework-development` | Создание/правка модулей, контроллеров, маршрутов, автозагрузки |
| `bitrix-orm-queries` | Запросы ORM (getList, Entity\Query), сущности, фильтры, CRUD |
| `bitrix-security` | Обработка ввода, вывод в HTML/JS, защита от SQL/XSS/CSRF |
| `bitrix-database` | Прямые SQL, транзакции, SqlHelper/SqlExpression, отладка запросов |
| `bitrix-cms-basics` | Сайты, пользователи, меню, шаблоны, userfields, почта, СМС |
| `bitrix-performance` | Кеш, оптимизация запросов, композитный сайт, высокие нагрузки |
| `bitrix-iblocks` | Инфоблоки: создание, элементы, разделы, свойства, D7 vs классика |
| `bitrix-advanced` | Дата/время, логгеры, изображения, локализация, UUID, stepper, бэкапы |
| `bitrix-about` | Экосистема Bitrix, сравнение с другими CMS и фреймворками |

Документация: https://docs.1c-bitrix.ru/. Локально: `.cursor/pages/` или `pages/` в корне проекта (если скопировал туда доки).

## Соответствие разделам `pages/`

| Раздел в pages/ | Правило | Скилл |
|-----------------|---------|--------|
| `about/` (экосистема, сравнения) | — | bitrix-about |
| `get-started/` | bitrix-framework | bitrix-framework-development |
| `framework/` | bitrix-framework | bitrix-framework-development |
| `database/` | bitrix-database | bitrix-database |
| `orm/` | bitrix-orm | bitrix-orm-queries |
| `cms-basics/` | bitrix-cms-basics | bitrix-cms-basics |
| `advanced/` | — | bitrix-advanced |
| `security/` | bitrix-security | bitrix-security |
| `performance/` | bitrix-performance | bitrix-performance |
| `modules/iblocks/` | bitrix-iblocks | bitrix-iblocks |

Все разделы из `pages/` учтены в правилах или скиллах.
