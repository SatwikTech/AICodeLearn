# Shipping Management Specification

**Specification ID:** AC-07  
**Specification Name:** Shipping Label Generation and Shipment Preparation  
**Related Acceptance Criteria:** AC-04, AC-07, AC-08, AC-09  
**Status:** Draft — Pending Human Review and Approval

---

## 1. Purpose

This specification defines the shipping preparation process for the E-Commerce Order Fulfillment Platform.

When an order successfully reaches the `PACKED` state, the system must trigger shipping-label generation through a stubbed shipping integration.

The system must calculate the shipping cost using configured shipping-zone and package-weight rules, generate a shipping label, and record a tracking identifier (`tracking_id`) immutably.

## 2. Scope

This specification covers:

- Shipping-label generation triggered by the `PACKED` state.
- Integration with a stubbed shipping provider.
- Shipping-zone identification.
- Package-weight-based shipping-cost calculation.
- Recording shipping details and tracking identifiers.
- Handling shipping-provider failures.
- Preventing duplicate label generation.
- Shipping audit history.
- Automated testing of shipping behaviour.

This specification does not define real carrier integration, physical delivery operations, customer returns, or the detailed delivery-status update mechanism.

## 3. Business Rules

### BR-SHIP-001: Shipping Eligibility

Shipping-label generation may begin only when an order has successfully reached the `PACKED` state.

Orders in earlier lifecycle states must not trigger shipping-label generation.

### BR-SHIP-002: Automatic Trigger

The system must trigger shipping-label generation as part of the approved `PACKED` processing workflow.

The shipping operation must be associated with the relevant order.

### BR-SHIP-003: Stubbed Shipping Integration

The initial implementation must use a stubbed shipping-provider integration.

The system must not depend on a real external carrier service for the initial implementation.

The stub must simulate the shipping-label generation response required by the application.

### BR-SHIP-004: Shipping-Zone Calculation

The shipping cost must be calculated using the shipping zone applicable to the destination address.

The system must use approved, configurable zone rules rather than hard-coded business assumptions.

### BR-SHIP-005: Weight-Based Calculation

The shipping cost must account for the package weight using approved pricing rules.

The system must validate that the weight information is available and valid before calculating the shipping cost.

### BR-SHIP-006: Monetary Precision

All shipping-cost calculations must use fixed-point Decimal arithmetic.

Floating-point arithmetic must not be used for monetary values.

The calculation must follow the approved currency precision and rounding policy.

### BR-SHIP-007: Immutable Tracking Identifier

After successful shipping-label generation, the system must record a `tracking_id` for the shipment.

The tracking identifier must be immutable after it has been successfully recorded.

An existing tracking identifier must not be silently overwritten or reused for another shipment.

### BR-SHIP-008: Duplicate Label Prevention

Repeated processing of the same packed order must not generate duplicate successful shipping labels or conflicting tracking identifiers.

The operation must support idempotent processing.

### BR-SHIP-009: Shipping Auditability

The system must retain an auditable shipping record containing the order, shipping cost, shipping zone, package weight, tracking identifier, and generation timestamp.

## 4. Shipping Data Requirements

The shipping model must support the following conceptual information:

| Field | Description |
|---|---|
| order_id | Identifies the order being shipped |
| warehouse_id | Identifies the warehouse fulfilling the order |
| shipping_zone | Destination shipping zone |
| package_weight | Weight used for shipping-cost calculation |
| shipping_cost | Calculated shipping charge |
| currency | Currency associated with the shipping cost |
| tracking_id | Unique tracking identifier returned by the shipping integration |
| label_reference | Reference to the generated shipping label |
| label_status | Status of label generation |
| created_at | Timestamp of successful label generation |

The shipping history must support:

| Field | Description |
|---|---|
| shipping_record_id | Unique shipping record identifier |
| order_id | Related order |
| tracking_id | Recorded tracking identifier |
| shipping_cost | Final calculated shipping cost |
| shipping_zone | Zone used in the calculation |
| package_weight | Weight used in the calculation |
| provider_reference | Reference returned by the stubbed provider |
| created_at | Record creation timestamp |

These are conceptual requirements. The final database schema and exact field types must be agreed during implementation planning.

## 5. Shipping Workflow

### 5.1 Trigger

