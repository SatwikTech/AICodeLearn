# Order Lifecycle Specification

**Specification ID:** SPEC-AC-04  
**Requirement:** AC-04 -- Order Lifecycle Management  
**Status:** Draft -- Pending Human Review and Approval  
**Parent Specification:** `specs/app_spec.md`

**Related Specifications:**
- `specs/order_intake_spec.md`
- `specs/validation_spec.md`
- `specs/warehouse_routing_spec.md`
- `specs/inventory_spec.md` (to be created)
- `specs/picking_spec.md` (to be created)
- `specs/shipping_spec.md` (to be created)
- `specs/cancellation_spec.md` (to be created)
- `specs/order_tracking_spec.md` (to be created)

---

## 1. Purpose

Define the permitted lifecycle states, state transitions, transition rules, and enforcement requirements for customer orders throughout the fulfillment process.

The order lifecycle must ensure that:

- Orders progress through a controlled sequence of fulfillment states.
- Only permitted state transitions are accepted.
- Invalid transitions raise `InvalidOrderStateException`.
- Every successful state transition is recorded with a timestamp.
- Lifecycle history is retained for auditability and customer tracking.
- Order transitions comply with inventory, warehouse, picking, shipping, and cancellation requirements.

The lifecycle must provide a consistent state-management mechanism used by all backend services and authorized actors.

## 2. Scope

### 2.1 In scope

- Definition of order lifecycle states.
- Definition of valid and invalid state transitions.
- Enforcement of transition preconditions.
- Validation of state-transition requests.
- Implementation of `InvalidOrderStateException`.
- Recording of transition timestamps and associated information.
- Maintaining an auditable order lifecycle history.
- Handling of `ON_HOLD` orders.
- Handling of order cancellation.
- Handling of return initiation.
- Preventing unauthorized or invalid state changes.
- Automated testing of lifecycle behavior.

### 2.2 Out of scope

- Initial order intake and creation (AC-01).
- Business validation rules (AC-02).
- Warehouse selection and assignment (AC-03).
- Inventory deduction and restoration implementation (AC-05).
- Warehouse picking implementation (AC-06).
- Shipping-label generation and shipping-cost calculation (AC-07).
- Refund processing and detailed cancellation workflow (AC-08).
- Customer-facing order timeline presentation (AC-09).
- Administrative dashboard and fulfillment analytics (AC-10).
- Detailed return inspection, refund, and restocking workflows.

These responsibilities are defined in their respective specifications.

## 3. Order Lifecycle States

The system must support the following primary fulfillment states.

| State | Description |
|---|---|
| `CREATED` | Order has been successfully received from the upstream order feed. |
| `CONFIRMED` | Order has passed the required validation and confirmation checks and is accepted for fulfillment. |
| `PICKED` | Warehouse personnel have successfully collected all required order items. |
| `PACKED` | All required items have been packed and the order is ready for shipment. |
| `SHIPPED` | The order has been handed over to the shipping or delivery provider. |
| `OUT_FOR_DELIVERY` | The shipment is with the delivery provider and is undergoing final delivery. |
| `DELIVERED` | The order has been successfully delivered to the customer. |
| `ON_HOLD` | The order cannot proceed because validation or another approved business condition requires it to be held. |
| `CANCELLED` | The order has been cancelled through an authorized cancellation process. |
| `RETURN_INITIATED` | A return process has been initiated for an eligible order. |

The state values must be represented consistently across the backend application, database, API responses, and automated tests.

Additional lifecycle states must not be introduced by implementation agents without approval and a corresponding specification update.

## 4. Primary Fulfillment Flow

The normal order fulfillment flow is:

`CREATED → CONFIRMED → PICKED → PACKED → SHIPPED → OUT_FOR_DELIVERY → DELIVERED`

The system must enforce this sequence.

An order must not skip required fulfillment states.

For example:

- An order cannot move directly from `CREATED` to `PICKED`.
- An order cannot move from `CONFIRMED` directly to `PACKED`.
- An order cannot move from `PACKED` directly to `DELIVERED`.
- An order cannot move from `SHIPPED` directly to `DELIVERED` unless an explicitly approved alternative workflow is introduced.

