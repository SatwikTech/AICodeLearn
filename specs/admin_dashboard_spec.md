# Admin Dashboard Specification

**Specification ID:** AC-10  
**Specification Name:** Admin Dashboard and Fulfillment Analytics  
**Related Acceptance Criteria:** AC-03, AC-04, AC-06, AC-07, AC-09, AC-10  
**Status:** Draft — Pending Human Review and Approval

---

## 1. Purpose

This specification defines the administrative dashboard for the E-Commerce Order Fulfillment Platform.

The dashboard must provide authorised administrators with operational visibility into order fulfillment performance across warehouses.

It must display:

- Warehouse capacity utilisation.
- Fulfillment SLA breaches.
- Daily order volume grouped by order status.
- Pick-pack throughput per warehouse.

The dashboard must present accurate information derived from persisted order, warehouse, inventory, and fulfillment records.

## 2. Scope

This specification covers:

- Administrative authentication and authorisation.
- Dashboard access and data retrieval.
- Warehouse capacity utilisation metrics.
- Fulfillment SLA breach monitoring.
- Daily order volume by lifecycle status.
- Pick-pack throughput per warehouse.
- Metric calculation and filtering.
- Data freshness and error handling.
- Audit and security requirements.
- Automated testing of dashboard metrics.

This specification does not define warehouse routing algorithms, order lifecycle processing, inventory deduction, picking operations, shipping-provider integration, or a general-purpose business intelligence platform.

## 3. Business Rules

### BR-ADM-001: Administrator Access

Only authenticated users with the `ADMIN` role may access the administrative dashboard.

Customers and warehouse workers must not have access to administrative dashboard data unless explicitly authorised through a separately approved role policy.

### BR-ADM-002: Accurate Operational Data

Dashboard metrics must be derived from persisted application data.

The system must not display invented, estimated, or fabricated operational metrics as actual values.

### BR-ADM-003: Warehouse Capacity Utilisation

The dashboard must display capacity utilisation for each relevant warehouse.

The metric must compare the warehouse's currently consumed or allocated capacity against its configured capacity limit.

The exact definition of capacity consumption must be approved before implementation.

### BR-ADM-004: Fulfillment SLA Breaches

The dashboard must identify orders that have exceeded their applicable fulfillment service-level agreement (SLA).

SLA breach calculations must use approved thresholds and timestamps.

The system must distinguish breached orders from orders that are approaching their SLA deadlines.

### BR-ADM-005: Daily Order Volume by Status

The dashboard must display the number of orders grouped by lifecycle status for a selected reporting date.

The report must support the lifecycle states defined in the approved order-lifecycle specification.

The calculation must follow a consistent date and timezone policy.

### BR-ADM-006: Pick-Pack Throughput

The dashboard must display pick-pack throughput for each warehouse.

The metric must be derived from recorded picking and packing events within the selected reporting period.

The exact throughput formula and measurement unit must be approved before implementation.

### BR-ADM-007: Consistent Metric Definitions

Each dashboard metric must have a documented calculation rule.

The same metric must produce consistent results when calculated for the same data and reporting period.

### BR-ADM-008: Warehouse-Level Visibility

Warehouse-specific metrics must be associated with the correct warehouse.

Orders must not be counted against an unrelated warehouse.

### BR-ADM-009: Read-Only Dashboard

The dashboard must provide read-only operational reporting.

Viewing dashboard metrics must not modify orders, inventory, warehouse assignments, picking records, or shipping records.

### BR-ADM-010: Data Freshness

The dashboard must communicate the timestamp at which its displayed data was last refreshed.

The system must not imply that information is real-time unless the implementation supports and verifies real-time updates.

## 4. Dashboard Data Requirements

The dashboard must support the following conceptual data.

### 4.1 Warehouse Capacity

| Field | Description |
|---|---|
| warehouse_id | Unique warehouse identifier |
| warehouse_name | Warehouse display name |
| configured_capacity | Approved warehouse capacity limit |
| consumed_capacity | Capacity currently consumed or allocated |
| available_capacity | Remaining capacity |
| utilisation_percentage | Percentage of configured capacity currently used |
| measured_at | Timestamp of the measurement |

