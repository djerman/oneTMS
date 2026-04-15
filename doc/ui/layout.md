# oneTMS — UI Layout Specification (`layout.md`)

Овај документ дефинише комплетан **layout систем** за oneTMS Vaadin апликацију. 
Layout представља темељ визуелне структуре и понашања апликације и јединствен је за целу LOGISTIK платформу.

---

# 1. Основни UI каркас: AppLayout

Све странице у oneTMS користе **Vaadin AppLayout** са три главне зоне:

```
+-------------------------------------------------------------+
|  HEADER (global actions, user menu, tenant switch)          |
+----------------------+--------------------------------------+
|      SIDEBAR         |         MAIN CONTENT AREA            |
| (navigation tree)    | (views, forms, tables, workflows)    |
|                      |                                      |
+----------------------+--------------------------------------+
```

---

# 2. Header (горња трака)

Header је **фиксан** и садржи:

- LOGISTIK logo / системски модул (oneTMS)
- Breadcrumb или Page Title
- Global search (опционо)
- Notification icon
- User avatar + menu (profile, logout)
- Tenant selector (само ако је корисник multi-tenant администратор)

## Компоненте у header-у:
- `H2` за наслов странице
- `HorizontalLayout` за акције
- Контекстуални toolbar (само у detail view-овима)

---

# 3. Sidebar Navigation

Sidebar је вертикална навигација са подржаним секцијама и иконицама.

## Структура sidebar-а:

```
Transport Management
  • Transport Orders
  • Dispatch Board
  • Shipments (V2)
  • Routes
  • Tracking Timeline

Master Data
  • Customers
  • Vehicles
  • Drivers
  • Locations
  • Carriers

System
  • Integration Status
  • Audit Log
  • Shadow Data Sync
```

## Напомене:
- Свака ставка позива `@Route` view.
- Sidebar садржи исту ширину у свим апликацијама.
- Mobile режим → sidebar се склања у drawer.

---

# 4. Content Layout (MAIN AREA)

Главни садржај користи следеће layout патерне:

## 4.1. Table-first Layout (за листе)
```
Page Title + Toolbar
Filter Bar
DataGrid (responsive)
Pagination
```

## 4.2. Master-Detail Split Layout
Десна страна отвара `<DetailForm>` када корисник селектује ред.

```
+--------------------+---------------------------+
|    TABLE VIEW      |       DETAIL FORM         |
| (list of orders)   | (edit, assign vehicle…)   |
+--------------------+---------------------------+
```

## 4.3. Card Layout (на мобилном или опционално)
Користи се за:
- transport order preview
- tracking events
- shipment info

## 4.4. Workflow Layout
Користи `VerticalLayout` мод са фазама приказаним као:

```
Created → Planned → Dispatched → In Transit → Delivered
```

---

# 5. Toolbar (Context Actions)

Сваки list view има toolbar са типичним акцијама:

- **New** (креира нови објекат)
- **Edit** (активно ако је изабран ред)
- **Delete** (уз потврду)
- **Refresh**
- **Bulk actions** (optionally)

Detail view toolbar:

- **Save**
- **Cancel**
- **Assign Vehicle** (ако је TransportOrder)
- **Add Item** (ако је Items list)
- **Tracking View** (shortcut)

---

# 6. Responsive Rules

## Desktop:
- Sidebar увек видљив
- Master-Detail Split
- 3–4 колоне у формама

## Tablet:
- Sidebar collapse
- Detail отвара нови екран
- 2 колоне у формама

## Mobile:
- Sidebar drawer
- Table → Card view
- 1 колона у формама

---

# 7. Shared Components Usage

Следеће компоненте су стандард у oneTMS:

- `LButtonPrimary`, `LButtonSecondary`
- `LCard`
- `LFormSection`
- `StatusPill`
- `TrackingTimeline`
- `VehicleChip`, `DriverChip`
- `LookupField` (customer/vehicle/driver/location)

---

# 8. Layout Examples

## Transport Orders List
```
Header: "Transport Orders"
Toolbar: [New] [Refresh] [Export]
Filter Bar: Customer, Status, Date Range
DataGrid: columns → OrderNumber, Customer, Status, Pickup, Delivery, Vehicle, Driver
```

## Transport Order Detail
```
Left: Items table
Right: Form (Customer, Addresses, Times, Vehicle, Driver)
Bottom: Timeline button
```

## Dispatch Board
Grid-based:
- left: unassigned orders
- right: available vehicles/drivers
- drag & drop assignment (V2 option)
```

---

# 9. Technical Guidelines

- Сваки view наследи `BaseView` који дефинише title + layout scaffolding.
- Сви layout-и користе `theme.md` spacing и боје.
- Не користити inline стилове – само theme variables.
- Forms користе Binder + validation + section titles.
- Сви DataGrid-и морају користити unified column templates.

---

# 10. Закључак

Овај документ дефинише:

- структуру странице,
- навигацију,
- sidebar,
- master-detail моделе,
- toolbar правила,
- responsive понашање.

Layout је стабилан и остаће исти чак и када систем добије 30+ ентитета.

Ово је temelj за screens.md, workflow.md и компоненцијски систем.
