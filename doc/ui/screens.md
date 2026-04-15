# oneTMS — UI Screens Specification (`screens.md`)

Овај документ дефинише све екране oneTMS апликације у складу са LOGISTIK UI theme-ом и layout-ом. 
Сваки екран је описан функционално, визуелно и технички тако да Cursor AI може генерисати Vaadin код директно из спецификације.

---

# 1. TRANSPORT MANAGEMENT ЕКРАНИ

---

# 1.1 Transport Orders — LIST VIEW

**Route:** `/transport-orders` 
**Layout:** Table-first + Toolbar + Filter Bar

## Циљ:
- преглед свих транспортних налога
- брза филтрација
- отварање detail екрана
- масовне акције

## Toolbar акције:
- **New** – креира нов налог
- **Refresh**
- **Export** (CSV/XLSX)
- **Bulk Delete** (само ако је више селектовано)

## Filters:
- Customer (lookup)
- Status (multi-select pill)
- Date Range (pickup или delivery)
- Vehicle
- Driver

## Табела — колоне:
| Колона | Опис |
|-------|------|
| Order Number | кључ налога |
| Customer | клијент |
| Pickup → Delivery | адресе као „A → B“ |
| Planned Times | време преузимања/испоруке |
| Status | статус pill |
| Vehicle | име / рег. број |
| Driver | име возача |
| Last Update | последња промена |

## User actions:
- Click row → отвара Detail view
- Double-click → Edit
- Right-click → контекстни мени:
  - Edit
  - Delete
  - View Timeline

---

# 1.2 Transport Order — DETAIL & EDITOR VIEW

**Route:** `/transport-orders/:id`

## Layout:
Master-detail → Form (десно) + Items list (доле или лево)

## Форм секције:

### 1) Customer & Basic Info
- Customer (LookupField)
- Order Number
- Reference Number (external)
- Carrier (lookup)

### 2) Addresses
- Pickup location (lookup)
- Delivery location (lookup)
- Optional middle stops (V2)

### 3) Timing
- Pickup planned
- Delivery planned
- Pickup actual (read-only)
- Delivery actual (read-only)

### 4) Assignment
- Vehicle (lookup)
- Driver (lookup)
- Route (auto-generated or manual)

### 5) Status
- Status (pill)
- Workflow buttons: 
  - Plan 
  - Dispatch 
  - Start 
  - Deliver 
  - Cancel 

---

# 1.3 Transport Order Items — LIST & EDIT

**Embed screen inside Detail**

## Табела:
- Description
- Weight (kg)
- Volume (m3)
- Barcode
- Quantity
- Handling instructions

## Акције:
- Add Item
- Edit Item
- Delete Item

## Форма за унос:
- Description (text)
- Weight
- Volume
- Barcode (scan-friendly)
- Quantity
- Notes

---

# 1.4 Dispatch Board (V1Lite)

**Route:** `/dispatch-board` 
**Variant:** Grid-based layout

## Лево: Unassigned Orders
Columns:
- Order Number
- Customer
- Pickup Time
- Destination
- Required Capacity

## Десно: Available Vehicles
Columns:
- Vehicle registration
- Type
- Capacity
- Assigned driver

## Акције:
- Assign vehicle → opens modal:
  - Select vehicle
  - Select driver
  - Confirm

(V2: drag & drop assignment на grid)

---

# 1.5 Tracking Timeline

**Route:** `/tracking/:orderId`

## Циљ:
Приказ хронолошких GPS догађаја и статусних догађаја.

## UI компонента: `TrackingTimeline`
Садржи:
- timestamp
- event icon (GPS, STATUS, WARNING)
- location 
- speed (ако постоји)
- description

## Карта (опционо V2):
- small static map preview with last known position

---

# 2. MASTER DATA ЕКРАНИ

---

# 2.1 Customers List & Editor

**Route:** `/customers`

## Табела:
- Name
- Type (Company/Individual)
- City
- Contact
- Active flag

## Editor:
- Name
- Address
- Contacts
- Tax info
- Notes

---

# 2.2 Vehicles List & Editor

**Route:** `/vehicles`

## Табела:
- Registration number
- Type (Truck/Van/Trailer)
- Capacity (kg / m3)
- Active
- Driver assigned?

## Editor:
- Registration
- Type
- Capacity
- Max load
- Dimensions
- Notes

---

# 2.3 Drivers List & Editor

**Route:** `/drivers`

## Табела:
- Name
- Phone
- License number
- Vehicle assigned
- Active

## Editor:
- First/Last name
- Phone
- License info
- Notes

---

# 2.4 Locations List & Editor

**Route:** `/locations`

## Табела:
- Name
- Country / City
- Address
- Coordinates (opt)
- Active

## Editor:
- Name
- Street / number
- Postal code
- Country
- Coordinates (optional)

---

# 2.5 Carriers List & Editor

**Route:** `/carriers`

## Табела:
- Carrier name
- Contact
- Fleet size
- Active

## Editor:
- Name
- Address
- Billing info
- Contacts

---

# 3. CONFIGURATION & SYSTEM ЕКРАНИ

---

# 3.1 Integration Status View

**Route:** `/system/integration-status`

Приказ статуса:

| Service | Status | Last Sync | Message |
|---------|--------|-----------|---------|
| Tenant | OK/ERR | timestamp | info |
| WMS | OK/ERR | timestamp | info |
| Prati | OK/ERR | timestamp | info |

---

# 3.2 Shadow Data Sync View

**Route:** `/system/shadow-sync`

## Приказ:
- Customers (sync status)
- Vehicles
- Drivers
- Locations

## Акције:
- Manual Sync
- Reset local shadow table
- Compare with master data

---

# 3.3 Audit Log

**Route:** `/system/audit`

## Табела:
- Timestamp
- User
- Action
- Object type
- Object ID
- Description

---

# 4. MOBILE ADAPTATION (implicit support)

## Мобилни приказ:
- Табеле → CardView
- Detail → Fullscreen
- Buttons → Bottom bar
- Filters → Collapsible panel

---

# 5. UI SCREEN SUMMARY TABLE

| Module | Screens |
|--------|---------|
| Transport Management | Orders List, Order Detail, Items, Dispatch Board, Tracking Timeline |
| Master Data | Customers, Vehicles, Drivers, Locations, Carriers |
| System | Integration Status, Shadow Sync, Audit Log |

---

# 6. Закључак

Ова спецификација дефинише:

- све екране у oneTMS,
- све компоненте,
- све форме,
- све табеле,
- све акције,
- све workflow елементе.

Ово служи као директна основа за Cursor AI, који може генерисати потпуни Vaadin UI.
