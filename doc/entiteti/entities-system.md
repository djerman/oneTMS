# System Entities — `entities-system.md`

Овај документ дефинише системске ентитете oneTMS‑а — оне који нису део пословног домена, већ омогућавају стабилност, auditabilnost, дијагностику и batch обраду података у оквиру LOGISTIK платформе.

Сви ентитети користе:
- snake_case
- BIGSERIAL PK
- tenant_id (осим глобалних системских)
- audit поља
- PostgreSQL оптималне типове

---

# 1. AuditLog  
Евиденција свих важних корисничких и системских акција.

## Табела: `audit_log`

| Назив | Тип | Опис |
|--------|------|-------|
| id | BIGSERIAL | PK |
| tenant_id | BIGINT | Tenant |
| user_id | BIGINT | Ко је иницирао акцију |
| action | VARCHAR(128) | Тип акције: create/update/delete/login/export… |
| entity_type | VARCHAR(64) | Тип ентитета на који се односи |
| entity_id | BIGINT | PK ентитета |
| description | TEXT | Додатне информације |
| ip_address | VARCHAR(64) | Опционално |
| created_at | TIMESTAMP | Време акције |

### Функција:
- омогућава усклађеност са ISO 9001/27001  
- критично за дебаговање  
- служи као улаз у аналитике понашања

---

# 2. ErrorLog  
Запис грешака које настану у систему.

## Табела: `error_log`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| service_name | VARCHAR(128) |
| error_type | VARCHAR(128) |
| error_message | TEXT |
| stacktrace | TEXT |
| context_json | TEXT | Допунски JSON контекст |
| occurred_at | TIMESTAMP |
| created_at | TIMESTAMP |

### Функција:
- хвата све runtime грешке  
- служи за алерте, debugging и анализу стабилности  
- интегрише се са monitoring системима (Grafana/Loki)

---

# 3. ImportJob  
Регистровани задаци за масовни увоз података.

## Табела: `import_job`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| job_type | VARCHAR(64) | customer/vehicle/location… |
| file_path | VARCHAR(512) |
| status | VARCHAR(32) | queued/processing/success/failed |
| processed_records | INT |
| total_records | INT |
| error_message | TEXT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Функција:
- batch import CSV/Excel података  
- омогућава контролисано пуњење master података  
- audit + retry подршка  

---

# 4. ExportJob  
Историја извозних операција.

## Табела: `export_job`

| Назив | Тип |
|--------|------|
| id | BIGSERIAL |
| tenant_id | BIGINT |
| job_type | VARCHAR(64) | tms_report, vehicle_list… |
| file_path | VARCHAR(512) |
| status | VARCHAR(32) |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

### Функција:
- чување генерисаних извештаја  
- интеграција са UI download системом  
- историја и audit за све export операције

---

# Закључак

Системски ентитети обезбеђују:

- **пуну auditabilnost** целог система  
- **сигурност и стабилност** у раду  
- **дијагностику и праћење грешака**  
- **batch import/export** као основе за ETL  
- интеграцију са monitoring алатима

Следећи документ → **`er-diagram.md`** (PlantUML ER модел)

