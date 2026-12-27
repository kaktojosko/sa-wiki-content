## Как устроена SQL-секция на собеседовании

На технических интервью для аналитика SQL проверяют не вопросами "что такое `JOIN`", а короткими задачами на 3-5 таблиц. Обычно дают схему интернет-магазина, банка или службы доставки и просят написать 3-5 запросов с нарастающей сложностью: от простого `GROUP BY` до `LEFT JOIN` с ловушкой в `WHERE`, оконных функций и поиска дублей.

Все задачи ниже построены на единой схеме курьерской службы **ParcelFlow**.

### Учебная схема базы данных ParcelFlow

```plantuml
@startuml
skinparam shadowing false
skinparam backgroundColor transparent
skinparam defaultFontName Inter
hide circle

entity "clients" as C {
  * client_id : BIGINT <<PK>>
  --
  company_name : VARCHAR
  city : VARCHAR
  created_at : TIMESTAMPTZ
}

entity "couriers" as K {
  * courier_id : BIGINT <<PK>>
  --
  full_name : VARCHAR
  city : VARCHAR
  is_active : BOOLEAN
}

entity "shipments" as S {
  * shipment_id : BIGINT <<PK>>
  --
  client_id : BIGINT <<FK>>
  courier_id : BIGINT <<FK, NULL>>
  tariff_code : VARCHAR
  status : VARCHAR
  cost_kopecks : INT
  weight_grams : INT
  created_at : TIMESTAMPTZ
  delivered_at : TIMESTAMPTZ
}

C ||--o{ S : "1 : N"
K ||--o{ S : "0..1 : N"
@enduml
```

## Уровень Junior: фильтрация, соединения и агрегации

### Задача 1. Клиенты без единого отправления

**Условие**: вывести `client_id` и `company_name` всех клиентов, у которых нет ни одной записи в `shipments`.

```sql
SELECT c.client_id, c.company_name
FROM clients c
LEFT JOIN shipments s ON s.client_id = c.client_id
WHERE s.shipment_id IS NULL;
```

**Типичная ошибка**: писать `INNER JOIN` (тогда клиенты без отправлений сразу исчезнут из выборки) или проверять `s.courier_id IS NULL` вместо первичного ключа `s.shipment_id IS NULL` (у созданной посылки курьер может быть ещё не назначен, и запрос вернёт лишних клиентов).

### Задача 2. Ловушка фильтрации при `LEFT JOIN`

**Условие**: вывести всех клиентов и количество их **доставленных** (`status = 'delivered'`) отправлений за 2026 год. Клиенты с нулём доставок тоже должны попасть в результат.

```sql
SELECT
  c.client_id,
  c.company_name,
  COUNT(s.shipment_id) AS delivered_count
FROM clients c
LEFT JOIN shipments s
  ON s.client_id = c.client_id
  AND s.status = 'delivered'
  AND s.created_at >= '2026-01-01'
  AND s.created_at < '2027-01-01'
GROUP BY c.client_id, c.company_name;
```

**Типичная ошибка**: перенести `s.status = 'delivered'` в `WHERE`. У клиентов без доставок поля `s.*` после `LEFT JOIN` равны `NULL`, поэтому `WHERE s.status = 'delivered'` отбросит их и превратит `LEFT JOIN` обратно в `INNER JOIN`. Вторая ошибка - `COUNT(*)` вместо `COUNT(s.shipment_id)`: `COUNT(*)` посчитает `NULL`-строку и выдаст `1` вместо `0`.

### Задача 3. Фильтрация групп через `HAVING`

**Условие**: найти клиентов, у которых за всё время более 10 доставленных посылок и общая сумма доставки превышает 500 000 копеек.

```sql
SELECT
  client_id,
  COUNT(*) AS delivered_cnt,
  SUM(cost_kopecks) AS total_cost
FROM shipments
WHERE status = 'delivered'
GROUP BY client_id
HAVING COUNT(*) > 10 AND SUM(cost_kopecks) > 500000
ORDER BY total_cost DESC;
```

