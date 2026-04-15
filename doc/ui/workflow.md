# oneTMS — Workflow Specification (`workflow.md`)

Овај документ дефинише *све пословне процесе* у oneTMS систему, у складу са архитектуром LOGISTIK платформе (oneWMS + oneTMS + Prati + Tenant Service).  
Workflow документ служи као основ за имплементацију backend сервиса, интеграција и UI акција.

---

# 1. TRANSPORT ORDER LIFECYCLE (главни процес)

Сваки транспортни налог пролази кроз јасно дефинисан lifecycle.  

```
CREATED → PLANNED → DISPATCHED → IN_TRANSIT → DELIVERED → CLOSED
                   ↘ CANCELLED
```

---

## 1.1 CREATED
Налог је креиран, али није планиран.

### Ко га креира:
- диспечер (ручни унос)
- WMS (нпр. outboud shipment)
- екстерни ERP преко API-ја

### Акције:
- Edit
- Add items
- Assign customer
- Move to PLANNED

---

## 1.2 PLANNED
Налог има:
- дефинисан pickup & delivery,
- познатог клијента,
- временске планове.

### Акције:
- Assign Vehicle
- Assign Driver
- Generate Route (optional)
- Move to DISPATCHED

---

## 1.3 DISPATCHED
Возило и возач су додељени.  
Налог је спреман за извршавање.

### Акције:
- Send dispatch info to mobile app
- Update planned times
- Start transportation → IN_TRANSIT
- Cancel dispatch → back to PLANNED

---

## 1.4 IN_TRANSIT
Прати се кретање у реалном времену.

### Стање садржи:
- GPS координате возила
- брзину
- задњи event (npr. ARRIVED_PICKUP)

### Акције:
- Mark Pickup Completed
- Mark Delivery Completed
- Tracking Timeline sync

---

## 1.5 DELIVERED
Достава је завршена.

### Акције:
- Add delivery notes
- Add documents (photos, POD)
- Move to CLOSED

---

## 1.6 CLOSED
Налог је завршен и закључан.

---

## 1.7 CANCELLED
Налог је отказан.

Правила:
- само са статусом CREATED или PLANNED.
- у DISPATCHED потребна потврда диспечера.

---

# 2. WORKFLOW: DISPATCH PROCESS

Диспечинг је централни процес TMS система.

## 2.1 Улазни подаци
- листа непланираних налога
- доступна возила
- доступни возачи
- капацитети возила
- ограничења руте

## 2.2 Поступак
1. диспечер бира налог
2. систем предлаже возило (capacity fit)
3. диспечер потврђује или ручно бира
4. систем ажурира assignment
5. прелаз у статус DISPATCHED

## 2.3 Валидације
- возило није у квару
- возач има валидну дозволу
- капацитет није прекорачен
- возило није додељено другом налогу у исто време

---

# 3. WORKFLOW: VEHICLE & DRIVER ASSIGNMENT

## 3.1 Assignment rules
- једно возило → више налога серијски
- један возач → једно возило истовремено
- забрана паралелних dispatch-а

## 3.2 Auto-assignment (V2)
Систем предлаже:
- возило са најмањим deviation-ом
- возача који је слободан
- optimalnu rutu

---

# 4. WORKFLOW: ROUTING

## 4.1 Стандардни routing
- pickup → delivery
- израчунавање растојања
- израчунавање времена

## 4.2 Advanced routing (V2)
- више тачака
- оптимизација руте (TSP light)
- избегавање подручја
- процена потрошње горива

---

# 5. INTEGRATION WORKFLOWS

---

# 5.1 Интеграција са oneWMS

Случајеви:

### (A) Preuzimanje shipment-а из WMS-а
1. WMS креира outbound shipment  
2. oneTMS генерише транспортни налог  
3. Items се копирају као shipment lines  
4. dispečing се наставља у oneTMS

### (B) Повратна информација WMS-у
- Pickup complete → WMS добија статус
- Delivery complete → WMS добија proof-of-delivery

---

# 5.2 Интеграција са Prati системом

### Инпути:
- GPS локације
- статус возила (стало, у покрету…)
- аларми (overspeed, deviation)

### Workflow:
1. Prati шаље GPS event  
2. oneTMS ажурира Tracking Timeline  
3. Ако је event “arrived” → статус Pickup/Delivery може да се аутоматски ажурира  
4. Налог остаје у IN_TRANSIT док не стигне final event  

---

# 5.3 Интеграција са Tenant сервисом

- свака операција мора бити tenant-scoped  
- shadow sync правила из master-data-rules.md  
- lookup подаци се увлаче из master hub-а

---

# 6. ERROR & RETRY WORKFLOW

Ово је критично за стабилан SaaS.

## 6.1 Network failure
- retry sa exponential backoff
- локално буферисање event-ова

## 6.2 GPS gaps
- interpolation (опционално)
- flag “low accuracy”

## 6.3 WMS unreachable
- queued notifications  
- batch retry на сваких 5 минута

## 6.4 Validation failure
- UI добија лако разумљив error  
- backend audit log бележи проблем

---

# 7. EVENT MODEL

## 7.1 order-events
- ORDER_CREATED  
- ORDER_PLANNED  
- ORDER_DISPATCHED  
- ORDER_STARTED  
- ORDER_DELIVERED  
- ORDER_CLOSED  
- ORDER_CANCELLED  

## 7.2 tracking-events
- GPS_UPDATE  
- STATUS_UPDATE  
- PICKUP_CONFIRMED  
- DELIVERY_CONFIRMED  

## 7.3 integration-events
- WMS_SYNC  
- PRATI_SYNC  
- TENANT_SYNC  

---

# 8. AUTOMATION WORKFLOW (V2)

Планира се:

## 8.1 Automatic dispatch
- систем сам бира возило
- диспечер само потврђује

## 8.2 Predictive arrival time
- на основу GPS + историје

## 8.3 Alerts
- касни pickup
- касни delivery
- возач скренуо са руте

---

# 9. WORKFLOW SUMMARY TABLE

| Модул | Workflow-и |
|-------|------------|
| Transport Orders | Lifecycle, Items workflow, Cancellation |
| Dispatch | Assignment, Validation, Auto-assign |
| Routing | Basic routing, Advanced routing |
| Tracking | GPS sync, Timeline updates |
| Integration | WMS, Prati, Tenant |
| System | Retry, audit, sync |

---

# 10. Закључак

Овај документ формализује:
- животни циклус налогâ  
- диспечинг  
- праћење возила  
- интеграције  
- грешке и retry  
- евентни модел  

Што значи да Cursor сада може да генерише:
- контролере
- сервисе
- домене
- event-handler-е
- UI workflow акције
- интеграционе сервисе
