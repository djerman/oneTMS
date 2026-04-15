# OneTMS Development Guidelines — `oneTMS-dev-guidelines.md`

Овај документ дефинише **стандардизована правила развоја, branching модел, commit конвенције, code review смернице, CI/CD правила, верзионисање и општа правила за рад на oneTMS систему**.  
Ово је документ намењен како програмерима, тако и Cursor AI окружењу.

---

# 1. Општа филозофија развоја

- Минимална комплексност, максимална јасноћа.  
- Сваки модул мора бити изолован и заменљив.  
- Код мора бити 100% детерминистички и предвидљив за Cursor AI.  
- Нема "скривене" логике у контролерима или репозиторијумима.  
- Све пословне одлуке су у сервис слоју.  
- Свака промена у ентитету → Liquibase + DTO + Mapper + Service update.  
- Нико не сме да мења базу директно — само преко Liquibase-а.

---

# 2. Branching модел

## 2.1 Основне гране
```
main        → стабилна продукциона грана
develop     → стабилна развојна грана
```

## 2.2 Функционе гране
Сваки задатак се ради у посебној feature грани:

```
feature/<short-description>
```

Примери:
```
feature/add-vehicle-module
feature/order-status-transitions
feature/wms-sync-adapter
```

## 2.3 Hotfix
```
hotfix/<issue>
```

## 2.4 Release
```
release/1.2.0
```

---

# 3. Commit правила

## 3.1 Формат commit поруке
```
<type>(scope): кратак опис
```

### Типови:
- **feat** — нова функционалност  
- **fix** — исправка грешке  
- **refactor** — реструктурирање без функционалне промене  
- **docs** — документација  
- **chore** — технички task  
- **test** — тестови  
- **db** — Liquibase промене  

### Примери:
```
feat(orders): додат createOrder endpoint
fix(tracking): исправљен null pointer за Prati events
db(masterdata): додата md_customer таблица
docs(api): ажуриран OpenAPI модел
```

---

# 4. Code Review смернице

## 4.1 Све измене морају proći PR
Нико не сме директно да commit-ује у develop или main.

## 4.2 Code Review чеклиста
Приликом прегледа PR-а обавезно проверити:

### ✔ Архитектонску усклађеност
- Да ли је код у тачном модулу?  
- Да ли је поштује separation-of-concerns?

### ✔ Јасноћу
- Имена класа и метода да буду јасна.  
- Коментари само ако су потребни (комплексни алгоритми).  

### ✔ Liquibase
- Да ли су миграције додате?
- Да ли табеле користе snake_case?

### ✔ DTO → Entity → DTO
- Да ли је MapStruct правилно подешен?
- Да ли контролер не експонује ентитет?

### ✔ Error handling
- Да ли се бацају праве грешке (NotFound, Forbidden...)?

### ✔ Тестови
- Да ли постоје тестови за критичне измене?

---

# 5. CI/CD смернице

## 5.1 GitHub Actions (прва фаза)
Workflow мора садржати:

1. Checkout репозиторијума  
2. Setup JDK 21  
3. Cache Maven dependencies  
4. Build + тестови  
5. Генерисање Docker image-а  
6. Push image-а у registry  

## 5.2 Запреге:
- Сваки PR → build + тестови  
- Сваки merge у main → аутоматски build image-а

## 5.3 Deployment (касније)
- Docker Compose deployment  
- K8s Helm chart deployment  

---

# 6. Правила за именовање

## 6.1 Пакети
```
rs.djerman.onetms.<module>.<submodule>
```

## 6.2 Класе
- Entity: `Customer`, `TransportOrder`  
- Repository: `CustomerRepository`  
- Service: `CustomerService`  
- Controller: `CustomerController`  
- DTO: `CreateCustomerDto`, `CustomerDto`  
- Mapper: `CustomerMapper`  
- Event: `OrderCreatedEvent`

## 6.3 Табеле
```
md_customer
op_order
op_route_plan
int_prati_event
```

---

# 7. Error Handling правила

- Сваки API враћа **стандардизовани error payload**:

```json
{
  "error": "NOT_FOUND",
  "message": "Order not found",
  "timestamp": "2025-01-18T10:21:00Z",
  "path": "/api/orders/1"
}
```

- Глобални exception handler хвата:
  - NotFoundException  
  - ForbiddenException  
  - ValidationException  
  - IntegrationException  

---

# 8. Logging правила

## 8.1 Стандарди
- Service слој користи info/debug  
- Error слој користи error (без stack trace-а када су очекиване грешке)

## 8.2 Структурирани логови
```json
{
  "tenantId": 1,
  "orderId": 2001,
  "action": "CREATE",
  "module": "orders"
}
```

---

# 9. Security правила

- Сваки захтев мора имати **X-Tenant-ID** или JWT који садржи tenantId.
- Access права се дефинишу у JWT role claim-овима.
- Нема cross-tenant приступа ни под којим условима.

---

# 10. Cursor AI правила

Cursor мора увек добити:

1. Назив модула  
2. Име ентитета  
3. Захтеване DTO-ове  
4. REST endpoints  
5. Liquibase табеле  

Cursor генерише:
- ентитете  
- мапере  
- сервисе  
- контролере  
- тестове  

Не генерише:
- тенант механику  
- глобални security  
- документацију  

---

# 11. Versioning правила

## 11.1 Semantic Versioning
```
MAJOR.MINOR.PATCH
```

### MAJOR  
Када се мења API или структура података.

### MINOR  
Када се додају нове функционалности без кршења компатибилности.

### PATCH  
Исправке грешака.

---

# 12. Pull Request смернице

PR мора садржати:

- опис промене  
- линк ка задацима  
- листу нових endpoint-а  
- Liquibase измене  
- скриншотове UI промена (ако постоје)  

PR се не спаја без две рецензије (минимум једна техничка, једна функционална).

---

# 13. Документација

За сваки модул морају постојати:

- README.md  
- API спецификација  
- Дијаграм ентитета  
- Business rules документ  

---

# 14. Завршне смернице

- Увек размишљати о следећој фази: микро-сервисима.  
- Никада не кршити модуларност.  
- Свака промена мора бити усклађена са:
  - архитектуром  
  - доменским моделом  
  - tenant правилима  
  - интеграцијама  

---

Следећи документ који можемо да направимо:

👉 **oneTMS-ci-pipeline.md**  
— детаљан CI/CD pipeline са YAML конфигурацијама за GitHub Actions.