**Что проверяют**: порядок выполнения SQL-запроса - `WHERE` отсекает строки **до** группировки (`status = 'delivered'`), а `HAVING` фильтрует уже сгруппированные агрегаты (`COUNT`, `SUM`).

### Задача 4. Топ городов по средней стоимости доставки

**Условие**: вывести 3 города с самой высокой средней стоимостью доставленной посылки среди активных курьеров, учитывая только города, где было минимум 5 доставок.

```sql
SELECT
  k.city,
  ROUND(AVG(s.cost_kopecks), 2) AS avg_cost_kopecks,
  COUNT(*) AS deliveries
FROM shipments s
JOIN couriers k ON k.courier_id = s.courier_id
WHERE s.status = 'delivered'
  AND k.is_active = TRUE
GROUP BY k.city
HAVING COUNT(*) >= 5
ORDER BY avg_cost_kopecks DESC
LIMIT 3;
```

### Задача 5. Доля отмен по каждому тарифу

**Условие**: для каждого тарифа (`tariff_code`) посчитать общее число отправлений, число отменённых (`status = 'cancelled'`) и процент отмен.

```sql
SELECT
  tariff_code,
  COUNT(*) AS total_cnt,
  COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled_cnt,
  ROUND(
    100.0 * COUNT(*) FILTER (WHERE status = 'cancelled') / NULLIF(COUNT(*), 0),
    2
  ) AS cancel_rate_pct
FROM shipments
GROUP BY tariff_code
ORDER BY cancel_rate_pct DESC;
```

**Что проверяют**: целочисленное деление (`100.0 *`, иначе `3 / 10` в PostgreSQL даст `0`), защита от деления на ноль через `NULLIF` и условная агрегация (`FILTER` в PostgreSQL или `SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END)` в стандартном SQL).

## Уровень Middle: подзапросы, CTE и оконные функции

### Задача 6. Последнее отправление каждого клиента

**Условие**: вывести для каждого клиента его самое свежее отправление (`shipment_id`, `status`, `created_at`).

```sql
WITH ranked AS (
  SELECT
    client_id,
    shipment_id,
    status,
    created_at,
    ROW_NUMBER() OVER (
      PARTITION BY client_id
      ORDER BY created_at DESC, shipment_id DESC
    ) AS rn
  FROM shipments
)
SELECT client_id, shipment_id, status, created_at
FROM ranked
WHERE rn = 1;
```

**Что проверяют**: почему добавили `shipment_id DESC` в `ORDER BY` - если две посылки созданы в одну и ту же миллисекунду, дополнительная сортировка делает результат предсказуемым.

### Задача 7. Топ-2 самых дорогих посылки в каждом городе (с учётом ничьих)

**Условие**: в каждом городе клиентов найти два самых высоких значения стоимости доставки и вывести все посылки с этими суммами.

```sql
WITH ranked AS (
  SELECT
    c.city,
    s.shipment_id,
    s.cost_kopecks,
    DENSE_RANK() OVER (
      PARTITION BY c.city
      ORDER BY s.cost_kopecks DESC
    ) AS dr
  FROM shipments s
  JOIN clients c ON c.client_id = s.client_id
)
SELECT city, shipment_id, cost_kopecks
FROM ranked
WHERE dr <= 2
ORDER BY city, cost_kopecks DESC;
```

**Что проверяют**: отличие `ROW_NUMBER()` (1, 2, 3, 4), `RANK()` (1, 1, 3, 4 - пропускает второе место при ничьей) и `DENSE_RANK()` (1, 1, 2, 3 - не пропускает ранги).

### Задача 8. Нарастающий итог выручки по дням

**Условие**: посчитать дневную выручку по доставленным посылкам и накопительный итог с начала месяца.

