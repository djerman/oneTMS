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

Почетна претпоставка:

- Partner/Customer, Address, External Location: `tenant-service`;
- Vehicle, Driver, Carrier: `tenant-service`;
- TransportOrder, Route, Stop, DispatchPlan: `oneTMS`;
- TrackingEvent: owner `oneGPS`, oneTMS конзумира;
- Shipment/Delivery order: owner `oneWMS`, oneTMS добија интеграциони contract.

Кровна правила:

- [Data ownership master plan](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_01_DATA_OWNERSHIP_MASTER_PLAN.md)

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
