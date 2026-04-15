# OneTMS Service Architecture — `oneTMS-service-architecture.md`

Овај документ описује унутрашњу архитектуру **oneTMS** backend система, модуларну организацију сервиса, слојеве, правила за имплементацију и интеграцију са осталим LOGISTIK системима — oneWMS, Prati и Tenant Service.

---

# 1. Архитектонски принципи

## 1.1 Технолошка основа
- **Java 21**
- **Spring Boot 3.3+**
- **Spring Web + Spring Validation**
- **Spring Data JPA (Hibernate)**
- **Liquibase**
- **PostgreSQL**
- **MapStruct**
- **Vaadin (одвојени UI пројекат)**
- **Cursor AI оптимизован код (строга структурност)**

## 1.2 Архитектонски стил
- Прва фаза: **modular monolith** (више модула, један deploy артефакт)
- Друга фаза: лако издвајање модула у микро-сервисе
- **Clean Architecture + Hexagonal elements**
- **Event-driven** интеграција (Application Events → Kafka/MQTT касније)

## 1.3 Стандарди
- Свака функција мора бити у једном од модула дефинисаних овде
- Све ентитет класе имају: @Entity, @Getter/@Setter, @Table, @Version
- Service класе су финалне и користе @RequiredArgsConstructor
- Controller класе користе стандардизоване response DTO-ове
- Све колекције у ентитетима су LAZY
- Сваки модул има свој `liquibase` subtree

---

# 2. Модуларна структура backend-а

oneTMS backend је подељен у логичке модуле:

```
oneTMS-backend/
 ├── core/
 │     ├── audit/
 │     ├── security/
 │     ├── errors/
 │     └── events/
 ├── masterdata/
 │     ├── customers/
 │     ├── locations/
 │     ├── vehicles/
 │     ├── drivers/
 │     └── tariffs/
 ├── operations/
 │     ├── orders/
 │     ├── planning/
 │     ├── dispatch/
 │     ├── tracking/
 │     └── kpi/
 ├── integration/
 │     ├── wms/
 │     ├── prati/
 │     └── tenantsync/
 ├── documents/
 └── system/
       ├── config/
       ├── health/
       └── auditlog/
```

---

# 3. Опис модула

## 3.1 **core/**
Садржи фундаменталну инфраструктуру.

### Подмодули:
- **audit/** — ентитети и сервис за audit entries  
- **security/** — JWT filter, tenant резолуција  
- **errors/** — глобални exception handler  
- **events/** — event publisher/subscriber механизам  

Типичне класе:
- `BaseEntity`
- `AuditEntry`
- `DomainEventPublisher`
- `GlobalExceptionHandler`

---

## 3.2 **masterdata/**
Модул за статичке и ређе променљиве податке.

### Укључује:
- Customers (shadow-sync из Tenant сервиса)
- Locations
- Vehicles
- Drivers
- Tariffs & Contracts

Сваки подмодул има:
- entity
- repository
- service
- controller
- dto
- liquibase changelog

---

## 3.3 **operations/**
Ово је срце TMS система.

### Подмодули:
#### **orders/**
TransportOrder ентитет и lifecycle.

#### **planning/**
RoutePlan логика, оптимизација (ручна у првој фази).

#### **dispatch/**
Assign логика (vehicle + driver).

#### **tracking/**
Tracking events (Prati → TMS → order update).

#### **kpi/**
Израчунавање KPI у финалној фази order lifecyle-а.

---

## 3.4 **integration/**
Садржи интеграционе адаптере према другим системима.

### Подмодули:
- **wms/** — Shipment → TransportOrder sync  
- **prati/** — VehicleLocation events  
- **tenantsync/** — master data shadow sync  

Сваки подмодул има:
- DTO mapping
- Validation правила
- Retry механизам
- Error event publisher

---

## 3.5 **documents/**
Генерисање:
- CMR  
- Delivery confirmation  
- Internal PDF документа  

---

## 3.6 **system/**
Техничке компоненте.

Укључује:
- health checks
- version endpoint
- system configuration screens (само за admin)

---

# 4. Слојеви унутар сваког модула

Сваки модул примењује исти модел организације:

```
module/
 ├── entity/
 ├── repository/
 ├── service/
 ├── controller/
 ├── dto/
 ├── mapper/
 └── events/
```

## 4.1 **Entity слој**
- JPA ентитети са @Version
- created_at/updated_at преко DB тригера

## 4.2 **Repository слој**
- Spring Data JPA интерфејси
- Њихова употреба је само из service слоја

## 4.3 **Service слој**
- Сва пословна логика  
- Domain events емитовање  
- Transactional правила  

## 4.4 **Controller слој**
- REST API
- DTO mapping via MapStruct
- Swagger / OpenAPI анотације

## 4.5 **Mapper слој**
- У сваком модулу засебан mapper  
- Строго дефинисан mapping профил  

## 4.6 **Events слој**
- Domain events listeners
- Integration event emitters

---

# 5. Животни циклус једне операције

### Пример: Креирање order-а из oneWMS

1. WMS позива `/integration/wms/shipment`.
2. Integration adapter валидира payload.
3. Adapter позива OrdersService.createOrder().
4. Service креира ентитет + емитује **OrderCreated** event.
5. Planning модул слуша и прави route skeleton.
6. Event се прослеђује tracking/KPI модулима.

---

# 6. Транзакциона правила

- @Transactional само у Service слоју  
- Domain event емитовање **AFTER COMMIT**  
- Забрањен cascade delete (користити soft delete ако је потребно)  
- Све master-data операције су idempotent  

---

# 7. Database структура

- Главна база: `oneTMS`  
- Схема: `public`  
- Тенант ID се чува у свакој табели (FK → tenant service master табли)  

Табеле су организоване по групама:

| Модул | Префикс |
|-------|---------|
| Core | core_* |
| Master | md_* |
| Operations | op_* |
| Integration | int_* |
| Documents | doc_* |

---

# 8. Liquibase организација

```
liquibase/
 ├── 001-core/
 ├── 010-masterdata/
 ├── 020-operations/
 ├── 030-integration/
 ├── 040-documents/
 └── master-changelog.xml
```

---

# 9. Event-driven архитектура

## 9.1 Прва фаза
- Spring ApplicationEventPublisher
- Internal event bus

## 9.2 Друга фаза
- Kafka topics:
  - `orders`
  - `tracking`
  - `integration`
  - `tenant-sync`
  - `kpi`

## 9.3 Правила
- Сви догађаји су JSON
- Сваки event садржи:
```
eventId
eventType
tenantId
timestamp
payload
```

---

# 10. Интеграција са осталим системима

## Tenant Service
- Shadow sync model
- Local cache табли за master data

## oneWMS
- WMSShipment → TransportOrder
- Status sync

## Prati
- Location events
- ETA prediction касније

---

# 11. Security архитектура

- JWT authentication
- TenantResolver преко токена
- RBAC (role-based access control)
- Све операције захтевају tenant ownership проверу

---

# 12. Понашање у продакшну

- Horizontal scaling friendly  
- Minimal shared state  
- Healthcheck енпоинти  
- Logging/monitoring преко OpenTelemetry  

---

# 13. Статус документа

✔ Верзија 1.0 — пуна архитектонска спецификација  
✔ Прилагођено за Cursor AI  
✔ Спремно за имплементацију backend skeleton-а  

Следећи документ (ако желиш):

👉 `oneTMS-module-structure.md` — детаљна структура сваког модула, фолдери, класе, именски стандарди.

