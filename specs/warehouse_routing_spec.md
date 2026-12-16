# Warehouse Routing Specification

**Specification ID:** SPEC-AC-03  
**Requirement:** AC-03 -- Warehouse Routing and Assignment  
**Status:** Draft -- Pending Human Review and Approval  
**Parent Specification:** `specs/app_spec.md`  
**Related Specifications:**
- `specs/validation_spec.md`
- `specs/order_lifecycle_spec.md` (to be created)
- `specs/inventory_spec.md` (to be created)

---

## 1. Purpose

Define the business and system requirements for assigning an eligible customer order to an appropriate warehouse.

The warehouse routing engine must evaluate configurable routing rules using the following factors:

1. Proximity between the shipping destination and the warehouse.
2. Availability of the required inventory at the warehouse.
3. Remaining daily fulfillment capacity of the warehouse.

The system must select an eligible warehouse, record the assignment, and preserve the reason for the routing decision.

The routing process must be configurable so that routing priorities and warehouse eligibility rules can be changed without redesigning the order domain.

This specification covers AC-03 only. Inventory deduction, order confirmation, picking, packing, and the complete order lifecycle are governed by their respective specifications.

## 2. Scope

### 2.1 In scope

- Identifying orders eligible for warehouse routing.
- Retrieving available warehouse information.
- Evaluating warehouse operational eligibility.
- Checking warehouse-level stock availability for requested order items.
- Evaluating warehouse proximity to the shipping destination.
- Evaluating remaining daily warehouse capacity.
- Applying configurable routing rules.
- Selecting an eligible warehouse.
- Recording the warehouse assignment.
- Recording the reason for the assignment.
- Handling situations where no eligible warehouse is available.
- Maintaining assignment history for auditability.
- Automated testing of routing decisions and failure scenarios.

### 2.2 Out of scope

- Initial order creation (AC-01).
- Order business validation (AC-02).
- Inventory deduction or reservation (AC-05).
- Order picking and packing (AC-06 and AC-07).
- Shipping-label generation (AC-07).
- Order cancellation and refunds (AC-08).
- Customer order tracking presentation (AC-09).
- Administrative dashboard presentation (AC-10).
- Live integration with external mapping or geolocation providers.
- Live warehouse-management-system integration.

These capabilities are covered by other acceptance criteria or future integration decisions.

## 3. Routing Trigger and Preconditions

Warehouse routing must be initiated only for an order that is eligible for fulfillment.

### 3.1 Preconditions

Before routing begins:

- The order must exist in the platform.
- The order must have a valid order identifier.
- The order must contain one or more valid order items.
- The order must have a shipping destination.
- The order must have a recorded validation outcome.
- The order must have passed the required AC-02 validation checks.
- The order must be in a lifecycle state permitted for routing by the approved order lifecycle specification.

An order in `ON_HOLD` must not be assigned to a warehouse.

The exact trigger mechanism, including automatic routing after successful validation or an explicit routing request, must be aligned with AC-02 and AC-04 before implementation.

### 3.2 Routing eligibility

The routing engine must reject or defer routing when:

- The order does not exist.
- Required order information is unavailable.
- Validation has failed or remains unresolved.
- The order is already assigned and reassignment is not permitted.
- The order is in a lifecycle state that does not permit routing.

The system must return a clear routing outcome without silently assigning an unsuitable warehouse.

## 4. Warehouse Information

The routing engine must use persisted warehouse information.

Each warehouse should provide the following conceptual information:

| Field | Description |
|---|---|
| `warehouse_id` | Unique warehouse identifier |
| `warehouse_name` | Human-readable warehouse name |
| `location` | Warehouse location information |
| `latitude` | Warehouse latitude, if supported by the approved location model |
| `longitude` | Warehouse longitude, if supported by the approved location model |
| `operational_status` | Current operational status |
| `daily_capacity` | Configured daily fulfillment capacity |
| `capacity_used` | Capacity already consumed or committed |
| `available_capacity` | Remaining capacity for the applicable period |

The exact warehouse schema, location representation, and capacity fields must be finalized in the data design.

### 4.1 Warehouse operational status

