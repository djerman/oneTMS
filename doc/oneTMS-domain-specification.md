# oneTMS — Доменска спецификација (MVP)

> **Статус:** `reference / pre-alignment`
> **Канонски parent:** [../docs/plan/03_ONETMS_MASTER_PLAN.md](../docs/plan/03_ONETMS_MASTER_PLAN.md)
> **Напомена:** ова спецификација је улаз за gap анализу. Не користити као коначни domain contract док се не усклади са platform ownership моделом.

## 1. Циљ фазе
Дефинисати основни доменски модел TMS-а који омогућава минимални, али потпуно функционалан транспортни процес:
1. Креирање транспортног налога
2. Планирање (возило + возач + рута)
3. Диспачинг
4. Pickup
5. Transport (in transit)
6. Delivery
7. Завршетак / затварање

---

## 2. Преглед главних ентитета

### A. Core Transport Entities
- TransportOrder
- TransportOrderItem
- Shipment (опционално)
- Route
- RouteSegment

### B. Resources
- Vehicle
- Driver

### C. Tracking & Events
- TrackingEvent
- OrderEvent

### D. Parties
- Customer (Shipper / Consignee)

### E. Integration Entities
- ExternalReference

---

## 3. Ентитети — детаљне дефиниције

### 3.1 TransportOrder
| Поље | Тип | Опис |
|------|------|------|
| id | UUID | јединствени ID |
| tenantId | UUID | претплатник |
| orderNumber | String | интерни број |
| externalRef | String? | референца WMS/ERP |
| status | Enum | CREATED, PLANNED, DISPATCHED, IN_TRANSIT, DELIVERED, CLOSED, CANCELLED |
| pickupAddress | String | адреса преузимања |
| deliveryAddress | String | адреса испоруке |
| pickupTimePlanned | OffsetDateTime | планирано време |
| deliveryTimePlanned | OffsetDateTime | планирано време |
| pickupTimeActual | OffsetDateTime? | стварно време |
| deliveryTimeActual | OffsetDateTime? | стварно време |
| vehicleId | UUID? | додељено возило |
| driverId | UUID? | додељен возач |
| routeId | UUID? | рута |
| notes | String? | напомене |
| createdAt | Timestamp | системски |
| updatedAt | Timestamp | системски |

---

### 3.2 TransportOrderItem
| Поље | Тип |
|------|------|
| id | UUID |
| orderId | UUID |
| description | String |
| weightKg | BigDecimal |
| volumeM3 | BigDecimal |
| barcode | String? |

---

### 3.3 Shipment (опционално)
| Поље | Тип |
|------|------|
| id | UUID |
| shipmentNumber | String |
| orderIds | List<UUID> |

---

### 3.4 Vehicle
| Поље | Тип |
|------|------|
| id | UUID |
| tenantId | UUID |
| registrationNumber | String |
| type | Enum (VAN, TRUCK, TRAILER) |
| capacityKg | BigDecimal |
| capacityM3 | BigDecimal |
| gpsUnitId | String? |
| active | Boolean |

---

### 3.5 Driver
| Поље | Тип |
|------|------|
| id | UUID |
| tenantId | UUID |
| firstName | String |
| lastName | String |
| phoneNumber | String |
| licenseNumber | String |
| active | Boolean |

---

### 3.6 Route
| Поље | Тип |
|------|------|
| id | UUID |
| orderId | UUID |
| segments | List<RouteSegment> |

---

### 3.7 RouteSegment
| Поље | Тип |
|------|------|
| id | UUID |
| routeId | UUID |
| sequence | Int |
| address | String |
| plannedArrival | OffsetDateTime |
| actualArrival | OffsetDateTime? |

---

### 3.8 TrackingEvent
| Поље | Тип |
|------|------|
| id | UUID |
| orderId | UUID |
| vehicleId | UUID |
| timestamp | OffsetDateTime |
| latitude | Double |
| longitude | Double |
| speed | Double? |
| eventType | Enum (GPS, STOP, START, CUSTOM) |

---

### 3.9 OrderEvent
| Поље | Тип |
|------|------|
| id | UUID |
| orderId | UUID |
| timestamp | OffsetDateTime |
| type | Enum (CREATED, ASSIGNED, DISPATCHED, PICKED_UP, IN_TRANSIT, DELIVERED, CLOSED) |
| message | String? |

---

## 4. Животни циклуси

### 4.1 Transport Order Lifecycle
CREATED → PLANNED → DISPATCHED → IN_TRANSIT → DELIVERED → CLOSED 
Алтернативно: CREATED → CANCELLED

### 4.2 Vehicle Lifecycle
ACTIVE → OUT_OF_SERVICE → MAINTENANCE

### 4.3 Driver Lifecycle
ACTIVE → UNAVAILABLE

---

## 5. MVP функционалности
- Креирање транспортног налога
- Додела возача и возила
- Додела руте
- Диспачинг
- Pickup потврда
- GPS праћење
- Delivery потврда
- Затварање налога
- Evidencija OrderEvent записа
- Основна претрага и филтери

---

## 6. Минимална правила и валидација
- PLANNED → DISPATCHED само уз дефинисане ресурсе
- DISPATCHED → IN_TRANSIT само преко мобилне апликације
- Pickup мора бити евидентиран пре IN_TRANSIT
- Delivery мора имати timestamp
- OrderEvent на сваку промену статуса
- Vehicle и Driver морају бити ACTIVE

---

*Крај документа — Фаза 1 (верзија 1.0)*