The `ON_HOLD`, `CANCELLED`, and `RETURN_INITIATED` states are additional lifecycle outcomes and must follow their respective business rules.

## 5. Valid State Transitions

The following transition table defines the proposed lifecycle rules.

| Current state | Requested state | Validity | Conditions |
|---|---|---|---|
| `CREATED` | `CONFIRMED` | Valid | Required validation and confirmation checks succeed. |
| `CREATED` | `ON_HOLD` | Valid | Required business validation fails or an approved hold condition occurs. |
| `ON_HOLD` | `CREATED` | Proposed | Hold is resolved and revalidation permits processing. Requires approval. |
| `ON_HOLD` | `CANCELLED` | Proposed | Authorized cancellation is accepted. Subject to AC-08. |
| `CONFIRMED` | `PICKED` | Valid | All required items have been successfully picked. |
| `CONFIRMED` | `CANCELLED` | Valid | Authorized cancellation before packing is accepted. |
| `PICKED` | `PACKED` | Valid | Packing requirements are satisfied. |
| `PICKED` | `CANCELLED` | Proposed | Cancellation is permitted before packing, subject to AC-08. |
| `PACKED` | `SHIPPED` | Valid | Shipping handover requirements are satisfied. |
| `SHIPPED` | `OUT_FOR_DELIVERY` | Valid | Delivery provider reports that the shipment is out for delivery. |
| `OUT_FOR_DELIVERY` | `DELIVERED` | Valid | Successful delivery is confirmed. |
| `DELIVERED` | `RETURN_INITIATED` | Proposed | Return eligibility and initiation requirements are satisfied. |

Transitions marked proposed must not be treated as approved behavior until the relevant business decisions are finalized.

The system must reject every transition that is not explicitly permitted.

## 6. Transition Preconditions

Every state transition must satisfy its applicable business preconditions.

### 6.1 CREATED to CONFIRMED

An order may enter `CONFIRMED` only when:

- The order exists.
- Required order information is present.
- AC-02 validation has succeeded.
- Payment status satisfies the approved payment requirements.
- Required warehouse assignment conditions are satisfied.
- Required inventory checks and inventory operations have succeeded.
- The order is still in `CREATED`.

Inventory deduction on confirmation is governed by AC-05.

The exact sequence between warehouse assignment, inventory reservation, inventory deduction, and confirmation must be coordinated across AC-03 and AC-05.

### 6.2 CREATED to ON_HOLD

An order may enter `ON_HOLD` when a required business validation fails.

Examples include:

- Product not found.
- Invalid item quantity.
- Insufficient stock.
- Missing required shipping address information.
- Invalid shipping address.
- Pending payment.
- Invalid payment status.

The system must record the reason for the hold.

The detailed validation rules and reason codes are defined in `specs/validation_spec.md`.

### 6.3 ON_HOLD recovery

An order in `ON_HOLD` must not proceed through normal fulfillment transitions until the hold condition has been resolved.

The proposed recovery process is:

1. Identify the recorded hold reason.
2. Resolve the underlying business issue.
3. Execute the required revalidation.
4. Record the validation result.
5. Permit the order to resume fulfillment through an approved transition.

Whether the order returns to `CREATED` or proceeds through another approved transition must be finalized before implementation.

A successful revalidation must not silently change the order's status.

### 6.4 CONFIRMED to PICKED

The transition is allowed only when:

- The order is assigned to a valid warehouse.
- The acting warehouse worker is authorized for that warehouse.
- All required order items have been collected.
- The collected quantities match the required quantities.
- The picking operation has succeeded.

Partial picks must raise `PartialPickException`.

A partial pick must leave the order in `CONFIRMED`.

The detailed picking workflow is defined in `specs/picking_spec.md`.

### 6.5 PICKED to PACKED

The transition is allowed only when:

- The order is in `PICKED`.
- All required items have been successfully picked.
- Packing requirements are satisfied.
- The packing operation has been successfully recorded.
- Required shipping preparation conditions are met.

The detailed packing and shipping preparation requirements are defined in `specs/shipping_spec.md`.

### 6.6 PACKED to SHIPPED

The transition is allowed only when:

