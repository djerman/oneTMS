# Operational Entities — `entities-operations.md`

Овај документ описује оперативне ентитете TMS система – оне који управљају планирањем, диспечингом, капацитетима и аналитиком.  
Ово су ентитети који подупиру *динамичко понашање* система: заказивање, доступност ресурса, капацитети и KPI мерења.

Све табеле користе:
- **snake_case**
- `BIGSERIAL` за PK
- `tenant_id` за tenant scoping
- audit поља преко DB тригера
- PostgreSQL оптималне типове

---

# 1. DispatchPlan

Планови диспечинга – један дан, више возила, више налога.

## Табела: `dispatch_plan`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL | PK |
| tenant_id | BIGINT |
| date | DATE | Дан планирања |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

## Везе:
- 1:N → dispatch_slot

---

# 2. DispatchSlot

Ставка у диспеч плану – веза између возила, времена и налога.

## Табела: `dispatch_slot`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| dispatch_plan_id | BIGINT | FK |
| order_id | BIGINT | FK → transport_order |
| vehicle_id | BIGINT | FK |
| driver_id | BIGINT | FK |
| timeslot_id | BIGINT | FK |
| status | VARCHAR(32) | planned/assigned/completed |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

## Напомена:
Ово је кључна табела за напредни диспечинг – омогућава планирање више налога по возилу током дана.

---

# 3. VehicleAvailability

Евиденција доступности возила.

## Табела: `vehicle_availability`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| vehicle_id | BIGINT | FK |
| available_from | TIMESTAMP |
| available_to | TIMESTAMP |
| reason | VARCHAR(128) | (maintenance, holiday…) |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 4. DriverAvailability

Доступност возача.

## Табела: `driver_availability`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| driver_id | BIGINT |
| available_from | TIMESTAMP |
| available_to | TIMESTAMP |
| reason | VARCHAR(128) |
| notes | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 5. Timeslot

Временски период за диспечинг или операције.

## Табела: `timeslot`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| start_time | TIMESTAMP |
| end_time | TIMESTAMP |
| slot_type | VARCHAR(32) | pickup/delivery/break/custom |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 6. CapacityProfile

Опис капацитета возила по типу или конверзија за сложене случајеве.

## Табела: `capacity_profile`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| vehicle_type_id | BIGINT | FK |
| max_weight_kg | NUMERIC(10,2) |
| max_volume_m3 | NUMERIC(10,3) |
| pallets | INT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 7. KPIRecord

Системска аналитика – KPI подаци за процес.

## Табела: `kpi_record`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| order_id | BIGINT | FK |
| metric | VARCHAR(128) | нпр. delivery_delay_minutes |
| value_numeric | NUMERIC(12,2) |
| value_text | VARCHAR(256) |
| recorded_at | TIMESTAMP |
| created_at | TIMESTAMP |

---

# Закључак

Ови оперативни ентитети:

- омогућавају напредни диспечинг,
- управљају доступношћу ресурса,
- дефинишу временска правила (timeslot),
- подржавају капацитетске прорачуне,
- представљају основу за KPI аналитику.

Следећи документ → **`entities-integration.md`**
