# OneTMS Mobile UI Specification — `oneTMS-mobile-ui.md`

Овај документ дефинише мобилну апликацију oneTMS за возаче, диспечере и партнерске превознике. 
Намењен је Android-у као примарној платформи, са архитектуром која омогућава и каснији iOS развој.

Апликација је дизајнирана да буде:
- минималистичка
- глатка у раду
- офлајн спремна
- потпуно интегрисана са oneTMS и Prati системом
- погодна за Cursor AI генерисање

---

# 1. Главни корисници мобилне апликације

## 1.1 Возачи
Функције за возаче:
- преглед додељених налога 
- приказ руте 
- старт/стоп транспортне операције 
- снимање GPS података 
- потврда преузимања/испоруке 
- фотографисање документације 
- offline caching 

---

# 2. Техничке напомене за Cursor AI

## 2.1 Архитектура
- Kotlin 
- Jetpack Compose UI 
- Retrofit за API 
- Room DB за offline cache 
- WorkManager за background sync 
- Map интеграција (Leaflet/Mapbox wrapper)

---

# 3. Главна структура екрана

Наведени су свеобухватни екрани апликације.

---

# 4. Login & Authentication

## Screen: LoginScreen  
**Purpose:** Пријава возача/диспечера

### Components:
- TextField username 
- PasswordField password 
- Button Login 
- Error label 

### API:
POST `/api/auth/login`

### Success:
- store JWT token 
- navigate to HomeScreen 

---

# 5. Home Screen (Driver Dashboard)

## Screen: HomeScreen  
**Purpose:** приказ активних налога возача

### Components:
- List of Assigned Orders
  - orderNumber 
  - pickup → delivery 
  - plannedPickupAt 
  - status chip 
- Refresh button 
- Menu → Profile, Settings, Logout 

### Actions:
- Tap order → navigate to OrderDetailsScreen 

### API:
GET `/api/driver/orders/active`

---

# 6. Order Details Screen

## Screen: OrderDetailsScreen  
**Route:** `/mobile/orders/{id}` 

### Components:
- Card: Summary 
  - customer 
  - pickup/delivery 
  - times 
- RouteMapPreview 
- Buttons:
  - Start Transport 
  - Pickup Confirm 
  - Delivery Confirm 
  - Upload Document 
  - Report Issue 

### API:
GET `/api/orders/{id}` 

---

# 7. Route Navigation Screen

## Screen: RouteNavigationScreen  
**Purpose:** приказ целе руте

### Components:
- Map with polyline 
- Next stop card 
- ETA 
- Button: Report Delay 
- Button: Arrived at Stop 

### Behavior:
- On arrival → POST tracking event 

### API:
POST `/api/tracking`

---

# 8. Pickup Confirmation

## Screen: PickupScreen

### Components:
- Order summary 
- Photo capture (optional) 
- Signature pad (optional) 
- Button: Confirm Pickup 

### API:
POST `/api/orders/{id}/status`
```
{ "status": "in_transit" }
```

---

# 9. Delivery Confirmation

## Screen: DeliveryScreen

### Components:
- Order summary 
- Photo capture 
- Signature pad 
- Notes input 
- Button: Confirm Delivery 

### API:
POST `/api/orders/{id}/status`
```
{ "status": "delivered" }
```

---

# 10. Upload Documents

## Screen: DocumentUploadScreen

### Components:
- CameraButton 
- GalleryButton 
- UploadedDocumentsList 

### API:
POST `/api/orders/{id}/documents`

---

# 11. Problems & Exceptions

## Screen: IssueReportScreen

### Components:
- Dropdown (reason)
  - traffic_jam
  - vehicle_breakdown
  - customer_not_available
  - other
- Notes input 
- Photo upload 
- Button: Submit 

### API:
POST `/api/orders/{id}/events`
```
{ "eventType": "issue_reported", "details": "..." }
```

---

# 12. Offline Mode

## Rules:
- Cache last 20 orders 
- Cache last 200 tracking events 
- Sync queue for:
  - tracking events 
  - delivery confirmations 
  - uploaded documents 

When reconnect:
- automatic sync using WorkManager

---

# 13. Tracking (background service)

## Behavior:
- send GPS event every 30–60 seconds 
- store local if offline 
- guarantee ordering via timestamp 

### API:
POST `/api/tracking`

---

# 14. Settings Screen

## Screen: SettingsScreen  
**Features:**
- toggle dark mode 
- GPS accuracy level 
- Sync now button 
- About 

---

# 15. App Navigation Map

```
Login →
Home →
  OrderDetails →
    RouteNavigation →
    Pickup →
    Delivery →
    DocumentUpload →
    IssueReport
Settings
Profile
```

---

# 16. UI Styling Rules

- Large touch targets 
- Minimal text 
- High contrast 
- Large buttons for in-vehicle use 
- Avoid multi-step dialogs 

---

# 17. Закључак

Ово је потпуна мобилна спецификација за oneTMS, намењена:

- Cursor AI код-генерацији 
- Backend тимовима за API усаглашавање 
- Мобилним програмерима за имплементацију 
- QA за писање сценарија 

Следећи документ: 
👉 `oneTMS-integration-spec.md` (детаљна правила за интеграције: WMS, Prati, Tenant).
