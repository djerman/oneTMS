# oneTMS — Transport Management System  
Модул LOGISTIK платформе (oneWMS + oneTMS + Prati + Tenant + Gateway)

> **Git:** `oneTMS/` је засебан nested Git репо у LOGISTIK workspace-у. Измене у овој фасцикли комитују се у oneTMS репоу, не у root `LOGISTIK` репоу.

## 📌 1. Увод
Пројекат **oneTMS** је нови Transport Management System који представља трећи стуб LOGISTIK платформе, поред:

- **oneWMS** — модернизована верзија myWMS система 
- **Prati** — систем за праћење возила (fleet tracking) 
- **oneTMS** — систем за управљање транспортом и логистичким токовима ван складишта 

Системи деле:

- централни Tenant сервис 
- централни Email сервис 
- API Gateway 
- Vaadin UI и мобилне апликације 
- REST API интеграције 

Овај документ дефинише архитектуру, фазе развоја и редослед изградње система.

Канонски плански улаз за platform roadmap:

- [oneTMS docs](./docs/README.md)
- [oneTMS master plan](./docs/plan/03_ONETMS_MASTER_PLAN.md)
- [Platform master plan](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_PLATFORM_MASTER_PLAN.md)

---

## 📌 2. Технолошки оквир

### Backend
- Java 21 
- Spring Boot (последња стабилна) 
- Liquibase 
- PostgreSQL 
- MapStruct 
- OpenAPI 3 
- Swagger

### UI
- Vaadin 24+

### Mobile
- Android (Java - Kotlin)

### Интеграције
- oneWMS 
- Prati (fleet tracking) 
- Tenant Service 
- Email Service 
- API Gateway 

---

## 📌 3. Архитектонски модел

Backend је један сервис, али модуларизован тако да се касније може лако раздвојити у више микро сервиса.

UI и Mobile су засебни пројекти.

Tenant сервис обезбеђује централизовано корисничко управљање.

API Gateway је једина улазна тачка.

---

## 📌 4. План развоја (фазе)

# Фаза 1 — Доменска спецификација TMS (MVP)
Дефиниција ентитета, поља, веза, lifecycle-а, ERD модела. 
Deliverables:
- Доменски модели 
- ERD 
- Lifecycle 
- МVP функционалности 

# Фаза 2 — API спецификација  
- REST endpoint-и 
- request/response модели 
- валидација 
- статуси 
- workflow endpoint-и 
- OpenAPI 

# Фаза 3 — UI (Vaadin) спецификација  
- dispatcher dashboard 
- transport order list 
- workflow screens 
- driver/vehicle management 

# Фаза 4 — Mobile App спецификација  
- driver onboarding 
- task receiving 
- pickup scanning 
- GPS position sending 
- delivery confirmation 

# Фаза 5 — Интеграције  
- WMS → TMS 
- TMS → WMS 
- TMS ↔ Prati 
- TMS → Email 
- Tenant → TMS 

# Фаза 6 — Deployment и архитектура  
- Docker 
- environment variables 
- gateway routing 
- security може фаза 1
- monitoring (опционално)

---

## 📌 5. Структура директоријума

```
oneTMS/
 ├── README.md
 ├── docs/
 │    ├── domain/
 │    ├── api/
 │    ├── ui/
 │    ├── mobile/
 │    ├── integration/
 │    └── architecture/
 ├── backend/
 ├── ui/
 └── mobile/
```

---

## 📌 6. Следећи корак

Следи **Фаза 1 — Доменска спецификација TMS-а**.
