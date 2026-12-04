# Master Data Entities — `entities-master-data.md`

> **Статус:** `reference / pre-alignment`
> **Канонски parent:** [Data Ownership Master Plan](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_01_DATA_OWNERSHIP_MASTER_PLAN.md)
> **Напомена:** овај документ више није source-of-truth за shared master data ownership. Коначне одлуке су у platform Data Ownership Master Plan-у и будућем oneTMS domain alignment плану.

Овај документ описује све master data ентитете који се користе у oneTMS систему.  
Master data долази из централног **Master Data Hub-а** (Tenant сервис + Shadow Sync механизам), а користи се у свим компонентама TMS‑а: транспортним налозима, диспечингу, рутирању, праћењу и интеграцијама.

Сви ентитети користе:
- **snake_case**
- `BIGSERIAL` као PK
- `tenant_id` обавезан
- audit поља (`created_at`, `updated_at`) — у бази преко тригера

---

# 0. Шема master data домена

Master data у TMS-у обухвата:

```
Customer
 └── Location
      └── Address
      └── LocationContact

Vehicle
 └── VehicleType

Driver

Carrier
 └── Vehicles (optional)

GeoCoordinate (shared)
```

---

# 1. Customer

## Табела: `customer`

Клијент коме се пружа услуга транспорта. Може бити компанија или физичко лице.

### Поља:
| Назив | Тип | Опис |
|-------|------|-------|
| id | BIGSERIAL | PK |
| tenant_id | BIGINT | Мембрански тенант |
| name | VARCHAR(256) | Име клијента |
| type | VARCHAR(32) | ENUM: company/individual |
| tax_number | VARCHAR(64) | МБ / ПИБ |
| default_location_id | BIGINT | FK → location |
| active | BOOLEAN DEFAULT true | Активност у систему |
| notes | TEXT | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

### Везе:
- 1:N → locations
- 1:N → transport_orders

---

# 2. Location

Место преузимања или испоруке робе. Везано за клијента.

## Табела: `location`

### Поља:
| Назив | Тип | Опис |
|-------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| customer_id | BIGINT | FK → customer |
| name | VARCHAR(256) | Назив локације |
| address_id | BIGINT | FK → address |
| primary_contact_id | BIGINT | FK → location_contact |
| active | BOOLEAN |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Напомене:
- Један клијент може имати више локација.
- Локација се користи у TransportOrder-има.

---

# 3. Address

Пуни формат адресе.

## Табела: `address`

### Поља:
| Назив | Тип |
|-------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| street | VARCHAR(256) |
| street_no | VARCHAR(32) |
| postal_code | VARCHAR(32) |
| city | VARCHAR(128) |
| country | VARCHAR(128) |
| geo_coordinate_id | BIGINT | FK → geo_coordinate |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 4. LocationContact

Контакт особа за локацију.

## Табела: `location_contact`

### Поља:
| Назив | Тип |
|-------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| name | VARCHAR(128) |
| phone | VARCHAR(64) |
| email | VARCHAR(128) |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 5. Vehicle

Возило које се користи у диспечингу и transport order workflow-у.

## Табела: `vehicle`

### Поља:
| Назив | Тип | Опис |
|-------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| registration_number | VARCHAR(64) | Таблице |
| vehicle_type_id | BIGINT | FK |
| carrier_id | BIGINT | FK → carrier |
| capacity_kg | NUMERIC(10,2) |
| capacity_m3 | NUMERIC(10,3) |
| max_load_kg | NUMERIC(10,2) |
| active | BOOLEAN |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Везе:
- 1:N → assignments
- 1:N → tracking events
- N:1 → carrier

---

# 6. VehicleType

Тип возила — за класификацију.

## Табела: `vehicle_type`

### Поља:
| Назив | Тип |
|-------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| name | VARCHAR(128) | (нпр. “Van”, “Truck”, “Trailer”) |
| description | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 7. Driver

Возач који управља возилом.

## Табела: `driver`

### Поља:
| Назив | Тип |
|-------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| first_name | VARCHAR(128) |
| last_name | VARCHAR(128) |
| phone | VARCHAR(64) |
| license_number | VARCHAR(64) |
| active | BOOLEAN |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Везе:
- 1:N → assignments
- 1:N → tracking events

---

# 8. Carrier

Превозник (подизвођач) — може имати своја возила.

## Табела: `carrier`

### Поља:
| Назив | Тип |
|-------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| name | VARCHAR(256) |
| address_id | BIGINT | FK |
| contact_phone | VARCHAR(64) |
| contact_email | VARCHAR(128) |
| active | BOOLEAN |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Везе:
- 1:N → vehicles

---

# 9. GeoCoordinate

Географске координате (shared entitet).

## Табела: `geo_coordinate`

### Поља:
| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| latitude | NUMERIC(10,6) |
| longitude | NUMERIC(10,6) |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# Закључак

Ови master data ентитети дефинишу фундаменталну структуру за:

- креирање transport order-а  
- диспечинг  
- рутирање  
- tracking  
- интеграцију са WMS и Prati системом  
- shadow sync из Tenant сервиса  

Следећи документ → **`entities-operations.md`**
