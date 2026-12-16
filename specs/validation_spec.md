
# Order Validation Specification

**Specification ID:** SPEC-AC-02\
**Requirement:** AC-02 -- Order Validation\
**Status:** Draft -- Pending Human Review and Approval\
**Parent Specification:** `specs/app_spec.md`\
**Related Specification:** `specs/order_intake_spec.md`

------------------------------------------------------------------------

## 1. Purpose

Define the business and system requirements for validating an order
after it has been accepted through the order-intake process.

The validation process must check:

1.  Stock availability for the requested order items.
2.  The format and completeness of the shipping address.
3.  Whether the recorded payment status is `PAID`.

If one or more validation checks fail, the order must be moved to
`ON_HOLD` and the system must record the applicable reason code or
codes.

This specification covers AC-02. It does not define warehouse
assignment, inventory deduction, picking, shipping, or the complete
order lifecycle.

## 2. Scope

### 2.1 In scope

-   Validating an order in the `CREATED` state.
-   Checking that each requested product is known to the
    inventory/catalog data source used by the platform.
-   Checking whether sufficient stock is available for each requested
    item.
-   Validating required shipping-address fields and agreed format rules.
-   Checking that `payment_status` is `PAID`.
-   Moving an order to `ON_HOLD` when one or more checks fail.
-   Recording reason codes and validation outcomes.
-   Recording validation attempts in a way that supports troubleshooting
    and auditability.
-   Automated tests for successful and unsuccessful validation.

### 2.2 Out of scope

-   Receiving and initially creating orders (AC-01).
-   Selecting or assigning a warehouse (AC-03).
-   Deducting or reserving inventory (AC-05).
-   Order picking and packing (AC-06 and AC-07).
-   Payment capture, payment authorization, or payment processing.
-   Live address verification with an external postal service.
-   Defining the complete lifecycle transition matrix (AC-04).
-   Customer notifications about validation outcomes.

## 3. Validation Trigger and Preconditions

The validation process is initiated for an order that has been
successfully created.

### Preconditions

-   The order exists in the platform.
-   The order has an identifier.
-   The order contains one or more items.
-   The order has a shipping address.
-   The order has a recorded payment status.
-   The order is in a state eligible for validation, expected initially
    to be `CREATED`.

The system must not silently validate an order that does not exist.

The precise trigger mechanism (automatic after intake, an explicit API
request, or a background process) is an open decision requiring
approval.

## 4. Validation Rules

### 4.1 Stock Availability

The system must check whether sufficient available stock exists for
every requested order item.

For each item:

-   The product identifier must resolve to a product tracked by the
    inventory system.
-   The requested quantity must be a positive whole number.
-   Available stock must be greater than or equal to the requested
    quantity.

If a product is unknown, has invalid quantity, or does not have
sufficient available stock, the stock validation must fail for that
item.

The validation result must identify the affected product without
exposing sensitive information.

**Important:** This check determines whether stock appears available at
validation time. It does not itself deduct or reserve stock. Inventory
deduction and concurrency protection are specified under AC-05. The
relationship between validation and stock reservation must be approved
before implementation.

### 4.2 Shipping Address Validation

The system must verify that the shipping address contains the required
fields and follows the approved format.

The proposed required fields are:

-   Recipient name
-   Address line 1
-   City
-   State or region, where applicable
-   Postal code
-   Country

Address line 2 is optional.

The validation must reject an address when a required field is missing,
blank, or malformed according to the approved country-specific rules.

The platform's initial implementation is not required to prove that an
address physically exists or is deliverable unless that capability is
explicitly approved.

The detailed rules for postal-code formats, country codes, field
lengths, normalization, and supported countries remain subject to human
approval.

### 4.3 Payment Status Validation

The system must verify that the order's recorded `payment_status` is
exactly `PAID` for the purposes of this validation rule.

-   `PAID`: payment validation passes.
-   `PENDING`: payment validation fails.
-   Missing or unsupported value: payment validation fails as invalid
    payment status.

The validation process must not change the payment status or initiate
payment processing.

The payment status must be obtained from the persisted order record or
an approved trusted source, not from an untrusted client-supplied value
in a validation request.

## 5. Validation Outcome

The validation process must evaluate all applicable checks and produce a
clear result.

### 5.1 Successful validation

When all validation checks pass:

-   The validation result must be recorded as successful.
-   The order must remain eligible for the next approved workflow step.
-   The system must not deduct inventory as part of validation.
-   The system must not independently assign a warehouse or advance the
    order to a later lifecycle state unless that behavior is explicitly
    approved in the lifecycle and routing specifications.

The exact state transition following successful validation must be
agreed with AC-03 and AC-04.

### 5.2 Failed validation

If one or more checks fail:

-   The order must be moved to `ON_HOLD`.
-   The system must record every applicable failure reason code.
-   The system must record when the validation occurred.
-   The system must preserve enough information to explain why the order
    was placed on hold.
