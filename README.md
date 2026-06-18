# Анализ вьюх и процессов передачи остатков в маркетплейсы

**Дата:** 2025-06-18  
**Статус:** аналитический отчёт (без изменений кода)  
**Объект анализа:** `IP_Yandex_Eda_Stock_v`, `I_Storage_Effective_v`, `ip_yandex_restoran_stock_v`, `IP_WS_Products_Sbermarket_Restaurant_Stock_V`, процессы `SchedulerUploadStocksFull` / `SchedulerUploadStocksPartial`

---

## 1. Резюме

Все рассматриваемые механизмы в итоге отвечают на один вопрос: **сколько какого товара доступно в какой торговой точке**. Различаются:

- **источник «сырых» остатков** (таблица `i_storage`, резервы, типы FMS/FRS/SAM);
- **фильтрация под канал** (матрица прайс-листа, флаги доступности магазина);
- **модель доставки данных** (push по расписанию vs pull по REST-запросу маркетплейса);
- **механизм дельты** (глобальный watermark vs per-store per-service).

**Важное ограничение анализа:** SQL-определения вьюх `IP_Yandex_Eda_Stock_v`, `ip_yandex_restoran_stock_v`, `IP_WS_Products_Sbermarket_Restaurant_Stock_V` и `I_Storage_Effective_v` **не найдены в git-репозитории** — они живут только в БД (миграции iDempiere / ручные скрипты). Ниже — реконструкция по всем местам использования в Java-коде и по аналогии с документированной `I_Storage_V` (см. `org.ipalich.imshop/docs/getProductsStockForBasket_Analysis.md`).

**Рекомендация верхнего уровня:** общий слой имеет смысл строить вокруг **`I_Storage_Effective_v` как единого «эффективного остатка»**, а не вокруг маркетплейс-специфичных вьюх. Маркетплейс-вьюхи, вероятно, дублируют часть этой логики + добавляют матрицу канала.

---

## 2. Сводная таблица

> Одна таблица «с высоты птичьего полёта». Детали — в разделах 4–5.

