# Inventory Management Specification

**Specification ID:** AC-05  
**Specification Name:** Atomic Inventory Management  
**Related Acceptance Criteria:** AC-03, AC-04, AC-05, AC-08  
**Status:** Draft — Pending Human Review and Approval

---

## 1. Purpose

This specification defines the inventory management behaviour required by the E-Commerce Order Fulfillment Platform.

The system must deduct inventory atomically when an order enters the `CONFIRMED` state. If an order is cancelled before it reaches `PACKED`, the deducted inventory must be restored.

The system must prevent inventory quantities from becoming negative, including when multiple orders attempt to consume the same stock concurrently.

## 2. Scope

This specification covers:

- Inventory tracking by product and warehouse.
- Inventory deduction during order confirmation.
- Atomic processing of multi-item orders.
- Inventory restoration when an eligible order is cancelled before packing.
- Prevention of negative inventory.
- Inventory transaction history and auditability.
- Concurrency control and duplicate-request protection.
- Automated testing of inventory rules.

This specification does not define warehouse routing algorithms, product catalogue management, purchasing, supplier replenishment, or physical stocktaking procedures.

## 3. Business Rules

### BR-INV-001: Inventory Must Be Warehouse-Specific

Inventory must be maintained for each product at each warehouse.

The system must identify the warehouse associated with an order before deducting inventory for that order.

### BR-INV-002: Deduction on Order Confirmation

When an order successfully transitions to `CONFIRMED`, the system must deduct the required quantities from the assigned warehouse's inventory.

Inventory deduction and the order confirmation operation must succeed or fail together.

### BR-INV-003: Atomic Multi-Item Deduction

For an order containing multiple products, all required inventory deductions must be processed as one atomic operation.

If any product has insufficient inventory, none of the deductions for that order may be committed.

The order must not transition to `CONFIRMED` if the inventory deduction fails.

### BR-INV-004: No Negative Inventory

The system must never allow an inventory balance to become negative.

Every deduction must verify that sufficient stock exists before committing the balance update.

### BR-INV-005: Inventory Restoration on Eligible Cancellation

When an order is successfully cancelled before reaching `PACKED`, the inventory deducted for that order must be restored.

The restoration must be performed exactly once for each applicable inventory deduction.

The precise handling of items that have already been physically picked must follow an approved warehouse-return procedure.

### BR-INV-006: No Duplicate Inventory Processing

Repeated confirmation or cancellation requests must not cause duplicate inventory deductions or restorations.

The system must make these operations idempotent.

### BR-INV-007: Inventory History Must Be Auditable

Every inventory deduction and restoration must generate an inventory transaction record.

Existing inventory transaction records must not be overwritten or deleted.

### BR-INV-008: Picking Must Not Deduct Inventory Twice

Inventory is deducted during order confirmation.

The subsequent picking operation under AC-06 must not deduct the same quantities again.

Picking represents the physical collection of inventory already accounted for by the confirmation operation.

## 4. Inventory Data Requirements

The inventory model must support the following conceptual information:

| Field | Description |
|---|---|
| warehouse_id | Identifies the warehouse holding the inventory |
| product_id | Identifies the product |
| available_quantity | Current quantity available for allocation |
| updated_at | Timestamp of the most recent balance update |

The inventory transaction history must support:

| Field | Description |
|---|---|
| transaction_id | Unique inventory transaction identifier |
| order_id | Related order identifier, when applicable |
| warehouse_id | Warehouse associated with the transaction |
| product_id | Product affected by the transaction |
| quantity | Quantity deducted or restored |
| transaction_type | Type of inventory operation |
| created_at | Transaction timestamp |
| reason | Explanation for the inventory operation |

These are conceptual requirements. The final database schema and exact field types must be agreed during implementation planning.

## 5. Inventory Deduction Workflow

### 5.1 Trigger

Inventory deduction must be triggered as part of the order transition from `CREATED` to `CONFIRMED`.

The order must have:

- Successfully completed the required validation under AC-02.
- An eligible warehouse assignment under AC-03.
- Sufficient inventory at the assigned warehouse for every order item.
- A valid lifecycle transition under AC-04.

### 5.2 Processing Steps

1. Receive the order confirmation request.
2. Verify that the order exists and is eligible for confirmation.
3. Identify the assigned warehouse.
4. Retrieve the inventory balances for all products in the order.
5. Verify that every requested quantity is available.
6. Begin an atomic database transaction.
7. Deduct the required quantities from the relevant inventory balances.
8. Record an inventory deduction transaction for each affected product.
9. Update the order state to `CONFIRMED`.
10. Commit the transaction.

If any operation fails, the transaction must be rolled back so that neither the inventory deductions nor the order confirmation are partially committed.

### 5.3 Insufficient Inventory

If any product has insufficient inventory:

- No inventory balance may be deducted for the order.
- The order must not transition to `CONFIRMED`.
- An appropriate business error must be returned.
- The failure must be logged without exposing customer-sensitive information.

The exact error response and whether the order should transition to `ON_HOLD` require approval.

## 6. Inventory Restoration Workflow

### 6.1 Trigger

Inventory restoration must be triggered when an order is successfully cancelled before it reaches `PACKED`, in accordance with AC-08.

### 6.2 Processing Steps

1. Receive the cancellation request.
2. Verify that the order is eligible for cancellation.
3. Retrieve the original inventory deduction transactions for the order.
4. Verify that those deductions have not already been restored.
5. Begin an atomic database transaction.
6. Restore the applicable quantities to the corresponding warehouse inventory balances.
7. Record inventory restoration transactions.
8. Update the order state to `CANCELLED`.
9. Commit the transaction.

If restoration or cancellation processing fails, the transaction must be rolled back to prevent inconsistent order and inventory records.