-   The system must not proceed with fulfillment actions that require
    successful validation.

If multiple checks fail, the system should record all detected failure
reasons in the same validation attempt rather than stopping after the
first failure, unless a technical failure prevents further checks.

## 6. Proposed Validation Reason Codes

The following reason codes are proposed for review. Their final names
and meanings require approval.

  -----------------------------------------------------------------------
  Reason code                         Meaning
  ----------------------------------- -----------------------------------
  `PRODUCT_NOT_FOUND`                 An order item references an unknown
                                      product.

  `INVALID_ITEM_QUANTITY`             An item quantity is missing, zero,
                                      negative, or invalid.

  `INSUFFICIENT_STOCK`                Available stock is lower than the
                                      requested quantity.

  `ADDRESS_REQUIRED_FIELD_MISSING`    A required shipping-address field
                                      is missing or blank.

  `ADDRESS_FORMAT_INVALID`            A shipping-address field does not
                                      follow the approved format.

  `PAYMENT_PENDING`                   The recorded payment status is
                                      `PENDING`.

  `PAYMENT_STATUS_INVALID`            Payment status is missing or
                                      unsupported.
  -----------------------------------------------------------------------

Reason codes must be stable machine-readable values. Human-readable
descriptions may be provided separately.

The system must not include the full shipping address, phone number, or
other customer PII in reason descriptions or application logs.

## 7. ON_HOLD State Requirements

When validation fails, the order must enter the `ON_HOLD` state as
required by AC-02.

The order's hold information must include:

-   Order identifier.
-   Validation attempt identifier, if used by the approved design.
-   Validation timestamp.
-   One or more reason codes.
-   Validation outcome.

The state change and its corresponding lifecycle/audit-history record
must be persisted consistently.

The exact representation of hold details (for example, a related
validation-result record or an append-only event) must be aligned with
the data model in `app_spec.md` and the lifecycle specification.

### 7.1 Revalidation and release from ON_HOLD

The rules for correcting an issue, retrying validation, and releasing an
order from `ON_HOLD` are not fully defined by AC-02.

The platform must not automatically move an order out of `ON_HOLD`
without an approved revalidation and state-transition rule.

The following decisions are open:

-   Which actor or process can request revalidation?
-   Does the system rerun all checks or only previously failed checks?
-   What state should the order enter after all checks pass?
-   Must the previous hold reason codes remain in the audit history?
-   Can an order be placed on hold more than once?

## 8. Data Integrity and Auditability

The implementation must ensure:

-   Validation is performed against the correct persisted order.
-   Each validation result is associated with the correct order.
-   All detected failure reason codes are recorded.
-   A failed validation results in the required `ON_HOLD` state.
-   The state change and audit record are persisted consistently.
-   Validation does not deduct or reserve inventory unless a separately
    approved requirement defines that behavior.
-   Validation does not modify the submitted order items or shipping
    address.
-   Repeated validation attempts do not erase prior audit history.

Validation history and lifecycle history must follow the append-only
audit requirements in NFR-02. Current order state may be maintained as a
current-state projection, provided the historical records remain
append-only.

## 9. Error Handling

The system must distinguish between a business validation failure and a
technical processing failure.

### 9.1 Business validation failures

Examples:

-   Insufficient stock.
-   Invalid address.
-   Payment pending.
-   Unknown product.
-   Invalid item quantity.

These failures must produce a failed validation outcome and the
applicable reason codes. They must cause the order to enter `ON_HOLD` as
required by AC-02.

### 9.2 Technical failures

Examples:

-   Inventory data source unavailable.
-   Database unavailable.
-   Unexpected processing error.

A technical failure must not be misrepresented as a confirmed business
failure such as `INSUFFICIENT_STOCK`.

The system must record a safe diagnostic event and return or expose an
appropriate technical error according to the approved
API/background-processing contract.

Whether a technical failure should also place the order on hold, leave
it in its current state for retry, or use a separate processing status
is an open decision.

Error responses and logs must not expose stack traces, credentials, or
customer PII.

## 10. Security and Logging

The implementation must comply with the application security
requirements:

-   Do not write shipping addresses, phone numbers, recipient names, or
    contact details to logs in plaintext.
-   Use structured JSON logs.
-   Include a request correlation identifier and `order_id` where
    available.
-   Record reason codes without copying sensitive address content into
    log messages.
-   Restrict validation operations according to the approved
    authentication and authorization model.
-   Use synthetic data only in development and automated tests.
-   Do not hardcode credentials or secrets.

## 11. Acceptance Criteria

