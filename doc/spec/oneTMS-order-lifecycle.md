# oneTMS Order Lifecycle Specification

## 1. Увод
Овај документ дефинише комплетан животни циклус транспортног налога (Order) у oneTMS систему: од креирања, преко планирања, рутинга, диспечирања, транспорта, до завршетка или отказивања.

## 2. Основни концепти
- **Order**: захтев за транспорт робе од тачке A до тачке B.
- **Tour**: скуп једног или више налога који се извршавају једним возилом.
- **Stop**: pickup или delivery корак.
- **Status Machine**: формалан модел свих могућих прелаза статуса.

## 3. Животни циклус Order-а

### 3.1 ORDER_CREATED
Налог је креиран, али није спреман за планирање.
Trigger-и:
- корисник ручно креира налог
- external API креира налог
- WMS outbound генерише транспортни налог

### 3.2 ORDER_VALIDATION_PENDING
Систем проверава:
- валидност адреса
- временске прозоре
- тип робе vs. тип возила
- ограничења (ADR, хладни режим итд.)

### 3.3 ORDER_READY_FOR_PLANNING
Order је валидан и спреман за routing engine.

### 3.4 ORDER_PLANNED
Routing Engine је доделио налог тури, али диспечер још није потврдио.
Order не може мењати pickup/delivery у овом статусу.

### 3.5 ORDER_ASSIGNED
Dispatch је доделио возача и возило тури која садржи овај Order.

### 3.6 ORDER_IN_TRANSIT
Возач је започео туру и order је у транзиту.
Trigger:
- DRIVER → "Start Tour"

### 3.7 ORDER_AT_PICKUP
Возач је стигао на локацију преузимања.

### 3.8 ORDER_PICKED_UP
Роба је преузета.
Могући додатни подаци:
- тежина
- фотографија
- потпис

### 3.9 ORDER_AT_DELIVERY
Долазак на место испоруке.

### 3.10 ORDER_DELIVERED
Роба испоручена. Order се сматра успешно завршеним.

### 3.11 ORDER_CANCELLED
Налог је отказан од стране корисника или dispatch-а.

### 3.12 ORDER_FAILED
Испорука није успела (возач одбио, клијент одбио, технички проблем).

## 4. Дијаграм статуса (упрошћено)

ORDER_CREATED  
 → VALIDATION_PENDING  
 → READY_FOR_PLANNING  
 → PLANNED  
 → ASSIGNED  
 → IN_TRANSIT  
 → AT_PICKUP  
 → PICKED_UP  
 → AT_DELIVERY  
 → DELIVERED  

Паралелне гране: CANCELLED / FAILED

## 5. Order API

### POST /api/orders
Креира нови order.

### GET /api/orders/{id}
Преузима order са статусима.

### POST /api/orders/{id}/cancel
Отказивање налога.

### POST /api/orders/{id}/status
Промена статуса (само диспечер/возач).

## 6. Интеграција са Routing Engine
- Routing Engine чита само order-е у статусу READY_FOR_PLANNING.
- Output routing-а додељује order тури.

## 7. Интеграција са Dispatch модулом
- Order добија статус ASSIGNED када турa добије возача.
- Статус се мења у зависности од driver actions.

## 8. Интеграција са oneWMS
- "Pickup completed" тригерира WMS outbound release.
- Могућност двосмерне синхронизације.

## 9. Cursor AI правила
- Status machine мора бити имплементирана у класи OrderStatusMachine.
- Сви статуси су enum.
- Све промене статусa су audit-оване.
- DTO никада не садржи логику, само податке.

## 10. Закључак
Ова спецификација дефинише стабилан и контролисан ток управљања транспортним налозима у oneTMS систему.