The routing engine must consider warehouse operational status.

A warehouse that is inactive, closed, suspended, or otherwise unavailable must not be selected.

The approved warehouse status values and their meanings must be defined before implementation.

## 5. Routing Evaluation Rules

The routing engine must evaluate candidate warehouses using configurable rules.

A warehouse is eligible only when it satisfies all mandatory eligibility conditions.

### 5.1 Inventory availability

The routing engine must check whether the candidate warehouse has sufficient available inventory for every item in the order.

For each order item:

- The product identifier must resolve to a product tracked by the inventory system.
- The requested quantity must be valid.
- The warehouse must have sufficient available stock for the requested quantity.

A warehouse that cannot satisfy the inventory requirement for any required order item must not be considered eligible under the initial single-warehouse fulfillment approach.

The routing engine must not assume that inventory observed during routing remains available indefinitely.

Inventory deduction and concurrency protection are governed by AC-05.

The relationship between routing eligibility, inventory reservation, and inventory deduction must be finalized with the inventory specification.

### 5.2 Warehouse proximity

The routing engine must evaluate the proximity of each eligible warehouse to the order's shipping destination.

The proximity calculation must use the approved warehouse location and shipping-destination location data.

The initial implementation may use a deterministic distance calculation based on synthetic location data.

The following decisions require human approval:

- Supported distance calculation method.
- Whether straight-line or road-network distance is required.
- How incomplete or invalid location data is handled.
- Whether maximum delivery-distance limits apply.
- Whether distance is a mandatory eligibility condition or a ranking factor.

The system must not silently substitute an arbitrary location when required location data is unavailable.

### 5.3 Daily warehouse capacity

The routing engine must evaluate the remaining daily capacity of each candidate warehouse.

A warehouse must not be selected when it has no available capacity for the applicable routing period.

The system must distinguish between configured capacity and capacity already used or committed.

The capacity calculation must use a consistent business definition across routing and administrative reporting.

The following decisions remain open:

- Whether capacity is measured in order count, item count, units, workload points, or another approved measure.
- How capacity is consumed.
- Whether capacity is reserved at assignment or at a later lifecycle transition.
- How cancelled orders affect capacity.
- The applicable daily reset time and timezone.
- How orders that exceed the remaining capacity are handled.

The routing engine must not invent a capacity definition.

## 6. Configurable Routing Rules

Routing priorities must be configurable rather than permanently hardcoded into the application.

The configuration must support the three required routing factors:

- Warehouse proximity.
- Inventory availability.
- Daily warehouse capacity.

The system must distinguish between:

1. Mandatory eligibility conditions.
2. Ranking or prioritization rules used to choose among eligible warehouses.

Inventory sufficiency and available capacity are proposed as mandatory eligibility conditions.

Proximity is a proposed ranking factor, subject to the approved routing policy.

The exact priority order, weighting, tie-breaking behavior, and configuration mechanism require human approval.

### 6.1 Candidate evaluation

The routing engine should evaluate candidate warehouses in a consistent and explainable manner.

The evaluation must:

1. Retrieve warehouses that are operationally eligible.
2. Check whether each warehouse can fulfill the required order items.
3. Check remaining daily capacity.
4. Calculate or retrieve the approved proximity measure.
5. Apply the active routing configuration.
6. Select the highest-priority eligible warehouse.
7. Record the routing outcome and its reason.

The same input data and routing configuration should produce a deterministic result, unless a documented business rule explicitly permits otherwise.

### 6.2 Tie-breaking

If multiple warehouses have equivalent routing priority, the system must use an approved deterministic tie-breaking rule.

Possible tie-breaking approaches include:

- Shortest calculated distance.
- Greatest remaining capacity.
- Stable warehouse identifier ordering.

The final tie-breaking rule must be approved before implementation.

## 7. Warehouse Assignment

When an eligible warehouse has been selected, the system must associate the order with that warehouse.

The assignment must record sufficient information to explain the routing decision.

The proposed assignment information includes:

