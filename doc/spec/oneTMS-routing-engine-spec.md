# oneTMS Routing Engine Specification

## 1. Увод
Овај документ дефинише домен, алгоритме, API и оперативна правила за Routing Engine у оквиру oneTMS система.

## 2. Циљ Routing Engine-а
Routing Engine има задатак да:
- генерише оптималне руте за транспортне налоге,
- додели возила и возаче,
- минимизује трошкове, време или растојање,
- узме у обзир ограничења (времена, капацитет, доступност, зоне).

## 3. Улазни подаци
### 3.1 Налози
- pickup_location
- delivery_location
- временски прозори
- тип робе / захтеви

### 3.2 Возила
- капацитет
- тип
- доступност
- геолокација (ако постоји интеграција са Prati)

### 3.3 Ограничења
- забрањене зоне
- максимална дужина туре
- driver shift rules

## 4. Алгоритми
Подржани алгоритми:
- Greedy Assignment
- Distance Matrix Routing
- VRP (Vehicle Routing Problem) – Future enhancement
- Time Window Routing – Future enhancement

## 5. Output Structure
Пример:

{
  "routes": [
    {
      "vehicleId": "VH-101",
      "driverId": "DR-09",
      "stops": [
        {"type": "pickup", "orderId": "O-112"},
        {"type": "delivery", "orderId": "O-112"}
      ],
      "distanceKm": 34.5,
      "estimatedTimeMin": 58
    }
  ]
}

## 6. Routing API
### POST /api/routing/plan
Унос налога и параметара рутинга.

### GET /api/routing/{tenantId}/jobs
Преузимање покренутих routing процеса.

## 7. Интеграција са Prati
Ако је доступан tracking:
- користи се актуелна локација возила
- користи се процењено време доласка

## 8. Интеграција са WMS
- узима се временски прозор и доступност термина у магацину.

## 9. Cursor AI правила
- сваки routing алгоритам у посебном сервису.
- API враћа увек детерминистички облик података.
- користити @Transactional(readOnly=true).

