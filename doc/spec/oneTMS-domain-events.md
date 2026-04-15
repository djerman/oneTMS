# OneTMS Domain Events Specification — `oneTMS-domain-events.md`

Овај документ дефинише све доменске догађаје у **oneTMS** систему, модел комуникације између модула и система, као и правила за конзумацију, емитовање и гаранције испоруке догађаја.  
Ово је основа за успостављање **event-driven архитектуре** у LOGISTIK екосистему.

---

# 1. Основни концепт доменских догађаја

Доменски догађај представља чињеницу да се нешто десило у систему — нешто што може да заинтересује друге модуле, сервисе или интеграције.

### Принципи:
- Имена су у формату: **OrderCreated**, **OrderAssigned**, **VehicleLocationUpdated**  
- Догађаји су immutable  
- Догађаји се емитују после завршене транзакције (AFTER COMMIT)  
- Формат је JSON  
- Ако се касније уведе Kafka, формат остаје исти

---

# 2. Топ ниво доменских догађаја

## Orders (TransportOrder)

### 2.1 **OrderCreated**
Емитује се када је креиран нови транспортни налог.

Payload:
```
{
  "eventType": "OrderCreated",
  "orderId": 2001,
  "customerId": 1001,
  "pickupLocationId": 501,
  "deliveryLocationId": 502,
  "timestamp": "2025-01-15T08:22:00Z"
}
```

---

### 2.2 **OrderPlanned**
Када је налог планиран (route plan креиран).

Payload:
```
{
  "eventType": "OrderPlanned",
  "orderId": 2001,
  "routePlanId": 3001,
  "timestamp": "..."
}
```

---

### 2.3 **OrderAssigned**
Када су возило и возач додељени налогу.

Payload:
```
{
  "eventType": "OrderAssigned",
  "orderId": 2001,
  "vehicleId": 3001,
  "driverId": 4001,
  "timestamp": "..."
}
```

---

### 2.4 **OrderStatusChanged**
Када статус пређе у нови state.

Payload:
```
{
  "eventType": "OrderStatusChanged",
  "orderId": 2001,
  "oldStatus": "planned",
  "newStatus": "dispatched",
  "timestamp": "..."
}
```

---

### 2.5 **OrderDelivered**
Када возач потврди испоруку.

Payload:
```
{
  "eventType": "OrderDelivered",
  "orderId": 2001,
  "deliveredAt": "2025-01-15T15:12:00Z"
}
```

---

### 2.6 **OrderClosed**
Када се налог званично затвори (КПИ израчунати, документи достављени).

Payload:
```
{
  "eventType": "OrderClosed",
  "orderId": 2001,
  "timestamp": "..."
}
```

---

# 3. Route / Tracking догађаји

## 3.1 **RouteStopArrived**
Када возило стигне на станицу.

Payload:
```
{
  "eventType": "RouteStopArrived",
  "orderId": 2001,
  "routePlanId": 3001,
  "stopId": 5001,
  "timestamp": "..."
}
```

---

## 3.2 **VehicleLocationUpdated**
Ово је најфреквентнији event (долази од Prati-а).

Payload:
```
{
  "eventType": "VehicleLocationUpdated",
  "vehicleId": 3001,
  "latitude": 44.81321,
  "longitude": 20.46192,
  "speed": 65.4,
  "timestamp": "..."
}
```

---

# 4. KPI догађаји

## 4.1 **KpiCalculated**
Када се израчуна KPI за неки налог.

Payload:
```
{
  "eventType": "KpiCalculated",
  "orderId": 2001,
  "pickupPunctuality": "minor_delay",
  "deliveryPunctuality": "on_time",
  "routeDeviationPercent": 4.2,
  "timestamp": "..."
}
```

---

# 5. Integration догађаји

## 5.1 **WmsShipmentSynced**
Када WMS синхронизација успешно ажурира налог.

Payload:
```
{
  "eventType": "WmsShipmentSynced",
  "shipmentId": "WMS-2025-00456",
  "orderId": 2001,
  "timestamp": "..."
}
```

---

## 5.2 **PratiEventReceived**
Када TMS прими од Prati систем неки tracking догађај.

Payload:
```
{
  "eventType": "PratiEventReceived",
  "vehicleId": 3001,
  "rawPayload": "{ ... }",
  "timestamp": "..."
}
```

---

## 5.3 **TenantDataUpdated**
Када стигне master-data промена из Tenant сервиса.

Payload:
```
{
  "eventType": "TenantDataUpdated",
  "entityType": "customer",
  "sourceId": 1001,
  "syncHash": "5fd67ab...",
  "timestamp": "..."
}
```

---

# 6. Error / Exception догађаји

## 6.1 **IntegrationFailed**
Када интеграција не може да се изврши (WMS/Prati/Tenant).

Payload:
```
{
  "eventType": "IntegrationFailed",
  "integration": "WMS",
  "errorCode": "invalid_payload",
  "details": "...",
  "timestamp": "..."
}
```

---

## 6.2 **AssignmentFailed**
Када система не може да додели возило или возача.

Payload:
```
{
  "eventType": "AssignmentFailed",
  "orderId": 2001,
  "reason": "vehicle_not_available",
  "timestamp": "..."
}
```

---

# 7. Емитовање догађаја

## 7.1 Начин емитовања
У првој фази:
- Spring ApplicationEventPublisher  
- Synced AFTER COMMIT  

У другој фази (опционо):
- Kafka topic-и  
- MQTT канал  
- Webhook емитовање према клијентима  

---

# 8. Guarantee модели

## 8.1 At-least-once (дозвољено је дуплицирање)
- за tracking events  
- за tenant sync догађаје  

## 8.2 Exactly-once (забрањено дуплицирање)
- OrderCreated  
- OrderClosed  
- IntegrationFailed  

---

# 9. Употреба догађаја у другим модулима

| Event | Конзументи |
|-------|------------|
| OrderCreated | dispatch engine, KPI module |
| OrderAssigned | Prati, mobile app |
| VehicleLocationUpdated | order tracking service |
| OrderDelivered | KPI module |
| TenantDataUpdated | shadow sync service |

---

# 10. Закључак

Овај документ дефинише доменски модел догађаја који омогућава:

- модуларну екстензију  
- event-driven workflow  
- стабилну интеграцију између услуга  
- аутоматску ескалацију у случају грешака  
- аналитичку обраду догађаја  

Следећи документ (ако желиш):

👉 `oneTMS-service-architecture.md` — технички опис backend сервисних слојева и модуларне архитектуре.

