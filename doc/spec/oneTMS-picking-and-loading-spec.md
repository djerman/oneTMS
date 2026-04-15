# oneTMS Picking & Loading Specification

## 1. Увод
Овај документ дефинише комплетну интеграцију процеса преузимања робе (Picking) и утовара (Loading) у oneTMS систему. Picking & Loading представљају мост између oneWMS (магацинских операција) и oneTMS (транспортних операција). 

Циљ модула:
- тачна синхронизација количина,
- потврда спремности робе за транспорт,
- контрола тежине и запремине,
- верификација робе пре утовара,
- обезбеђивање интегритета података у order lifecycle-у.

---

## 2. Веза између oneWMS и oneTMS

### 2.1 OneWMS генерише:
- списак робе за издавање (outbound)
- количине
- тежину / запремину
- статусе (picking started, picking finished)

### 2.2 OneTMS преузима:
- списак артикала за транспортни налог
- коначне количине након picking-а
- утоварне податке (loading info)
- потврду да је роба стварно предата возачу

---

## 3. Picking Lifecycle

### 3.1 PICKING_REQUESTED
WMS шаље сигнал да је започет picking за одређени транспортни налог.

### 3.2 PICKING_IN_PROGRESS
Оператери у магацину раде picking.

### 3.3 PICKING_COMPLETED
WMS шаље:
- коначне количине
- нето бруто тежину
- фотографије ако је подржано
- списак пакета

### 3.4 VALIDATION_IN_TMS
TMS проверава:
- капацитет возила (из fleet модула)
- ADR ограничења
- да ли се количине поклапају са очекиваним
- да ли су све ставке обрађене

### 3.5 CONFIRMED_FOR_LOADING
Order је спреман за утовар.

---

## 4. Loading Lifecycle

### 4.1 LOADING_STARTED
Возач (mobile app) или WMS оператор иницира утовар.

### 4.2 LOADING_IN_PROGRESS
Ставке се проверавају:
- број пакета 
- тежина 
- баркодови 
- евентуалне неусклађености

### 4.3 LOADING_COMPLETED
Сви пакети су утоварени и валидирани.

### 4.4 LOADING_CONFIRMED_BY_DRIVER
Возач потврђује да је:
- роба физички примљена
- број колета тачан
- возило испуњава услове (температура, ADR…)

### 4.5 ORDER_READY_FOR_DISPATCH
Order може у dispatch фази добити возача и возило.

---

## 5. Проверe и правила

### 5.1 TMS мора проверити:
- weight ≤ vehicle.maxWeight 
- volume ≤ vehicle.maxVolume 
- ADR requirement ≤ vehicle ADR capability 
- све ставке су скениране (ако mobile scanning постоји)

### 5.2 WMS мора послати:
- finalPickList 
- finalWeight 
- finalVolume 

### 5.3 Разлике
Ако WMS picking ≠ TMS очекиване количине → ORDER_EXCEPTION.

---

## 6. Picking & Loading API

### POST /api/picking/start
Покреће picking процес.

### POST /api/picking/update
WMS шаље делимичне резултате.

### POST /api/picking/complete
WMS шаље завршене количине.

### POST /api/loading/start
Покреће утовар.

### POST /api/loading/confirm
Возач потврђује утовар.

### POST /api/loading/complete
TMS потврђује спремност за dispatch.

---

## 7. Мобилна апликација (возач)
Возач на телефону види:
- број колета за утовар 
- тежину 
- листу ставки 
- статус утовара 
- потврду примопредаје 

---

## 8. Интеграција са oneWMS
- WMS → TMS: picking резултати 
- TMS → WMS: статустура ORDER_READY_FOR_TRANSPORT 
- two-phase commit *није потребан* (event-driven).

---

## 9. Domain Events

### WMS_PICKING_COMPLETED
{
  "orderId": "O-1001",
  "items": [...],
  "tenantId": "tnt-001"
}

### TMS_LOADING_CONFIRMED
{
  "orderId": "O-1001",
  "driverId": "D-22",
  "timestamp": "...",
  "tenantId": "tnt-001"
}

---

## 10. Cursor AI правила
- сва логика иде у PickLoadingService 
- контролери без пословне логике 
- event-и морају садржати tenantId 
- DTO без сувишних података 
- све операције морају бити идемпотентне 

---

## 11. Закључак
Picking & Loading представљају кључну фазу у order lifecycle-у и обезбеђују интегритет података између oneWMS и oneTMS. Ова спецификација даје стабилан модел за имплементацију и даљи развој TMS функционалности.
