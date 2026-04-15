# OneTMS Module Templates — `oneTMS-module-templates.md`

Овај документ садржи **стандардне код шаблоне** за све елементе backend-а oneTMS система, оптимизоване за употребу у Cursor AI.  
Шаблони су унифицирани, минимални али комплетни, и усклађени са архитектуром коју смо дефинисали.

---

# 1. Entity Template

```java
package rs.djerman.onetms.<module>.entity;

import jakarta.persistence.*;
import lombok.*;
import java.time.OffsetDateTime;

@Entity
@Table(name = "<table_name>")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class <EntityName> extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long tenantId;

    // пример поља
    private String name;

    // @Version за optimistic locking
    @Version
    private Integer version;
}
```

---

# 2. Repository Template

```java
package rs.djerman.onetms.<module>.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import rs.djerman.onetms.<module>.entity.<EntityName>;
import java.util.List;

public interface <EntityName>Repository extends JpaRepository<<EntityName>, Long> {
    List<<EntityName>> findByTenantId(Long tenantId);
}
```

---

# 3. DTO Templates

## 3.1 Create DTO

```java
package rs.djerman.onetms.<module>.dto;

import jakarta.validation.constraints.*;

public record Create<EntityName>Dto(
    @NotBlank String name
) {}
```

## 3.2 Update DTO

```java
package rs.djerman.onetms.<module>.dto;

import jakarta.validation.constraints.*;

public record Update<EntityName>Dto(
    @NotBlank String name
) {}
```

## 3.3 Response DTO

```java
package rs.djerman.onetms.<module>.dto;

public record <EntityName>Dto(
    Long id,
    Long tenantId,
    String name
) {}
```

---

# 4. Mapper Template (MapStruct)

```java
package rs.djerman.onetms.<module>.mapper;

import org.mapstruct.Mapper;
import org.mapstruct.MappingTarget;
import rs.djerman.onetms.<module>.entity.<EntityName>;
import rs.djerman.onetms.<module>.dto.*;

@Mapper(componentModel = "spring")
public interface <EntityName>Mapper {

    <EntityName> toEntity(Create<EntityName>Dto dto);

    <EntityName>Dto toDto(<EntityName> entity);

    void updateEntity(Update<EntityName>Dto dto, @MappingTarget <EntityName> entity);
}
```

---

# 5. Service Template

```java
package rs.djerman.onetms.<module>.service;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import rs.djerman.onetms.<module>.repository.<EntityName>Repository;
import rs.djerman.onetms.<module>.mapper.<EntityName>Mapper;
import rs.djerman.onetms.<module>.dto.*;
import rs.djerman.onetms.<module>.entity.<EntityName>;

@Service
@RequiredArgsConstructor
public class <EntityName>Service {

    private final <EntityName>Repository repository;
    private final <EntityName>Mapper mapper;

    @Transactional
    public <EntityName>Dto create(Create<EntityName>Dto dto, Long tenantId) {
        <EntityName> entity = mapper.toEntity(dto);
        entity.setTenantId(tenantId);
        repository.save(entity);
        return mapper.toDto(entity);
    }

    @Transactional
    public <EntityName>Dto update(Long id, Update<EntityName>Dto dto, Long tenantId) {
        <EntityName> entity = repository.findById(id)
            .orElseThrow(() -> new NotFoundException("<EntityName> not found"));

        if (!entity.getTenantId().equals(tenantId))
            throw new ForbiddenException("Tenant mismatch");

        mapper.updateEntity(dto, entity);
        return mapper.toDto(entity);
    }

    public <EntityName>Dto get(Long id, Long tenantId) {
        <EntityName> entity = repository.findById(id)
            .orElseThrow(() -> new NotFoundException("<EntityName> not found"));

        if (!entity.getTenantId().equals(tenantId))
            throw new ForbiddenException("Tenant mismatch");

        return mapper.toDto(entity);
    }
}
```

---

# 6. Controller Template

