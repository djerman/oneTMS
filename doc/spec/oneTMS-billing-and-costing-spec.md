# oneTMS Billing & Costing Specification

## 1. Увод
Billing & Costing модул дефинише трошкове, тарифе, ценовнике и обрачунске моделе у TMS систему. Овај модул је кључна веза између оперативних процеса (order, routing, dispatch) и финансијског дела система (ERP, фактурисање, cost reporting).

Циљеви:
- стандардан модел цена по километру, тежини, времену или зони,
- израчунавање трошкова тура и налога,
- подршка уговорним тарифама по клијентима,
- припрема података за ERP / фактурисање,
- видљивост марже, профитабилности и варијабилних трошкова.

---

## 2. Доменски објекти

### 2.1 TariffPlan
- id  
- tenantId  
- name  
- type (PER_KM, PER_HOUR, FLAT_RATE, ZONE_BASED)  
- validFrom  
- validTo  
- isActive  

### 2.2 TariffRule  
Појединачно правило у тарифном плану:
- tariffPlanId  
- minKm  
- maxKm  
- pricePerKm  
- pricePerKg  
- fixedCost  
- zoneFrom (optional)  
- zoneTo (optional)  

### 2.3 OrderCost
Обрачун за један order:
- orderId  
- totalDistanceKm  
- totalWeightKg  
- appliedTariffPlan  
- calculatedPrice  

### 2.4 TourCost
Трошкови за целу туру:
- tourId  
- fuelCost  
- driverCost  
- maintenanceAllocation  
- totalCost  
- profit (calculated vs revenue)

### 2.5 ClientContract
- clientId  
- tariffPlanId  
- surchargeRules (holiday, ADR, night shifts)

---

## 3. Израчунавање трошкова

### 3.1 Основни модел
При креирању или ажурирању туре:
1. преузимају се тарифе везане за клијента (ClientContract),
2. читају се TariffRule правила,
3. користи се distance matrix као основа,
4. уносе се додатни трошкови:
   - ADR доплата,
   - temperature-controlled extra,
   - зона доплате.

### 3.2 Калкулација
```
base = distanceKm * pricePerKm
weightPart = totalWeightKg * pricePerKg
cost = base + weightPart + fixedCost + surcharges
```

### 3.3 Tour-level costing
```
tourCost = Σ(orderCosts) + fuel + driverWage + maintenanceAllocation
```

---

## 4. API

### GET /api/billing/tariffs
Листа тарифних планова

### POST /api/billing/tariffs
Креира тарифни план

### POST /api/billing/tariffs/{id}/rules
Додаје правило у тарифни план

### POST /api/billing/order/{orderId}/calculate
Израчунава трошкове order-а

### POST /api/billing/tour/{tourId}/calculate
Израчунава трошкове туре

### GET /api/billing/client-contracts
Листа клијентских тарифних уговора

---

## 5. Интеграција са ERP системом
- Export фактурних података у Excel, CSV или XML.
- Webhook: BILLING_CALCULATED → ERP.
- Могућност двосмерне синхронизације цена.

---

## 6. Интеграција са другим модулима

### 6.1 Fleet
- цене горива по километру,
- трошкови возила (amortization).

### 6.2 Routing Engine
- оптимизација по цени (не само по растојању).

### 6.3 Dispatch
- диспечер види процењену цену у real-time.

### 6.4 Order Lifecycle
- ORDER_COMPLETED → финална калкулација.

---

## 7. Cursor AI правила
- BillingService мора бити чист доменски сервис.
- Тарифна логика у засебним класама (Strategy pattern).
- Забрањено кодирање цена у контролеру.
- Unit тестови су обавезни.
- DTO без осетљивих података.

---

## 8. Извештаји и KPI
Billing омогућава:
- профитабилност по клијенту,
- профитабилност по возилу,
- cost per km,
- cost per tour,
- revenue vs cost анализа.

---

## 9. Закључак
Billing & Costing је централни финансијски модул који повезује TMS са ERP системима и пружа увид у економску ефикасност транспортних операција. Ова спецификација дефинише стабилан, проширив и једноставан модел за имплементацију.