### 4.2 Fulfillment SLA

| Field | Description |
|---|---|
| order_id | Related order identifier |
| warehouse_id | Assigned warehouse |
| sla_type | Applicable fulfillment SLA category |
| sla_threshold | Approved SLA duration or deadline |
| start_timestamp | Timestamp from which SLA measurement begins |
| due_timestamp | Calculated SLA deadline |
| actual_timestamp | Completion timestamp, when applicable |
| breach_status | Indicates whether the SLA has been breached |

### 4.3 Daily Order Volume

| Field | Description |
|---|---|
| reporting_date | Selected reporting date |
| order_status | Current or event-based lifecycle status, according to the approved metric definition |
| order_count | Number of qualifying orders |
| warehouse_id | Warehouse grouping, where applicable |

### 4.4 Pick-Pack Throughput

| Field | Description |
|---|---|
| warehouse_id | Warehouse identifier |
| reporting_period | Selected reporting period |
| picked_order_count | Number of qualifying picking completions |
| packed_order_count | Number of qualifying packing completions |
| throughput_value | Calculated throughput metric |
| measured_at | Timestamp of calculation |

These are conceptual requirements. The final database schema, metric storage strategy, and exact field types must be agreed during implementation planning.

## 5. Dashboard Workflow

### 5.1 Trigger

An authenticated administrator accesses the dashboard through the administrative application interface or approved API endpoint.

### 5.2 Processing Steps

1. Authenticate the requesting user.
2. Verify that the user has the `ADMIN` role.
3. Receive the dashboard reporting date or period, if supplied.
4. Validate the requested filters.
5. Retrieve relevant warehouse capacity information.
6. Retrieve order and lifecycle information required for SLA calculations.
7. Retrieve order counts grouped by lifecycle status.
8. Retrieve picking and packing event information.
9. Calculate the requested operational metrics.
10. Include the data refresh timestamp.
11. Return the dashboard response.
12. Display the metrics in the administrative dashboard interface.

The dashboard must return only data that the requesting administrator is authorised to access.

## 6. Warehouse Capacity Utilisation

### 6.1 Purpose

Capacity utilisation provides administrators with visibility into how much of each warehouse's configured fulfillment capacity is currently being consumed.

### 6.2 Calculation

The proposed calculation is:

`Utilisation Percentage = (Consumed Capacity / Configured Capacity) × 100`

The system must also display the consumed and configured capacity values so administrators can understand the percentage.

### 6.3 Validation Rules

- Configured capacity must be available and greater than zero.
- Consumed capacity must not be negative.
- Utilisation must be calculated using the approved capacity definition.
- A warehouse with missing or invalid capacity configuration must be flagged rather than assigned an invented percentage.
- The dashboard must not silently cap or alter utilisation values that exceed the configured capacity.

### 6.4 Capacity Definition

The project must approve what consumes warehouse capacity.

Possible definitions include:

- Active orders assigned to the warehouse.
- Inventory storage occupancy.
- Available picking or packing workload.
- A configurable combination of operational capacity measures.

The final definition must be consistent with the warehouse routing rules under AC-03.

## 7. Fulfillment SLA Breach Monitoring

### 7.1 Purpose

The dashboard must help administrators identify orders that are not meeting their fulfillment service-level expectations.

### 7.2 SLA Calculation

The system must calculate SLA deadlines using approved rules.

Each applicable order must have:

- An identified SLA category.
- An approved SLA threshold.
- A defined start event or timestamp.
- A calculated deadline.
- A completion event or timestamp, where applicable.

### 7.3 Breach Identification

An order must be identified as an SLA breach when its applicable deadline has passed without the required fulfillment milestone being completed.

The dashboard should distinguish:

- Within SLA.
- Approaching SLA deadline.
- SLA breached.
- Completed within SLA.
- Completed after SLA deadline.

The exact thresholds for approaching a deadline and the definition of the required completion milestone require approval.

### 7.4 SLA Visibility

The dashboard must allow administrators to identify:

- The affected order.
- The assigned warehouse.
- The relevant SLA category.
- The SLA deadline.
- The breach status.
- The elapsed time or delay, where available.

Customer-sensitive information must not be exposed
