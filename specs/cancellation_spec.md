# Order Cancellation Specification

**Specification ID:** AC-08  
**Specification Name:** Order Cancellation and Refund Processing  
**Related Acceptance Criteria:** AC-04, AC-05, AC-07, AC-08, AC-09  
**Status:** Draft — Pending Human Review and Approval

---

## 1. Purpose

This specification defines the order cancellation and refund process for the E-Commerce Order Fulfillment Platform.

The system must allow an eligible customer to cancel an order before it reaches the `PACKED` state.

A successful cancellation must:

- Update the order lifecycle state to `CANCELLED`.
- Restore inventory previously deducted for the order, in accordance with AC-05.
- Trigger a refund through a stubbed payment integration when applicable.
- Record the cancellation and refund processing history.
- Prevent duplicate cancellation and refund operations.

## 2. Scope

This specification covers:

- Customer cancellation eligibility.
- Order-state validation before cancellation.
- Cancellation processing and lifecycle updates.
- Inventory restoration.
- Stubbed refund processing.
- Cancellation and refund audit history.
- Duplicate-request and retry protection.
- Error handling and automated testing.

This specification does not define real payment-provider integration, detailed payment settlement procedures, return merchandise authorisation, or post-delivery returns.

## 3. Business Rules

### BR-CAN-001: Cancellation Eligibility

A customer may cancel an order only before it reaches the `PACKED` state.

The system must reject cancellation requests for orders that have already reached `PACKED` or a later lifecycle state.

### BR-CAN-002: Customer Ownership

A customer may cancel only an order that belongs to their authenticated customer account.

The system must not trust a customer identifier supplied directly by the client as proof of ownership.

### BR-CAN-003: Order Lifecycle Update

A successful cancellation must transition the order to `CANCELLED`.

The transition must follow the approved lifecycle rules defined in AC-04.

### BR-CAN-004: Inventory Restoration

When an eligible order is successfully cancelled, inventory deducted during order confirmation must be restored in accordance with AC-05.

Inventory must be restored to the warehouse from which it was originally deducted.

Inventory restoration must occur exactly once for each applicable original deduction.

### BR-CAN-005: Stubbed Refund Processing

The initial implementation must use a stubbed payment/refund integration.

The system must simulate refund processing without initiating real financial transactions.

### BR-CAN-006: Refund Eligibility

Refund processing must be based on the recorded payment information and the approved refund policy.

The system must distinguish between:

- Orders whose payment status was `PAID`.
- Orders whose payment status was `PENDING`.
- Orders that have already been refunded.
- Orders for which refund processing has failed.

A pending payment must not result in an invented or unsupported refund.

### BR-CAN-007: Idempotent Cancellation

Repeated cancellation requests must not:

- Cancel the same order more than once.
- Restore inventory more than once.
- Initiate duplicate successful refunds.
- Create conflicting cancellation records.

### BR-CAN-008: Cancellation Auditability

Every cancellation attempt must be auditable.

A successful cancellation must record the order, customer, timestamp, cancellation reason where supplied, inventory restoration outcome, and refund outcome.

### BR-CAN-009: Cancellation After Picking

An order may be cancelled after picking if it has not reached `PACKED`, subject to the approved warehouse-return procedure.

Physically collected items must not automatically be treated as available inventory without an approved return-to-stock process.

## 4. Cancellation Data Requirements

The cancellation model must support the following conceptual information:

| Field | Description |
|---|---|
| cancellation_id | Unique cancellation identifier |
| order_id | Order being cancelled |
| customer_id | Authenticated customer associated with the order |
| cancellation_reason | Reason supplied for cancellation, if applicable |
| cancellation_status | Processing outcome |
| requested_at | Cancellation request timestamp |
| completed_at | Successful cancellation timestamp |

The refund record must support:

| Field | Description |
|---|---|
| refund_id | Unique refund identifier |
| order_id | Related order |
| payment_reference | Reference to the original payment, when available |
| refund_amount | Amount requested for refund |
| currency | Currency associated with the refund |
| refund_status | Refund processing outcome |
| provider_reference | Reference returned by the stubbed payment integration |
| created_at | Refund request timestamp |
| completed_at | Successful refund timestamp, when applicable |

These are conceptual requirements. The final database schema and exact field types must be agreed during implementation planning.

## 5. Cancellation Workflow

### 5.1 Trigger

Cancellation begins when an authenticated customer submits a cancellation request for an order.

### 5.2 Processing Steps

1. Authenticate the requesting customer.
2. Retrieve the requested order.
3. Verify that the order belongs to the authenticated customer.
4. Verify that the order is eligible for cancellation.
5. Verify that the current lifecycle state is before `PACKED`.
6. Check whether the order has already been cancelled.
7. Retrieve the original inventory deduction records.
8. Determine whether inventory restoration requires warehouse return handling.
9. Begin an atomic cancellation transaction or an approved recoverable workflow.
10. Restore eligible inventory in accordance with AC-05.
11. Update the order state to `CANCELLED`.
12. Record the cancellation event and audit information.
13. Determine refund eligibility using the recorded payment status.
14. Initiate the stubbed refund process when a refund is applicable.
15. Record the refund outcome.
16. Return the cancellation and refund status to the customer.

