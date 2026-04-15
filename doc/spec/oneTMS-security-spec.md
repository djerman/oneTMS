# oneTMS Security Specification (Full Version)

## 1. Увод
Овај документ дефинише комплетан безбедносни модел за oneTMS систем у контексту LOGISTIK платформе. Заснива се на Keycloak-у као централном IAM систему и покрива backend, UI, mobile и интеграције.

## 2. Keycloak Архитектура
- Један shared realm LOGISTIK.
- Сваки корисник има tenant_id као User Attribute.
- Ulоге: ADMIN, DISPATCHER, DRIVER, ROUTE_PLANNER, VIEWER.
- Клијенти:
  - onetms-backend (confidential)
  - onetms-ui (public)
  - onetms-mobile (public + PKCE)
  - onetms-gateway (bearer-only)

## 3. JWT Структура
Пример корисног payload-а:

{
  "sub": "user-123",
  "email": "user@example.com",
  "tenant_id": "tnt-001",
  "roles": ["DISPATCHER"],
  "exp": 1735689600,
  "iat": 1735686000
}

## 4. Authentication Flow
### 4.1 Vaadin UI
- Redirect на Keycloak Login.
- После успешног login-а UI добија ID токен + Access токен.

### 4.2 Mobile App
- PKCE Authorization Code Flow.
- Secure storage за access token.

### 4.3 Backend Services
- Gateway врши провере токена.
- Backend service користи Keycloak adapter.

## 5. Authorization Model
### 5.1 RBAC
DISPATCHER – управљање налозима, диспечирање  
DRIVER – приступ сопственим турама  
ROUTE_PLANNER – планирање рута  
ADMIN – све дозволе  

### 5.2 ABAC
Правила по tenant_id — ниједан корисник не може приступити подацима другог тенанта.

## 6. API Gateway Security
- Bearer token валидација.
- Rate limiting.
- CORS правила.
- API keys за B2B партнере.

## 7. Backend Security
- GlobalExceptionHandler за 401, 403, 404, 409.
- Domain-level security: проверити tenant_id у свим query-јима.
- Logging без PII података.

## 8. Event Security
- Сваки event има tenant_id.
- Потписано публиковање за B2B webhook-е.

## 9. UI Security Rules
- Навигација условљена улогама.
- Автоматско скривање компоненти.
- Сваки API позив мора садржати access token.

## 10. Mobile App Security
- Token refresh политика.
- Secure Enclave / Android Keystore.
- Забрана кеширања осетљивих података.

## 11. Data Protection
- Шифровање PIT (Personally Identifiable Transport data).
- Забрањено логовање регистрација, докумената, адреса.

## 12. Cursor AI Guidelines
- Сваки контролер мора прво проверити tenant_id.
- DTO никада не сме носити креденцијале.
- Сервисни слој никад не користи SecurityContext директно.
- Све интеграције морају имати signature validation.

## 13. Threat Model
- Tenant breakout (главна претња) – решење: tenant_id guards.
- Token theft – решење: short-lived tokens + refresh токени.
- API abuse – решење: rate limiting.
- Unauthorized dispatch changes – решење: RBAC + audit log.

## 14. Закључак
Ова спецификација поставља темељ за безбедну имплементацију oneTMS система у мултитенант SaaS окружењу.
