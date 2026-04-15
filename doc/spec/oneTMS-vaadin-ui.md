# OneTMS Vaadin UI Specification — `oneTMS-vaadin-ui.md`

Овај документ дефинише све екране, компоненте, навигацију, акције и API везе за Vaadin 24+ клијентски интерфејс oneTMS система. 
Структура је оптимизована за Cursor AI да може директно да генерише UI skeleton + service позиве + DTO мапирање.

---

# 1. Основни концепт UI архитектуре

- Сваки екран је посебан Vaadin `@Route` view. 
- Навигација користи clean URLs (без параметара у query-ју ако није неопходно). 
- Листе користе `Grid<>`. 
- Форме користе `FormLayout` + `Binder<>`. 
- Actions се дефинишу јасно: save, cancel, assign, dispatch… 
- Сви API позиви иду преко service класа у UI модулу.

---

# 2. Orders Module (централни модул)

## 2.1 Orders List View  
**Route:** `/orders` 
**Purpose:** приказ листе транспортних налога по tenant-у 

### Components:
- `H1("Transport Orders")`
- `HorizontalLayout` → Filters:
  - ComboBox<CustomerDTO> (filter by customer)
  - ComboBox<String> (filter by status)
  - DatePicker (dateFrom)
  - DatePicker (dateTo)
  - Button("Search")
- `Grid<OrderDTO>` with columns:
  - orderNumber
  - customerName
  - pickupLocationName
  - deliveryLocationName
  - plannedPickupAt
  - status
- Button("New Order") → navigate `/orders/new`

### Actions:
- Row click → `/orders/{id}`
- New Order → open form 
- Search → reload list

### API:
GET `/api/orders`

---

## 2.2 Order Details View  
**Route:** `/orders/{id}` 
**Purpose:** комплетан приказ једног налога, editable док је у статусима created/planned.

### Sections:
1. Order Summary 
2. Items 
3. Assignment 
4. Route Plan 
5. Status History 
6. Documents (optional) 

### Components:
- Display fields: customer, pickup, delivery 
- Buttons:
  - Edit (if editable)
  - Cancel Order
  - Assign Vehicle/Driver
  - Plan Route
  - Change Status
  - Back to list

### API:
GET `/api/orders/{id}`

---

## 2.3 Order Form View  
**Route:** `/orders/new` and `/orders/{id}/edit` 

### Components:
- ComboBox<CustomerDTO> customer 
- ComboBox<LocationDTO> pickup 
- ComboBox<LocationDTO> delivery 
- DateTimePicker plannedPickupAt 
- DateTimePicker plannedDeliveryAt 
- Items Grid (editable)
- Buttons: Save / Cancel

### API:
POST `/api/orders` 
PUT `/api/orders/{id}`

---

# 3. Order Items Module

## 3.1 Items Editor Dialog  
**Used in:** Order Form, Order Details

### Components:
- Dialog 
- Grid<TransportOrderItemDTO> 
- TextField description 
- NumberField quantity 
- Buttons: Add Item, Remove Item, Close

### API:
POST `/api/orders/{orderId}/items` 
DELETE `/api/orders/{orderId}/items/{itemId}`

---

# 4. Assignment Module

## 4.1 Assignment Dialog  
**Used in:** Order Details

**Purpose:** додела возила и возача

### Components:
- ComboBox<VehicleDTO>
- ComboBox<DriverDTO>
- Button("Assign")
- Label → validation errors

### Business Rules:
- Vehicle must be available 
- Driver must be available 
- Only 1 assignment per order 

### API:
POST `/api/orders/{id}/assign` 
DELETE `/api/orders/{id}/assign`

---

# 5. Route Planning Module

## 5.1 Route Plan Editor  
**Route:** `/orders/{id}/route`

### Components:
- Grid<RouteStopDTO> (sequence, type, location, plannedArrival)
- Button("Add Stop")
- Button("Delete Selected")
- Button("Save Route")

### API:
POST `/api/orders/{id}/route` 
POST `/api/routes/{routePlanId}/stops` 
PUT `/api/routes/{routePlanId}/stops/{stopId}` 
DELETE `/api/routes/{routePlanId}/stops/{stopId}`