Shipping-label generation is triggered when an order successfully transitions to `PACKED`.

### 5.2 Processing Steps

1. Receive the successful `PACKED` lifecycle event.
2. Retrieve the order and verify that its current state is `PACKED`.
3. Verify that the order has an assigned warehouse.
4. Retrieve the shipping destination and required package information.
5. Determine the applicable shipping zone using the configured zone rules.
6. Calculate the package weight using the approved weight-calculation rules.
7. Calculate the shipping cost using the configured zone and weight pricing rules.
8. Validate the calculated shipping cost and required shipping information.
9. Submit a shipping-label request to the stubbed shipping provider.
10. Receive the provider response.
11. Validate the returned tracking identifier and label reference.
12. Persist the shipping record and tracking identifier.
13. Make the shipping information available to the order-tracking functionality under AC-09.

The system must not report successful shipping-label generation until the required shipping record has been persisted successfully.

### 5.3 Processing Consistency

The system must prevent an inconsistent outcome in which:

- A shipping label is reported as generated but no shipping record exists.
- A tracking identifier is recorded without a successful label-generation response.
- Duplicate processing creates conflicting shipping records.

If the provider successfully generates a label but the database operation fails, the system must support safe recovery without generating an uncontrolled duplicate label.

## 6. Shipping-Zone Rules

The shipping-zone calculation must:

- Use the destination address associated with the order.
- Apply approved, configurable zone-mapping rules.
- Return a valid shipping zone for supported destinations.
- Reject or flag destinations that cannot be mapped.
- Avoid assuming a zone when the destination information is incomplete.

The actual zone definitions, geographic boundaries, and mapping strategy must be approved before implementation.

## 7. Package-Weight and Shipping-Cost Calculation

### 7.1 Package Weight

The system must calculate or obtain the package weight using an approved source.

The implementation must define whether package weight is based on:

- Product weights recorded in the product catalogue.
- A package or packaging-weight allowance.
- A measured package weight supplied by the warehouse.
- A combination of these sources.

The weight unit and conversion rules must be consistent throughout the calculation.

### 7.2 Shipping Cost

The shipping cost must be calculated from the approved pricing configuration.

The pricing configuration must support:

- Shipping-zone-based rates.
- Weight-based rates.
- A defined currency.
- Approved rounding and precision rules.

The exact pricing formula and rate table must be documented and approved separately or included in the application configuration specification.

### 7.3 Calculation Failure

If the destination cannot be mapped to a shipping zone, package weight is invalid, or a pricing rule is missing, the system must not generate a successful shipping record with an invented or default shipping cost.

The failure must be recorded and made available for operational investigation.

## 8. Shipping Label and Tracking Identifier

The stubbed shipping provider must return the information required to identify the generated label and shipment.

The application must validate the provider response before persisting it.

The `tracking_id` must:

- Be present in a successful provider response.
- Be unique according to the approved uniqueness scope.
- Be associated with the correct order and shipping record.
- Remain unchanged after successful persistence.
- Be available to the order-tracking functionality.

If label generation fails, the system must not create a successful shipping record or assign a fabricated tracking identifier.

## 9. Error Handling

The system must handle the following scenarios:

| Scenario | Expected Behaviour |
|---|---|
| Order not found | Return an appropriate not-found error |
| Order is not `PACKED` | Reject shipping-label generation |
| Warehouse assignment missing | Reject or flag the operation |
| Destination information incomplete | Reject shipping processing |
| Shipping zone cannot be determined | Record a configuration or validation failure |
| Package weight missing or invalid | Reject cost calculation |
| Shipping pricing rule missing | Reject cost calculation |
| Stubbed provider returns an error | Record failure and allow approved retry |
| Provider response has no tracking identifier | Reject the response as unsuccessful |
| Duplicate label request | Prevent duplicate successful label generation |
| Tracking identifier conflicts with an existing record | Reject and flag the conflict |
| Database persistence fails | Recover safely without uncontrolled duplicate label generation |

Error responses must follow the application-wide API error-handling standards.

## 10. Retry and Idempotency Requirements

The shipping-label operation must be safe to retry.

The implementation must:

- Associate each label-generation operation with its order.
- Prevent duplicate successful shipping records.
- Use an idempotency mechanism for repeated requests.
- Distinguish a failed attempt from a successful label generation.
- Preserve the tracking identifier after successful persistence.
- Define how to recover when the provider succeeds but local persistence fails.

