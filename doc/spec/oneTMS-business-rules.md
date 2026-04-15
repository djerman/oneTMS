
# OneTMS Business Rules — `oneTMS-business-rules.md`

Овај документ описује све кључне пословне процесе, правила, ограничења и workflow логике неопходне да Cursor AI може да генерише потпуно функционалан TMS систем.  
Правила су прилагођена LOGISTIK платформи (oneWMS + oneTMS + Prati + Tenant).

---

# 1. Основни концепт транспорта у oneTMS

## 1.1 Главни објекат: Transport Order
TransportOrder представља централни ентитет TMS-а.  
Свака пошиљка (shipment) или транспортни налог садржи:

- клијента (Customer)
- места преузимања (pickup location)
- места испоруке (delivery location)
- листу ставки (TransportOrderItem)
- планиране датуме (pickup/delivery)
- статус
- додељено возило (Assignment)
- додељеног возача (Assignment)
- руту (RoutePlan + RouteStop)
- интеграционе линкове (WMS, Prati)

---

# 2. Правила статусних транзиција

Статус пошиљке мора бити један од:

```
created
planned
dispatched
in_transit
delivered
closed
cancelled
```

## 2.1 Дозвољене транзиције

```
created → planned
planned → dispatched
dispatched → in_transit
in_transit → delivered
delivered → closed
ANY → cancelled
```

## 2.2 Блокаде транзиција
- није могуће ући у `dispatched` без додељеног возила и возача.
- није могуће ући у `in_transit` без прве GPS локације уласка у транспорт.
- `closed` може само ако су сви документи достављени и KPIs уписани.

---

# 3. Правила за Assignment (возач + возило)

## 3.1 Услов за креирање Assignment-а
- возило мора бити активно (`active = true`)
- возач мора бити активан
- возач и возило морају бити из истог carrier-а (ако carrier већ није TMS owner)
- возило мора бити „available“ у датом временском опсегу
- возач мора бити „available“ у датом временском опсегу

## 3.2 Један Assignment по TransportOrder-у
TransportOrder може имати само једног активног assignment-а.

---

# 4. Route Planning — правила

## 4.1 RoutePlan садржи више RouteStop елемената

RouteStop садржи:
- тип станице: `pickup`, `delivery`, `break`, `custom`
- редослед (sequence)
- локацију
- очекивано време доласка
- стварно време доласка (филује се из Prati GPS-а)

## 4.2 Правила валидности руте
- рута мора имати минимум 2 стајалишта
- прво стајалиште мора бити pickup
- последње стајалиште мора бити delivery
- sequence мора бити јединствен и растући

---

# 5. Веза са oneWMS системом (warehouse)

## 5.1 WMS производи TransportOrderItem
Када се налог креира из WMS-а:

```
TransportOrderItem.quantity = ShipmentItem.quantity
```

## 5.2 Забрана разилажења података
- ако WMS измени shipment количину → oneTMS ради sync и уписује у TransportOrderItem
- ако TMS измени количину → **не сме** се послати у WMS

TMS је „read-only“ за податке који долазе из WMS-а.

---

# 6. Веза са Prati системом (vehicle tracking)

## 6.1 TrackingEvent се креира автоматски
Сваки GPS event који стигне:
- везује се за Assignment (vehicle_id)
- ако је налог у статусу `dispatched` → иде у `in_transit`
- ако је локација близу delivery_location → систем креира event `arrival_notification`

## 6.2 Завршетак испоруке
Када возач потврди испоруку у мобилној апликацији Prati-а:

```
TransportOrder.status = delivered
```

---

# 7. Диспечинг правила

## 7.1 Диспечинг може бити ручни или аутоматски

### Ручни:
- оператор бира возило
- оператор бира возача
- систем проверава валидност

### Аутоматски (ако се имплементира у каснијој фази):
- систем бира возило по капацитету
- систем бира возача по availability-у
- систем бира оптималну руту преко external API (Google, GraphHopper)

## 7.2 Забрана доделе
Assignment се не може креирати ако су:
- возач на одмору
- возило на сервису
- prelazi дозволjen threshold од радних сати

---

# 8. KPI правила

Мере се следеће метрике:

- pick-up punctuality  
- delivery punctuality  
- route deviation %  
- idle time  
- total drive time  
- fuel usage (ако Prati шаље податке)

KPI правилник:

```
delay = actual_time - planned_time
status:
  < 5 min → on_time
  < 20 min → minor_delay
  >= 20 min → major_delay
```

---

# 9. Error-handling правила

Сваки API мора враћати следеће кодове:

- `400` → invalid data  
- `404` → not found  
- `409` → conflicting state (пример: forbidden статусна транзиција)  
- `422` → validation error  
- `500` → unexpected error  

Пример:

```
409: cannot_assign_vehicle_not_available
409: status_transition_forbidden
422: route_invalid
```

---

# 10. Workflow: животни циклус TransportOrder-а

1. **Креирање**
   - систем генерише order_number
   - статус = `created`

2. **Планирање**
   - оператор уноси руту
   - уноси временске процене
   - статус → `planned`

3. **Диспечинг**
   - додељује се vehicle + driver
   - статус → `dispatched`

4. **У транзиту**
   - Prati шаље GPS event
   - статус → `in_transit`

5. **Испорука**
   - потврда у мобилној апликацији
   - статус → `delivered`

6. **Затварање**
   - генерише KPI запис
   - статус → `closed`

---

# 11. Shadow Sync правила (WMS + Prati + Tenant)

Shadow табеле се користе да би се избегли конфликтни подаци из више система.

Сваки shadow ред садржи:

```
source_id
sync_hash
updated_at
is_active
```

Правила:

- master систем је увек Tenant service  
- WMS и Prati подаци се рефенцирају преко source_id  
- синхронизација никад не сме брисати редове → само деактивирати (`is_active = false`)

---

# 12. Business Validation правила

## 12.1 TransportOrder не може бити креиран ако:
- клиент не постоји
- локације не постоје
- pickup и delivery су исте адресе

## 12.2 Не може се обрисати налог ако:
- има assignment
- има tracking event
- статус није `created` или `cancelled`

---

# 13. Закључак

Ово је комплетан пословни модел TMS-а који Cursor може директно да користи за:

- генерисање ентитета
- грађење service логике
- креирање контролера
- креирање Vaadin UI екрана
- интеграцију са WMS и Prati системима
- креирање workflow-а

Следећи документ биће **oneTMS-api-detailed.md** — детаљни опис свих API endpoint-а.

