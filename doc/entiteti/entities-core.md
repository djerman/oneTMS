# Core TMS Entities — `entities-core.md`

Овај документ описује централне ентитете oneTMS система.  
Сви ентитети користе **snake_case** у бази, JPA аннотације, PostgreSQL типове и усклађени су са Liquibase стратегијом.

---

# 0. Заједничка правила (важи за све ентитете)

## 0.1 Идентификатори
- Свако постоље користи:  
  `id BIGSERIAL PRIMARY KEY`

## 0.2 Audit поља
- `created_at TIMESTAMP WITH TIME ZONE DEFAULT now()`
- `updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()`
(у бази преко тригера)

## 0.3 Tenant-scoping
- `tenant_id BIGINT NOT NULL`
→ обавезно на сваком ентитету.

## 0.4 Soft delete (ако се уведе)
- За сада не користимо.

---

# 1. TransportOrder

Главни ентитет целог система.

## Табела: `transport_order`

### Поља:
| Назив | Тип | Опис |
|-------|-----|-------|
| id | BIGSERIAL | PK |
| tenant_id | BIGINT | Јединствени tenant |
| order_number | VARCHAR(64) | Интерни број налога |
| external_ref | VARCHAR(128) | Референца из WMS/ERP |
| customer_id | BIGINT | FK → customer |
| pickup_location_id | BIGINT | FK → location |
| delivery_location_id | BIGINT | FK → location |
| planned_pickup_at | TIMESTAMP | |
| planned_delivery_at | TIMESTAMP | |
| actual_pickup_at | TIMESTAMP | |
| actual_delivery_at | TIMESTAMP | |
| status | VARCHAR(32) | ENUM: created/planned/… |
| notes | TEXT | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

### Везе:
- 1:N → transport_order_item  
- 1:N → order_event  
- 1:N → tracking_event  
- 1:1 → assignment  
- 1:N → document  
- N:1 → customer

---

# 2. TransportOrderItem

## Табела: `transport_order_item`

### Поља:
| Назив | Тип | Опис |
|-------|-----|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT | FK → transport_order |
| description | VARCHAR(256) |
| weight_kg | NUMERIC(10,2) |
| volume_m3 | NUMERIC(10,3) |
| quantity | INT |
| barcode | VARCHAR(128) |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 3. Assignment  
Представља доделу возила и возача за налог.

## Табела: `assignment`

### Поља:
| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT | UNIQUE FK |
| vehicle_id | BIGINT | FK |
| driver_id | BIGINT | FK |
| assigned_at | TIMESTAMP |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 4. RoutePlan  
План руте за налог.

## Табела: `route_plan`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT |
| total_distance_km | NUMERIC(10,2) |
| total_duration_min | INT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 5. RouteStop  
Појединачна тачка на рути.

## Табела: `route_stop`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| route_plan_id | BIGINT |
| sequence_no | INT |
| location_id | BIGINT |
| planned_arrival | TIMESTAMP |
| actual_arrival | TIMESTAMP |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 6. OrderEvent  
Историја статусних догађаја за налог.

## Табела: `order_event`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT |
| event_type | VARCHAR(64) |
| description | TEXT |
| event_time | TIMESTAMP |
| created_at | TIMESTAMP |

---

# 7. TrackingEvent  
GPS / телематски догађаји из Prati система.

## Табела: `tracking_event`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT |
| vehicle_id | BIGINT |
| driver_id | BIGINT |
| latitude | NUMERIC(10,6) |
| longitude | NUMERIC(10,6) |
| speed_kmh | NUMERIC(10,2) |
| event_time | TIMESTAMP |
| source | VARCHAR(32) |
| created_at | TIMESTAMP |

---

# 8. Document  
Документација везана за налог (POD, фотографије, фактуре…).

## Табела: `document`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT |
| file_name | VARCHAR(256) |
| file_type | VARCHAR(64) |
| storage_path | VARCHAR(512) |
| uploaded_at | TIMESTAMP |
| created_at | TIMESTAMP |

---

# 9. ShipmentLink  
Повезује налог са WMS shipment-ом.

## Табела: `shipment_link`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT |
| wms_shipment_id | VARCHAR(128) |
| wms_reference | VARCHAR(256) |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# Закључак

Ово је основни модел око којег се формира цео TMS.  
Сваки од ових ентитета директно подржава lifecycle, dispatching, routing, tracking и интеграцију са oneWMS и Prati системом.

Следећи документ: **entities-master-data.md**