| Field | Description |
|---|---|
| `assignment_id` | Unique assignment record identifier |
| `order_id` | Assigned order identifier |
| `warehouse_id` | Selected warehouse identifier |
| `routing_rule_version` | Version or identifier of the applied routing configuration |
| `assignment_reason` | Explanation of why the warehouse was selected |
| `assigned_at` | Assignment timestamp |
| `assigned_by` | System or authorized actor responsible for assignment |
| `distance_value` | Calculated distance, if used by the approved routing policy |
| `capacity_snapshot` | Relevant capacity information at assignment time, if approved |

The final fields and data types must be confirmed during detailed data design.

### 7.1 Assignment consistency

The order-to-warehouse association and its corresponding assignment history must be persisted consistently.

A failed assignment operation must not leave an order partially assigned.

The assignment operation must use appropriate database transaction and concurrency controls.

If the warehouse's eligibility changes while routing is being processed, the system must re-evaluate the relevant eligibility conditions before committing the assignment.

### 7.2 Assignment reason

Every successful assignment must include a meaningful reason.

The reason should explain the relevant routing outcome, including the applicable proximity, inventory, capacity, and configuration factors.

A generic message such as "Warehouse assigned" is insufficient as the only audit explanation.

The system must not expose customer PII in assignment reasons or application logs.

## 8. No Eligible Warehouse

The routing engine must handle situations where no warehouse satisfies the required eligibility conditions.

When no eligible warehouse is found:

- The order must not be assigned to an unsuitable warehouse.
- The routing outcome must indicate that no eligible warehouse was available.
- The system must record the routing attempt and its outcome.
- The system must preserve a meaningful reason for the unsuccessful routing attempt.
- The order must not proceed to fulfillment actions that require a warehouse assignment.

The exact order state following unsuccessful routing must be defined in the order lifecycle specification.

The system must not automatically move an order to `ON_HOLD` solely because routing failed unless that transition is explicitly approved.

### 8.1 Proposed routing outcome codes

The following codes are proposed for review:

| Outcome code | Meaning |
|---|---|
| `WAREHOUSE_ASSIGNED` | An eligible warehouse was successfully assigned |
| `NO_ELIGIBLE_WAREHOUSE` | No warehouse satisfied the mandatory eligibility rules |
| `INSUFFICIENT_WAREHOUSE_STOCK` | Candidate warehouses could not satisfy the required inventory |
| `WAREHOUSE_CAPACITY_EXCEEDED` | No eligible warehouse had sufficient remaining capacity |
| `WAREHOUSE_UNAVAILABLE` | No operationally eligible warehouse was available |
| `ROUTING_DATA_INCOMPLETE` | Required routing information was missing or invalid |
| `ROUTING_CONFIGURATION_INVALID` | The active routing configuration could not be applied |

These are proposed machine-readable values. Their final names, meanings, and response behavior require approval.

## 9. Reassignment and Routing Retry

The initial routing implementation must prevent accidental duplicate assignment records or silent replacement of an existing assignment.

The following behavior requires human approval:

- Whether an order can be reassigned after its initial warehouse assignment.
- Which lifecycle states permit reassignment.
- Which actors may request reassignment.
- Whether reassignment requires a reason.
- How the previous assignment is retained.
- Whether inventory or capacity reservations must be released.
- How failed routing attempts can be retried.

If reassignment is approved, the system must preserve the previous assignment history.

Existing assignment records must not be silently overwritten or deleted.

## 10. Order Lifecycle Integration

Warehouse routing must comply with the order lifecycle rules defined in `specs/order_lifecycle_spec.md`.

The routing engine must not independently invent or perform an order-state transition.

The assignment operation and any resulting lifecycle transition must be coordinated through the approved lifecycle service.

The following decisions must be aligned with AC-04:

- The lifecycle state from which routing is permitted.
- Whether warehouse assignment occurs before or after `CONFIRMED`.
- Whether assignment itself causes a state transition.
- The behavior when routing succeeds but a subsequent lifecycle transition fails.
- Whether an assigned order may be rerouted.

A warehouse assignment must not bypass validation or lifecycle controls.

## 11. Inventory and Capacity Consistency

The routing engine must use sufficiently current warehouse inventory and capacity information.

Routing must not itself deduct inventory unless explicitly defined by the approved AC-05 specification.

