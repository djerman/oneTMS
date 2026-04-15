# OneTMS Integration Specification — `oneTMS-integration-spec.md`

Овај документ дефинише све интеграционе токове у LOGISTIK екосистему за систем **oneTMS**, у вези са:

- **oneWMS** (оперативе и складишна логистика)  
- **Prati** (GPS праћење, статуси у транзиту, позиције, догађаји)  
- **Tenant Service** (централизовани master data и права приступа)  

Документ је оптимизован за Cursor AI и backend сервисе и представља званичну референтну спецификацију.

---

# 1. Архитектонски преглед

## 1.1 Централна улога oneTMS
oneTMS је систем за:

- креирање и управљање транспортним налозима  
- диспечинг (driver + vehicle assignment)  
- руте  
- статусне транзиције  
- праћење испорука  
- KPI аналитику

oneTMS није извор истине за:

- клијенте  
- локације  
- возила  
- возаче  
- артикле/товар  

Ти подаци долазе из Tenant сервиса (master) и shadow-sync механизма.

---

# 2. Интеграција са Tenant сервисом

## 2.1 Циљ
Tenant сервис је **master** за SVE master-data ентитете у систему:

- Customer  
- Location  
- Address  
- Vehicle  
- VehicleType  
- Driver  
- Carrier  

oneTMS одржава *shadow табеле* ради перформанси и да би омогућио локалну консистентност.

## 2.2 Data Flow
```
Tenant → oneTMS (shadow)
```

## 2.3 Trigger
- Periodic sync (default: every 10 min)
- Manual sync (admin panel)
- Webhook push (optional future)

## 2.4 Endpoint (Tenant → oneTMS)

### **POST `/api/integration/tenant/sync`**

#### Request:
```
{
  "entityType": "customer",
  "records": [
    {
      "sourceId": 1001,
      "name": "XYZ Logistics",
      "active": true,
      "syncHash": "5fd67ab..."
    }
  ]
}
```

#### Behavior in oneTMS:
- ако sourceId не постоји → INSERT shadow  
- ако syncHash се разликује → UPDATE shadow  
- ако active = false → is_active = false (не брисати!)  

## 2.5 Shadow таблице — правила

Свака shadow табела мора садржати:

```
source_id BIGINT  
sync_hash VARCHAR(64)  
is_active BOOLEAN DEFAULT true  
last_synced_at TIMESTAMP  
```

oneTMS НИКАД не сме уписивати master-data назад у Tenant.

---

# 3. Интеграција са oneWMS

## 3.1 Циљ
Када WMS креира shipment → TMS креира TransportOrder.

## 3.2 Data Flow
```
oneWMS → oneTMS (create or update order)
```

## 3.3 Endpoint (oneWMS → oneTMS)

### **POST `/api/integration/wms/shipment`**

#### Request:
```
{
  "shipmentId": "WMS-2025-00456",
  "customerId": 1001,
  "pickupLocationId": 501,
  "deliveryLocationId": 502,
  "items": [
    { "description": "Palette", "quantity": 32 }
  ],
  "plannedPickupAt": "2025-02-15T08:00:00Z",
  "plannedDeliveryAt": "2025-02-15T14:00:00Z"
}
```

#### Behavior:
1. Провера да ли shipmentId већ постоји у ShipmentLink  
2. Ако постоји → UPDATE order-а  
3. Ако не → CREATE new TransportOrder  
4. Items се увек overwrite-ују (WMS → TMS је извор истине за количине)

## 3.4 Забрањене операције
- TMS не сме послати shipment update назад у WMS  
- TMS не сме мењати количине у items који су došli из WMS  

---

# 4. Интеграција са Prati системом (GPS tracking)

## 4.1 Циљ
Prati шаље tracking events који утичу на статус TransportOrder-а.

## 4.2 Data Flow
```
Prati → oneTMS (events)
oneTMS → Prati (assignment info) [optional]
```

---

## 4.3 Endpoint (Prati → oneTMS)

### **POST `/api/tracking`**

#### Request:
```
{
  "vehicleId": 3001,
  "timestamp": "2025-03-01T12:40:12Z",
  "latitude": 44.81234,
  "longitude": 20.46111,
  "speed": 72.4
}
```

#### Behavior:
1. TrackingEvent → insert  
2. Пронаћи assignment за vehicleId  
3. Ако order.status = "dispatched" → set to "in_transit"  
4. Ако локација ≈ deliveryLocation → create arrival event  

---

## 4.4 Status Automation Rules

### If order = dispatched + first GPS event  
→ status = **in_transit**

### If arrival near delivery location  
→ status = **delivered (pending confirmation)**  
(Driver потврђује у мобилној апликацији)

---

# 5. Интеграција са мобилном апликацијом oneTMS Mobile

## 5.1 Purpose
- потврда pickup/delivery  
- report issue  
- upload докумената  
- send GPS (optional, ако нема Prati)

## 5.2 Endpoints:
- POST `/api/orders/{id}/status`
- POST `/api/orders/{id}/documents`
- POST `/api/orders/{id}/events`

---

# 6. Error Codes (стандардизовани за све интеграције)

```
400 invalid_payload
401 unauthorized
404 entity_not_found
409 conflict_state
422 validation_failed
500 internal_error
```

---

# 7. Security Rules

## 7.1 Authentication
- JWT for app/system  
- API keys for machine-to-machine (WMS, Prati)

## 7.2 Allowed IP ranges
- WMS сервери  
- Prati сервери  
- Tenant сервис  

## 7.3 Rate limiting
- 100 req/min per IP for tracking  
- 10 req/min for WMS shipment sync  

---

# 8. Retry & Backoff

## 8.1 WMS shipment sync
```
Retries: 3  
Backoff: 5s, 15s, 45s  
```

## 8.2 Prati tracking events
```
Retries: 5  
Backoff: 1s increasing  
On fail: store to local queue  
```

## 8.3 Tenant Sync
```
Retries: unlimited  
Backoff: 60s  
```

---

# 9. Интеграциони Monitoring

## 9.1 Endpoint
GET `/api/integration/status`

## 9.2 Response
```
{
  "wms": { "ok": true, "lastSync": "..." },
  "prati": { "ok": true, "lastEvent": "..." },
  "tenant": { "ok": true, "lastSync": "..." }
}
```

---

# 10. Закључак

Овај документ представља **комплетну интеграциону спецификацију oneTMS система**.

Омогућава backend тиму, Cursor AI-ју, DevOps-у и интеграционим сервисима да:
- одржавају стабилан проток података  
- избегну дуплиране податке  
- обезбеде workflow који је увек конзистентан  
- гарантују да системи не утичу негативно један на другог  

Следећи документ (ако желиш):

👉 `oneTMS-domain-events.md` – доменски догађаји и event-driven архитектура.