| Маркетплейс | Вьюха / источник данных | Процесс / класс | Push / Pull | Что собирает (вход) | Что выдаёт (выход) | Матрица товаров | Фильтр магазинов | Типы остатков | Дельта | Watermark |
|-------------|-------------------------|-----------------|-------------|---------------------|--------------------|-----------------|------------------|---------------|--------|-----------|
| **Базовый слой** | `I_Storage_Effective_v` | ImShop, Webstore, Ozon, Сбер retail… | — | `i_storage` − резервы − scrap; тип, локация, товар | `M_Product_ID`, `Qty`, `C_BPartner_Location_ID`, `Type`, `Updated` | Нет (в JOIN-ах потребителя) | Зависит от потребителя | FMS, FRS, SAM… | Поле `Updated` | — |
| **Яндекс.Еда** | `IP_Yandex_Eda_Stock_v` | `YandexService` (push), `NomenclatureApiServiceImpl` (pull) | Push + Pull | Effective + матрица Яндекс.Еда + FMS/FRS | `M_Product_ID` → `id` / `origin_product_id`; `Qty` → `stock` / `stocks`; магазин → `placeId` | `ip_yandex_eda_product_v` (внутри view) | `IsYandexEdaAvailable` | FMS, FRS (вероятно) | Нет | — |
| **Яндекс.Еда СГП** | *без view* | `YandexService`, `NomenclatureApiServiceImpl` | Push + Pull | `WebstoreMechanism.createStorageCsd` (прогноз +2 дня) | То же, что Яндекс.Еда | Отдельная логика CSD | `YANDEX_SGP_ID` | — | Нет | — |
| **Яндекс.Ресторан** | `ip_yandex_restoran_stock_v` | `MenuServiceImpl` | **Pull** | Effective + ресторанная матрица + модификаторы | `M_Product_ID` → `itemId` / `modifierId`; `Qty` → `stock` | `ip_yandex_restoran_product_v` | `ip_yandex_restoran_store_v` | FMS, FRS (вероятно) | Нет (полный SELECT на запрос) | — |
| **Сбермаркет Retail** | `I_Storage_Effective_v` + `ip_currentpricelist_for_marketplace_v` | `SchedulerUploadStocksFull`, `SchedulerUploadStocksPartial` | **Push** | Effective + матрица 1001014 + BPL/BP | `M_Product_ID` → `offerId`; `ShopNo` → `outletId`; `Qty` → `stock` | PL `1001014` в Java | `isSberMarketAvailable = 'Y'` | FMS, FRS | Full / Partial | `AD_SysConfig.SBERMARKET_STOCK_LAST_UPDATE` (глобально) |
| **Сбермаркет.Ресторан** | `IP_WS_Products_Sbermarket_Restaurant_Stock_V` | `SchedulerSendSbermarketRestaurantOfferFullStock`, `…PartialStock` | **Push** | Effective + ресторанная матрица; `ShopNo` в view | `M_Product_ID` → `offerId`; `ShopNo` → `outletId`; `Qty` → `stock` | Внутри view | `IsSbermarketRestauranavailable = 'Y'` | (внутри view) | Full / Partial | `IP_StorageLastUpdatedTime` (`SbermarketRestaurant`, per магазин) |
| **Ozon Express** *(смежный)* | `I_Storage_Effective_v` | `SchedulerOzonLoadUpdatedStocksToCabinets`, `OzonApiService` | **Push** | Effective + каталог Ozon | `M_Product_ID`, `Qty` | `IP_OzonCatalog_v` | `IsOzonExpressAvailable` | — | Partial | `IP_StorageLastUpdatedTime` (`OZON`, per магазин) |
| **Legacy Сбер** *(устар.)* | `I_Storage_v` | `ExportPartialStock` | Файлы на диск | Старая view + `ip_currentpricelist_v` | Файлы по магазинам | PL `1001014` | `isSberMarketAvailable` | FMS, FRS | Partial | `AD_SysConfig` |

### Маппинг полей: БД → API

| Маркетплейс | Товар (БД) | Количество (БД) | Магазин (БД) | Товар (API) | Количество (API) | Магазин (API) |
|-------------|------------|-----------------|--------------|-------------|------------------|---------------|
| Яндекс.Еда push | `M_Product_ID` | `Qty` | `shopCode` (снаружи) | `origin_product_id` | `stocks` | `origin_place_id` |
| Яндекс.Еда pull | `M_Product_ID` | `Qty` | `placeId` → location | `id` | `stock` | `placeId` |
| Яндекс.Ресторан | `M_Product_ID` | `Qty` | `restaurantId` → location | `itemId` / `modifierId` | `stock` | `restaurantId` |
| Сбер Retail | `M_Product_ID` | `Qty` (≥ 0) | `ShopNo` (BPL) | `offerId` | `stock` | `outletId` |
| Сбер.Ресторан | `M_Product_ID` | `Qty` | `ShopNo` (в view) | `offerId` | `stock` | `outletId` |

### Что общее / что разное

| Аспект | Общее для всех FM-каналов | Различается по каналам |
|--------|---------------------------|------------------------|
| Расчёт остатка | `i_storage` − резервы (через Effective) | СГП, предзаказ, CSD — отдельно |
| Ключ данных | `(локация, товар) → qty` | — |
| Типы FM/FR | `FMS`, `FRS` | SAM и др. — только отдельные каналы |
| Матрица SKU | Принцип один: только товары из прайса канала | Разные view / PL ID |
| Магазины | Только активные BPL с флагом канала | Разные флаги (`isSberMarketAvailable`, `IsYandexEdaAvailable`…) |
| Нормализация qty | Отрицательные → 0 | Явно в Сбер; в view — вероятно |
| Доставка данных | — | Push (Сбер, Ozon) vs Pull (Яндекс) |
| Дельта | Идея watermark | Глобальный sysconfig vs per-store |
| Кэшировать вместе? | **Да:** слой `I_Storage_Effective_v` | **Нет:** матрицы и API-форматы |

