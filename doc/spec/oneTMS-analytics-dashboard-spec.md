# oneTMS — Analytics & Dashboard Specification (Complete)

## 1. Увод
Analytics модул представља централно место за визуелизацију свих оперативних, финансијских и организационих KPI података у TMS систему. Овај документ дефинише:
- које метрике систем прати
- начин обрачуна
- структуру података
- API
- Vaadin UI layout
- интеграције са WMS и Tracking системом
- правила за Cursor AI

## 2. Главни циљеви
1. Приказ кључних индикатора успешности (KPI) за транспортне операције.
2. Прати стање у реалном времену.
3. Пружа историјске и тренд анализе.
4. Подржава multi-tenant архитектуру.
5. Подршка за fleet, руте, трошкове, приходе, KPI возача.
6. Припрема података за BI алате (PowerBI / Grafana).

## 3. KPI групе

### 3.1 Оперативни KPI
- Број испорука (дан/седмица/месец)
- Проценат успешних испорука
- Време преузимања / време испоруке
- Просечно кашњење
- Failed delivery ratio
- Време задржавања (waiting time)

### 3.2 Финансијски KPI
- Приход по клијенту
- Приход по возачу
- Просечан приход по рути
- Трошкови горива / toll-а / parking-а
- Профитабилност руте
- Invoice Aging

### 3.3 Рутни KPI
- Km по испоруци
- Време вожње
- Оптерећење возила (capacity utilization)
- ETA тачност
- Route Optimization Score

### 3.4 Возачки KPI
- Остварене руте
- Fuel efficiency score
- Delivery success score
- Behavior flags (braking, speeding — ако Tracking систем подржава)

---

## 4. Подаци и модели

### 4.1 AggregatedDailyStats
- date
- tenantId
- totalDeliveries
- failedDeliveries
- avgDelay
- totalDistance
- revenue
- cost
- profit

### 4.2 RealTimeStats
- activeRoutes
- driversOnline
- avgETADeviation
- vehiclesInMotion
- temperatureAlerts (ако tracking има сензоре)

### 4.3 FleetUtilization
- vehicleId
- kmToday
- loadUtilization
- idleTime

### 4.4 RevenueBreakdown
- byClient
- byDriver
- byRoute

---

## 5. Извор података

Analytics модул повлачи податке из:

1. **oneTMS Dispatch Engine**
2. **oneTMS Order Lifecycle**
3. **oneTMS Invoicing**
4. **Fleet Tracking систем (Prati)** — GPS, telemetriја
5. **oneWMS (преузимање/утовар)** — тежина, количине
6. **Billing & Costing**

Коришћење Event Streaming-а:
- Kafka / RabbitMQ
- Async worker који агрегира и пише у аналитичку таблицу

---

## 6. Обрачун KPI

### Пример: Delivery Success Rate
```
successRate = deliveredCount / totalDeliveries
```

### Пример: Fleet Utilization
```
utilization = actualLoadWeight / maxVehicleCapacity
```

### Пример: ETA Accuracy
```
etaDeviation = abs(actualArrival - estimatedArrival)
```

### Пример: Profitability
```
profit = revenue - cost
```

---

## 7. Базне табеле за Analytics (TimescaleDB препоручен)

1. **tms_analytics_daily**
2. **tms_analytics_realtime**
3. **tms_analytics_fleet**
4. **tms_kpi_driver**
5. **tms_kpi_route**

---

## 8. REST API спецификација

```yaml
/analytics/summary:
  get:
    summary: Daily summary KPI

/analytics/realtime:
  get:
    summary: Current operational status

/analytics/client/{clientId}:
  get:
    summary: Revenue and performance by client

/analytics/driver/{driverId}:
  get:
    summary: Driver KPI

/analytics/route/{routeId}:
  get:
    summary: Route analytics
```

---

## 9. Vaadin UI Layout

### 9.1 Dashboard — Main Screen
Cards:
- Deliveries Today  
- Success Rate  
- Avg ETA Deviation  
- Profit (Today / Month)  
- Active Routes  
- Vehicles in Motion  

### 9.2 Fleet Dashboard
- Табела за возила  
- km today  
- utilization  
- fuel efficiency  

### 9.3 Finance Dashboard
- приход по клијенту  
- trend по месецима  
- aging invoices  

### 9.4 Driver KPI View
- score  
- deliveries  
- success rate  
- incidents  

---

## 10. Integration with Prati (Tracking)
Ако Prati шаље telemetriју:
- speed alerts  
- braking  
- geofencing  
- fuel consumption  

Сви подаци улазе у Analytics engine.

---

## 11. Cursor AI правила
- сва агрегирања у backend сервису  
- UI генерисати из template секција (cards + charts)  
- API мора бити flatten модели без дубоке хијерархије  
- сви KPI преко посебних сервис класа:  
  - DriverKpiService  
  - RouteKpiService  
  - FleetKpiService  
  - FinanceKpiService  

---

## 12. Валидација и безбедност
- сваки KPI мора бити ограничен tenantId-ом  
- финансијски подаци не смеју ићи у realtime stream  
- rate limiting API endpoint-а  

---

## 13. Будућа проширења
- AI anomaly detection  
- predictive ETA  
- оптимизација базе на Timescale continuous aggregates  
- ML scoring за ризична понашања возача  

---

## 14. Закључак
Ова спецификација дефинише потпуно функционалан и производно спреман Analytics модул који:
- агрегира податке у реалном времену  
- израчунава KPI  
- обезбеђује Vaadin приказ  
- повезује три кључна система: oneWMS + oneTMS + Prati  
- даје платформу за модеран SaaS аналитички систем
