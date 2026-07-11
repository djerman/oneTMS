# Integration Entities — `entities-integration.md`

> **Статус:** `reference / pre-alignment`
> **Канонски parent:** [../../docs/plan/03_ONETMS_MASTER_PLAN.md](../../docs/plan/03_ONETMS_MASTER_PLAN.md)
> **Напомена:** помињање `Master Data Hub` и `shadow sync` у овом документу је стари design input. Коначни integration модел мора бити усклађен са platform ownership планом и будућим oneTMS integration contract-ом.

Овај документ покрива ентитете који обезбеђују поуздану, auditabilnu и стабилну интеграцију TMS система са:

- **oneWMS**  
- **Prati (tracking систем)**  
- **Tenant сервисом / Master Data Hub-ом**

Ови ентитети служе као *интеграциони слој* са подршком за:
- retry механизме  
- error‑logging  
- batch синхронизацију  
- shadow sync master података  
- monitoring интеграција  

Сви ентитети користе:
- snake_case  
- BIGSERIAL PK  
- tenant_id  
- audit поља  
- PostgreSQL оптималне типове  

---

# 1. WmsSyncRecord  
Ентитет који прати све синхронизације са oneWMS системом.

## Табела: `wms_sync_record`

| Назив | Тип | Опис |
|-------|------|-------|
| id | BIGSERIAL | PK |
| tenant_id | BIGINT | Tenant |
| entity_type | VARCHAR(64) | Тип објекта који се синхронизује (shipment, order...) |
| entity_id | VARCHAR(128) | ИД у WMS систему |
| local_order_id | BIGINT | FK → transport_order (ако постоји) |
| direction | VARCHAR(16) | inbound/outbound |
| status | VARCHAR(32) | success / failed / pending |
| retry_count | INT | Број понављања |
| last_attempt_at | TIMESTAMP | Последњи покушај |
| message | TEXT | Опционална WMS порука / грешка |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

### Опис
- Свака синхронизација shipment-а или update-а из WMS-а се бележи овде.  
- Подржава retry са exponential backoff-ом.  
- Користи се и за debugging и као audit лог интеграције.

---

# 2. PratiSyncRecord  
Ентитет за GPS/Tracking интеграцију са Prati системом.

## Табела: `prati_sync_record`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| vehicle_id | BIGINT | FK |
| driver_id | BIGINT | FK |
| order_id | BIGINT | FK |
| event_time | TIMESTAMP | Време догађаја |
| latitude | NUMERIC(10,6) |
| longitude | NUMERIC(10,6) |
| speed_kmh | NUMERIC(10,2) |
| raw_payload | TEXT | Необрађени JSON/XML из Prati уређаја |
| processed | BOOLEAN | Да ли је догађај већ примењен |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Опис
- Користи се као staging табела за tracking догађаје.  
- Спречава губљење података ако downstream сервис падне.  
- Служи за offline buffering (без зависности од real‑time stream‑а).  

---

# 3. TenantSyncRecord  
Ентитет који прати shadow‑sync master података из Tenant сервиса.

## Табела: `tenant_sync_record`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| master_data_type | VARCHAR(64) | customer, vehicle, driver, location… |
| master_id | BIGINT | ИД у Tenant сервису |
| local_id | BIGINT | ИД у локалној shadow табели |
| sync_status | VARCHAR(32) | synced / pending / failed |
| modified_at | TIMESTAMP | Време када је master data промењена |
| synced_at | TIMESTAMP | Време последње синхронизације |
| retry_count | INT |
| message | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Опис
- Ово је *кључни ентитет* за multi‑service master data архитектуру.  
- Подржава shadow sync тако да сваки систем има локалну копију master података.  
- При свакој промени у Tenant сервису добија се event → уписује се у ову табелу → TMS сервис обрађује.

---

# Закључак

Интеграциони ентитети омогућавају:

- поуздану синхронизацију са WMS‑ом,  
- стабилно GPS праћење из Prati система,  
- јединствени master data модел из Tenant сервиса,  
- retry + audit механизме без губитка података,  
- једноставно отклањање грешака.

Следећи документ → **`entities-system.md`**