### Business Rules:
- first stop must be pickup 
- last stop must be delivery 
- sequence must be unique & increasing 

---

# 6. Dispatch Dashboard

**Route:** `/dispatch` 
**Purpose:** један екран за диспечера

### Components:
- List of unassigned orders 
- List of available vehicles 
- List of available drivers 
- Drag & drop:
  - order → vehicle/driver combo 
- Button("Auto-Dispatch") — optional (future)

### Actions:
- On assign → open Assignment Dialog 
- Double-click order → Order Details 

### API:
GET `/api/orders?status=planned` 
GET `/api/vehicles/available` 
GET `/api/drivers/available`

---

# 7. Tracking Module (Prati integration)

## 7.1 Live Tracking View  
**Route:** `/tracking/{orderId}` 

### Components:
- Map (OpenLayers / Leaflet integration via Vaadin JS module)
- Vehicle marker 
- Route polyline 
- Last event timestamp 
- KPIs summary 

### API:
GET `/api/orders/{id}/tracking` 
GET `/api/orders/{id}/events`

---

# 8. KPI & Analytics Module

## 8.1 KPI Dashboard  
**Route:** `/kpi`

### Components:
- Filters: dateFrom, dateTo, customer 
- Charts:
  - On-time pickup %
  - On-time delivery %
  - Average delay 
  - Route deviation histogram 

### API:
GET `/api/kpi/summary` 
GET `/api/kpi/detailed`

---

# 9. Master Data Module

## 9.1 Customers List & Form  
Route: `/customers`

Components:
- Grid<Customer>
- Form (name, taxNumber, contacts)
- CRUD Buttons

API:
- GET `/api/customers`
- POST `/api/customers`
- PUT `/api/customers/{id}`
- DELETE `/api/customers/{id}`

---

## 9.2 Locations List & Form  
Route: `/locations`

Components:
- Grid<Location>
- Form: address fields
- Button to open map preview

API:
- GET/POST/PUT/DELETE `/api/locations`

---

## 9.3 Vehicles  
Route: `/vehicles`

Components:
- Grid<Vehicle>
- Form: registration, type, capacity, carrier
- Availability editor

API:
- GET/POST/PUT/DELETE `/api/vehicles`
- POST `/api/vehicles/{id}/availability`

---

## 9.4 Drivers  
Route: `/drivers`

Components:
- Grid<Driver>
- Form: firstName, lastName, phone
- Availability

API:
- GET/POST/PUT/DELETE `/api/drivers`
- POST `/api/drivers/{id}/availability`

---

# 10. System Module

## 10.1 Integration Monitoring  
Route: `/system/integration`

Components:
- Grid<SyncRecord>
- Filters by type (WMS, Prati, Tenant)
- Status chips (“success”, “failed”, “pending”)

API:
GET `/api/integration/status`

---

## 10.2 Audit Log Viewer  
Route: `/system/audit`

Components:
- Grid<AuditRecord>
- Filters: entity, user, dateFrom, dateTo

API:
GET `/api/system/audit`

---

# 11. Navigation Structure (Sitemap)

```
/orders
/orders/new
/orders/{id}
/orders/{id}/edit
/orders/{id}/route
/dispatch
/tracking/{orderId}
/kpi
/customers
/locations
/vehicles
/drivers
/system/integration
/system/audit
```

---

# 12. UI Consistency Rules

- Use vertical layout for forms. 
- Use `Binder` for validation. 
- Use notification bars for errors (Notification.show). 
- Keep spacing uniform (Padding.MEDIUM). 
- All screens must have `Back` buttons where relevant. 
- Grid rows must be clickable.

---

# 13. Закључак

Ова спецификација дефинише комплетан Vaadin UI слој oneTMS система. 
Cursor AI може директно да генерише:
- све view класe
- DTO мапирање
- service позиве
- навигацију
- layout skeletons

Следећи документ (ако желиш): 
👉 `oneTMS-mobile-ui.md` — спецификација мобилне апликације за возаче и диспечере.
