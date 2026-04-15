# OneTMS Module & Code Structure Specification — `oneTMS-module-structure.md`

Овај документ дефинише **стандардизовану структуру модула, класа, пакета, DTO-ова, контролера, сервиса, mapper-а, Liquibase changelog-а и тестова** за комплетан oneTMS backend.  
Унапређен је за употребу у **Cursor AI** окружењу да би Omniflow могао лако да генерише код.

---

# 1. Основна организација backend пројекта

Пројекат је **modular monolith** са јасно изолованим модулима унутар једног Maven пројекта:

```
oneTMS-backend/
 ├── core/
 ├── masterdata/
 ├── operations/
 ├── integration/
 ├── documents/
 └── system/
```

Сваки модул има исту унутрашњу структуру:

```
module/
 ├── entity/
 ├── repository/
 ├── service/
 ├── controller/
 ├── dto/
 ├── mapper/
 ├── events/
 ├── liquibase/
 └── tests/
```

Ово омогућава да се касније сваки модул издвоји у микро-сервис без великих измена.

---

# 2. Пакет структура

## 2.1 Главни пакет

```
rs.djerman.onetms
```

## 2.2 Модули

```
rs.djerman.onetms.core
rs.djerman.onetms.masterdata
rs.djerman.onetms.operations
rs.djerman.onetms.integration
rs.djerman.onetms.documents
rs.djerman.onetms.system
```

## 2.3 Под-пакети по модулу

### Пример за `masterdata`:

```
rs.djerman.onetms.masterdata.customers
rs.djerman.onetms.masterdata.locations
rs.djerman.onetms.masterdata.vehicles
rs.djerman.onetms.masterdata.drivers
rs.djerman.onetms.masterdata.tariffs
```

Сваки има:

```
entity/
repository/
service/
controller/
dto/
mapper/
events/
```

---

# 3. Entity правила

## 3.1 Основни стандарди

Сваки ентитет мора имати:

```java
@Entity
@Table(name = "md_customer")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Customer extends BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long tenantId;

    private String name;
}
```

### Правила:
- НЕ користити `@Data`
- Сва поља са временима:  
  - `created_at` → DB DEFAULT now()  
  - `updated_at` → DB trigger  
- Додати `@Version`
- Све релације **LAZY**

---

# 4. Repository правила

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    List<Customer> findByTenantId(Long tenantId);
}
```

Правила:
- Репозиторијум сме да користи само Service слој
- Забрањена бизнес логика у репозиторијумима

---

# 5. Service правила

## Пример:

```java
@Service
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository repository;
    private final CustomerMapper mapper;

    @Transactional
    public CustomerDto create(CreateCustomerDto dto) {
        Customer customer = mapper.toEntity(dto);
        repository.save(customer);
        return mapper.toDto(customer);
    }
}
```

Стандарди:
- `@Transactional` само у сервисима
- Логика у сервисима, никада у контролеру
- Свака функција враћа DTO

---

# 6. Controller правила

## Пример:

```java
@RestController
@RequestMapping("/api/masterdata/customers")
@RequiredArgsConstructor
public class CustomerController {

    private final CustomerService service;

    @PostMapping
    public ResponseEntity<CustomerDto> create(
         @Valid @RequestBody CreateCustomerDto dto
    ) {
        return ResponseEntity.ok(service.create(dto));
    }
}
```

Правила:
- Сваки енпоинт документован @Operation(summary="", description="")
- Сваки контролер враћа ResponseEntity
- Валидација преко Spring Validation

---

# 7. DTO правила

## Две групе DTO-а:

### ✔ Request DTO — Create / Update

```
CreateCustomerDto
UpdateCustomerDto
```

### ✔ Response DTO — Data

```
CustomerDto
CustomerListDto
```

## DTO стандарди:

- Никада не враћати ентитет у контролеру
- DTO имена морају бити јасна
- Без business логике у DTO-овима

---

# 8. Mapper правила (MapStruct)

## Пример:

```java
@Mapper(componentModel = "spring")
public interface CustomerMapper {

    Customer toEntity(CreateCustomerDto dto);

    CustomerDto toDto(Customer customer);
}
```

Правила:
- Сваки ентитет има свој mapper
- Забрањено ручно мапирање у сервисима

---

# 9. Event структура

Сваки доменски догађај је POJO + Spring @EventListener.

Пример:

```java
public record OrderCreatedEvent(Long orderId, Long tenantId) {}
```

Listener:

```java
@Component
@RequiredArgsConstructor
public class PlanningListener {

    @EventListener
    public void handle(OrderCreatedEvent event) {
        // ...
    }
}
```

Правила:
- Догађаји се емитују AFTER COMMIT
- Event payload је immutable (користити record)

---

# 10. Liquibase структура

```
liquibase/
 ├── 001-core/
 ├── 010-masterdata/
 ├── 020-operations/
 ├── 030-integration/
 ├── 040-documents/
 └── master-changelog.xml
```

Правила:
- Сваки модул има своје changeSet-ове
- Фајлови по реду:
  - `001-tables.xml`
  - `010-constraints.xml`
  - `020-indexes.xml`
  - `030-insert-master-data.xml`
- НЕ користити auto-generated SQL

---

# 11. Структура тестова

```
module/tests/
 ├── unit/
 │     ├── service/
 │     └── mapper/
 ├── integration/
 │     ├── controller/
 │     └── repository/
 └── TestConfig.java
```

Unit тестови:
- Mockito  
- assertj  

Integration тестови:
- @SpringBootTest  
- Тест база → Testcontainers PostgreSQL  

---

# 12. Стандарди именовања

| Тип | Формат |
|-----|---------|
| Entity | PascalCase (Customer, Driver, Vehicle) |
| Table | snake_case (md_customer) |
| DTO | SuffixDto |
| Mapper | SuffixMapper |
| Service | SuffixService |
| Controller | SuffixController |
| Package | lower case without underscores |

---

# 13. Правила за Cursor AI

- Сваки модул строго одвојен у фолдере
- Mapper-и увек генеришу ентитете на основу DTO-а
- Све класе финалне осим ентитета
- Сваки метод мора имати јасан коментар
- Никада не укључивати business логику у контролер
- Domain events се генеришу у сервисима

---

# 14. Закључак

Овај документ дефинише **комплетан структурни оквир** за развој oneTMS backend система.  
Омогућава:

- брзо генерисање кода у Cursor-у  
- високу одрживост  
- лако издвајање модула у микро-сервисе  
- јасну separation-of-concerns архитектуру  

Следећи документ (ако желиш):

👉 `oneTMS-module-templates.md` — шаблони за сервис, контролер, ентитет, DTO, mapper, integration adapter итд.