---

## 3. Карта компонентов

```mermaid
flowchart TB
    subgraph sources [Источники данных в БД]
        IS[i_storage]
        ISV[I_Storage_V]
        ISE[I_Storage_Effective_v]
    end

    subgraph marketplace_views [Маркетплейс-специфичные вьюхи]
        YEda[IP_Yandex_Eda_Stock_v]
        YRest[ip_yandex_restoran_stock_v]
        SberRest[IP_WS_Products_Sbermarket_Restaurant_Stock_V]
    end

    subgraph consumers [Потребители]
        YPush[YandexService.sendStock PUSH]
        YPull[NomenclatureApiServiceImpl PULL]
        YRestAPI[MenuServiceImpl PULL]
        SberRetailFull[SchedulerUploadStocksFull]
        SberRetailPart[SchedulerUploadStocksPartial]
        SberRestFull[SbermarketRestaurantService full]
        SberRestPart[SbermarketRestaurantService partial]
        Ozon[SchedulerOzonLoadUpdatedStocksToCabinets]
        Webstore[WebstoreMechanism / CreateShopStorage]
        ImShop[ImShopService]
    end

    IS --> ISV
    ISV --> ISE
    ISE --> YEda
    ISE --> YRest
    ISE --> SberRest
    ISE --> SberRetailFull
    ISE --> SberRetailPart
    ISE --> Ozon
    ISE --> Webstore
    ISE --> ImShop

    YEda --> YPush
    YEda --> YPull
    YRest --> YRestAPI
    SberRest --> SberRestFull
    SberRest --> SberRestPart
```

---

## 4. Детальный разбор по компонентам

### 4.1. `I_Storage_Effective_v` — базовый слой «эффективных» остатков

#### Что собирает (входные данные, по косвенным признакам)

| Источник | Назначение |
|----------|------------|
| `i_storage` | Фактические остатки по товару / локации / типу |
| Резервы заказов (как в `I_Storage_V`) | Вычитание `qtyordered` / `qtyreserved` по каналам доставки |
| `qtyscrap` | Списания |
| Типы остатков `Type` | `FMS`, `FRS`, `SAM` и др. |

По смыслу названия и использованию — **«Effective» = остаток после резервов и бизнес-корректировок**, в отличие от «сырой» `I_Storage_V` или таблицы `i_storage`.

#### Какие поля используются в коде

| Поле | Где используется |
|------|------------------|
| `M_Product_ID` | Везде |
| `Qty` | Везде |
| `C_BPartner_Location_ID` | Фильтр по магазину |
| `Type` | Фильтр `IN ('FMS', 'FRS')` — Сбермаркет retail, webstore |
| `Updated` | Дельта-выгрузки (Сбер partial, Ozon partial) |
| `IsActive` | Ozon partial |

#### Что выдаёт потребителям

Универсальный набор: **(локация, товар, количество, время изменения)**. Дальнейшее преобразование — в Java или в JOIN-ах процесса.

#### Ключевые потребители (не только маркетплейсы)

| Модуль | Назначение |
|--------|------------|
| `SchedulerUploadStocksFull/Partial` | Сбермаркет retail |
| `SchedulerOzonLoadUpdatedStocksToCabinets` | Ozon Express (дельта) |
| `OzonApiService` | Ozon Express (полная) |
| `WebstoreMechanism`, `CreateShopStorage` | Сайт / витрина |
| `ImShopService`, `ImShopXmlServiceImpl` | Мобильное приложение |

**Вывод:** это уже де-факто **общий слой остатков** для большинства каналов. Маркетплейс-специфичные вьюхи, вероятно, повторяют его расчёт и добавляют матрицу.

---

### 4.2. `IP_Yandex_Eda_Stock_v` — Яндекс.Еда

#### Потребители