- The order is in `PACKED`.
- Shipping requirements have been satisfied.
- The shipping handover has been confirmed.
- Required shipping information has been recorded.
- The tracking information is available as required by AC-07.

The system must not mark an order as `SHIPPED` merely because a shipping label has been generated.

Label generation and shipment handover are distinct business events.

### 6.7 SHIPPED to OUT_FOR_DELIVERY

The transition is allowed only when:

- The order is in `SHIPPED`.
- A valid shipment exists.
- The delivery provider or approved shipment-processing mechanism reports the out-for-delivery event.
- The transition is recorded successfully.

### 6.8 OUT_FOR_DELIVERY to DELIVERED

The transition is allowed only when:

- The order is in `OUT_FOR_DELIVERY`.
- Successful delivery has been confirmed through the approved delivery mechanism.
- The delivery event has been recorded.

The system must not mark an order as `DELIVERED` based only on an elapsed delivery estimate.

### 6.9 DELIVERED to RETURN_INITIATED

Return initiation must follow the approved return policy.

The system must verify the applicable return eligibility conditions and record the return-initiation event.

The exact return window, eligibility rules, authorization, and subsequent return lifecycle remain subject to the return requirements and human approval.

## 7. Cancellation Integration

Cancellation must be governed by AC-08.

The proposed cancellation boundary is:

- Orders may be cancelled before entering `PACKED`.
- Orders in `PACKED` or later states must not use the ordinary pre-packing cancellation transition.
- Cancellation must be authorized and recorded.
- Required inventory restoration and refund processing must follow AC-08.
- A cancellation request must not directly modify the order state without passing through the lifecycle service.

The exact permitted cancellation transitions from `CREATED`, `ON_HOLD`, `CONFIRMED`, and `PICKED` must be finalized in the cancellation specification.

An order in `CANCELLED` must not return to the normal fulfillment lifecycle.

## 8. Return Lifecycle Integration

`RETURN_INITIATED` represents the beginning of a return process.

It must not be treated as equivalent to `CANCELLED`.

The return process is separate from the original order fulfillment lifecycle.

The following decisions remain open:

- Whether returns can be initiated only after `DELIVERED` or also before delivery.
- The return eligibility window.
- Whether a return can cover individual order items or only the complete order.
- How returned inventory is inspected and restocked.
- Whether refunds are triggered at return initiation or after return verification.
- Whether additional return states are required.

Until these decisions are approved, implementation agents must not invent additional return states or workflows.

## 9. Invalid State Transition Handling

The system must enforce lifecycle rules through a centralized order lifecycle mechanism.

Any request to perform an invalid transition must raise:

`InvalidOrderStateException`

The exception must contain enough structured information to identify the invalid operation without exposing sensitive data.

Proposed exception information:

- `order_id`
- `current_state`
- `requested_state`
- `error_code`
- `message`
- `correlation_id`, where available

Example:

An order is currently in `CREATED` and a request attempts to move it directly to `SHIPPED`.

Expected behavior:

- The transition is rejected.
- `InvalidOrderStateException` is raised.
- The order's current state remains `CREATED`.
- No invalid transition event is recorded as a successful state change.
- The error is logged using the approved structured logging format.

The API layer must map the exception to an appropriate client response using the common error-response contract defined in `app_spec.md`.

## 10. State Transition History

Every successful state transition must produce an auditable lifecycle history record.

The proposed history record includes:

| Field | Description |
|---|---|
| `event_id` | Unique lifecycle event identifier |
| `order_id` | Related order identifier |
| `previous_state` | State before the transition |
| `new_state` | State after the transition |
| `transitioned_at` | Timestamp of the transition |
| `actor_id` | Authorized actor or system process |
| `reason_code` | Business reason for the transition, where applicable |
| `reason_description` | Human-readable explanation, where appropriate |
| `correlation_id` | Request correlation identifier |

Exact fields and data types must be finalized during data design.

### 10.1 Append-only history

Lifecycle history must be append-only.

Once a successful transition event is recorded:

- It must not be silently modified.
- It must not be deleted to conceal a previous transition.
- Corrections must be represented through additional auditable events where an approved correction process exists.

The current order state may be maintained as an updateable projection for efficient queries.