The system must avoid treating a routing-time stock check as a permanent inventory guarantee.

If multiple orders are routed concurrently, the system must use appropriate concurrency controls to prevent inconsistent assignment decisions.

The final strategy for inventory reservation, capacity reservation, locking, and transaction boundaries must be defined in the relevant specifications.

## 12. Data Integrity and Auditability

The implementation must ensure:

- Every successful assignment references an existing order.
- Every successful assignment references an existing warehouse.
- An order cannot receive conflicting active assignments.
- The reason for each successful assignment is recorded.
- Failed routing attempts can be traced.
- Assignment history is retained.
- Reassignment, when approved, preserves previous assignment records.
- Failed database transactions do not leave partial assignment data.

Historical assignment information must not be silently overwritten.

The assignment-history retention and access policy must follow the project's audit governance.

## 13. Security and Logging

The implementation must comply with the security requirements in `specs/app_spec.md` and `.claude/rules/development-governance.md`.

Requirements:

- Routing operations must be enforced by backend services.
- Only authorized system processes or actors may initiate or administer routing.
- Warehouse workers must not gain access to orders outside their assigned warehouse.
- Customer shipping addresses and contact information must never be logged in plaintext.
- Logs must use structured JSON format.
- Logs must include a request correlation identifier and `order_id` where available.
- Routing failures must not expose stack traces or sensitive information.
- Only synthetic or dummy data may be used during development and testing.
- Credentials and secrets must not be hardcoded or committed to Git.

The exact authorization rules for manual routing and reassignment must be finalized before implementation.

## 14. Error Handling

The routing process must handle expected failures clearly.

Expected scenarios include:

- Unknown order identifier.
- Order not eligible for routing.
- Order validation not completed or unsuccessful.
- Missing shipping-destination information.
- Missing warehouse location information.
- No eligible warehouse.
- Insufficient inventory.
- Insufficient daily capacity.
- Invalid routing configuration.
- Concurrent assignment conflict.
- Database or persistence failure.
- Unexpected routing-service failure.

Errors must use a consistent API error structure.

The system must distinguish between a valid business outcome, such as no eligible warehouse, and a technical failure, such as database unavailability.

Technical failures must not be reported as successful routing outcomes.

## 15. API and Integration Requirements

The routing capability must be exposed through the backend application service and API architecture defined in `specs/app_spec.md`.

The API design must define:

- Routing initiation mechanism.
- Request validation.
- Routing result structure.
- Assignment response.
- No-eligible-warehouse response.
- Error status-code mapping.
- Authorization requirements.
- Idempotency and duplicate-request behavior.

Exact endpoint paths and request/response schemas remain subject to API design approval.

The initial implementation must use local or synthetic warehouse, location, inventory, and capacity data.

No live mapping provider or external warehouse-management integration is required for the initial implementation.

## 16. Acceptance Criteria

The implementation will be considered compliant with AC-03 when the following conditions are demonstrated:

| ID | Acceptance condition |
|---|---|
| WR-01 | The system identifies orders eligible for warehouse routing. |
| WR-02 | Orders that have failed validation or are in `ON_HOLD` are not assigned to a warehouse. |
| WR-03 | The routing engine evaluates warehouse operational eligibility. |
| WR-04 | The routing engine checks whether a candidate warehouse has sufficient stock for every required order item. |
| WR-05 | The routing engine evaluates warehouse proximity using the approved location and distance rules. |
| WR-06 | The routing engine evaluates remaining daily warehouse capacity using the approved capacity definition. |
| WR-07 | The routing engine applies the active configurable routing rules. |
| WR-08 | The system selects an eligible warehouse according to the approved routing priorities and tie-breaking rules. |
| WR-09 | A successful assignment records the order, warehouse, timestamp, and assignment reason. |
| WR-10 | The system does not assign an order when no eligible warehouse is available. |
| WR-11 | Failed routing attempts produce a traceable outcome and meaningful reason. |
| WR-12 | Concurrent routing operations do not create conflicting active assignments. |
| WR-13 | Assignment history is preserved and is not silently overwritten. |
| WR-14 | Routing operations comply with authorization, logging, and synthetic-data requirements. |