```java
package rs.djerman.onetms.<module>.controller;

import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import jakarta.validation.Valid;
import rs.djerman.onetms.<module>.service.<EntityName>Service;
import rs.djerman.onetms.<module>.dto.*;

@RestController
@RequestMapping("/api/<module>/<endpoint>")
@RequiredArgsConstructor
public class <EntityName>Controller {

    private final <EntityName>Service service;

    @PostMapping
    public ResponseEntity<<EntityName>Dto> create(
        @Valid @RequestBody Create<EntityName>Dto dto,
        @RequestHeader("X-Tenant-ID") Long tenantId
    ) {
        return ResponseEntity.ok(service.create(dto, tenantId));
    }

    @PutMapping("/{id}")
    public ResponseEntity<<EntityName>Dto> update(
        @PathVariable Long id,
        @Valid @RequestBody Update<EntityName>Dto dto,
        @RequestHeader("X-Tenant-ID") Long tenantId
    ) {
        return ResponseEntity.ok(service.update(id, dto, tenantId));
    }

    @GetMapping("/{id}")
    public ResponseEntity<<EntityName>Dto> get(
        @PathVariable Long id,
        @RequestHeader("X-Tenant-ID") Long tenantId
    ) {
        return ResponseEntity.ok(service.get(id, tenantId));
    }
}
```

---

# 7. Domain Event Template

## 7.1 Event class (Java record)

```java
package rs.djerman.onetms.<module>.events;

public record <EventName>(
    Long entityId,
    Long tenantId
) {}
```

## 7.2 Publisher call inside service

```java
applicationEventPublisher.publishEvent(
    new <EventName>(entity.getId(), entity.getTenantId())
);
```

## 7.3 Listener

```java
@Component
@RequiredArgsConstructor
public class <EventName>Listener {

    @EventListener
    public void handle(<EventName> event) {
        // ...
    }
}
```

---

# 8. Integration Adapter Template

```java
package rs.djerman.onetms.integration.<system>;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import rs.djerman.onetms.integration.<system>.dto.*;

@Component
@RequiredArgsConstructor
public class <SystemName>Client {

    private final RestClient restClient;

    public <ResponseDto> send(<RequestDto> request) {
        return restClient.post()
            .uri("https://external/api/endpoint")
            .body(request)
            .retrieve()
            .body(<ResponseDto>.class);
    }
}
```

---

# 9. Liquibase Template

## 9.1 Табела

```xml
<changeSet id="001-create-md-customer" author="system">
    <createTable tableName="md_customer">
        <column name="id" type="bigserial" constraints.primaryKey="true"/>
        <column name="tenant_id" type="bigint" constraints.nullable="false"/>
        <column name="name" type="varchar(255)"/>
        <column name="version" type="int"/>
        <column name="created_at" type="timestamp" defaultValueComputed="NOW()"/>
        <column name="updated_at" type="timestamp"/>
    </createTable>
</changeSet>
```

## 9.2 Тригер

```sql
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
   NEW.updated_at = NOW();
   RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER md_customer_update
BEFORE UPDATE ON md_customer
FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

---

# 10. Test Templates

## 10.1 Unit Test — Service

```java
@ExtendWith(MockitoExtension.class)
class <EntityName>ServiceTest {

    @Mock
    private <EntityName>Repository repository;

    @Mock
    private <EntityName>Mapper mapper;

    @InjectMocks
    private <EntityName>Service service;

    @Test
    void testCreate() {
        // ...
    }
}
```

---

## 10.2 Integration Test — Controller

```java
@SpringBootTest
@AutoConfigureMockMvc
class <EntityName>ControllerIT {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void createCustomer() throws Exception {
        mockMvc.perform(post("/api/masterdata/customers")
                .contentType(MediaType.APPLICATION_JSON)
                .header("X-Tenant-ID", 1)
                .content("{ \"name\": \"Test\" }"))
            .andExpect(status().isOk());
    }
}
```

---

# 11. Закључак

Овај документ обезбеђује **унифициране шаблоне** које Cursor може да користи за:

- брзу генерацију целих модула  
- аутоматско додавање CRUD функционалности  
- event-driven логику  
- интеграције  
- тестове  
- Liquibase измене  

Следећи документ који можемо да направимо:

👉 `oneTMS-dev-guidelines.md` — правила за развој, branching, code review, commit стандарде и CI/CD смернице.

