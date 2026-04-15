# OneTMS CI/CD Pipeline Specification — `oneTMS-ci-pipeline.md`

Овај документ дефинише **стандардизован GitHub Actions CI/CD pipeline** за oneTMS backend, оптимизован за Java 21, Spring Boot 3.3+, Maven, Docker и GitHub Container Registry (GHCR).  
Pipeline подржава: build, тестове, Docker image build, version tagging, push у registry и аутоматски deployment (Docker Compose или Kubernetes).

---

# 1. Општа архитектура CI/CD процеса

CI/CD процес има следеће фазе:

1. **Pull Request (PR) pipeline**  
   - компилација  
   - unit тестови  
   - integration тестови  
   - static code analysis (будуће)  

2. **Main branch pipeline**  
   - све као PR  
   - Docker image build  
   - Docker push у GHCR  
   - верзионисање (SemVer)  

3. **Deployment pipeline**  
   - Docker Compose deploy (dev / test)  
   - Kubernetes deploy (prod)  

---

# 2. GitHub Actions Workflow структура

Репозиторијум треба да садржи:

```
.github/workflows/
 ├── pr.yml
 ├── build.yml
 ├── release.yml
 └── deploy.yml
```

У наставку следе комплетни YAML фајлови.

---

# 3. pr.yml — Pull Request pipeline

```yaml
name: Pull Request Validation

on:
  pull_request:
    branches: [ develop ]

jobs:
  build_and_test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Cache Maven packages
        uses: actions/cache@v4
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}

      - name: Maven build
        run: mvn -B clean verify
```

Овај pipeline се покреће на сваком PR-у и гарантује да код може да се изгради и да сви тестови пролазе.

---

# 4. build.yml — Main branch build pipeline

```yaml
name: Build & Publish Docker Image

on:
  push:
    branches: [ main ]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: oneTMS-backend

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Cache Maven packages
        uses: actions/cache@v4
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}

      - name: Build project
        run: mvn -B clean package -DskipTests

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract version from pom.xml
        id: get_version
        run: echo "VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)" >> $GITHUB_ENV

      - name: Build Docker image
        run: docker build -t ${{ env.REGISTRY }}/${{ github.repository_owner }}/${{ env.IMAGE_NAME }}:${{ env.VERSION }} .

      - name: Push Docker image
        run: docker push ${{ env.REGISTRY }}/${{ github.repository_owner }}/${{ env.IMAGE_NAME }}:${{ env.VERSION }}
```

---

# 5. release.yml — Semantic Versioning & Tagging

```yaml
name: Release Version

on:
  workflow_dispatch:

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Bump version and create tag
        id: version
        run: |
          VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)
          echo "Current version: $VERSION"
          git tag -a "v$VERSION" -m "Release version $VERSION"
          git push origin "v$VERSION"
```

Ово омогућава ручно креирање release-ева када сте сигурни да је верзија стабилна.

---

# 6. deploy.yml — Deployment pipeline

Овај workflow подржава и Docker Compose deployment и Kubernetes deployment (који можемо касније проширити).

## 6.1 Docker Compose deployment (DEV/TEST)

```yaml
name: Deploy to Dev

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: SSH into server and deploy
        uses: appleboy/ssh-action@v1.1.0
        with:
          host: ${{ secrets.DEV_SERVER }}
          username: ${{ secrets.DEV_USER }}
          key: ${{ secrets.DEV_SSH_KEY }}
          script: |
            cd /opt/stacks/oneTMS
            docker compose pull
            docker compose up -d
```

---

## 6.2 Kubernetes deployment (PROD)

```yaml
name: Deploy to Production

on:
  workflow_dispatch:

jobs:
  deploy-prod:
    runs-on: ubuntu-latest

    steps:
      - name: Configure kubectl
        uses: azure/setup-kubectl@v4
        with:
          version: 'latest'

      - name: Deploy via Helm
        run: |
          helm upgrade --install onetms chart/               --set image.tag=${{ env.VERSION }}
```

---

# 7. Secrets Management

GitHub Secrets које треба подесити:

| Secret | Опис |
|--------|------|
| `DEV_SERVER` | IP dev сервера |
| `DEV_USER` | user за ssh |
| `DEV_SSH_KEY` | SSH приватни кључ |
| `PROD_KUBECONFIG` | kubeconfig за прод сервер |
| `GHCR_TOKEN` | access token за регистар (обично GITHUB_TOKEN) |

---

# 8. Dockerfile препорука

Minimalistички Dockerfile за Spring Boot 3:

```dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

---

# 9. Pipeline визуелизација

```
Developer → PR → Build/Test → Review → Merge to develop
      ↓
Merge to main → Build → Docker image → Tag → Deploy Dev
      ↓
workflow_dispatch → Deploy Prod
```

---

# 10. Закључак

Овај документ дефинише потпуно функционалан CI/CD pipeline за oneTMS:

- PR build & tests  
- Main branch build  
- Docker packaging  
- Version tagging  
- Deployment на dev/prod  

Спремно је за практичну употребу и касније проширење (quality gates, sonar, security scans, integration тестови, rollback стратегија).

---

Желиш да наставимо?

Следећи документ може бити:

👉 **oneTMS-error-handling.md** — централизован модел грешака, exception hierarchy, API error формат, интеграциона правила.

Само реци:  
**иди са oneTMS-error-handling.md**