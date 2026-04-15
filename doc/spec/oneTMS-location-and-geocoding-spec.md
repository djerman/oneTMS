# oneTMS Location & Geocoding Specification

## 1. Увод
Локације су темељ свих операција у TMS-у: routing, dispatch, fleet, order lifecycle и аналитика. Овај документ дефинише модел локација, адреса, зоне, геокодирање, distance matrix и правила интеграције са екстерним сервисима.

## 2. Циљеви модула
- Стандардизована адресна структура за све системе (oneTMS, oneWMS, Prati).
- Геокодирање (lat/lon) ради тачних маршрута.
- Нормализација адреса и зона.
- Distance & time matrix за routing engine.
- Подршка за реалне GPS координате.
- Cursor-friendly архитектура.

## 3. Ентитети

### 3.1 Location
- id
- tenantId
- name
- addressLine1
- addressLine2
- city
- postalCode
- country
- latitude
- longitude
- locationType (WAREHOUSE, CUSTOMER, HUB, OTHER)
- isActive

### 3.2 GeoZone
- id
- tenantId
- name
- polygonPoints (GeoJSON)
- allowedVehicleTypes
- restrictedRules (ADR, temp, tonnage)

### 3.3 DistanceMatrixEntry
- fromLocationId
- toLocationId
- distanceKm
- durationMin
- lastCalculated

## 4. Геокодирање
Подржани провајдери:
- Google Maps Geocoding API
- OpenStreetMap Nominatim (default за SaaS)
- Offline geocoder (будуће проширење)

### 4.1 Геокодирање приликом креирања локације
При снимању нове локације:
1. Normalize address.
2. Attempt geocoding.
3. If success → store lat/lon.
4. If fail → mark location as “manual_geocoding_required”.

## 5. Distance Matrix
Routing Engine користи distance матрицу за планирање.

### 5.1 Освежавање матрице
- при промени локације,
- nightly batch за све парове активних локација,
- само за истог tenant-а.

### 5.2 Стратегије
- direct API calls (за мале тенанте)
- caching (Redis) за веће системе
- future: OSRM локални engine

## 6. Zone Rules
Зоне могу дефинисати:
- забрањене области за возила
- ADR ограничења
- температурне услове
- ограничења висине/дужине

Routing Engine користи зоне током планирања.

## 7. Location API

### POST /api/locations
Креира локацију са геокодирањем.

### GET /api/locations
Листа локација.

### GET /api/locations/{id}
Детаљи локације.

### POST /api/locations/{id}/geocode
Ручно рестартује геокодирање.

### GET /api/locations/distance
Враћа удаљеност између две тачке.

## 8. Интеграција са oneWMS
- WMS warehouse адресе су master локације.
- Outbound order → pickup location по default-у.

## 9. Интеграција са Prati
- GPS координате возила се користе за ETA израчунавање.
- Ако Prati има функцију geofencing, она се мапира на GeoZone.

## 10. Cursor AI правила
- Geocoding service мора бити изолована класа.
- Location мора увек имати tenantId.
- DistanceMatrix service мора бити идемпотентан.
- Зоне се чувају у GeoJSON формату (String).
- Никада не радити geocoding у контролеру.

## 11. Закључак
Ова спецификација даје стабилан темељ за рад routing и dispatch модула, као и за ефикасно управљање локацијама у TMS-у.
