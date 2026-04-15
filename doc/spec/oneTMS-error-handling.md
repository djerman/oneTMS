# OneTMS Error Handling Specification — `oneTMS-error-handling.md`

Овај документ дефинише **централизован систем руковања грешкама** у oneTMS backend-у, као и стандардни JSON формат за све API грешке, хијерархију exception класа, интеграциона правила, мапирање грешака у Vaadin / Mobile UI, као и упутства за Cursor AI.

---

# 1. Основни принципи

1. **Ниједан контролер не сме ручно да гради ResponseEntity са грешком.**  
   Све грешке се хватају у *GlobalExceptionHandler*-у.

2. **Све грешке морају имати стандардан JSON формат.**

3. **Не постоје „неме“ грешке.**  
   Свака грешка мора имати error code, message, path, timestamp.

4. **HTTP статуси су стриктно дефинисани.**

5. **Интеграционе грешке (WMS, Prati, Tenant) морају имати посебан error payload.**

---

# 2. Стандардни JSON формат грешке

Сваки API endpoint у случају грешке враћа:

```json
{
  "error": "NOT_FOUND",
  "message": "Order not found",
  "timestamp": "2025-01-21T14:11:00Z",
  "path": "/api/orders/2001",
  "details": null
}
```

## Поља:
| Поље | Опис |
|------|------|
| `error` | системски код грешке (ENUM стил) |
| `message` | човек-разумљива порука |
| `timestamp` | ISO-8601 време |
| `path` | API пут који је произведео грешку |
| `details` | додатни подаци (опционо) |

---

# 3. HTTP статуси по типу грешке

| Тип грешке | HTTP код | Описи |
|------------|----------|--------|
| `NOT_FOUND` | **404** | Ресурс не постоји |
| `BAD_REQUEST` | **400** | Неважећи подаци, валидација |
| `FORBIDDEN` | **403** | Tenant mismatch, забрањена радња |
| `UNAUTHORIZED` | **401** | Нема JWT или је неважећи |
| `CONFLICT` | **409** | Order lifecycle конфликт, дупликат |
| `INTEGRATION_ERROR` | **502** | грешка приликом позива екстерног система |
| `INTERNAL_ERROR` | **500** | неочекивана грешка |

---

# 4. Хијерархија exception класа

## 4.1 Основни апстрактни exception

```java
public abstract class OneTmsException extends RuntimeException {
    private final String errorCode;
    public OneTmsException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
    public String getErrorCode() { return errorCode; }
}
```

---

## 4.2 Конкретни exception-и

```java
public class NotFoundException extends OneTmsException {
    public NotFoundException(String msg) { super("NOT_FOUND", msg); }
}

public class BadRequestException extends OneTmsException {
    public BadRequestException(String msg) { super("BAD_REQUEST", msg); }
}

public class ForbiddenException extends OneTmsException {
    public ForbiddenException(String msg) { super("FORBIDDEN", msg); }
}

public class ConflictException extends OneTmsException {
    public ConflictException(String msg) { super("CONFLICT", msg); }
}

public class IntegrationException extends OneTmsException {
    public IntegrationException(String msg) { super("INTEGRATION_ERROR", msg); }
}
```

---

# 5. Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(OneTmsException.class)
    public ResponseEntity<ApiError> handleOneTmsException(
            OneTmsException ex, HttpServletRequest request) {

        HttpStatus status = mapStatus(ex.getErrorCode());

        ApiError error = new ApiError(
            ex.getErrorCode(),
            ex.getMessage(),
            OffsetDateTime.now(),
            request.getRequestURI(),
            null
        );

        return ResponseEntity.status(status).body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleOther(Exception ex, HttpServletRequest request) {
        ApiError error = new ApiError(
            "INTERNAL_ERROR",
            "Unexpected error occurred",
            OffsetDateTime.now(),
            request.getRequestURI(),
            null
        );
        return ResponseEntity.status(500).body(error);
    }
}
```

---

# 6. ApiError DTO

```java
public record ApiError(
    String error,
    String message,
    OffsetDateTime timestamp,
    String path,
    Object details
) {}
```

---

# 7. Validation errors

Spring Validation грешке морају бити у овом формату:

```json
{
  "error": "BAD_REQUEST",
  "message": "Validation failed",
  "details": {
    "name": "must not be blank",
    "volume": "must be greater than 0"
  }
}
```

Handler за ово се додаје у GlobalExceptionHandler:

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex, HttpServletRequest request) {
    Map<String, String> fieldErrors = new HashMap<>();
    ex.getBindingResult().getFieldErrors().forEach(err ->
        fieldErrors.put(err.getField(), err.getDefaultMessage())
    );

    ApiError error = new ApiError(
        "BAD_REQUEST",
        "Validation failed",
        OffsetDateTime.now(),
        request.getRequestURI(),
        fieldErrors
    );

    return ResponseEntity.status(400).body(error);
}
```

---

# 8. Integration Error Payload (WMS, Prati, Tenant)

Интеграционе грешке увек имају додатне информације:

```json
{
  "error": "INTEGRATION_ERROR",
  "message": "WMS payload invalid",
  "system": "WMS",
  "details": {
    "reason": "missing field: itemId",
    "payload": "{...}"
  }
}
```

Backend код:

```java
throw new IntegrationException("WMS payload invalid");
```

---

# 9. Error Mapping for Vaadin UI

Vaadin мора да мапира backend грешке у UI компоненте:

| Error code | Vaadin UI |
|------------|------------|
| BAD_REQUEST | Notification.error("Неисправни подаци") |
| NOT_FOUND | Notification.error("Запис није пронађен") |
| CONFLICT | Dialog са поруком "Конфликт у статусу" |
| INTEGRATION_ERROR | Banner: "Проблем са екстерним системом" |
| INTERNAL_ERROR | Notification.error("Грешка у систему") |

---

# 10. Error Mapping for Mobile App

Мобилна апликација приказује:

```json
{
 "toast": "Order not found",
 "type": "error"
}
```

и може да користи:

| Code | Mobile UI action |
|------|------------------|
| NOT_FOUND | Toast(error) |
| BAD_REQUEST | Form highlight + toast |
| FORBIDDEN | Redirect to login |
| UNAUTHORIZED | Token refresh |
| INTEGRATION_ERROR | Retry popup |

---

# 11. Cursor AI правила

Cursor мора следити:

1. Не сме да прави контролере без обраде грешака.  
2. Сваки сервис баца конкретне exception типове.  
3. DTO валидација увек користи @Valid.  
4. Никада не враћа ентитете.  
5. Сваки Endpoint мора имати опис грешака у OpenAPI-ју.  

---

# 12. OpenAPI Error Examples

```yaml
responses:
  "404":
    description: Not Found
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/ApiError'
```

---

# 13. Закључак

Ова спецификација дефинише:

✔ Униформан JSON формат грешке  
✔ Exception хијерархију  
✔ Мапирање HTTP статус кôдова  
✔ Интеграционе грешке за WMS, Prati и Tenant  
✔ Vaadin и Mobile UI мапирање  
✔ Cursor правила  

Ово гарантује да ће oneTMS систем имати потпуно контролисано, предвидљиво и професионално руковање грешкама.

---

Следећи документ може бити:

👉 **oneTMS-testing-strategy.md** – стратегија тестирања: unit, integration, API tests, тестови за event-driven логику.

