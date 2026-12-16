# Warehouse Order Picking Specification

**Specification ID:** AC-06  
**Specification Name:** Warehouse Order Picking  
**Related Acceptance Criteria:** AC-03, AC-04, AC-05, AC-06, AC-08  
**Status:** Draft — Pending Human Review and Approval

---

## 1. Purpose

This specification defines the warehouse order-picking process for the E-Commerce Order Fulfillment Platform.

The system must allow an authorised warehouse worker to mark an order as `PICKED` after physically collecting all items required by that order.

The system must verify the collected items against the original order items. If the worker attempts to complete a pick with missing or incorrect quantities, the system must raise a `PartialPickException` and keep the order in the `CONFIRMED` state.

## 2. Scope

This specification covers:

- Warehouse worker authorisation.
- Retrieval of eligible orders for picking.
- Recording collected items and quantities.
- Validation against the original order items.
- Successful transition from `CONFIRMED` to `PICKED`.
- Partial-pick handling.
- Prevention of duplicate picking operations.
- Picking audit history.
- Automated tests for picking behaviour.

This specification does not define warehouse routing, inventory deduction, packing, shipping-label generation, or delivery operations.

## 3. Business Rules

### BR-PICK-001: Picking Eligibility

Only an order in the `CONFIRMED` state may enter the picking process.

Orders in other states must not be marked as `PICKED`.

### BR-PICK-002: Warehouse Assignment

An order must have an assigned warehouse before picking can begin.

Picking must be performed at the warehouse assigned to the order.

### BR-PICK-003: Worker Authorisation

Only an authenticated user with the `WAREHOUSE_WORKER` role may perform picking operations.

A warehouse worker may only pick orders assigned to their authorised warehouse.

Attempts to pick orders belonging to another warehouse must be rejected.

### BR-PICK-004: Collected Items Required

The warehouse worker must submit the list of collected items and their quantities.

The submitted list must be validated against the original order items.

### BR-PICK-005: Complete Picking Required

An order may transition to `PICKED` only when all required items and quantities have been successfully collected.

The collected item quantities must match the required order quantities.

### BR-PICK-006: Partial Pick Handling

If one or more required items are missing, or the collected quantities do not match the order requirements:

- The system must raise `PartialPickException`.
- The order must remain in `CONFIRMED`.
- The order must not transition to `PICKED`.
- The failed picking attempt must be recorded for audit purposes.
- The system must not mark the picking operation as successfully completed.

### BR-PICK-007: No Additional Inventory Deduction

Inventory is deducted during the order confirmation process under AC-05.

The picking process must not deduct inventory again.

Picking records the physical collection of inventory that has already been accounted for by the confirmation operation.

### BR-PICK-008: No Duplicate Successful Picking

A completed picking operation must not be executed more than once for the same order.

Repeated requests must not create duplicate successful picking records or repeat the lifecycle transition.

### BR-PICK-009: Picking Auditability

Every successful picking operation must create an auditable record containing the order, warehouse, worker, collected items, and timestamp.

Failed picking attempts must also be recorded without incorrectly changing the order state.

## 4. Picking Data Requirements

The picking process must support the following conceptual information:

| Field | Description |
|---|---|
| order_id | Identifies the order being picked |
| warehouse_id | Identifies the assigned warehouse |
| worker_id | Identifies the authenticated warehouse worker |
| product_id | Identifies a product in the order |
| required_quantity | Quantity originally requested in the order |
| collected_quantity | Quantity physically collected by the worker |
| picking_status | Outcome of the picking operation |
| picked_at | Timestamp of successful picking |

The picking history must support:

| Field | Description |
|---|---|
| picking_record_id | Unique picking record identifier |
| order_id | Related order |
| warehouse_id | Warehouse where picking was performed |
| worker_id | Worker who performed the operation |
| collected_items | Items and quantities collected |
| result | Successful or failed picking outcome |
| failure_reason | Reason for a failed attempt, when applicable |
| created_at | Timestamp of the recorded attempt |

These are conceptual requirements. The final database schema and exact field types must be agreed during implementation planning.

## 5. Picking Workflow

### 5.1 Trigger

Picking begins when an authorised warehouse worker requests an eligible `CONFIRMED` order for collection.

### 5.2 Processing Steps

1. Authenticate the requesting user.
2. Verify that the user has the `WAREHOUSE_WORKER` role.
3. Retrieve the requested order.
4. Verify that the order is in the `CONFIRMED` state.
5. Verify that the order has an assigned warehouse.
6. Verify that the assigned warehouse matches the worker's authorised warehouse.
7. Retrieve the original order items and required quantities.
8. Receive the collected items and quantities from the worker.
9. Compare the collected items against the original order items.
10. Verify that every required item has been collected in the correct quantity.
11. If all items match, record the successful picking operation.
12. Transition the order from `CONFIRMED` to `PICKED`.
13. Record the lifecycle event and picking audit information.

The successful picking record and lifecycle transition must be committed consistently so that the system cannot record a completed pick while leaving the order in an inconsistent lifecycle state.

## 6. Item Validation Rules

The system must validate the submitted collected-item list.

Validation must check:

- Every required product is included.
- No required product is missing.
- Collected quantities are positive.
- Collected quantities match the quantities required by the order.
- Duplicate product entries are handled according to an approved aggregation or rejection rule.
- Unexpected products not present in the original order are rejected.
- The submitted list is not empty when the order contains items.

The system must not accept a successful picking operation if any required item or quantity is missing or incorrect.

## 7. Partial Pick Handling

If the worker submits an incomplete or incorrect collected-item list, the system must raise `PartialPickException`.

Examples include:

