# oneTMS Master Plan

## 1. Сврха

oneTMS је планирани транспортни модул LOGISTIK платформе.

Овај документ је плански улаз у oneTMS и повезује постојеће TMS спецификације са платформским master plan-ом.

## 2. Циљ

Изградити multi-tenant TMS који покрива:

- транспортне налоге;
- диспечинг;
- route/stop модел;
- vehicle/driver assignment;
- интеграцију са oneWMS shipment/delivery токовима;
- интеграцију са oneGPS tracking event-има;
- документе, трошкове и извештаје;
- Vaadin UI и по потреби mobile канал.

## 3. Фазе

### Фаза 1 — усаглашавање спецификација са platform ownership моделом

Задаци:

1. Прегледати постојеће `oneTMS/doc` спецификације.
2. Закључати shared master ownership.
3. Издвојити TMS domain-owned ентитете.
4. Дефинисати integration contract са WMS и GPS.

### Фаза 2 — backend/API contract

Задаци:

1. Transport order API.
2. Route/stop API.
3. Dispatch/assignment API.
4. Integration API за WMS shipments и GPS tracking.
5. Authz и tenant isolation.

### Фаза 3 — UI и оперативни токови

Задаци:

1. Vaadin TMS shell.
2. Налози и диспечинг.
3. Руте и stop-ови.
4. Праћење извршења преко GPS event-а.
5. Извештаји.

### Фаза 4 — интеграције и UAT

Задаци:

1. WMS -> TMS shipment/status.
2. TMS -> GPS assignment/route.
3. GPS -> TMS tracking/geofence.
4. End-to-end UAT.

## 4. Ownership смернице

Платформски регистар власништва и циљна архитектура одређују уговоре
за заједничке податке. У прихваћеном обухвату нове инсталације:

| Подаци | Власник и граница за oneTMS |
|---|---|
| `Partner`, `Contact`, `PartnerRoleType` | `master-data-service` (NVEL-64). Клијентска улога користи Partner референцу, а транспортни процес и његови подаци остају у oneTMS-у. |
| `VehicleType`, `Vehicle`, `Driver` | `master-data-service` (NVEL-61). Расположивост за план и распоређивање возила и возача припадају oneTMS-у. |
| `Calendar`, радни сати, изузеци и везе календара са возилом и возачем | `master-data-service` (NVEL-61). `LocationCalendar` и календарске референце пословне локације остају у `tenant-service`. |
| Географски `Zone` и системски `ZoneType` | `master-data-service` (NVEL-61). GPS телеметрија и извршавање geofence правила припадају oneGPS-у. |
| `Item`, `ItemGroup` и глобални каталог јединица мере | `master-data-service` (NVEL-61). Складишна проширења артикла припадају oneWMS-у. |
| `BusinessLocation`, `Address` и `Location` у платформском моделу | `tenant-service`. Редослед стајалишта и рута припада oneTMS-у. |
| `TransportOrder`, `Route`, `Stop`, `DispatchPlan` | `oneTMS`. |
| WMS отпрема и испорука, GPS догађаји праћења | `oneWMS`, односно `oneGPS`. oneTMS користи одобрене интеграционе уговоре. |

`Carrier` је изван одобреног MDS преноса возног парка. Власништво над
`DeviceBinding` остаје отворено. Из фазе нове инсталације не следи
миграција затечених података у сваком окружењу.

Кровна правила:

- [Платформски регистар власништва](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_01_DATA_OWNERSHIP_MASTER_PLAN.md)
- [Циљна архитектура заједничких пословних података](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_08_SHARED_BUSINESS_MASTER_DATA_TARGET_ARCHITECTURE.md)

## 5. Постојеће oneTMS референце

- [Domain specification](../../doc/oneTMS-domain-specification.md)
- [API specification](../../doc/oneTMS-api-specification.md)
- [Master data rules](../../doc/master-data-rules.md)
- [Service architecture](../../doc/spec/oneTMS-service-architecture.md)
- [Security spec](../../doc/spec/oneTMS-security-spec.md)
- [Testing strategy](../../doc/spec/oneTMS-testing-strategy.md)
- [Vaadin UI](../../doc/spec/oneTMS-vaadin-ui.md)
- [Mobile UI](../../doc/spec/oneTMS-mobile-ui.md)

## 6. Статус

Статус: **планирано**.

Наредни корак:

1. Направити gap анализу постојећих `oneTMS/doc` докумената у односу на platform ownership модел.
2. Закључати integration contract са oneWMS и oneGPS.
3. Одлучити да ли се `oneTMS/doc` мигрира у `oneTMS/docs`.

## 7. Услов за CI/CD укључење

oneTMS не улази у platform test deployment док не постоје независан oneTMS
репо, извршив backend/UI обим, одобрени WMS/GPS integration contract-и,
објављени Docker image-ови и health/API/UI smoke сценарији. Тек тада
platform/infra додаје oneTMS верзију у test version matrix. Production deploy
није део овог предуслова.
