# oneTMS — Document Management Specification (Complete)

## 1. Увод
Модул Document Management служи за управљање свим документима који настају током транспортног процеса:
- CMR (товарни лист)
- POD (Proof of Delivery)
- Фотографије и потписи примаоца
- Скенови докумената (фактуре, утоварни листови)
- Прикачени документи уз налоге, руте или фактуре
- Аутоматски генерисани PDF документи

Систем мора да подржава:
- складиштење великих докумената
- брзо преузимање
- контролу приступа
- multi-tenant изолацију
- lifecycle менаџмент докумената
- интеграцију са мобилном апликацијом и Vaadin интерфејсом

---

## 2. Циљеви система
1. Безбедно складиштење докумената на нивоу тенанта. 
2. Чување метаподатака и ревизија докумената. 
3. Прихватање докумената са мобилне апликације (слике, потписи). 
4. Генерисање PDF докумената (CMR, POD, Invoice attachments). 
5. Извоз докумената другим системима (ERP, WMS, externally). 
6. Интеграција са CDN системима (S3, MinIO). 
7. Ефикасна организација докумената кроз категорије и референце.

---

## 3. Типови докумената

### 3.1 POD (Proof of Delivery)
Садржи:
- потпис примаоца 
- фотографије пакета 
- временски печат (timestamp) 
- GPS координате 
- статус доставе 

### 3.2 CMR документ
Може бити:
- ручно учитан као PDF 
- аутоматски генерисан

### 3.3 Инвоис прилози
- PDF фактура 
- извозни документи 
- царинска документација 

### 3.4 Фотографије и скенирани документи
- оштећење пакета 
- доказ преузимања 
- додатне инструкције

---

## 4. Модели података

### Document
- id 
- tenantId 
- documentType 
- fileName 
- contentType 
- storagePath 
- size 
- metadata (JSON) 
- linkedEntityType (ORDER / ROUTE / INVOICE / VEHICLE) 
- linkedEntityId 
- createdAt 
- createdBy 

### DocumentAudit
- documentId 
- action (UPLOAD / DOWNLOAD / DELETE) 
- timestamp 
- userId 
- ipAddress 

### PodRecord
- orderId 
- deliveredAt 
- signatureImagePath 
- gpsCoordinates 
- photos[] ← Document референце

---

## 5. Архитектура складиштења

### Подржани модели:

#### A. Local storage (dev)
```
/storage/tenantId/orderId/documentId.file
```

#### B. S3 / MinIO (prod)
Bucket структура:
```
tenantId/
   documents/
      {documentId}
```

Мета подаци се чувају у PostgreSQL, фајлови у S3.

---

## 6. Правила приступа

1. Корисник може видети само документе свог тенанта. 
2. API мора да провери да ли корисник има право да приступи повезаном ентитету. 
3. Преузимање докумената мора бити потписано (signed URL). 
4. Преузимање потписа (signature image) дозвољено само овлашћеним улогама. 

---

## 7. Унос докумената са мобилне апликације

### Подржани формати:
- JPG / PNG (слике)
- JSON + Base64 (потпис)
- GPS координате
- timestamp

Мобилна апликација шаље:
```json
{
  "orderId": "O-8842",
  "photos": ["base64...", "base64..."],
  "signature": "base64...",
  "gps": { "lat": 44.82, "lng": 20.45 },
  "timestamp": "2025-01-24T12:20:00Z"
}
```

Backend:
- креира документе
- креира PodRecord
- емитује `order.pod.received` догађај

---

## 8. PDF Генерација

Типови PDF докумената:
- CMR 
- POD confirmation 
- Invoice PDF 
- Route manifest 
- Delivery summary 

Шаблони:
- Freemarker / Thymeleaf HTML → PDF 
- Multi-tenant брендирање (лого, боје)

---

## 9. REST API спецификација (OpenAPI sketch)

```yaml
/documents:
  post:
    summary: Upload document

/documents/{id}:
  get:
    summary: Download document
  delete:
    summary: Delete document

/orders/{id}/documents:
  get:
    summary: List documents for order

/orders/{id}/pod:
  post:
    summary: Submit POD

/routes/{id}/documents:
  get:
    summary: List route documents
```

---

## 10. Vaadin UI — Екрани

### 10.1 Order Documents View
- листа докумената 
- preview (слике, PDF) 
- download 
- upload 
- delete 

### 10.2 POD Detail View
- приказ потписа 
- фотографије 
- GPS локација на мапи 

### 10.3 Document Audit Log View
- сваки приступ документима 
- IP адресе 
- корисници 
- временски печати 

---

## 11. Cursor AI правила

1. Сваки документ мора имати `tenantId` и soft-delete поље. 
2. Услуга складиштења у засебном сервису: `DocumentStorageService`. 
3. Upload мора бити streaming (не у меморији). 
4. Preview за PDF и слике у засебном контролеру. 
5. POD upload мора аутоматски да тригерира order статус. 
6. За сваки документ генерисати JPA entity + repository + service + controller. 

---

## 12. Domain Events
- `document.uploaded`
- `document.deleted`
- `pod.received`
- `cmr.generated`
- `route.documents.updated`

---

## 13. Безбедност
- Signed URLs (time-limited) 
- Document ACL на основу ентитета 
- Encryption-at-rest (S3 SSE-KMS) 
- Logging свих преузимања 

---

## 14. Будуће надоградње
- OCR читање докумената 
- Automatic POD verification 
- Sync са ERP DMS системима 
- Watermarking PDF докумената 

---

## 15. Закључак
Document Management модул обједињује све документе у оквиру транспорта, омогућава њихово безбедно складиштење, повезивање са налозима, приказ у UI-ју, као и коришћење у процесима фактурисања, диспечинга и аналитике.
Систем је у потпуности компатибилан са cloud-native архитектуром oneTMS-а и multi-tenant моделом.
