# oneTMS — Invoicing Specification (Complete)

## 1. Увод  
Модул **Invoicing** представља финални корак у финансијском циклусу транспорта.  
Он консолидује податке из модула Billing & Costing, Order Lifecycle, Dispatching и Fleet Management и претвара их у:

- формалне фактуре (invoices)  
- корективне документе  
- извештаје о обрачуну  
- документе спремне за ERP интеграцију  
- PDF рачуне, CMR прилоге, потврде испоруке  

Овај документ дефинише целокупан функционални и технички опсег потребан за изградњу Invoicing сервиса у оквиру oneTMS платформе.

---

## 2. Циљеви система  
Систем за фактурисање мора да обезбеди:

1. **Аутоматско генерисање фактура** на крају периода, руте или испоруке.  
2. **Ручно креирање фактура** по потреби.  
3. **Мулти-тенант изолацију** података.  
4. **Подршку за различите тарифне моделе:**
   - фиксне цене  
   - цена по километру  
   - цена по рути  
   - цена по товарном месту  
   - цена по тежини/волумену  
5. **Подршку за евиденцију корекција:**
   - кредит-ноте  
   - дебит-ноте  
   - ребилови  
6. **Интеграције са ERP системима** (REST / File Export / CSV / XML / EDI).  
7. **PDF генерацију** са брендирањем по клијенту.  
8. **Аутоматско слање фактура клијентима (email, webhook).**

---

## 3. Основни концепти

### 3.1 Invoice  
Формални документ наплате. Садржи:  
- header (клијент, датум, валута, број фактуре)  
- ставке (line items)  
- порезе  
- укупан износ  
- статус (DRAFT, FINAL, SENT, PAID, CANCELLED)

### 3.2 Invoice Line Item  
Свака ставка представља једну тарифу или услугу:  
- Transport service  
- Extra handling  
- Waiting time  
- Failed delivery fee  
- Toll fee / bridge fee  
- Loading/unloading fee

### 3.3 Invoice Batch  
Логичка група фактура генерисаних у једном периоду, корисно за:
- месечне обрачуне  
- седмичне обрачуне  
- обрачуне по клијенту  

### 3.4 Credit Note  
Корективни документ који умањује или поништава вредност раније фактуре.

---

## 4. Животни циклус фактуре (Invoice Lifecycle)

### 4.1 DRAFT  
Фактура је креирана али није коначна.

### 4.2 FINALIZED  
Закључана и спремна за слање.

### 4.3 SENT  
Послата клијенту путем email-а или API webhook-а.

### 4.4 PAID  
Потврђена уплата (ручни унос или ERP callback).

### 4.5 CANCELLED  
Поништена — може се заменити credit note-ом.

---

## 5. Правила за генерисање фактура

### 5.1 Аутоматска генерација  
Фактуре се аутоматски креирају када се испуне услови:  
- рута затворена  
- све испоруке обележене као DELIVERED или FAILED  
- систем прими POD (Proof of Delivery)

### 5.2 Ручна генерација  
Омогућава диспечеру или администратору да креира фактуру за:
- нестандардне услуге  
- ад-хок наплату  
- корекције

### 5.3 Истовремено креирање више фактура  
Batch процес:
- по клијенту  
- по временском периоду  
- по возачу  
- по рутама  

---

## 6. ERP интеграција

### Подржани модели:
- REST API  
- CSV/Excel export  
- XML  
- EDI (EDIFACT INVOIC)

### Подаци који се шаљу:
- header: клијент, датум, валута  
- line items  
- порези  
- IBAN, reference number  
- PDF документ  

### Callback подршка:
ERP може да јави:
- да је фактура прихваћена  
- да је плаћена  
- да је одбијена  

---

## 7. PDF Генерација

### Садржи:
- бренд (лого, боје) по клијенту / тенанту  
- QR код (плаћање)  
- CMR прилоге  
- Proof of Delivery (слике, потписи)  
- рута + локације  
- резиме километраже

Технологија:
- FlyingSaucer, OpenPDF или Apache PDFBox  
- template engine: Thymeleaf или Freemarker  

---

## 8. Vaadin UI

### Главни екрани:
1. **Invoice List View**
   - филтери: статус, клијент, датум, batch  
2. **Invoice Detail View**
   - line items  
   - PDF preview  
   - actions: finalize, send, export  
3. **Batch Processing View**  
4. **ERP Sync Dashboard**  
5. **Credit Notes View**  

---

## 9. REST API спецификација (OpenAPI sketch)

```yaml
/invoices:
  get:
    summary: List all invoices
  post:
    summary: Create invoice manually

/invoices/{id}:
  get:
    summary: Get invoice detail
  put:
    summary: Update invoice draft
  delete:
    summary: Delete draft invoice

/invoices/{id}/finalize:
  post:
    summary: Finalize invoice

/invoices/{id}/send:
  post:
    summary: Send invoice to customer

/invoices/{id}/pdf:
  get:
    summary: Download PDF

/credit-notes:
  post:
    summary: Create credit note
```

---

## 10. Cursor AI правила

### Развојне смернице за аутогенерисање кода:
- сваки ентитет мора имати **id**, **tenantId**, **createdAt**, **updatedAt**  
- сваки контролер треба имати CRUD + FINISH/SEND акције  
- сервис слој мора садржати валидаторе стања фактуре  
- мапирање у PDF мора бити у засебном модулу  
- ERP интеграција мора бити преко интерфејса (pluggable provider)

---

## 11. Ентитети

1. **Invoice**  
2. **InvoiceLineItem**  
3. **InvoiceBatch**  
4. **CreditNote**  
5. **InvoiceAttachment** (PDF, CMR)  
6. **ERPExportRecord**  
7. **TaxRate**  
8. **PaymentRecord**

---

## 12. Правила обрачуна

- наплата по рутама = сума line item ставки  
- примена пореза зависи од клијента  
- rounding мора бити правилом *HALF_UP*  
- валута дефинисана на нивоу тенанта  
- multi-currency подршка: conversionRate_snapshot  

---

## 13. Догађаји (Domain Events)

- `invoice.created`  
- `invoice.finalized`  
- `invoice.sent`  
- `invoice.payment.received`  
- `invoice.creditNote.issued`  

Ови догађаји се користе за:
- нотификације  
- ERP синхронизацију  
- аналитичке dashboard-е  

---

## 14. Аналитика

Кључни KPI:
- просечно време наплате  
- удео кредит-нота  
- укупан приход по клијенту  
- приход по возачу  
- профитабилност рута  

---

## 15. Безбедност

- сваки API позив проверава tenantId  
- никакви cross-tenant подаци се не смеју појавити у PDF  
- финансијски документи морају бити неизмењиви након финализације  
- encryption at rest за PDF и attachment-е  

---

## 16. Future Extensions

- eInvoice (Peppol, UBL)  
- аутоматско поређење фактуре са ERP-ом (reconciliation)  
- machine learning детекција одступања у тарифама  

---

## 17. Закључак

Ово је комплетна спецификација Invoicing модула за oneTMS, довољно прецизна да Cursor AI изгенерише:

- backend (entities, services, controllers)
- Vaadin UI
- PDF генератор
- ERP интеграциони модул
- event system

Систем је дизајниран modularno, scalable, multi-tenant и production-ready.

