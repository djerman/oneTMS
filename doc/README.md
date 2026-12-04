# oneTMS legacy/reference спецификације

> **Статус:** `reference / pre-alignment`
> **Канонски parent:** [../docs/plan/03_ONETMS_MASTER_PLAN.md](../docs/plan/03_ONETMS_MASTER_PLAN.md)
> **Правило приоритета:** `oneTMS/docs/plan/03_ONETMS_MASTER_PLAN.md` је канонски module-level plan. Документи у овој фасцикли су reference/pre-alignment input и не смеју самостално да мењају platform ownership, architecture или active scope.

## Сврха

Ова фасцикла садржи постојеће oneTMS спецификације настале пре канонизације platform планова.

Оне су корисне као:

- domain input;
- API/design draft;
- UI и process reference;
- полазни материјал за gap анализу.

Не смеју се користити као коначна спецификација ако су у конфликту са:

1. [Platform Master Plan](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_PLATFORM_MASTER_PLAN.md)
2. [Data Ownership Master Plan](https://github.com/djerman/logistic_central/blob/main/docs/plan/00_01_DATA_OWNERSHIP_MASTER_PLAN.md)
3. [oneTMS Master Plan](../docs/plan/03_ONETMS_MASTER_PLAN.md)

Референце за master data, укључујући `master-data-rules.md` и
`entiteti/entities-master-data.md`, садрже предлоге настале пре преноса
власништва. За `Partner`, возни парк и остале заједничке податке примењује
се [одељак о власништву из важећег плана](../docs/plan/03_ONETMS_MASTER_PLAN.md#4-ownership-смернице).

## Следећи корак

Пре имплементације oneTMS-а треба направити:

1. `03_01_TMS_DOMAIN_ALIGNMENT_PLAN.md`
2. `03_02_TMS_API_CONTRACT_PLAN.md`
3. `03_03_TMS_WMS_GPS_INTEGRATION_PLAN.md`

Тек после тога се садржај из `doc/` мигрира, скраћује или архивира.