The exact retry limits, delay strategy, and provider idempotency mechanism require approval.

## 11. Audit and Logging Requirements

The system must:

- Record successful label-generation operations.
- Record failed label-generation attempts.
- Retain the shipping-zone and package-weight values used in the calculation.
- Retain the calculated shipping cost and currency.
- Record the tracking identifier and provider reference.
- Record generation timestamps.
- Preserve successful shipping records and tracking identifiers.
- Include request correlation IDs in structured application logs.
- Avoid logging customer personal information in plaintext.

Shipping history must be append-only. A correction must be represented through an approved compensating or additional record rather than silently overwriting the original history.

## 12. Security Requirements

- Only authorised application services may initiate shipping-label generation.
- Shipping processing must use the approved service and controller boundaries.
- Customer-sensitive destination information must not be exposed in application logs.
- Provider credentials, if introduced in a future real integration, must be stored securely and must never be committed to the repository.
- Shipping records must not be editable through ordinary customer-facing operations.

## 13. Acceptance Criteria

The implementation will be considered compliant when:

- [ ] Shipping-label generation is triggered when an order reaches `PACKED`.
- [ ] Orders not in `PACKED` cannot generate shipping labels.
- [ ] The initial shipping integration uses a stubbed provider.
- [ ] Shipping zones are determined through configurable rules.
- [ ] Shipping costs account for the applicable zone and package weight.
- [ ] Monetary calculations use fixed-point Decimal arithmetic.
- [ ] Invalid weight or missing pricing rules prevent successful processing.
- [ ] A successful provider response supplies a valid tracking identifier.
- [ ] The tracking identifier is persisted and remains immutable.
- [ ] Duplicate requests do not generate duplicate successful shipping records.
- [ ] Provider and persistence failures can be recovered safely.
- [ ] Shipping records are auditable and append-only.
- [ ] Automated tests cover successful generation, cost calculation, provider failures, retries, and duplicate requests.

## 14. Dependencies

| Dependency | Relationship |
|---|---|
| AC-04 — Order Lifecycle | Defines the `PACKED` state and subsequent `SHIPPED` transition |
| AC-06 — Warehouse Picking | Ensures all required items have been collected before packing |
| AC-08 — Cancellation | Defines cancellation restrictions after packing |
| AC-09 — Order Tracking | Uses the recorded tracking identifier and shipping information |
| NFR-01 | Requires fixed-point Decimal arithmetic for monetary values |
| NFR-02 | Requires append-only shipping and lifecycle records |
| NFR-03 | Prohibits plaintext customer PII in logs |
| NFR-06 | Requires structured logs with correlation IDs and order IDs |

## 15. Open Decisions Requiring Human Approval

The following decisions must be resolved before implementation:

1. **Shipping-zone definitions:** What destinations and geographic boundaries define each shipping zone?
2. **Weight source:** Are product catalogue weights sufficient, or must actual package weights be entered by warehouse workers?
3. **Packaging weight:** Should packaging weight be included in the final billable weight?
4. **Weight units:** Which standard weight unit will be used throughout the platform?
5. **Pricing formula:** Should shipping cost use fixed weight bands, per-unit weight rates, base fees, or a combination?
6. **Currency and rounding:** What currency, decimal precision, and rounding policy must be applied?
7. **Stubbed provider contract:** What request and response fields must the simulated shipping provider support?
8. **Tracking identifier uniqueness:** Must tracking identifiers be unique globally or only within a provider?
9. **Label storage:** Should the stub return a label URL, a generated document, or a simple label reference?
10. **Provider success and persistence failure:** What recovery strategy should be used if the provider generates a label but the application fails to persist the response?
11. **Lifecycle transition:** Should the order transition from `PACKED` to `SHIPPED` immediately after label generation, or only after a separate shipment-handover confirmation?

These decisions must be reviewed before implementation agents generate production code.

## 16. Governance

This specification follows the project governance rules:

- Production code, tests, and database migrations must be generated by Claude Code agents.
- Human changes to requirements must be reflected in the approved specification before code regeneration.
- Changes must be submitted through a reviewed GitLab Merge Request.
- Only synthetic data may be used during development and testing.

**End of Shipping Management Specification**
