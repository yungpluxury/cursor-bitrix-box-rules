---
name: bitrix-cms-basics
description: Works with Bitrix CMS basics: sites, templates, users, user groups, menu, breadcrumbs, pagination, includes, userfields, admin panel, mail, SMS. Use when configuring sites, user management, menu, templates, or UF_* fields.
---

# Основы CMS Bitrix

Опирайся на документацию: docs.1c-bitrix.ru, раздел «Основы CMS». Локально: `.cursor/pages/cms-basics/` или `pages/cms-basics/`.

## Быстрые ориентиры

- **Сайты**: SITE_ID, мультисайт; шаблоны сайта и страницы — настройки, свои в `/local/templates/`.
- **Пользователи**: админка «Настройки > Пользователи»; CUser (старый API), UserTable/main (D7); регистрация и обязательные поля — настройки Главного модуля.
- **Группы пользователей**: привязка пользователей к группам, уровни доступа — user-groups.
- **Меню, хлебные крошки, постраничная навигация**: стандартные компоненты и API; файлы меню в шаблонах.
- **Включаемые области**: подключение в шаблоне (include).
- **Пользовательские поля (UF_*)**: типы и настройка сущностей; документация userfields.
- **Почта, СМС**: настройки и API — mail, sms.
- **Админ-панель**: кастомизация пунктов и своих страниц — admin-panel.

Детали — docs.1c-bitrix.ru или `.cursor/pages/cms-basics/`, `pages/cms-basics/`.
