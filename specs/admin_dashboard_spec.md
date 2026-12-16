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

Customer-sensitive information must not be exposed unnecessarily.

## 8. Daily Order Volume by Status

### 8.1 Purpose

The dashboard must provide daily visibility into order volumes grouped by lifecycle status.

### 8.2 Reporting Requirements

For the selected reporting date, the dashboard must display the number of qualifying orders for each applicable lifecycle status.

The report must account for the approved lifecycle states, including:

- `CREATED`
- `CONFIRMED`
- `PICKED`
- `PACKED`
- `SHIPPED`
- `OUT_FOR_DELIVERY`
- `DELIVERED`
- `ON_HOLD`
- `CANCELLED`
- `RETURN_INITIATED`

### 8.3 Calculation Definition

The project must explicitly decide whether daily order volume represents:

- Orders currently in each status at the end of the reporting date; or
- Status-transition events that occurred during the reporting date.

These are different measurements and must not be mixed.

The dashboard must also define how an order with multiple state transitions on the same day is counted.

### 8.4 Date and Timezone

The reporting date must follow the approved platform reporting timezone.

The date-boundary calculation must be consistent for all dashboard metrics.

## 9. Pick-Pack Throughput per Warehouse

### 9.1 Purpose

The dashboard must provide administrators with visibility into warehouse picking and packing performance.

### 9.2 Measurement Requirements

The dashboard must display picking and packing completion metrics grouped by warehouse.

The calculation must use recorded picking and packing events rather than inferred lifecycle states alone.

### 9.3 Proposed Metrics

The dashboard should support:

- Number of orders successfully picked.
- Number of orders successfully packed.
- Pick-to-pack completion duration, if approved.
- Throughput per selected reporting period.

### 9.4 Calculation Definition

The project must approve the final throughput formula.

Possible measurement units include:

- Completed orders per day.
- Completed picks per hour.
- Completed packed orders per day.
- Average elapsed time between `PICKED` and `PACKED`.

The dashboard must clearly label the selected metric and its measurement unit.

### 9.5 Warehouse Attribution

Picking and packing events must be attributed to the warehouse responsible for the operation.

Historical warehouse assignment information must be used where reassignment occurs.

## 10. Filtering and Reporting Requirements

The dashboard should support the following filters, subject to implementation approval:

- Reporting date.
- Reporting date range.
- Warehouse.
- Order lifecycle status.
- SLA breach status.

The dashboard must validate filter inputs and return results consistent with the selected reporting period.

If no records match the selected filters, the dashboard must display an appropriate empty state rather than an error or fabricated metric.

## 11. Error Handling

The system must handle the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| User is not authenticated | Reject dashboard access |
| User does not have `ADMIN` role | Reject dashboard access |
| Invalid reporting date | Return a validation error |
| Invalid warehouse filter | Return a validation error |
| Warehouse capacity configuration missing | Flag the metric as unavailable |
| Configured capacity is zero or negative | Reject or flag the capacity calculation |
| SLA configuration missing | Flag affected SLA metrics as unavailable |
| Required lifecycle data unavailable | Return an appropriate service error |
| Picking or packing history unavailable | Flag affected throughput metrics as unavailable |
| No orders match filters | Return an empty result with zero qualifying records |
| Dashboard data source unavailable | Return an appropriate service error |

The system must not substitute invented data when a required metric cannot be calculated.

## 12. Audit and Logging Requirements

The system must:

- Record administrative dashboard access where required by the security policy.
- Record the authenticated administrator identity.
- Record relevant reporting filters used for dashboard requests.
- Include request correlation IDs in structured application logs.
- Record dashboard data refresh timestamps.
- Avoid logging customer personal information in plaintext.
- Preserve the integrity of the underlying order, warehouse, inventory, picking, and packing records.

Dashboard access must not modify the underlying operational records.

## 13. Security Requirements

- Only authenticated administrators may access dashboard endpoints.
- Role authorisation must be enforced at the controller or approved application boundary.
- Dashboard APIs must not rely solely on frontend visibility controls.
- Customer personal information must not be exposed unnecessarily.
- Administrative reporting endpoints must validate all filters.
- Dashboard responses must not expose secrets, credentials, or internal configuration.
- Read-only reporting access must not provide a route for modifying operational data.

## 14. Acceptance Criteria

The implementation will be considered compliant when:

- [ ] Only authenticated `ADMIN` users can access the dashboard.
- [ ] Warehouse capacity utilisation is displayed for relevant warehouses.
- [ ] Capacity calculations use approved capacity definitions.
- [ ] Fulfillment SLA breaches are identified using approved thresholds.
- [ ] The dashboard distinguishes breached and non-breached orders.
- [ ] Daily order volumes are grouped by lifecycle status.
- [ ] The reporting date and timezone rules are applied consistently.
- [ ] Pick-pack throughput is displayed per warehouse.
- [ ] Throughput is calculated from recorded picking and packing events.
- [ ] Reporting filters return accurate results.
- [ ] Empty datasets are handled correctly.
- [ ] Unavailable or invalid metrics are identified rather than fabricated.
- [ ] Dashboard refresh timestamps are displayed.
- [ ] Dashboard operations are read-only.
- [ ] Automated tests cover metric calculations, filtering, authorisation, and missing data.

## 15. Dependencies

| Dependency | Relationship |
|---|---|
| AC-03 — Warehouse Routing | Provides warehouse assignment and capacity-related information |
| AC-04 — Order Lifecycle | Provides lifecycle states and transition history |
| AC-06 — Warehouse Picking | Provides successful picking records |
| AC-07 — Shipping Management | Provides shipment preparation information where required |
| AC-09 — Order Tracking | Uses consistent lifecycle and warehouse history |
| NFR-03 | Prohibits plaintext customer PII in logs |
| NFR-04 | Defines authentication and ADMIN authorisation |
| NFR-06 | Requires structured logs with correlation IDs and order IDs |
| NFR-08 | Requires architectural rules to be enforced through tests |

## 16. Open Decisions Requiring Human Approval

The following decisions must be resolved before implementation:

1. **Capacity definition:** What exactly constitutes consumed warehouse capacity?
2. **Capacity source:** Which service or data model supplies configured and consumed capacity?
3. **SLA definitions:** What fulfillment SLA thresholds apply, and do they vary by warehouse, order type, or shipping zone?
4. **SLA start event:** Does SLA measurement begin at order creation, confirmation, or another approved event?
5. **SLA completion milestone:** Is the target milestone `PACKED`, `SHIPPED`, or another lifecycle state?
6. **Approaching SLA:** How far ahead of the deadline should an order be flagged as approaching a breach?
7. **Daily order-volume definition:** Should the dashboard show end-of-day status counts or status-transition counts during the day?
8. **Reporting timezone:** Which timezone defines reporting-day boundaries?
9. **Throughput formula:** Which pick-pack measurement units and formulas are required?
10. **Reporting periods:** Should administrators be able to view daily, weekly, and monthly metrics?
11. **Data refresh frequency:** Should the dashboard refresh on demand, at a scheduled interval, or continuously?
12. **Warehouse reassignment:** How should orders reassigned between warehouses be attributed in historical throughput and capacity metrics?
13. **Dashboard presentation:** Which visualisations and export formats, if any, are required?

These decisions must be reviewed before implementation agents generate production code.

## 17. Governance

This specification follows the project governance rules:

- Production code, tests, and database migrations must be generated by Claude Code agents.
- Human changes to requirements must be reflected in the approved specification before code regeneration.
- Changes must be submitted through a reviewed GitLab Merge Request.
- Only synthetic data may be used during development and testing.

**End of Admin Dashboard Specification**
