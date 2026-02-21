---
name: bitrix-performance
description: Optimizes Bitrix performance: caching (Cache class), query optimization, composite site, sharding, replication. Use when implementing cache, reducing DB load, or tuning high-load Bitrix projects.
---

# Производительность Bitrix

Опирайся на документацию: docs.1c-bitrix.ru, раздел «Производительность». Локально: `.cursor/pages/performance/` или `pages/performance/`.

## Кеширование

- Класс `Bitrix\Main\Data\Cache` (или `Application::getInstance()->getCache()`).
- Цикл: `initCache(ttl, id, dir)` → при успехе `getVars()`; иначе `startDataCache()` → получение данных → `endDataCache($data)` или `abortDataCache()`.
- Теги для сброса кеша — по доке (caching.md).

## Оптимизация запросов

- Не выполнять запросы в цикле: собрать ID/условия, один getList или query с фильтром по массиву.
- Специализированные методы модулей вместо универсальных setFields, где нужны обработчики.
- Анализ тяжёлых запросов: SQL Tracker; ограничивать select и limit. Документация: query-optimization.md.

## Композит, шардинг, кластер

- Композитный сайт: отдача статики и кешированных фрагментов — composite-site.md.
- Шардинг, репликация и кластер, hot/cold-сессия — для высоких нагрузок; см. соответствующие статьи раздела «Производительность».

При сомнениях — docs или `.cursor/pages/performance/`, `pages/performance/`.