| Класс | Режим | Endpoint / метод |
|-------|-------|------------------|
| `YandexService.prepareStocksForYAEda` | **Push** | `POST /partner-integration/v1/stocks/v1/push` |
| `NomenclatureApiServiceImpl.partnerNomenclatureAvailabilityGet` | **Pull** | REST API для Яндекса (запрос остатков по `placeId`) |

#### Запрос в коде

```sql
SELECT M_Product_ID, Qty
  FROM IP_Yandex_Eda_Stock_v
 WHERE C_BPartner_Location_ID = ?
```

#### Что собирает (реконструкция)

С высокой вероятностью внутри вьюхи:

- эффективный остаток (`I_Storage_Effective_v` или аналог `I_Storage_V`);
- фильтр по матрице Яндекс.Еда (`ip_yandex_eda_product_v` / прайс-лист магазина);
- только магазины с `IsYandexEdaAvailable = 'Y'`;
- типы FMS/FRS;
- возможно: обработка весовых товаров, нулевые остатки.

Связанные вьюхи того же домена: `ip_yandex_eda_store_v`, `ip_yandex_eda_product_v`, `ip_yandex_eda_category_v`.

#### Что выдаёт

| Поле вьюхи | Поле API |
|------------|----------|
| `M_Product_ID` | `origin_product_id` / `id` |
| `Qty` | `stocks` / `stock` |
| (магазин снаружи) | `origin_place_id` / `placeId` |

#### Особый случай: СГП (`YANDEX_SGP_ID`)

Для центрального склада **вьюха не используется** — остатки берутся из `WebstoreMechanism.createStorageCsd(0, 2, ...)` (прогноз на послезавтра). Это отдельная ветка, не унифицируется с FM/FR.

#### Замечание

`YandexService.sendStock()` в репозитории **нигде не вызывается** из других Java-классов (возможно, процесс зарегистрирован только в AD_Process в БД). Фактически активен **pull** через `NomenclatureApiServiceImpl`.

---

### 4.3. `ip_yandex_restoran_stock_v` — Яндекс.Ресторан

#### Потребители

| Класс | Режим |
|-------|-------|
| `MenuServiceImpl.availability` | **Pull** — Яндекс запрашивает остатки по `restaurantId` |
| `MenuServiceImpl.getAvailabilityModifiersList` | Остатки **модификаторов** (через JOIN с `M_RelatedProduct`) |

#### Запрос

```sql
SELECT M_Product_ID, Qty
  FROM ip_yandex_restoran_stock_v
 WHERE C_BPartner_Location_ID = ?
```

#### Что собирает (реконструкция)

- остатки по ресторанной матрице (`ip_yandex_restoran_product_v`);
- магазины из `ip_yandex_restoran_store_v`;
- вероятно те же FMS/FRS + резервы;
- для модификаторов — связанные товары с `MarketPlacename = 'ЯндексРесторан'`.

#### Что выдаёт

| Поле вьюхи | Поле API |
|------------|----------|
| `M_Product_ID` | `itemId` / `modifierId` |
| `Qty` | `stock` |

Дельта-выгрузки нет — при каждом запросе Яндекса выполняется полный SELECT по магазину.

---

### 4.4. `IP_WS_Products_Sbermarket_Restaurant_Stock_V` — Сбермаркет.Ресторан

#### Потребители

| Процесс | Сервис |
|---------|--------|
| `SchedulerSendSbermarketRestaurantOfferFullStock` | `SbermarketRestaurantService.sendFullStock()` |
| `SchedulerSendSbermarketRestaurantOfferPartialStock` | `SbermarketRestaurantService.sendPartialStock()` |

#### Запросы

**Полная выгрузка:**
```sql
SELECT v.M_Product_ID, v.ShopNo, v.Qty
  FROM IP_WS_Products_Sbermarket_Restaurant_Stock_V v
 WHERE v.C_BPartner_Location_ID = ?
```

**Дельта:**
```sql
... AND v.updated > ?
```

