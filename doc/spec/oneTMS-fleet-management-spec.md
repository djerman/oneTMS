# oneTMS Fleet Management Specification

## 1. Увод
Овај документ дефинише управљање возилима, возачима, капацитетима, ограничењима и свим ресурсима потребним за оперативни рад TMS-а. Fleet Management је основа за routing, dispatch и праћење реализације транспортних налога.

## 2. Основни циљеви Fleet модула
- Управљање возилима (vehicle registry)
- Управљање типовима возила и капацитетима
- Управљање возачима и њиховом доступношћу
- Управљање правилима и ограничењима (ADR, temperature, zones)
- Интеграција са Prati системом (позиције возила)
- Подршка за routing и dispatch модуле

## 3. Ентитети

### 3.1 Vehicle
Полиња:
- id
- tenantId
- registrationNumber
- vehicleTypeId
- capacityKg
- capacityVolume
- isActive
- gpsTrackingId (external reference)

### 3.2 VehicleType
- id
- name
- description
- supportsADR
- supportsCooling
- maxWeight
- maxVolume

### 3.3 Driver
- id
- tenantId
- fullName
- phone
- licenseTypes
- active
- assignedVehicleId (optional)

### 3.4 DriverShift
- driverId
- shiftStart
- shiftEnd
- mandatoryBreaks
- maxHoursPerDay

### 3.5 VehicleMaintenance
- vehicleId
- maintenanceDate
- type
- notes
- nextDueDate

## 4. Правила доступности возила

### 4.1 Возило је „AVAILABLE“ ако:
- активно је (`isActive=true`)
- није у сервису (maintenance)
- није додељено већ постојећој тури
- има капацитет адекватан за налоге

### 4.2 Возач је „AVAILABLE“ ако:
- у активној смени
- није већ на тури
- испуњава услове (ADR, license type)

## 5. Интеграција са Routing Engine
Routing Engine користи Vehicle + Driver податке за:
- избор најбољег возила за туре
- проверу ограничења (capacity, ADR)
- процену ETA ако Prati даје GPS feed

## 6. Интеграција са Dispatch модулом
Dispatch приказује:
- возна стања (free, assigned, en route)
- реално време локације (Prati)
- доступне возаче

## 7. Fleet API

### GET /api/fleet/vehicles
Листа возила.

### POST /api/fleet/vehicles
Креирање возила.

### GET /api/fleet/vehicles/{id}
Детаљи возила.

### POST /api/fleet/vehicles/{id}/maintenance
Пријава сервисирања.

### GET /api/fleet/drivers
Листа возача.

### POST /api/fleet/drivers
Креирање возача.

## 8. Интеграција са Prati (Tracking)
- `gpsTrackingId` користи се за повезивање са локацијама.
- Prati периодично шаље координате у oneTMS.
- Fleet модул складишти последњу познату локацију.

## 9. Cursor AI правила
- Vehicle, Driver и Maintenance морају бити засебни модули.
- Све операције морају садржати tenantId.
- DTO никад не сме да носи осетљиве податке о возачима.
- Service слој мора имати `validateAvailability()` методе.

## 10. Закључак
Fleet модул обезбеђује основу за планирање, диспечирање и реализацију тура. Он је кључни део TMS-а и мора бити доследно имплементиран у складу са овом спецификацијом.
