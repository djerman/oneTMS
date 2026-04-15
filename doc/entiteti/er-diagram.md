# ER Diagram — `er-diagram.md`

Ово је комплетан ER модел oneTMS система, приказан у PlantUML синтакси.

```
@startuml

' -------------------------
' CORE ENTITIES
' -------------------------

entity TransportOrder {
  *id : BIGSERIAL
  --
  tenant_id : BIGINT
  order_number : VARCHAR
  customer_id : BIGINT
  pickup_location_id : BIGINT
  delivery_location_id : BIGINT
  status : VARCHAR
  planned_pickup_at : TIMESTAMP
  planned_delivery_at : TIMESTAMP
}

entity TransportOrderItem {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  description : VARCHAR
  quantity : INT
}

entity Assignment {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  vehicle_id : BIGINT
  driver_id : BIGINT
}

entity RoutePlan {
  *id : BIGSERIAL
  --
  order_id : BIGINT
}

entity RouteStop {
  *id : BIGSERIAL
  --
  route_plan_id : BIGINT
  location_id : BIGINT
}

entity OrderEvent {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  event_type : VARCHAR
}

entity TrackingEvent {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  vehicle_id : BIGINT
}

entity Document {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  file_name : VARCHAR
}

entity ShipmentLink {
  *id : BIGSERIAL
  --
  order_id : BIGINT
  wms_shipment_id : VARCHAR
}

' -------------------------
' MASTER DATA
' -------------------------

entity Customer {
  *id : BIGSERIAL
  --
  name : VARCHAR
}

entity Location {
  *id : BIGSERIAL
  --
  customer_id : BIGINT
  address_id : BIGINT
}

entity Address {
  *id : BIGSERIAL
  --
  street : VARCHAR
  city : VARCHAR
}

entity LocationContact {
  *id : BIGSERIAL
  --
  name : VARCHAR
}

entity Vehicle {
  *id : BIGSERIAL
  --
  registration_number : VARCHAR
  vehicle_type_id : BIGINT
  carrier_id : BIGINT
}

entity VehicleType {
  *id : BIGSERIAL
  --
  name : VARCHAR
}

entity Driver {
  *id : BIGSERIAL
  --
  first_name : VARCHAR
}

entity Carrier {
  *id : BIGSERIAL
  --
  name : VARCHAR
}

entity GeoCoordinate {
  *id : BIGSERIAL
  --
  latitude : NUMERIC
  longitude : NUMERIC
}

' -------------------------
' OPERATIONS
' -------------------------

entity DispatchPlan {
  *id : BIGSERIAL
}

entity DispatchSlot {
  *id : BIGSERIAL
  --
  dispatch_plan_id : BIGINT
  order_id : BIGINT
  vehicle_id : BIGINT
  driver_id : BIGINT
}

entity VehicleAvailability {
  *id : BIGSERIAL
  --
  vehicle_id : BIGINT
}

entity DriverAvailability {
  *id : BIGSERIAL
  --
  driver_id : BIGINT
}

entity Timeslot {
  *id : BIGSERIAL
}

entity CapacityProfile {
  *id : BIGSERIAL
  --
  vehicle_type_id : BIGINT
}

entity KPIRecord {
  *id : BIGSERIAL
  --
  order_id : BIGINT
}

' -------------------------
' INTEGRATION
' -------------------------

entity WmsSyncRecord {
  *id : BIGSERIAL
  --
  local_order_id : BIGINT
}

entity PratiSyncRecord {
  *id : BIGSERIAL
  --
  order_id : BIGINT
}

entity TenantSyncRecord {
  *id : BIGSERIAL
  --
  master_id : BIGINT
}

' -------------------------
' SYSTEM ENTITIES
' -------------------------

entity AuditLog {
  *id : BIGSERIAL
}

entity ErrorLog {
  *id : BIGSERIAL
}

entity ImportJob {
  *id : BIGSERIAL
}

entity ExportJob {
  *id : BIGSERIAL
}

' -------------------------
' RELATIONSHIPS
' -------------------------

TransportOrder ||--|{ TransportOrderItem : items
TransportOrder ||--|| Assignment : assignment
TransportOrder ||--|{ OrderEvent : events
TransportOrder ||--|{ TrackingEvent : tracking
TransportOrder ||--|{ Document : documents
TransportOrder ||--|| ShipmentLink : shipment_link
TransportOrder ||--|| RoutePlan : route_plan
RoutePlan ||--|{ RouteStop : stops

Customer ||--|{ Location : locations
Location ||--|| Address : address
VehicleType ||--|{ Vehicle : vehicles
Carrier ||--|{ Vehicle : vehicles
Driver ||--|{ Assignment : driver_assignments
Vehicle ||--|{ Assignment : vehicle_assignments

DispatchPlan ||--|{ DispatchSlot : slots
Vehicle ||--|{ VehicleAvailability : availability
Driver ||--|{ DriverAvailability : availability

TransportOrder ||--|{ KPIRecord : kpis

TransportOrder ||--|{ WmsSyncRecord : wms_sync
TransportOrder ||--|{ PratiSyncRecord : prati_sync

@enduml
```

Ово је комплетан ER модел oneTMS система у PlantUML формату.  
Груписан је по доменима (core, master data, operations, integration, system) и спреман за визуелизацију у било ком UML алату.