### 6.3 Restoration Restrictions

- Inventory must be restored to the warehouse from which it was originally deducted.
- Inventory must not be restored more than once for the same deduction.
- Restoration must be linked to the original deduction transaction.
- Inventory history must retain both the original deduction and the subsequent restoration.
- Physical items already picked may require verification and return-to-stock handling before they can be considered available again.

## 7. Atomicity and Concurrency Control

The inventory service must protect stock balances when multiple orders are confirmed concurrently.

The implementation must use an appropriate database concurrency-control mechanism, such as:

- Row-level locking.
- Conditional balance updates.
- Optimistic locking with version checks.
- Database transactions with appropriate isolation.

The selected approach must ensure that two concurrent confirmation requests cannot both consume the same available stock.

For multi-item orders, the system must maintain all-or-nothing behaviour even when different product balances are updated.

## 8. Inventory Transaction Types

The following transaction types are proposed:

| Transaction Type | Description |
|---|---|
| ORDER_CONFIRMATION_DEDUCTION | Inventory deducted when an order is confirmed |
| ORDER_CANCELLATION_RESTORATION | Inventory restored following eligible cancellation |

Additional transaction types, such as authorised manual stock adjustments, may be introduced through a separately approved specification.

## 9. Error Handling

The inventory service must handle the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| Product inventory not found | Reject confirmation without deducting stock |
| Insufficient inventory | Reject confirmation without partial deductions |
| Warehouse assignment missing | Reject confirmation |
| Concurrent stock deduction | Prevent negative inventory through concurrency control |
| Database transaction failure | Roll back all affected changes |
| Duplicate confirmation request | Prevent repeated deduction |
| Duplicate cancellation request | Prevent repeated restoration |
| Original deduction transaction missing | Reject or flag restoration for investigation |
| Inventory restoration failure | Roll back cancellation and restoration together |

Error responses must be consistent with the API error-handling standards defined in the application specification.

## 10. Audit and Logging Requirements

The system must:

- Record every committed inventory deduction.
- Record every committed inventory restoration.
- Associate transactions with the relevant order and warehouse.
- Preserve inventory transaction history.
- Record timestamps for inventory operations.
- Include correlation IDs in structured application logs.
- Avoid logging customer personal information in plaintext.
- Support investigation of failed or repeated inventory operations.

Inventory balances may be updated as the current-state projection, but transaction history must remain append-only.

## 11. Security Requirements

- Only authorised application services may modify inventory balances.
- Customer-facing requests must not directly modify warehouse inventory.
- Inventory operations must be performed through the approved service and controller boundaries.
- Administrative or manual inventory adjustments, if introduced, must require appropriate authorisation and auditing.
- Secrets and customer-sensitive information must not appear in inventory logs.

## 12. Acceptance Criteria

The implementation will be considered compliant when:

- [ ] Inventory is maintained separately for each product and warehouse.
- [ ] Inventory is deducted when an order successfully enters `CONFIRMED`.
- [ ] Multi-item deductions are atomic.
- [ ] Insufficient stock prevents order confirmation.
- [ ] Failed deductions do not leave partial inventory updates.
- [ ] Inventory balances can never become negative.
- [ ] Eligible cancellations before `PACKED` restore inventory.
- [ ] Inventory restoration occurs only once per original deduction.
- [ ] Repeated confirmation requests do not cause duplicate deductions.
- [ ] Repeated cancellation requests do not cause duplicate restorations.
- [ ] Picking does not deduct the same inventory a second time.
- [ ] Inventory transactions are auditable and append-only.
- [ ] Automated tests cover concurrent requests and transaction rollback.

## 13. Dependencies

| Dependency | Relationship |
|---|---|
| AC-02 — Order Validation | Confirms that an order passes required business validation |
| AC-03 — Warehouse Routing | Identifies the warehouse from which inventory must be deducted |
| AC-04 — Order Lifecycle | Defines the `CONFIRMED` and `CANCELLED` transitions |
| AC-06 — Picking | Uses inventory already deducted at confirmation |
| AC-08 — Cancellation | Initiates inventory restoration for eligible cancellations |
| NFR-01 | Requires fixed-point Decimal handling for monetary values |
| NFR-02 | Requires append-only inventory transaction history |
| NFR-08 | Requires inventory protection against negative balances |

## 14. Open Decisions Requiring Human Approval

The following decisions must be resolved before implementation:

1. **Inventory quantity model:** Are all products measured in whole units, or must fractional quantities be supported?
2. **Meaning of available quantity:** Does the inventory balance represent physical on-hand stock, or stock available for allocation after other commitments?
3. **Confirmation and deduction boundary:** Must the order state update and inventory deduction use the same database transaction?
4. **Warehouse assignment:** Must warehouse assignment always be completed before confirmation?
5. **Insufficient inventory outcome:** Should an order remain `CREATED`, move to `ON_HOLD`, or follow another approved outcome?
6. **Picked-item cancellation:** If an order is cancelled after picking but before packing, when can the collected items be restored to available inventory?
7. **Concurrent operations:** Which database locking or concurrency-control strategy should be used?
8. **Manual adjustments:** Are warehouse staff or administrators allowed to adjust inventory manually, and what authorisation is required?
9. **Restoration policy:** Should restored quantities immediately become available, or require a warehouse inspection or put-back confirmation?

These decisions must be reviewed before the implementation agents generate production code.

## 15. Governance

This specification follows the project governance rules:

- Production code, tests, and database migrations must be generated by Claude Code agents.
- Human changes to requirements must be reflected in the approved specification before code regeneration.
- Changes must be submitted through a reviewed GitLab Merge Request.
- Only synthetic data may be used during development and testing.

**End of Inventory Management Specification**