| Scenario | Expected Behaviour |
|---|---|
| One or more required products are missing | Raise `PartialPickException` |
| Collected quantity is lower than required | Raise `PartialPickException` |
| Collected quantity is greater than required | Reject the picking attempt |
| Unexpected product is submitted | Reject the picking attempt |
| Collected quantity is zero or negative | Reject the picking attempt |
| No items are submitted | Reject the picking attempt |

For a partial pick:

- The order remains `CONFIRMED`.
- No successful `PICKED` lifecycle event is created.
- No inventory deduction or restoration occurs.
- The failed attempt is recorded.
- The worker receives an appropriate error response.

The exact API error response and whether the worker may submit a corrected pick immediately or must create a new attempt require approval.

## 8. Successful Picking Behaviour

When all collected items match the original order requirements:

- The picking operation is recorded as successful.
- The order transitions from `CONFIRMED` to `PICKED`.
- The worker and warehouse are recorded.
- The collected items and quantities are retained in the picking record.
- The lifecycle history receives a `PICKED` event.
- The operation is committed consistently.

The successful picking operation must not modify the original order-item requirements or deduct inventory a second time.

## 9. Error Handling

The system must handle the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| Order not found | Return an appropriate not-found error |
| Order not in `CONFIRMED` state | Reject the picking operation |
| Warehouse assignment missing | Reject the picking operation |
| Worker lacks required role | Reject the operation |
| Worker belongs to a different warehouse | Reject the operation |
| Missing collected items | Raise `PartialPickException` |
| Incorrect collected quantities | Raise `PartialPickException` or an appropriate validation error |
| Unexpected products submitted | Reject the picking operation |
| Duplicate successful picking request | Prevent duplicate completion |
| Concurrent picking requests | Allow only one successful lifecycle transition |
| Database transaction failure | Roll back inconsistent picking and lifecycle updates |

Error responses must follow the application-wide API error-handling standards.

## 10. Audit and Logging Requirements

The system must:

- Record successful picking operations.
- Record failed picking attempts.
- Associate each attempt with the order, warehouse, and worker.
- Record the collected items and quantities.
- Record the timestamp of each attempt.
- Record the outcome and failure reason where applicable.
- Maintain append-only picking and lifecycle history.
- Include request correlation IDs in structured application logs.
- Avoid logging customer personal information in plaintext.

A failed attempt must not overwrite or modify an earlier successful picking record.

## 11. Security Requirements

- Only authenticated warehouse workers may perform picking operations.
- Authorisation must be enforced at the controller or approved application boundary.
- A worker may only operate on orders assigned to their warehouse.
- Worker identity must come from the authenticated security context, not from an untrusted client-supplied identifier.
- Customers must not be allowed to invoke warehouse picking operations.
- Picking history must not be editable through ordinary worker operations.

## 12. Acceptance Criteria

The implementation will be considered compliant when:

- [ ] Only `CONFIRMED` orders can be picked.
- [ ] An order must have an assigned warehouse.
- [ ] Only authorised warehouse workers can perform picking.
- [ ] Workers can only pick orders assigned to their warehouse.
- [ ] Workers must submit the collected items and quantities.
- [ ] Collected items are validated against the original order.
- [ ] Complete and correct picking transitions the order to `PICKED`.
- [ ] Incomplete picking raises `PartialPickException`.
- [ ] Partial picking leaves the order in `CONFIRMED`.
- [ ] Failed picking attempts do not create successful lifecycle events.
- [ ] Picking does not deduct inventory a second time.
- [ ] Duplicate requests cannot create duplicate successful picking operations.
- [ ] Concurrent requests cannot cause conflicting lifecycle transitions.
- [ ] Picking operations and attempts are auditable.
- [ ] Automated tests cover successful, partial, unauthorised, duplicate, and concurrent picking attempts.

## 13. Dependencies

| Dependency | Relationship |
|---|---|
| AC-03 — Warehouse Routing | Assigns the warehouse responsible for fulfilling the order |
| AC-04 — Order Lifecycle | Defines the `CONFIRMED` to `PICKED` transition |
| AC-05 — Inventory Management | Deducts inventory at confirmation; picking must not deduct it again |
| AC-08 — Cancellation | Defines cancellation eligibility before packing |
| NFR-02 | Requires append-only lifecycle and audit history |
| NFR-04 | Defines authentication and warehouse-worker authorisation |
| NFR-08 | Requires architecture rules to be enforced through tests |

## 14. Open Decisions Requiring Human Approval

The following decisions must be resolved before implementation:

1. **Picking interface:** Will workers submit collected items through a web interface, an API, or both?
2. **Item identification:** Will workers identify products using product IDs, SKU values, barcode scans, or another approved mechanism?
3. **Partial-pick recovery:** Can workers correct and resubmit a partial pick immediately, or must a new picking attempt be created?
4. **Duplicate item entries:** Should repeated product entries be aggregated or rejected?
5. **Picking assignment:** Can multiple workers work on the same order, or must one worker own a picking operation?
6. **Concurrent attempts:** What should happen when two workers attempt to pick the same order at the same time?
7. **Picking after partial collection:** How should physically collected items be handled if the overall picking attempt fails?
8. **Cancellation after picking:** What warehouse return and inventory-restoration procedure is required when an order is cancelled after picking but before packing?
9. **Picking evidence:** Is additional evidence, such as barcode confirmation or a scan timestamp, required?

These decisions must be reviewed before implementation agents generate production code.

## 15. Governance

This specification follows the project governance rules:

- Production code, tests, and database migrations must be generated by Claude Code agents.
- Human changes to requirements must be reflected in the approved specification before code regeneration.
- Changes must be submitted through a reviewed GitLab Merge Request.
- Only synthetic data may be used during development and testing.

**End of Warehouse Order Picking Specification**