Updating the current-state projection must not modify or erase the historical transition records.

This distinction is required by NFR-02.

### 10.2 Timestamp requirements

Every successful transition must have a timestamp.

The system must use a consistent timestamp representation and storage convention.

The chosen timezone convention and timestamp serialization format must be confirmed in the application specification.

## 11. Concurrency and Transaction Consistency

Lifecycle transitions must be protected against concurrent updates.

The system must prevent two simultaneous requests from independently applying incompatible transitions to the same order.

The implementation must ensure:

- The current order state is checked before transition.
- The requested transition is validated against the current state.
- The state update and history event are persisted consistently.
- Failed transitions do not leave partial state changes.
- Concurrent requests cannot silently overwrite each other's transitions.

The implementation strategy may use database transactions, optimistic locking, version checks, or another approved concurrency-control mechanism.

The exact strategy must be finalized during technical design.

## 12. Security and Authorization

Lifecycle operations must comply with the security and authorization requirements in `specs/app_spec.md`.

The system must enforce authorization at the backend controller and service boundaries.

The proposed authorization responsibilities are:

| Actor | Lifecycle responsibilities |
|---|---|
| CUSTOMER | View order status and request cancellation where permitted. |
| WAREHOUSE_WORKER | Perform authorized picking and packing-related transitions for orders in the assigned warehouse. |
| ADMIN | Perform authorized administrative actions according to approved policies. |
| SYSTEM | Perform automated transitions triggered by validated internal business events. |

Warehouse workers must not modify orders belonging to another warehouse.

Customers must not directly change order states.

The exact authorization matrix and administrative override policy must be finalized before implementation.

## 13. Logging and Audit Requirements

Lifecycle operations must comply with NFR-02, NFR-03, and NFR-06.

Requirements:

- Record successful state transitions.
- Retain historical transition events.
- Record invalid transition attempts in application logs.
- Use structured JSON logs.
- Include request correlation identifiers and `order_id` where available.
- Avoid logging customer PII in plaintext.
- Avoid logging credentials, secrets, or sensitive authentication information.
- Preserve the distinction between successful business transitions and failed requests.

Only synthetic or dummy data may be used during development and testing.

## 14. API and Service Requirements

All lifecycle transitions must pass through the centralized order lifecycle service.

Individual controllers and domain services must not independently modify the order state.

The application architecture must provide:

- A centralized transition-validation mechanism.
- A consistent state-transition interface.
- Appropriate authorization checks.
- Consistent exception handling.
- Atomic persistence of current state and transition history.
- Support for internal service-triggered transitions.
- A consistent API error-response format.

The exact endpoint paths and request/response schemas are subject to API design approval.

## 15. Acceptance Criteria

The implementation will be considered compliant with AC-04 when the following conditions are demonstrated:

| ID | Acceptance condition |
|---|---|
| OL-01 | The system supports the approved order lifecycle states. |
| OL-02 | The system enforces the normal fulfillment sequence. |
| OL-03 | A `CREATED` order can move to `CONFIRMED` only when required confirmation conditions are satisfied. |
| OL-04 | A `CREATED` order can move to `ON_HOLD` when an approved hold condition occurs. |
| OL-05 | Orders in `ON_HOLD` cannot proceed through normal fulfillment without approved recovery. |
| OL-06 | A `CONFIRMED` order can move to `PICKED` only after all required items have been successfully picked. |
| OL-07 | Partial picking raises `PartialPickException` and leaves the order in `CONFIRMED`. |
| OL-08 | A `PICKED` order can move to `PACKED` only when packing conditions are satisfied. |
| OL-09 | A `PACKED` order can move to `SHIPPED` only after the required shipment handover conditions are met. |
| OL-10 | A `SHIPPED` order can move to `OUT_FOR_DELIVERY` following a valid delivery event. |
| OL-11 | An `OUT_FOR_DELIVERY` order can move to `DELIVERED` only after successful delivery confirmation. |
| OL-12 | The system supports `CANCELLED` according to the approved AC-08 cancellation policy. |
| OL-13 | The system supports `RETURN_INITIATED` according to the approved return policy. |
| OL-14 | Invalid state transitions raise `InvalidOrderStateException`. |
| OL-15 | Invalid transitions do not modify the current order state. |
| OL-16 | Every successful transition creates an append-only history record with a timestamp. |
| OL-17 | The current state and corresponding history record are persisted consistently. |
| OL-18 | Concurrent transition requests cannot create conflicting lifecycle updates. |
| OL-19 | Lifecycle operations enforce the approved role and warehouse authorization rules. |
| OL-20 | Lifecycle processing complies with audit, logging, and synthetic-data requirements. |

