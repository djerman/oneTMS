# oneTMS — Notifications & Webhooks Specification (Complete)

## 1. Увод
Модул Notifications & Webhooks обезбеђује све механизме комуникације система oneTMS према:
- корисницима (email, mobile push),
- другим системима (webhooks, API callbacks),
- интеграционим сервисима (ERP, WMS, Tracking).

Ово је централни event-driven комуникациони модул који реагује на доменске догађаје (Order Created, Driver Assigned, Invoice Finalized итд.) и прослеђује релевантне информације правим каналима.

---

## 2. Основни циљеви
1. Подршка за више канала нотификација (email, push, SMS* ако се дода).
2. Подршка за webhooks (JSON event payloads).
3. Конфигурисање правила нотификација по тенанту.
4. Потврда пријема (acknowledgement) за webhooks.
5. Сигурност — HMAC потписивање payload-а.
6. Queue механизам за поуздану испоруку (RabbitMQ / Kafka).
7. Интеграција са mobile Android клијентом.
8. Интеграција са external SaaS системима.

---

## 3. Типови нотификација

### 3.1 Email нотификације
- Order created 
- Driver assigned 
- Pickup completed 
- Delivery completed 
- Failed delivery 
- Invoice finalized 
- Invoice sent 

### 3.2 Push Notifications (мобилна апликација)
- нови посао за возача 
- промена руте 
- промена распореда 
- хитна обавештења (delay, traffic issue)

### 3.3 Webhooks
- order.created 
- order.updated 
- order.delivered 
- order.failed 
- dispatch.driverAssigned 
- fleet.vehicleStatusChanged 
- invoice.finalized 

Payload се увек шаље као JSON.

---

## 4. Конфигурација тенанта
Сваки тенант може да конфигурише:
- које нотификације добија
- које канале користи
- webhook URL
- auth token
- retry правила

Модел:

### TenantNotificationConfig
- tenantId 
- enableEmail 
- enablePush 
- webhookUrl 
- webhookSecret 
- retryCount 
- retryDelaySeconds 

---

## 5. Доменски догађаји (Domain Events)
Систем слуша следеће догађаје:

### Order Events
- `order.created`
- `order.assignedToDriver`
- `order.pickedUp`
- `order.delivered`
- `order.failed`

### Dispatch Events
- `dispatch.routeOptimized`
- `dispatch.driverAssigned`

### Fleet Events
- `fleet.vehicleStatusChanged`

### Financial Events
- `invoice.finalized`
- `invoice.sent`
- `invoice.paid`

Сви ови догађаји активирају нотификације.

---

## 6. Архитектура

### 6.1 Компоненте
1. **Event Listener** – прима догађаје из RabbitMQ/Kafka.
2. **Notification Processor** – одлучује које нотификације се шаљу.
3. **Email Sender Service** – SMTP / API (Mailgun, SES).
4. **Push Notification Service** – Firebase Cloud Messaging.
5. **Webhook Dispatcher** – шаље JSON payload на URL клијента.
6. **Retry Manager** – покушава поново неуспеле испоруке.
7. **Audit Log Service** – чува историју испорука.

### 6.2 Ток нотификације
1. Догађај се појави у event bus-у. 
2. Notification Processor чита конфигурацију тенанта. 
3. Одређује да ли иде email/push/webhook. 
4. Прослеђује у ред. 
5. Канали шаљу поруке. 
6. Audit log бележи успех/неуспех.

---

## 7. Webhook Payload — пример

```json
{
  "event": "order.delivered",
  "timestamp": "2025-01-24T12:30:22Z",
  "tenantId": "T123",
  "orderId": "O-8842",
  "routeId": "R-55",
  "status": "DELIVERED",
  "deliveredAt": "2025-01-24T12:28:11Z",
  "signatureUrl": "https://cdn.onetms.com/pod/8842.png"
}
```

---

## 8. HMAC Signature

Хедер:
```
X-OneTMS-Signature: sha256=ab3f92...
```

Алгоритам:
```
HMAC_SHA256(secret, body)
```

Сваки прималац може да провери аутентичност payload-а.

---

## 9. Retry логика за webhooks
- по дефаулту 5 покушаја 
- exponential backoff: 10s, 30s, 2m, 10m, 30m 
- ако не успе → статус FAILED 

Тенант може да види статус сваког webhook-а.

---

## 10. REST API спецификација (OpenAPI sketch)

```yaml
/notifications/config:
  get:
    summary: Get tenant notification settings
  put:
    summary: Update settings

/webhooks/test:
  post:
    summary: Send test webhook

/audit/notifications:
  get:
    summary: List sent notifications

/audit/webhooks:
  get:
    summary: List webhook delivery attempts
```

---

## 11. Vaadin UI екрани

### 11.1 Tenant Notification Settings View
- укључивање/искључивање канала
- тест порука
- унос webhook URL-а и тајног кључа
- дефинисање правила по догађајима

### 11.2 Notification Audit View
- приказ послатих email/push/webhook порука
- статус (SENT / FAILED / RETRYING)
- payload preview
- resend action

### 11.3 Webhook Delivery Log View
- временска линија покушаја
- HTTP статуси
- latency metrics

---

## 12. Cursor AI правила
- Сва нотификациона правила морају бити у засебном сервису: `NotificationRuleService`.
- Сваки канал има свој интерфејс: `EmailChannel`, `PushChannel`, `WebhookChannel`.
- Audit log мора бити преко JPA entity модела. 
- Retry механизам се ради у background scheduled task-у.
- UI генерисати преко динамичких форми (Vaadin FormLayout + Binder).
- API payload модели морају бити flatten JSON структуре без дубоке рекурзије.

---

## 13. Безбедност
1. Сваки webhook payload мора бити потписан (HMAC). 
2. Нотификације се шаљу увек у контексту tenantId-а. 
3. Email адресе морају бити валидиране. 
4. Push notifications само за аутентификоване уређаје. 

---

## 14. Будуће надоградње
- SMS Gateway 
- Slack / Teams интеграција 
- AI smart alerting 
- PDF attachments у email потврдама 
- Webhook dashboards за клијенте 

---

## 15. Закључак
Ова спецификација дефинише комплетан систем нотификација и webhooks-а за oneTMS платформу. 
Систем је дизајниран да буде:
- скалабилан, 
- сигуран, 
- конфигурабилан по тенанту, 
- у потпуности компатибилан са event-driven архитектуром коју користи oneTMS. 
