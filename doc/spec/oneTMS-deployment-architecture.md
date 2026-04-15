# oneTMS Deployment Architecture (Full Version)

## 1. Увод
Овај документ описује начин деплоја, инфраструктуру, мрежну топологију и правила за подизање LOGISTIK платформе (oneTMS + oneWMS + Prati + Tenant + Gateway + Keycloak).

## 2. Инфраструктурни модели
- DEV: Docker Compose, локални Keycloak, локални PostgreSQL.
- PROD: Multi-node Docker / Kubernetes (будуће унапређење).
- Gateway (Caddy или Traefik) на front-line позицији.

## 3. Network Layout
- Public network: HTTPS termination.
- Internal service network: Docker network `logistik_internal`.
- Keycloak и базе увек остају у приватној мрежи.

## 4. Deployment Components
- oneTMS-backend: Java 21, Spring Boot, Docker image.
- oneTMS-UI: Vaadin app сервирана из backend-а или као одвојени фронт.
- oneTMS-mobile API: исти backend.
- Keycloak: централни IAM.
- Tenant service: за мултитенанте.
- Gateway: routing + OIDC валидација.
- PostgreSQL: за сва три сервиса (одвојене базе).

## 5. Docker Compose (DEV)
- Сваки сервис је свој image.
- Keycloak контејнер са import realm-ом.
- Caddy са HTTPS proxy.

## 6. Deployment Pipeline
- GitHub Actions издаје Docker image за сваки сервис.
- Таговање: semver + build metadata.
- Пуш у GHCR.
- SERVER pulls → docker-compose up -d.

## 7. Logging & Monitoring
- Loki / Promtail (будуће).
- Grafana dashboards.
- AUDIT логови за све безбедносне догађаје.

## 8. Backup & Recovery
- Nightly PostgreSQL backup.
- Keycloak realm export.
- images pinned by digest.

## 9. Security in Deployment
- Gateway врши TLS termination и OIDC enforcement.
- Сваки backend сервис има ingress само преко Gateway-а.
- Admin порте (Keycloak, базe) доступне само преко VPN-а.

## 10. Scalability
- Horizontal scaling backend сервиса.
- Separate DB nodes for performance.