Магазины: `C_BPartner_Location` с `IsSbermarketRestauranavailable = 'Y'`.

#### Что собирает (реконструкция)

- эффективные остатки по ресторанной матрице Сбермаркета;
- `ShopNo` уже внутри вьюхи (удобно для API);
- поле `updated` для инкрементальной выгрузки.

#### Что выдаёт

| Поле | API Сбермаркета |
|------|-----------------|
| `M_Product_ID` | `offerId` |
| `ShopNo` | `outletId` |
| `Qty` | `stock` |

#### Механизм дельты

`StorageLastUpdatedTimeUtils` + таблица `IP_StorageLastUpdatedTime` с `ServiceType = 'SbermarketRestaurant'` **per магазин** — более зрелый подход, чем глобальный `AD_SysConfig` у retail.

---

### 4.5. `SchedulerUploadStocksFull` / `SchedulerUploadStocksPartial` — Сбермаркет Retail

Оба процесса **не используют** отдельную маркетплейс-вьюху — работают напрямую с `I_Storage_Effective_v` + `ip_currentpricelist_for_marketplace_v`.

#### Общая логика

| Аспект | Значение |
|--------|----------|
| Матрица | `M_PriceList_ID = 1001014` (матрица Сбермаркета) |
| Типы остатков | `FMS`, `FRS` |
| Магазины | `isSberMarketAvailable = 'Y'`, активные BPartner/BPL |
| Qty | `CASE WHEN Qty < 0 THEN 0 ELSE Qty END` |
| API | `ImportApiImpl.importStocks` |
| Батчинг | до 1000 записей, **1 магазин на запрос** (идеально), пауза 1 сек |

#### Различия Full vs Partial

| | Full | Partial |
|---|------|---------|
| Источник | Матрица active → JOIN остатки; матрица inactive → Qty=0 CROSS JOIN магазины | Только изменённые остатки |
| Фильтр дельты | Нет | `s.Updated > AD_SysConfig.SBERMARKET_STOCK_LAST_UPDATE` |
| Watermark | Обновляет `SBERMARKET_STOCK_LAST_UPDATE` после успеха | То же |

#### Что выдаёт в API

```java
stock.setOfferId(String.valueOf(M_Product_ID));
stock.setOutletId(shopNo);      // из C_BPartner_Location.ShopNo
stock.setStock(qty.toString());
```

#### Историческая справка

Старый процесс `ExportPartialStock` использовал **`I_Storage_v`** (не Effective) + `ip_currentpricelist_v` и выгрузку в файлы на диск. Новые schedulers переведены на `I_Storage_Effective_v` и API.

---

## 5. Сравнительная таблица (по критериям)

| Критерий | I_Storage_Effective_v | IP_Yandex_Eda_Stock_v | ip_yandex_restoran_stock_v | IP_WS_Products_Sbermarket_Restaurant_Stock_V | Sber Retail schedulers |
|----------|----------------------|----------------------|---------------------------|---------------------------------------------|------------------------|
| **Уровень** | Базовый | Канальный | Канальный | Канальный | Базовый + JOIN в Java |
| **Матрица товаров** | Нет (в Java/других JOIN) | Внутри вьюхи (вероятно) | Внутри вьюхи (вероятно) | Внутри вьюхи (вероятно) | `ip_currentpricelist_for_marketplace_v` |
| **ShopNo в вьюхе** | Нет | Нет | Нет | Да | JOIN к BPL |
| **Поле Updated** | Да | Не используется в коде | Не используется | Да | Да |
| **Модель API** | — | Push + Pull | Pull | Push | Push |
| **Дельта** | — | Нет в коде | Нет | Per-store (`IP_StorageLastUpdatedTime`) | Global (`AD_SysConfig`) |
| **Выходные поля** | product, qty, location | product, qty | product, qty | product, shopNo, qty | product, shopNo, qty |

---

## 6. Что общего

### 6.1. Данные