## 17. Testing Requirements

Automated tests must be implemented using Pytest for backend behavior.

### 17.1 Unit tests

Tests must cover:

- Candidate warehouse eligibility.
- Operational-status filtering.
- Warehouse inventory sufficiency.
- Proximity calculation.
- Daily capacity evaluation.
- Configurable routing priorities.
- Tie-breaking behavior.
- Assignment reason generation.
- No-eligible-warehouse outcomes.
- Invalid routing configuration.

### 17.2 Integration tests

Tests must cover:

- Routing an eligible order.
- Retrieving warehouse, inventory, and capacity information.
- Persisting warehouse assignment and assignment history.
- Handling database transaction failures.
- Handling concurrent routing attempts.
- Preventing duplicate or conflicting assignments.
- Integration with order validation and lifecycle services.

### 17.3 Security and architecture tests

Tests must verify:

- Routing cannot bypass order validation.
- Orders in `ON_HOLD` cannot be assigned.
- Unauthorized actors cannot perform restricted routing operations.
- Warehouse workers cannot access orders outside their assigned warehouse.
- Customer PII is not written to plaintext logs.
- Assignment history is preserved.
- Synthetic data is used throughout automated testing.

### 17.4 Test data

All warehouse locations, warehouse capacity values, product inventory, orders, and customer destinations used in tests must be synthetic.

Real customer addresses, production inventory, and confidential Virtusa information must not be used.

## 18. Open Decisions Requiring Human Approval

The following decisions must be resolved before implementation:

1. **Routing trigger:** Should routing run automatically after successful validation, through an explicit API request, or through a background process?
2. **Routing and lifecycle sequence:** At which lifecycle state is warehouse assignment permitted, and does assignment trigger a state transition?
3. **Proximity calculation:** Should proximity use straight-line distance, road distance, or another method?
4. **Location data:** What location fields and coordinate format will be used for warehouses and shipping destinations?
5. **Missing location data:** How should routing behave when a warehouse or shipping destination has incomplete location information?
6. **Routing priorities:** Is proximity the primary ranking factor, or should inventory availability and capacity influence ranking beyond mandatory eligibility?
7. **Configurable rules:** Where will routing rules be stored and how can authorized administrators change them?
8. **Tie-breaking:** What deterministic rule should be applied when multiple warehouses have equivalent priority?
9. **Daily capacity:** Is capacity measured by order count, item count, unit count, workload, or another measure?
10. **Capacity accounting:** At what workflow stage is capacity consumed or reserved, and how is it released?
11. **Inventory relationship:** Is inventory reserved at routing time or only deducted when the order enters `CONFIRMED`?
12. **Concurrent routing:** What transaction, locking, or optimistic-concurrency strategy will protect assignments and capacity?
13. **Split fulfillment:** Can one order be fulfilled by multiple warehouses, or must one warehouse hold all required items?
14. **No eligible warehouse:** Should the order remain in its current state, enter a dedicated routing exception state, or follow another approved workflow?
15. **Retry behavior:** Which routing failures are retryable, and who or what may initiate a retry?
16. **Reassignment:** Can an order be reassigned after initial assignment, and under which lifecycle conditions?
17. **Authorization:** Which roles may initiate manual routing, change routing configuration, or request reassignment?
18. **Assignment history:** What retention, access, and audit policies apply to assignment records?

Claude Code agents must not independently invent or finalize these business decisions.

## 19. Approval and Change Control

This specification remains a draft until reviewed and approved by the human engineer.

Once approved:

- It becomes the authoritative detailed specification for AC-03.
- Warehouse routing implementation must comply with its approved requirements.
- Related decisions must remain consistent with `app_spec.md`, `validation_spec.md`, `order_lifecycle_spec.md`, and `inventory_spec.md`.
- Changes must be deliberate and documented.
- Affected specifications must be reviewed when routing rules change.
- Production code, tests, and database migrations must be generated by Claude Code agents in accordance with the No-Hand-Coding Rule.
- All changes must follow the Virtusa GitLab feature-branch and Merge Request workflow.

---

**End of Warehouse Routing Specification**
