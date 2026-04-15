# OneTMS API Detailed Specification — `oneTMS-api-detailed.md`

Овај документ дефинише све REST API ендпоинте за oneTMS систем.  
API је дизајниран као чист, resource-oriented, стабилан и усклађен са потребама Cursor AI код-генерације.

Сваки ендпоинт садржи:

- Purpose  
- Method  
- Path  
- Query params / Path params  
- Request body  
- Response body  
- Error codes  
- Authorization rule  

---

# 1. Transport Order API

## 1.1 Create Transport Order
**Method:** POST  
**Path:** `/api/orders`

### Request:
```
{
  "customerId": 1001,
  "pickupLocationId": 501,
  "deliveryLocationId": 502,
  "plannedPickupAt": "2025-01-10T09:00:00Z",
  "plannedDeliveryAt": "2025-01-10T15:00:00Z",
  "items": [
    { "description": "Palette", "quantity": 10 }
  ]
}
```

### Response:
```
{
  "id": 2001,
  "orderNumber": "TMS-2025-0001",
  "status": "created"
}
```

### Errors:
- 400: invalid_request  
- 404: customer_not_found  
- 404: location_not_found  

---

## 1.2 Get Order by ID
**Method:** GET  
**Path:** `/api/orders/{id}`

### Response:
```
{
  "id": 2001,
  "customer": { ... },
  "pickupLocation": { ... },
  "deliveryLocation": { ... },
  "status": "planned",
  "items": [ ... ],
  "assignment": { ... },
  "routePlan": { ... }
}
```

### Errors:
- 404: order_not_found

---

## 1.3 Search Orders
**Method:** GET  
**Path:** `/api/orders`

### Query params:
- `status`  
- `customerId`  
- `dateFrom`  
- `dateTo`  

### Response:
```
[
  { "id": 1, "orderNumber": "...", "status": "...", ... }
]
```

---

## 1.4 Update Order (only before dispatch)
**Method:** PUT  
**Path:** `/api/orders/{id}`

### Rules:
- дозвољено само ако је статус `created` или `planned`  

---

## 1.5 Cancel Order
**Method:** POST  
**Path:** `/api/orders/{id}/cancel`

### Response:
```
{ "status": "cancelled" }
```

### Errors:
- 409: status_transition_forbidden  

---

# 2. Order Item API

## 2.1 Add Item
**Method:** POST  
**Path:** `/api/orders/{orderId}/items`

### Request:
```
{ "description": "Box", "quantity": 20 }
```

---

## 2.2 Remove Item
**Method:** DELETE  
**Path:** `/api/orders/{orderId}/items/{itemId}`

---

# 3. Assignment API (Vehicle + Driver)

## 3.1 Assign
**Method:** POST  
**Path:** `/api/orders/{orderId}/assign`

### Request:
```
{
  "vehicleId": 3001,
  "driverId": 4001
}
```

### Errors:
- 409: vehicle_not_available  
- 409: driver_not_available  
- 409: assignment_exists  

---

## 3.2 Remove Assignment
**Method:** DELETE  
**Path:** `/api/orders/{orderId}/assign`

---

# 4. Status Transition API

## 4.1 Set Status
**Method:** POST  
**Path:** `/api/orders/{id}/status`

### Request:
```
{ "status": "dispatched" }
```

### Errors:
- 409: status_transition_forbidden  

---

# 5. Route Plan API

## 5.1 Create Route Plan  
**Method:** POST  
**Path:** `/api/orders/{orderId}/route`

### Request:
```
{
  "stops": [
    { "locationId": 501, "type": "pickup", "sequence": 1 },
    { "locationId": 502, "type": "delivery", "sequence": 2 }
  ]
}
```

---

## 5.2 Add Stop  
**Method:** POST  
**Path:** `/api/routes/{routePlanId}/stops`

---

## 5.3 Update Stop  
**Method:** PUT  
**Path:** `/api/routes/{routePlanId}/stops/{stopId}`

---

## 5.4 Delete Stop  
**Method:** DELETE  
**Path:** `/api/routes/{routePlanId}/stops/{stopId}`

---

# 6. Tracking API (from Prati System)

## 6.1 Receive Tracking Event
**Method:** POST  
**Path:** `/api/tracking`

### Request:
```
{
  "vehicleId": 3001,
  "timestamp": "2025-01-10T11:32:00Z",
  "latitude": 44.8123,
  "longitude": 20.4615
}
```

System behavior:
- ако је order.status = dispatched → прелаз у in_transit  
- ако је локација близу delivery → креира delivery_event  

---

# 7. KPI API

## 7.1 Generate KPI for Order
**Method:** POST  
**Path:** `/api/orders/{id}/kpi`

### Response:
```
{
  "orderId": 2001,
  "pickupPunctuality": "minor_delay",
  "deliveryPunctuality": "on_time",
  "routeDeviation": 3.1
}
```

---

# 8. Customer API

## CRUD:
- GET `/api/customers`
- GET `/api/customers/{id}`
- POST `/api/customers`
- PUT `/api/customers/{id}`
- DELETE `/api/customers/{id}` (soft delete)

---

# 9. Location API

## CRUD:
- GET `/api/locations`
- POST `/api/locations`
- PUT `/api/locations/{id}`
- DELETE `/api/locations/{id}`

---

# 10. Vehicle API

## CRUD:
- GET `/api/vehicles`
- POST `/api/vehicles`
- PUT `/api/vehicles/{id}`
- DELETE `/api/vehicles/{id}`

## Availability:
- POST `/api/vehicles/{id}/availability`

---

# 11. Driver API

## CRUD:
- GET `/api/drivers`
- POST `/api/drivers`
- PUT `/api/drivers/{id}`
- DELETE `/api/drivers/{id}`

## Availability:
- POST `/api/drivers/{id}/availability`

---

# 12. Integration API

## 12.1 Sync WMS Shipment → TMS Order
**Method:** POST  
**Path:** `/api/integration/wms/shipment`

### Request:
```
{
  "shipmentId": "WMS-1001",
  "customerId": 1001,
  "pickupLocationId": 501,
  "deliveryLocationId": 502,
  "items": [
    { "description": "Palette", "quantity": 10 }
  ]
}
```

---

## 12.2 Sync Tenant Data
**Method:** POST  
**Path:** `/api/integration/tenant/sync`

---

# 13. Error Response Model

Сви API-ји враћају унификован формат:

```
{
  "error": "status_transition_forbidden",
  "message": "Cannot transition from planned to delivered"
}
```

---

# 14. Authorization Rules

| Endpoint | Role |
|---------|------|
| /api/orders/** | USER |
| /api/customers/** | ADMIN |
| /api/vehicles/** | ADMIN |
| /api/drivers/** | ADMIN |
| /api/integration/** | SYSTEM |

---

# 15. Закључак

Ово је комплетна спецификација API-ја за oneTMS и служи као главни ресурс за:

- Cursor AI код-генерацију  
- backend развој  
- UI развој  
- mobile развој  
- интеграције  

Следећи документ који треба да се креира је:  
👉 `oneTMS-vaadin-ui.md` — спецификација свих екрана.
