# Liquibase Rules — `liquibase-rules.md`

Овај документ дефинише стандарде које морају пратити СВЕ Liquibase миграције у оквиру LOGISTIK платформе (oneWMS + oneTMS + Prati + Tenant).  
Правила су оптимизована за PostgreSQL 15+, snake_case, audit поља, master/shadow модел и Cursor AI генерисање.

---

# 1. Општа правила за називе

## 1.1 Називи табела
- УВЕК **snake_case**
- УВЕК **једнина**, нпр:
  - `transport_order`
  - `vehicle_type`
  - `tracking_event`

## 1.2 Називи колона
- Такође snake_case
- Доследно:
  - foreign key: `<referenced_table>_id`  
    пример: `customer_id`, `vehicle_id`
  - timestamp: `created_at`, `updated_at`
  - boolean: `is_active` или само `active`

## 1.3 Називи constraint-а
Формат:

```
pk_<table>
fk_<table>_<column>
uq_<table>_<column>
ck_<table>_<column>
idx_<table>_<column>
```

Примери:

- `pk_transport_order`
- `fk_transport_order_customer_id`
- `idx_route_stop_route_plan_id`

---

# 2. Правила за PK, FK, Index-е

## 2.1 Primary Key
Свака табела:

```
id BIGSERIAL PRIMARY KEY
```

У Liquibase-у:

```xml
<column name="id" type="BIGSERIAL">
    <constraints primaryKey="true" primaryKeyName="pk_<table>"/>
</column>
```

---

## 2.2 Foreign Keys
Сваки FK мора имати:

- индекс → због join performance-а
- on delete restrict (осим integration таблица)
- конзистентан назив

Пример:

```xml
<addForeignKeyConstraint
    baseTableName="transport_order"
    baseColumnNames="customer_id"
    referencedTableName="customer"
    referencedColumnNames="id"
    constraintName="fk_transport_order_customer_id"
    onDelete="RESTRICT"/>
```

---

## 2.3 Index правила

Обавезно креирати index када:

- колона је FK
- колона се користи у WHERE условима
- колона је део претраге у UI-у

Пример:

```xml
<createIndex 
    tableName="transport_order" 
    indexName="idx_transport_order_customer_id">
    <column name="customer_id"/>
</createIndex>
```

---

# 3. Audit поља

Свака табела мора имати:

```
created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
```

ВАЖНО: `updated_at` се не сме мењати из апликације → користи се DB триггер.

Liquibase пример:

```xml
<column name="created_at" type="TIMESTAMP WITH TIME ZONE" defaultValueDate="now()"/>
<column name="updated_at" type="TIMESTAMP WITH TIME ZONE" defaultValueDate="now()"/>
```

---

# 4. Tenant-scoping

Свака табела која садржи податке специфичне за организацију мора имати:

```
tenant_id BIGINT NOT NULL
```

И index:

```
idx_<table>_tenant_id
```

Пример у Liquibase-у:

```xml
<column name="tenant_id" type="BIGINT">
    <constraints nullable="false"/>
</column>

<createIndex indexName="idx_transport_order_tenant_id" tableName="transport_order">
    <column name="tenant_id"/>
</createIndex>
```

---

# 5. Master / Shadow Sync правила

ТMS не сме чувати сопствене master податке за:

- customers
- vehicles
- drivers
- locations

Уместо тога:

- користи shadow табеле
- све се ажурира преко `tenant_sync_record`

Shadow табеле имају:

```
source_id BIGINT NOT NULL  -- ID у master систему
sync_hash VARCHAR(64)      -- детекција промена
is_active BOOLEAN DEFAULT true
```

---

# 6. ENUM правила

Не користити PostgreSQL ENUM типове.  
Уместо тога:

- `VARCHAR(32)`  
- check constraint  
- лакше прошириво

Пример:

```xml
<addCheckConstraint tableName="transport_order" 
    constraintName="ck_transport_order_status"
    checkCondition="status in ('created', 'planned', 'dispatched', 'in_transit', 'delivered', 'closed', 'cancelled')"/>
```

---

# 7. Soft Delete (ако се уведе)

Ако користимо soft-delete:

- додаје се колона:

```
deleted_at TIMESTAMP WITH TIME ZONE NULL
```

- све query-је морају филтрирати `deleted_at IS NULL`

Liquibase:

```xml
<column name="deleted_at" type="TIMESTAMP WITH TIME ZONE"/>
```

---

# 8. Миграције — организациона правила

## 8.1 Структура датотека
Сваки модул има свој поддир:

```
/liquibase/
   core/
   master-data/
   operations/
   integration/
   system/
```

## 8.2 Именовање фајлова
Формат:

```
001-create-<table>.xml
002-add-index-<table>.xml
003-add-fk-<table>-<fk>.xml
```

## 8.3 Не мешати више табела у једном changelog-у

→ Cursor AI мора имати једноставне миграције ради аутоматског генерисања.

---

# 9. Пример целе табеле у Liquibase-у

```
<changeSet id="001-transport-order" author="system">
    <createTable tableName="transport_order">
        <column name="id" type="BIGSERIAL">
            <constraints primaryKey="true" primaryKeyName="pk_transport_order"/>
        </column>

        <column name="tenant_id" type="BIGINT">
            <constraints nullable="false"/>
        </column>

        <column name="order_number" type="VARCHAR(64)"/>
        <column name="customer_id" type="BIGINT"/>

        <column name="status" type="VARCHAR(32)"/>
        <column name="planned_pickup_at" type="TIMESTAMP"/>

        <column name="created_at" type="TIMESTAMP WITH TIME ZONE" defaultValueDate="now()"/>
        <column name="updated_at" type="TIMESTAMP WITH TIME ZONE" defaultValueDate="now()"/>
    </createTable>

    <createIndex tableName="transport_order" indexName="idx_transport_order_customer_id">
        <column name="customer_id"/>
    </createIndex>

    <addForeignKeyConstraint
        baseTableName="transport_order"
        baseColumnNames="customer_id"
        referencedTableName="customer"
        referencedColumnNames="id"
        constraintName="fk_transport_order_customer_id"
        onDelete="RESTRICT"/>
</changeSet>
```

---

# 10. Закључак

Ова правила обезбеђују:

- 100% конзистентан DB модел  
- оптималне перформансе у PostgreSQL-у  
- једноставно Cursor AI генерисање  
- поуздан master/shadow систем  
- стабилан audit и интеграциони модел  

Следећи документ → **`cursor-rules.md`**