The system must ensure that cancellation and inventory restoration cannot leave the order and inventory in an inconsistent state.

### 5.3 Processing Consistency

The implementation must prevent an outcome in which:

- An order is marked `CANCELLED` but inventory is restored twice.
- Inventory is restored without a valid cancellation.
- A refund is successfully processed more than once.
- A cancellation request is reported as successful when its required transactional operations have failed.

If refund processing is performed outside the database transaction, the system must use a recoverable and idempotent workflow to handle provider failures.

## 6. Cancellation Eligibility Rules

The system must evaluate the current order lifecycle state before accepting cancellation.

| Current State | Cancellation Eligibility |
|---|---|
| `CREATED` | Eligible, subject to approved rules |
| `ON_HOLD` | Eligibility requires approval |
| `CONFIRMED` | Eligible |
| `PICKED` | Eligible, subject to warehouse return handling |
| `PACKED` | Not eligible |
| `SHIPPED` | Not eligible |
| `OUT_FOR_DELIVERY` | Not eligible |
| `DELIVERED` | Not eligible under this cancellation process |
| `CANCELLED` | Already cancelled; reject duplicate processing |
| `RETURN_INITIATED` | Not eligible under this cancellation process |

The final permitted states and transitions must match the approved order-lifecycle specification.

## 7. Inventory Restoration

### 7.1 Restoration Requirements

Inventory restoration must follow AC-05.

The system must:

- Identify the original inventory deductions for the order.
- Restore quantities to the original warehouse.
- Record restoration transactions.
- Link restoration transactions to the original deductions.
- Prevent duplicate restoration.
- Preserve append-only inventory history.

### 7.2 Orders Already Picked

If cancellation occurs after the order has reached `PICKED` but before `PACKED`, the system must account for the physical location and condition of collected items.

The system must not make physically collected items available for allocation until the approved warehouse return and verification process has completed.

The exact operational steps require approval.

## 8. Refund Processing

### 8.1 Refund Trigger

Refund processing must be initiated after cancellation has been accepted and refund eligibility has been established.

### 8.2 Payment Status Handling

| Original Payment Status | Expected Behaviour |
|---|---|
| `PAID` | Initiate the stubbed refund process according to the approved refund policy |
| `PENDING` | Do not initiate a refund unless an approved payment rule requires it |
| Invalid or missing status | Flag for investigation and do not invent a refund outcome |

### 8.3 Refund Amount

The refund amount must be determined using the approved payment and refund rules.

All monetary calculations must use fixed-point Decimal arithmetic.

The system must not use floating-point arithmetic for refund amounts.

The treatment of shipping charges, discounts, taxes, partial refunds, and other adjustments requires approval.

### 8.4 Stubbed Refund Provider

The initial implementation must use a stubbed refund provider.

The stub must support simulated success and failure outcomes so that refund behaviour can be tested.

No real payment-provider calls or financial transactions may be performed in the initial implementation.

### 8.5 Refund Outcome

The system must record the refund outcome separately from the cancellation lifecycle state.

A successful cancellation must not be silently reversed merely because refund processing is temporarily unavailable.

The order must remain `CANCELLED` after a valid cancellation, while refund processing can remain pending or failed until resolved under the approved recovery process.

## 9. Error Handling

The system must handle the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| Order not found | Return an appropriate not-found error |
| Order belongs to another customer | Reject the request |
| Unauthenticated request | Reject the request |
| Order already `PACKED` or later | Reject cancellation |
| Order already cancelled | Prevent duplicate processing |
| Invalid lifecycle transition | Reject cancellation |
| Inventory deduction record missing | Flag for investigation; do not invent a restoration |
| Inventory restoration failure | Do not report fully completed cancellation processing |
| Duplicate restoration request | Prevent duplicate inventory restoration |
| Refund provider failure | Record refund failure and support approved retry |
| Duplicate refund request | Prevent duplicate successful refund |
| Payment status is `PENDING` | Apply approved no-refund behaviour |
| Database transaction failure | Roll back affected transactional changes |

Error responses must follow the application-wide API error-handling standards.

## 10. Retry and Idempotency Requirements

Cancellation, inventory restoration, and refund processing must be safe against repeated requests.

The implementation must:

- Associate cancellation processing with the order.
- Prevent multiple successful cancellations for the same order.
- Prevent repeated inventory restoration.
- Use an idempotency mechanism for refund requests.
- Distinguish cancellation success from refund success.
- Preserve refund attempt history.
- Support safe recovery after temporary provider or database failures.

The retry limits, delay strategy, and final failure-handling process require approval.

## 11. Audit and Logging Requirements

The system must:

- Record every cancellation attempt.
- Record successful cancellation events.
- Record the authenticated customer associated with the request.
- Record cancellation timestamps and supplied reasons.
- Record inventory restoration transactions.
- Record refund requests and outcomes.
- Preserve cancellation, inventory