```sql
WITH daily AS (
  SELECT
    DATE(delivered_at) AS delivery_day,
    SUM(cost_kopecks) AS day_revenue
  FROM shipments
  WHERE status = 'delivered'
    AND delivered_at >= '2026-05-01'
    AND delivered_at < '2026-06-01'
  GROUP BY DATE(delivered_at)
)
SELECT
  delivery_day,
  day_revenue,
  SUM(day_revenue) OVER (ORDER BY delivery_day) AS cumulative_revenue
FROM daily
ORDER BY delivery_day;
```

### Задача 9. Интервал между соседними заказами клиента (`LAG`)

**Условие**: для каждой посылки клиента посчитать, сколько дней прошло с его предыдущей посылки.

```sql
SELECT
  client_id,
  shipment_id,
  created_at,
  LAG(created_at) OVER (
    PARTITION BY client_id
    ORDER BY created_at
  ) AS prev_created_at,
  EXTRACT(EPOCH FROM (
    created_at - LAG(created_at) OVER (
      PARTITION BY client_id
      ORDER BY created_at
    )
  )) / 86400.0 AS days_since_prev
FROM shipments
ORDER BY client_id, created_at;
```

### Задача 10. Поиск дубликатов записей

**Условие**: из-за сбоя без идемпотентности в таблицу `shipments` попали дубли - одинаковые `(client_id, cost_kopecks, weight_grams)` в одну и ту же минуту. Найти такие группы.

```sql
SELECT
  client_id,
  cost_kopecks,
  weight_grams,
  DATE_TRUNC('minute', created_at) AS created_minute,
  COUNT(*) AS dup_count
FROM shipments
GROUP BY client_id, cost_kopecks, weight_grams, DATE_TRUNC('minute', created_at)
HAVING COUNT(*) > 1;
```

### Задача 11. Клиенты с выручкой выше средней по своему городу

**Условие**: найти клиентов, чья суммарная стоимость доставок строго выше средней суммарной выручки на одного клиента в их же городе.

```sql
WITH client_totals AS (
  SELECT
    c.client_id,
    c.company_name,
    c.city,
    SUM(s.cost_kopecks) AS client_revenue
  FROM clients c
  JOIN shipments s ON s.client_id = c.client_id
  WHERE s.status = 'delivered'
  GROUP BY c.client_id, c.company_name, c.city
),
with_city_avg AS (
  SELECT
    client_id,
    company_name,
    city,
    client_revenue,
    AVG(client_revenue) OVER (PARTITION BY city) AS city_avg_revenue
  FROM client_totals
)
SELECT client_id, company_name, city, client_revenue, ROUND(city_avg_revenue, 2) AS city_avg
FROM with_city_avg
WHERE client_revenue > city_avg_revenue;
```

## Уровень Middle+ / Senior: сложная логика, оптимизация и `EXPLAIN`

### Задача 12. Курьеры, которые доставляли посылки во все доступные тарифы

**Условие**: найти `courier_id`, у которых есть хотя бы одна доставленная посылка по каждому существующему тарифу из `shipments`.

```sql
SELECT courier_id
FROM shipments
WHERE status = 'delivered'
  AND courier_id IS NOT NULL
GROUP BY courier_id
HAVING COUNT(DISTINCT tariff_code) = (
  SELECT COUNT(DISTINCT tariff_code) FROM shipments
);
```

### Задача 13. Повторные клиенты следующего месяца (удержание)

**Условие**: посчитать, сколько клиентов из тех, кто оформлял посылки в апреле 2026 года, вернулись и оформили хотя бы одну посылку в мае 2026 года.

```sql
WITH april_clients AS (
  SELECT DISTINCT client_id
  FROM shipments
  WHERE created_at >= '2026-04-01' AND created_at < '2026-05-01'
),
may_clients AS (
  SELECT DISTINCT client_id
  FROM shipments
  WHERE created_at >= '2026-05-01' AND created_at < '2026-06-01'
)
SELECT
  COUNT(a.client_id) AS april_cnt,
  COUNT(m.client_id) AS returned_in_may_cnt,
  ROUND(100.0 * COUNT(m.client_id) / NULLIF(COUNT(a.client_id), 0), 2) AS retention_pct
FROM april_clients a
LEFT JOIN may_clients m ON m.client_id = a.client_id;
```

