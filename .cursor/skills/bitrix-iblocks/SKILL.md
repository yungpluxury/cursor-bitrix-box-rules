---
name: bitrix-iblocks
description: Works with Bitrix information blocks (infoblocks): D7 ORM vs classic API, creating types and ibocks, elements, sections, properties, permissions, search. Use when developing or debugging infoblock features, creating iblock structure, or optimizing iblock queries.
---

# Информационные блоки Bitrix

Опирайся на документацию: docs.1c-bitrix.ru, раздел «Модули > Информационные блоки». Локально: `.cursor/pages/modules/iblocks/` или `pages/modules/iblocks/`.

## D7 vs классический API

- **D7 ORM**: повседневная работа — элементы, разделы, чтение/запись. Типизация, автоподсказки.
- **Классический API**: типы (`CIBlockType::Add`), создание инфоблока (`CIBlock::Add` — обязательно IBLOCK_TYPE_ID, NAME, LID, API_CODE), свойства (`CIBlockProperty::Add`), права (`CIBlockElement::SetPermission`), поиск (`UpdateSearch`), ресайз (`CFile::ResizeImage`), копирование структуры. ORM не создаёт инфоблок «под ключ» с сайтами и правами.

## Создание инфоблока

- Через `CIBlock::Add()` с привязкой к сайтам (`LID`), при необходимости `GROUP_ID` для прав. `API_CODE` нужен для работы через D7.

## Производительность

- Не вызывать GetList/ORM в цикле по элементам; собрать ID и один запрос (избегать N+1). См. performance.md в разделе инфоблоков.

Детали: overview, architecture, api, performance — docs или `.cursor/pages/modules/iblocks/`, `pages/modules/iblocks/`.