The implementation will be considered compliant with AC-02 when the
approved requirements are demonstrated.

  -----------------------------------------------------------------------
  ID                                  Acceptance condition
  ----------------------------------- -----------------------------------
  VAL-01                              The system can validate an existing
                                      order in an eligible state.

  VAL-02                              The system checks stock
                                      availability for every requested
                                      item.

  VAL-03                              An item with insufficient available
                                      stock causes validation failure.

  VAL-04                              An unknown product or invalid
                                      quantity causes the applicable
                                      validation failure.

  VAL-05                              The system checks required
                                      shipping-address fields and
                                      approved format rules.

  VAL-06                              A missing or malformed required
                                      address field causes validation
                                      failure.

  VAL-07                              An order with
                                      `payment_status = PAID` passes the
                                      payment check.

  VAL-08                              An order with
                                      `payment_status = PENDING` fails
                                      the payment check.

  VAL-09                              Missing or unsupported payment
                                      status causes validation failure.

  VAL-10                              If any business validation check
                                      fails, the order is moved to
                                      `ON_HOLD`.

  VAL-11                              All detected validation failure
                                      reason codes are recorded.

  VAL-12                              A successful validation result is
                                      recorded without performing
                                      inventory deduction.

  VAL-13                              Validation history and hold-state
                                      changes are auditable.

  VAL-14                              Logs and error responses do not
                                      expose customer PII.
  -----------------------------------------------------------------------

## 12. Testing Requirements

Claude Code agents must generate automated tests for the approved
requirements. Tests must use synthetic data.

### 12.1 Unit tests

-   Stock validation passes when sufficient stock is available.
-   Stock validation fails when stock is insufficient.
-   Unknown product identifiers are handled correctly.
-   Zero, negative, and invalid quantities are rejected.
-   Required address fields are checked.
-   Address format rules are applied according to the approved rules.
-   `PAID` passes payment validation.
-   `PENDING` fails payment validation.
-   Missing and unsupported payment statuses fail validation.
-   Multiple failures produce all applicable reason codes.
-   Failed validation produces the `ON_HOLD` outcome.

### 12.2 Integration tests

-   Validation reads the correct persisted order.
-   Stock availability is read from the approved inventory source.
-   Failed validation and the `ON_HOLD` state are persisted
    consistently.
-   Validation history and reason codes are persisted.
-   A successful validation does not deduct inventory.
-   A technical dependency failure is distinguished from a business
    validation failure.

### 12.3 API or workflow tests

-   The approved validation trigger invokes the validation process.
-   The response or workflow result reports success or failure
    consistently.
-   Invalid requests are handled safely.
-   Error responses do not disclose PII or internal implementation
    details.

### 12.4 Test data

All order, product, inventory, address, and payment test data must be
synthetic. Do not use Virtusa confidential information or real customer
data.

## 13. Traceability

  Requirement                                  Source
  -------------------------------------------- --------------------
  Stock availability validation                AC-02
  Shipping-address format validation           AC-02
  Payment status must be `PAID`                AC-02
  Failed validation moves order to `ON_HOLD`   AC-02
  Failure reason codes                         AC-02
  No plaintext customer PII in logs            NFR-03
  Structured JSON logs and correlation ID      NFR-06
  Append-only validation/audit history         NFR-02
  No negative inventory                        NFR-08
  Synthetic data                               Project governance

## 14. Open Decisions -- Human Approval Required

The following decisions must be resolved before implementation:

1.  **Validation trigger:** Does validation run automatically
    immediately after order intake, through a separate API call, or
    through a background worker?
2.  **Stock source and meaning:** Is stock checked globally or per
    warehouse? Does "available stock" mean on-hand stock minus existing
    reservations?
3.  **Stock reservation:** Is validation a read-only availability check,
    or should it reserve stock? AC-05 currently assigns inventory
    deduction to confirmation; reservation behavior must be explicitly
    decided.
4.  **Address rules:** Which countries are supported initially, and what
    exact field and postal-code rules apply?
5.  **Address verification:** Is structural format validation
    sufficient, or is external address verification required?
6.  **Payment authority:** Is the `payment_status` received at intake
    trusted for this project, or must it be checked against a separate
    payment stub/source?
7.  **Multiple failures:** Should all validation checks run and all
    reason codes be recorded in one attempt? The proposed behavior is
    yes.
8.  **Successful validation transition:** Does a successful result leave
    the order in `CREATED`, or trigger a transition to another state?
    Coordinate this with AC-03 and AC-04.
9.  **ON_HOLD recovery:** Who can request revalidation, what checks are
    rerun, and what state follows successful revalidation?
10. **Technical failures:** Should a technical dependency failure leave
    the order in its current state for retry, or move it to `ON_HOLD`
    with a distinct technical reason?
11. **Reason-code contract:** Are the proposed reason-code names and
    meanings approved?

No agent should silently invent answers to these unresolved decisions.
The human engineer must approve the decisions before the corresponding
implementation is generated.

------------------------------------------------------------------------

**Document Status:** Draft -- Pending Human Review and Approval

**Implementation Rule:** Production code, tests, and database migrations
for this specification must be generated by Claude Code agents in
accordance with `CLAUDE.md` and
`.claude/rules/development-governance.md`.