1. **Ключ остатка:** `(C_BPartner_Location_ID, M_Product_ID) → Qty`
2. **Базовый расчёт qty:** таблица `i_storage` минус резервы (документировано для `I_Storage_V`, наследуется Effective)
3. **Типы FM/FR:** `Type IN ('FMS', 'FRS')` — стандарт для офлайн-магазинов
4. **Матрица канала:** каждый маркетплейс выгружает только товары из своего прайс-листа
5. **Флаги магазина:** `isSberMarketAvailable`, `IsYandexEdaAvailable`, `IsSbermarketRestauranavailable`
6. **Нормализация qty:** отрицательные → 0 (явно в Сбер retail; вероятно в вьюхах)

### 6.2. Паттерны в коде

1. **Сбор → батч → HTTP** — одинаковый каркас у Сбер retail и Сбер restaurant
2. **Watermark для дельты** — два варианта (глобальный vs per-location), но идея одна
3. **Дублирование SQL** — одни и те же JOIN-ы BPL/BP/матрица в разных модулях
4. **Pull-модель Яндекса** — при частых опросах одни и те же вьюхи считаются многократно

### 6.3. Что НЕ общее

- СГП / CSD / предзаказ — отдельные источники (`createStorageCsd`, `ip_available_to_order_matrix`)
- Формат API (разные поля, лимиты, push vs pull)
- Ресторанные модификаторы (Яндекс.Ресторан)
- Full-выгрузка с нулевыми остатками для снятых с матрицы товаров (только Сбер retail Full)

---

## 7. Проблемы текущей архитектуры

| # | Проблема | Влияние |
|---|----------|---------|
| 1 | **Дублирование логики в 3+ SQL-вьюхах** | Сложно менять правила резервирования — нужно править несколько view в БД |
| 2 | **Нет SQL в git** | Невозможен code review, расхождение dev/prod |
| 3 | **Параллельные опросы одних данных** | N маркетплейсов × M магазинов × тяжёлые view с резервами |
| 4 | **Разные watermark-механизмы** | `AD_SysConfig` vs `IP_StorageLastUpdatedTime` — разная семантика дельты |
| 5 | **Pull без кэша (Яндекс)** | Каждый HTTP-запрос Яндекса = полный пересчёт вьюхи по магазину |
| 6 | **I_Storage_v vs I_Storage_Effective_v** | Legacy (`ExportPartialStock`) и новый код используют разные источники |

---

## 8. Варианты унификации и кэширования

### Вариант A. «Тонкий кэш поверх Effective» (минимальный риск)

**Идея:** один раз за тик (например, 1–2 мин) материализовать снимок из `I_Storage_Effective_v` в таблицу `IP_Stock_Snapshot`:

```text
(C_BPartner_Location_ID, M_Product_ID, Type, Qty, Updated, SnapshotAt)
```

Маркетплейс-адаптеры читают snapshot + свой фильтр матрицы в лёгком JOIN.

| Плюсы | Минусы |
|-------|--------|
| Малый объём изменений в Java | Snapshot устаревает на 1–2 мин |
| Один тяжёлый запрос вместо N | Нужен scheduler refresh |
| Effective остаётся single source of truth | Не убирает дублирование матричных вьюх |

**Подходит для:** быстрый выигрыш по нагрузке на БД без переписывания вьюх.

---

### Вариант B. «Единый Java-сервис StockSnapshotService» (средний риск)

**Идея:** класс в `org.ipalich.utils`:

```text
StockSnapshotService
  loadEffectiveStocks(types, locationIds?) → Map<LocationProductKey, StockRecord>
  filterByMatrix(snapshot, priceListId) → ...
  filterByChannelFlag(snapshot, channel) → ...
```

Все schedulers и (опционально) REST pull-эндпоинты используют сервис. In-memory кэш с TTL 30–120 сек на уровне JVM или Caffeine/Redis.

