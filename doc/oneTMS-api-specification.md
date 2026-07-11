# oneTMS — API спецификација (MVP)

> **Статус:** `reference / pre-alignment`
> **Канонски parent:** [../docs/plan/03_ONETMS_MASTER_PLAN.md](../docs/plan/03_ONETMS_MASTER_PLAN.md)
> **Напомена:** ова спецификација је draft/API input. Коначни API contract треба дефинисати у `oneTMS/docs/plan/03_02_TMS_API_CONTRACT_PLAN.md`.

## 1. Циљ фазе
Ова фаза дефинише комплетан REST API за oneTMS систем, укључујући:
- транспортне налоге,
- ставке налога,
- возила,
- возаче,
- праћење (tracking events),
- догађаје налога (order events),
- OpenAPI YAML спецификацију.

Овај документ служи као основ за имплементацију backend-а и за Cursor AI код-генерацију.

---

# 2. API Спецификација (REST)

## 2.1 Transport Orders

### 2.1.1 Креирање транспортног налога  
**POST** `/api/transport-orders`

**Request**
```json
{
  "orderNumber": "ORD123456",
  "pickupAddress": "Адреса преузимања",
  "deliveryAddress": "Адреса испоруке",
  "pickupTimePlanned": "2025-12-31T10:00:00Z",
  "deliveryTimePlanned": "2025-12-31T14:00:00Z"
}
```

**Response**
```json
{
  "id": "UUID",
  "orderNumber": "ORD123456",
  "status": "CREATED",
  "createdAt": "2025-12-30T12:00:00Z"
}
```

---

### 2.1.2 Добијање транспортног налога  
**GET** `/api/transport-orders/{id}`

**Response**
```json
{
  "id": "UUID",
  "orderNumber": "ORD123456",
  "pickupAddress": "Адреса преузимања",
  "deliveryAddress": "Адреса испоруке",
  "status": "PLANNED",
  "vehicleId": "UUID",
  "driverId": "UUID",
  "routeId": "UUID"
}
```

---

### 2.1.3 Ажурирање транспортног налога  
**PUT** `/api/transport-orders/{id}`

**Request**
```json
{
  "status": "DISPATCHED",
  "vehicleId": "UUID",
  "driverId": "UUID",
  "routeId": "UUID"
}
```

**Response**
```json
{
  "id": "UUID",
  "status": "DISPATCHED",
  "updatedAt": "2025-12-31T10:30:00Z"
}
```

---

## 2.2 Transport Order Items

### 2.2.1 Додавање ставке  
**POST** `/api/transport-orders/{orderId}/items`

**Request**
```json
{
  "description": "Палета са робом",
  "weightKg": 120,
  "volumeM3": 1.2,
  "barcode": "123456789012"
}
```

**Response**
```json
{
  "id": "UUID",
  "orderId": "UUID",
  "description": "Палета са робом",
  "weightKg": 120,
  "volumeM3": 1.2,
  "barcode": "123456789012"
}
```

---

# 2.3 Vehicles (Возила)

### 2.3.1 Додавање возила  
**POST** `/api/vehicles`

**Request**
```json
{
  "registrationNumber": "BG1234AB",
  "type": "TRUCK",
  "capacityKg": 2000,
  "capacityM3": 15
}
```

**Response**
```json
{
  "id": "UUID",
  "registrationNumber": "BG1234AB",
  "type": "TRUCK",
  "capacityKg": 2000,
  "capacityM3": 15,
  "active": true
}
```

---

# 2.4 Drivers (Возачи)

### 2.4.1 Додавање возача  
**POST** `/api/drivers`

**Request**
```json
{
  "firstName": "Јован",
  "lastName": "Петровић",
  "phoneNumber": "0612345678",
  "licenseNumber": "B12345678"
}
```

**Response**
```json
{
  "id": "UUID",
  "firstName": "Јован",
  "lastName": "Петровић",
  "phoneNumber": "0612345678",
  "licenseNumber": "B12345678",
  "active": true
}
```

---

# 2.5 Tracking Events

### 2.5.1 Додавање tracking event-а  
**POST** `/api/tracking-events`

**Request**
```json
{
  "orderId": "UUID",
  "vehicleId": "UUID",
  "timestamp": "2025-12-31T10:00:00Z",
  "latitude": 44.8176,
  "longitude": 20.4633,
  "speed": 80,
  "eventType": "GPS"
}
```

---

# 2.6 Order Events

### 2.6.1 Додавање order event-а  
**POST** `/api/order-events`

**Request**
```json
{
  "orderId": "UUID",
  "type": "DISPATCHED",
  "message": "Налог је додељен возачу и возилу"
}
```

---

# 3. OpenAPI YAML спецификација

```yaml
openapi: 3.0.0
info:
  title: oneTMS API
  version: 1.0.0
  description: API спецификација за oneTMS

paths:
  /api/transport-orders:
    post:
      summary: Креирање новог транспортног налога
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                orderNumber:
                  type: string
                pickupAddress:
                  type: string
                deliveryAddress:
                  type: string
                pickupTimePlanned:
                  type: string
                  format: date-time
                deliveryTimePlanned:
                  type: string
                  format: date-time
      responses:
        "200":
          description: Успешно креиран налог
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: string
                  orderNumber:
                    type: string
                  status:
                    type: string

  /api/transport-orders/{id}:
    get:
      summary: Преузимање транспортног налога
      parameters:
        - in: path
          name: id
          schema:
            type: string
      responses:
        "200":
          description: Враћа детаље налога
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/TransportOrder"

components:
  schemas:
    TransportOrder:
      type: object
      properties:
        id:
          type: string
        orderNumber:
          type: string
        status:
          type: string
```

---

Крај документа — Фаза 2 API спецификација (верзија 1.0)
