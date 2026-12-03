# AGENTS.md — oneTMS

## 1. Сврха и активни обухват

`oneTMS` је независан domain Git репозиторијум. Тренутни радни обухват је документација и спецификација; master план сам по себи није одобрење за runtime имплементацију или deployment.

`docs/plan/03_ONETMS_MASTER_PLAN.md` је канонски module-level план. `doc/` је reference/pre-alignment улаз и не сме самостално мењати platform ownership, architecture или active scope.

TMS поседује своје runtime ентитете, укључујући `TransportOrder`, `Route`, `Stop` и `DispatchPlan`, као и остале одобрене TMS моделе. WMS shipment/delivery остаје WMS-owned, GPS tracking/event подаци GPS-owned, а shared business master подаци следе platform ownership модел. Сваки нови или измењени WMS ↔ TMS ↔ GPS contract захтева претходно одобрење.

## 2. Документација и интеграционе границе

- Platform master, architecture, security и ownership документација је нормативна за shared одлуке; локални документ не сме да је заобилази.
- Код и runtime доказ су current-state evidence, али не мењају target architecture или ownership без усвојене одлуке.
- Нема direct DB приступа WMS, GPS или platform сервисима. Интеграција иде преко одобрених API/event contract-а.
- При documentation/code drift-у забележити разлику, одредити нормативни извор и предложити усаглашавање.

## 3. Безбедност и квалитет

- Сваки API, догађај, query и UI ток морају обезбедити tenant изолацију, authentication, authorization, validation и одговарајући audit.
- Не излагати persistence entity кроз API; controller је thin, business logic је у service/domain слоју, а persistence у repository слоју.
- Измене behavior-а или contract-а захтевају документацију и пропорционалне unit, API/integration, authz и tenant-isolation тестове.
- Secrets и осетљиви подаци не иду у код или логове.

## 4. Начин рада, Jira и Git

- За нетривијалан рад: анализа → план → одобрење → имплементација → верификација. Одобрење ограниченог задатка покрива мале кораке унутар њега.
- Изричито одобрење је потребно за scope/architecture/ownership промену, security ризик, деструктивне DB/rollback операције, некомпатибилан contract, staging bypass и production deploy.
- Локална документација је нормативна, а Jira `NVEL` оперативни backlog. Jira измена захтева одобрени workflow; не измишљати worklog време.
- Репо има независну Git историју. Пре измене проверити diff и сачувати постојећи рад; не радити reset, checkout, restore или stash. Commit, push и deploy су само по изричитој инструкцији.

## 5. Native subagents

Read-only planning/contract exploration је дозвољен. Runtime implementation worker је BLOCKED док нема approved implementation task и resolved dependency/contract gate. `docs/plan/03_ONETMS_MASTER_PLAN.md` остаје канон; reference `doc/` не постаје target architecture због subagent-а.