| Плюсы | Минусы |
|-------|--------|
| Один опрос БД на цикл планировщиков | Нужна координация при нескольких нодах iDempiere |
| Убирает дублирование SQL из Java | Маркетплейс-вьюхи остаются для pull, пока не мигрируете API |
| Проще тестировать | Рефакторинг нескольких модулей |

**Подходит для:** поэтапная миграция push-процессов (Сбер, Ozon).

---

### Вариант C. «Канальный кэш с матрицей» (максимальная унификация данных)

**Идея:** таблица `IP_Marketplace_Stock_Cache`:

```text
(ServiceType, C_BPartner_Location_ID, M_Product_ID, Qty, Updated, ComputedAt)
```

Заполняется одним процессом `RefreshMarketplaceStockCache` для всех каналов:

| ServiceType | Матрица / фильтр |
|-------------|------------------|
| `SbermarketRetail` | PL 1001014 + isSberMarketAvailable |
| `SbermarketRestaurant` | ресторанная матрица |
| `YandexEda` | ip_yandex_eda_* |
| `YandexRestoran` | ip_yandex_restoran_* |
| `Ozon` | IP_OzonCatalog_v |

Маркетплейс-вьюхи **заменяются** чтением из кэша. Pull API Яндекса тоже читает кэш.

| Плюсы | Минусы |
|-------|--------|
| Один расчёт на канал | Сложная инвалидация при изменении матрицы |
| Убирает 3+ тяжёлых view | Задержка актуальности |
| Единый watermark на `ComputedAt` / `Updated` | Большой объём миграции |

**Подходит для:** долгосрочная цель, если нагрузка на БД критична.

---

### Вариант D. «Materialized View в PostgreSQL» (инфраструктурный)

**Идея:**

```sql
CREATE MATERIALIZED VIEW ip_storage_effective_mv AS
  SELECT ... FROM I_Storage_Effective_v;

CREATE UNIQUE INDEX ... ON ip_storage_effective_mv (c_bpartner_location_id, m_product_id, type);

-- REFRESH CONCURRENTLY по cron / pg_cron / процессу iDempiere
```

Канальные вьюхи переписать как `SELECT ... FROM ip_storage_effective_mv JOIN matrix ...`.

| Плюсы | Минусы |
|-------|--------|
| Прозрачно для Java — минимум изменений | REFRESH блокирует или требует CONCURRENTLY + unique index |
| Сильное ускорение тяжёлых JOIN | Не решает дублирование логики между view |
| Нативно для PostgreSQL | Сложнее отладка «почему устарело» |

**Подходит для:** DBA-управляемая оптимизация без большого Java-рефакторинга.

---

### Вариант E. «Event-driven инвалидация» (продвинутый)

**Идея:** триггер на `i_storage` / model validator → запись в `IP_Stock_Change_Log` (location, product, ts). Фоновый агрегатор обновляет кэш только для затронутых ключей. Push-процессы читают change log.

| Плюсы | Минусы |
|-------|--------|
| Минимальная задержка | Сложность, риск пропуска событий |
| Эффективная дельта | Нужна надёжная доставка при пиковых обновлениях |

**Подходит для:** если дельта критична и объём изменений невелик относительно полного снимка.

---

## 9. Рекомендуемый план (поэтапно)

### Этап 0 — обязательно до любой унификации

1. **Выгрузить DDL всех view из prod/stage в git** (`db/views/marketplace/`).
2. **Сравнить** `I_Storage_Effective_v` vs `I_Storage_V` vs содержимое `IP_Yandex_Eda_Stock_v` — зафиксировать точные отличия.
3. **Замерить** `EXPLAIN ANALYZE` для типичных запросов (1 магазин, full, delta).

### Этап 1 — быстрые победы (1–2 спринта)

1. Унифицировать watermark → везде `IP_StorageLastUpdatedTime` (как у Сбер restaurant / Ozon).
2. Для **pull** Яндекса — кэш в JVM с TTL 60 сек на `(view, location_id)` в `NomenclatureApiServiceImpl` / `MenuServiceImpl`.
3. Вынести общий SQL-фрагмент Сбер retail (BPL + matrix + qty normalize) в DB function `ip_marketplace_stock_sber_retail(location_id, delta_since)`.

