
# Cursor Rules — `cursor-rules.md`

Овај документ дефинише стандарде како писати спецификације, описе ентитета, API-ја и UI-а тако да **Cursor AI** може да генерише:
- 100% исправан backend (Java 21 + Spring Boot)
- 100% исправан frontend (Vaadin 24+)
- Liquibase миграције
- интеграционе сервисе
- модуларну архитектуру
- чисте ентитете, репозиторијуме, сервисе и контролере
- стабилну UI навигацију и форме
- структуру мобилне апликације

Ово су правила која обезбеђују да твоја документација *директно служи као input за генерацију кода*.

---

# 1. Основни концепт Cursor-friendly документације

## 1.1 Свако поглавље мора бити кратко, структурисано, недвосмислено
Cursor не сме да „нагађа“.  
Сваки елемент мора бити експлицитан:

❌ Нејасно:  
„Order има више ставки и може имати разне статусе.“

✅ Добро:  
„TransportOrder има листу TransportOrderItem преко односа 1:N. Статус може бити само један од: `created`, `planned`, `dispatched`, `in_transit`, `delivered`, `closed`, `cancelled`.“

---

## 1.2 За сваки ентитет — једна јасна табела са пољима
Формат:

```
Entity: TransportOrder

Table: transport_order

Fields:
- id : BIGSERIAL (PK)
- tenant_id : BIGINT (NOT NULL)
- customer_id : BIGINT (FK → customer.id)
- pickup_location_id : BIGINT (FK → location.id)
- delivery_location_id : BIGINT (FK → location.id)
- status : VARCHAR(32), enum = [...]
- planned_pickup_at : TIMESTAMP
- planned_delivery_at : TIMESTAMP
- created_at : TIMESTAMP WITH TIME ZONE
- updated_at : TIMESTAMP WITH TIME ZONE
```

Cursor од овога приступа генерише:
- JPA ентитет
- репозиторијум
- сервис
- контролер са CRUD endpoint-има
- Vaadin форму

---

## 1.3 Обавезно дефинисати релације
Пример:

```
Relations:
- TransportOrder 1:N TransportOrderItem (order → items)
- TransportOrder 1:1 Assignment
- RoutePlan 1:N RouteStop
```

Cursor онда правилно генерише моделиране односе.

---

# 2. Правила за опис API спецификација

## 2.1 Увек користити структуру:
```
Endpoint:
Method:
Path:
Request:
Response:
Errors:
Authorization:
```

Пример:

```
Endpoint: Create Transport Order
Method: POST
Path: /api/orders
Request:
  customerId: long
  pickupLocationId: long
  deliveryLocationId: long
  items: list of { description, quantity }
Response:
  id: long
  status: string
Errors:
  400: validation_error
  404: customer_not_found
Authorization:
  role: USER
```

Cursor на основу овога генерише:
- контролер
- DTO
- валидацију
- сервисни слој

---

# 3. Правила за Vaadin UI спецификације

Cursor одlično генерише Vaadin екране **само када је спецификација јасна**.

## 3.1 Структура UI спецификације
```
Screen: OrdersListView
Route: /orders
Purpose: приказ свих transport order-а за tenant-а

Components:
- Grid<OrderDTO> : columns = id, customerName, status, plannedPickupAt
- Button: "Нови налог" → navigate to /orders/new
- Filter panel: customer, status

Actions:
- On row click → navigate to /orders/{id}
```

## 3.2 Структура форме
```
Screen: OrderFormView
Route: /orders/new

Fields:
- Customer (ComboBox<CustomerDTO>)
- PickupLocation (ComboBox<LocationDTO>)
- DeliveryLocation (ComboBox<LocationDTO>)
- Items (Grid editable)

Buttons:
- Save → POST /api/orders
- Cancel → navigate back
```

Cursor од овога генерише:
- Vaadin view (.java)
- сервис позиве
- DTO мапирање
- навигацију

---

# 4. Правила за интеграционе сервисе

## 4.1 Увек дефиниши:
```
External System:
Purpose:
Data flow:
Endpoints to call:
Auth method:
Batch or real-time:
Retry rules:
```

Пример:

```
External System: oneWMS
Purpose: повлачење клијената и локација
Data flow: oneWMS → oneTMS (shadow tables)
Endpoints to call:
  GET /api/customers
  GET /api/locations
Auth: Bearer JWT
Sync: batch, every 10 minutes
Retry: exponential backoff x5
```

---

# 5. Правила за Liquibase спецификацију

У документацији нема XML, већ само опис:

```
Table: transport_order
Indexes:
  - idx_transport_order_customer_id (customer_id)
FK:
  - fk_transport_order_customer_id: customer_id → customer.id
Constraints:
  - ck_status_enum: status in (...)
```

Cursor затим од овога генерише:

- Liquibase XML changelog  
- JPA ентитет  
- репозиторијум  
- сервис  
- контролер  

---

# 6. Правила за мобилну апликацију

Mobile спецификација мора бити веома прецизна:

```
Screen: DriverDashboard
Purpose: приказ активних налога за возача

Data:
- GET /api/driver/orders/active

Components:
- List of orders
- Button "Start"
- Button "Complete stop"

Offline mode: cache last 20 orders
Sync on reconnect
```

---

# 7. Забрањено у Cursor документацији

❌ Више ствари у једној реченици  
❌ Филозофске sentence-и  
❌ Недефинисане ставке („order може имати додатна стања…“)  
❌ ASCII дијаграми  
❌ Комбиновање више ентитета у једном опису  

---

# 8. Шаблон за нови документ

```
# Title

## 1. Purpose
Кратак опис.

## 2. Data Structures
Entity: ...
Fields: ...

## 3. API
Endpoint: ...
Method: ...
Path: ...
Request:
Response:

## 4. UI
Screen: ...
Route: ...
Components:
Actions:

## 5. Business Rules
- правило 1
- правило 2

## 6. Errors
- error_code: опис
```

---

# 9. Закључак

Ова правила омогућавају да:

- Cursor генерише 80–90% кода без замерке  
- документација буде функционална спецификација  
- систем буде доследан на сва три сервиса (oneWMS, oneTMS, Prati)  
- развој иде брзо уз минималан ручни рад  

Следећи документ: **oneTMS-business-rules.md**