### Задача 14. Разворот строк в колонки (Pivot без сторонних расширений)

**Условие**: вывести по каждому клиенту выручку за 2026 год в разбивке по колонкам `standard_rev`, `express_rev`, `heavy_rev`.

```sql
SELECT
  client_id,
  COALESCE(SUM(cost_kopecks) FILTER (WHERE tariff_code = 'standard'), 0) AS standard_rev,
  COALESCE(SUM(cost_kopecks) FILTER (WHERE tariff_code = 'express'), 0) AS express_rev,
  COALESCE(SUM(cost_kopecks) FILTER (WHERE tariff_code = 'heavy'), 0) AS heavy_rev
FROM shipments
WHERE status = 'delivered'
  AND created_at >= '2026-01-01'
  AND created_at < '2027-01-01'
GROUP BY client_id;
```

### Задача 15. Почему индекс по `created_at` не сработал (Sargable-запрос)

**Условие**: на таблице `shipments` (50 млн строк) создан индекс `idx_shipments_created_at (created_at)`. Запрос ниже работает 14 секунд через `Seq Scan`. Как исправить?

**Медленный запрос:**

```sql
SELECT *
FROM shipments
WHERE DATE_TRUNC('month', created_at) = '2026-05-01';
```

**Исправленный запрос (использует `Index Scan`):**

```sql
SELECT shipment_id, client_id, status, cost_kopecks, created_at
FROM shipments
WHERE created_at >= '2026-05-01'
  AND created_at < '2026-06-01';
```

**Разбор**: оборачивание индексированного столбца в функцию (`DATE_TRUNC`, `EXTRACT`, `LOWER`, `COALESCE`) делает условие неиндексируемым (non-sargable) - планировщик не может использовать обычный B-Tree индекс и сканирует всю таблицу целиком. Замена на полуоткрытый диапазон `>= ... AND < ...` возвращает быстрый `Index Scan`. Заодно убрали `SELECT *`, чтобы не тащить лишние столбцы.

## Частые вопросы на собеседовании

### В каком логическом порядке СУБД выполняет части SQL-запроса?

Порядок вычисления отличается от порядка записи: `FROM / JOIN` -> `WHERE` -> `GROUP BY` -> `HAVING` -> оконные функции (`OVER`) -> `SELECT` -> `DISTINCT` -> `ORDER BY` -> `LIMIT / OFFSET`. Именно поэтому алиас из `SELECT` нельзя использовать в `WHERE`, а оконную функцию нельзя фильтровать напрямую в `WHERE` без CTE или подзапроса.

### Почему `COUNT(*)` и `COUNT(column)` дают разные результаты при `LEFT JOIN`?

`COUNT(*)` считает все строки группы, включая строки с `NULL` из правой таблицы после `LEFT JOIN` (поэтому клиент без заказов получит `1`). `COUNT(s.shipment_id)` игнорирует `NULL` и честно вернёт `0`.

### Почему в SQL нельзя сравнивать с `NULL` через `=` и `!=`?

`NULL` означает "значение неизвестно", поэтому любое сравнение `status != 'cancelled'` для строки со значением `NULL` возвращает не `TRUE`, а `UNKNOWN`, и строка отбрасывается. Для проверки на `NULL` используют `IS NULL`, `IS NOT NULL` или `IS DISTINCT FROM`.

## Связь с другими темами

- [SQL JOIN](/topic/sql-join) - как работают виды соединений и где теряются строки
- [GROUP BY](/topic/sql-group-by) и [Агрегатные функции](/topic/sql-aggregates) - группировки и `HAVING`
- [Оконные функции SQL](/topic/sql-window-functions) - `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG` и `LEAD`
- [Индексы БД и EXPLAIN](/topic/db-indexes-explain) - как читать план выполнения и ускорять запросы
- [Вопросы с собеседований по SQL и БД](/interview-questions/sql) - теоретический банк вопросов с ответами