## 16. Testing Requirements

Backend lifecycle tests must be implemented using Pytest.

### 16.1 Unit tests

Tests must cover:

- Every approved valid transition.
- Every invalid transition.
- `InvalidOrderStateException`.
- Transition precondition failures.
- `ON_HOLD` behavior.
- Cancellation transition restrictions.
- Return initiation restrictions.
- State-history event creation.
- Timestamp recording.
- Authorization checks.

### 16.2 Integration tests

Tests must cover:

- Successful order progression through the normal lifecycle.
- Order validation integration.
- Warehouse assignment integration.
- Picking integration.
- Packing and shipping integration.
- Cancellation integration.
- Return initiation integration.
- Atomic persistence of current state and history.
- Database transaction failures.
- Concurrent transition requests.
- Rejection of invalid state transitions.

### 16.3 Architecture and security tests

Tests must verify:

- Order states cannot be changed outside the approved lifecycle service.
- Shipped orders cannot have protected business fields mutated, while legitimate subsequent lifecycle transitions remain possible.
- Customers cannot directly modify order states.
- Warehouse workers cannot transition orders outside their assigned warehouse.
- Historical transition records cannot be silently modified or deleted.
- Customer PII is not logged in plaintext.
- Synthetic data is used throughout automated tests.

## 17. Open Decisions Requiring Human Approval

The following decisions must be finalized before implementation:

1. **ON_HOLD recovery:** Should an order return to `CREATED` after successful revalidation, or should it use a dedicated recovery transition?
2. **ON_HOLD cancellation:** Can an order in `ON_HOLD` be cancelled?
3. **Cancellation boundary:** Confirm whether cancellation is permitted in `CREATED`, `CONFIRMED`, and `PICKED`, but prohibited from `PACKED` onward.
4. **Routing sequence:** Does warehouse assignment occur before or after `CONFIRMED`?
5. **Inventory deduction:** Confirm the exact relationship between `CONFIRMED` and atomic inventory deduction under AC-05.
6. **Picking failure:** Confirm that a partial pick leaves the order in `CONFIRMED` and define the handling of any already-collected items.
7. **Packing transition:** Define the precise conditions required for `PICKED` to become `PACKED`.
8. **Shipping transition:** Define the event that confirms shipment handover and permits `SHIPPED`.
9. **Delivery confirmation:** Identify the authoritative source for delivery confirmation.
10. **Return eligibility:** Can return initiation occur only after `DELIVERED`, or are additional cases supported?
11. **Return lifecycle:** Are additional return states required beyond `RETURN_INITIATED`?
12. **Administrative overrides:** Can an administrator correct or override a lifecycle state, and under what audit requirements?
13. **Concurrency strategy:** Select the database-level mechanism for protecting state transitions.
14. **History schema:** Finalize lifecycle event fields, timestamp conventions, and retention policy.
15. **Authorization matrix:** Finalize lifecycle permissions for CUSTOMER, WAREHOUSE_WORKER, ADMIN, and SYSTEM.

Claude Code agents must not independently invent or finalize these business decisions.

## 18. Approval and Change Control

This specification remains a draft until reviewed and approved by the human engineer.

Once approved:

- It becomes the authoritative detailed specification for AC-04.
- All order state changes must follow its approved transition rules.
- Other specifications that introduce lifecycle changes must remain consistent with it.
- Any change to lifecycle behavior must be reflected in the relevant specifications before implementation is regenerated.
- Lifecycle implementation, tests, and database migrations must be generated by Claude Code agents in accordance with the No-Hand-Coding Rule.
- All changes must follow the Virtusa GitLab feature-branch and Merge Request workflow.

---

**End of Order Lifecycle Specification**