### Этап 2 — средний срок (2–4 спринта)

1. Реализовать **Вариант B** (`StockSnapshotService`) для push-процессов.
2. Deprecate `ExportPartialStock` / убедиться что везде `I_Storage_Effective_v`.
3. Один scheduler `RefreshStockSnapshot` перед пачкой маркетплейс-процессов.

### Этап 3 — стратегический (по результатам метрик)

Выбор между **Вариантом C** (полный кэш по каналам) или **D** (materialized view) на основе реальной нагрузки.

---

## 10. Матрица «что кэшировать вместе»

| Данные | Общие для маркетплейсов? | Кэшировать один раз? |
|--------|--------------------------|----------------------|
| Расчёт qty из `i_storage` − резервы | **Да** | **Да** (`I_Storage_Effective_v`) |
| Фильтр FMS/FRS | **Да** (для FM-каналов) | **Да** |
| Матрица товаров канала | Нет | Нет — отдельно per channel |
| Список активных магазинов канала | Нет | Можно кэшировать списки ID (редко меняются) |
| ShopNo / ShopCode | **Да** (справочник BPL) | Да, статический кэш |
| СГП / CSD / предзаказ | Нет | Отдельный pipeline |
| Весовые товары (`getWeightProductQty`) | Частично | Да, на уровне Effective |

---

## 11. Риски унификации

1. **Расхождение остатков** между каналами, если раньше вьюхи считали по-разному — нужен период параллельного сравнения (shadow mode).
2. **Pull vs Push** — кэш с TTL увеличивает лаг для pull API; для Яндекса может быть неприемлемо без короткого TTL или event-invalidation.
3. **Full-выгрузка с нулями** (Сбер retail) — общий кэш должен поддерживать «явный ноль» для снятых с матрицы SKU.
4. **Мульти-нода iDempiere** — in-memory кэш не разделяется; нужен Redis или DB-кэш.

---

## 12. Следующие шаги (action items)

- [ ] Получить DDL четырёх view из БД и добавить в репозиторий
- [ ] Зафиксировать SLA актуальности остатков per маркетплейс (допустимый лаг)
- [ ] Собрать метрики: частота schedulers, частота pull-запросов Яндекса, время SQL
- [ ] Выбрать пилотный канал для Варианта B (рекомендация: **Сбер retail partial** — уже близок к `I_Storage_Effective_v` без промежуточной view)
- [ ] Проверить в AD_Process, вызывается ли `YandexService.sendStock` по расписанию

---

## 13. Ссылки на код

| Компонент | Путь |
|-----------|------|
| Сбер retail full | `org.ipalich.sbermarket/.../SchedulerUploadStocksFull.java` |
| Сбер retail partial | `org.ipalich.sbermarket/.../SchedulerUploadStocksPartial.java` |
| Сбер restaurant | `org.ipalich.sbermarket/.../SbermarketRestaurantService.java` |
| Яндекс.Еда push | `org.ipalich.yandex/.../YandexService.java` |
| Яндекс.Еда pull | `org.ipalich.webservices.rest/.../NomenclatureApiServiceImpl.java` |
| Яндекс.Ресторан pull | `org.ipalich.webservices.rest/.../MenuServiceImpl.java` |
| Watermark utils | `org.ipalich.utils/.../StorageLastUpdatedTimeUtils.java` |
| Legacy Сбер (I_Storage_v) | `org.ipalich.sbermarket/.../ExportPartialStock.java` |
| Документация I_Storage_V | `org.ipalich.imshop/docs/getProductsStockForBasket_Analysis.md` |

---

*Отчёт подготовлен на основе статического анализа кодовой базы. Для точного описания входных данных маркетплейс-специфичных view необходима выгрузка DDL из PostgreSQL.*
