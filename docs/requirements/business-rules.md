# Business Rules

## 1. Business and Tenant Rules

- BR-001: Every business must have a unique identifier.
- BR-002: A user may belong to multiple businesses.
- BR-003: A business must have at least one active owner.
- BR-004: Users can access only authorized businesses.
- BR-005: Business-owned records must remain tenant-scoped.

## 2. Customer Rules

- BR-006: Every customer must belong to a business.
- BR-007: Customer name is mandatory.
- BR-008: A customer with financial history must not be
  permanently deleted through normal operations.
- BR-009: Inactive customers cannot receive new invoices.
- BR-010: Existing invoices of inactive customers may still
  receive valid payments.

## 3. Invoice Rules

- BR-011: Every invoice must belong to a customer and business.
- BR-012: Invoice numbers must be unique within a business.
- BR-013: An invoice must contain at least one valid item
  before finalization.
- BR-014: Item quantity must be greater than zero.
- BR-015: Item unit price must not be negative.
- BR-016: Invoice due date cannot precede the invoice date.
- BR-017: Final invoices must have a positive total amount.
- BR-018: Draft invoices may be edited.
- BR-019: Finalized financial values must not be silently edited.
- BR-020: Draft and cancelled invoices cannot receive payments.
- BR-021: An invoice with active payments cannot be cancelled
  until those payments have been resolved.

## 4. Payment Rules

- BR-022: A payment must belong to an invoice.
- BR-023: Payment amount must be greater than zero.
- BR-024: A payment cannot exceed the outstanding invoice balance.
- BR-025: Multiple partial payments are allowed.
- BR-026: Duplicate payment requests must not create duplicate
  financial records.
- BR-027: Concurrent payments must not cause overpayment.
- BR-028: Recorded payments must not be permanently deleted.
- BR-029: Payment reversal requires appropriate permission.
- BR-030: Payment reversal must include a reason.
- BR-031: Payment reversal must restore the affected balance.
- BR-032: Financial calculations must use decimal precision.

## 5. Invoice Status Rules

- BR-033: An unfinished invoice has Draft status.
- BR-034: A finalized invoice with no effective payments is Unpaid.
- BR-035: An invoice with partial effective payments is PartiallyPaid.
- BR-036: An invoice with zero outstanding balance is Paid.
- BR-037: A cancelled invoice has Cancelled status.
- BR-038: Overdue is a separate indicator from payment status.
- BR-039: An outstanding invoice becomes overdue when its due
  date has passed in the business timezone.

## 6. Reminder Rules

- BR-040: Reminders apply only to finalized outstanding invoices.
- BR-041: Paid and cancelled invoices must not receive reminders.
- BR-042: Reminders must respect business notification settings.
- BR-043: Duplicate reminders must be prevented.
- BR-044: Outstanding balance must be rechecked before delivery.

## 7. Audit Rules

- BR-045: Critical financial operations must be auditable.
- BR-046: Audit records must identify the responsible user.
- BR-047: Audit records must contain operation timestamps.
- BR-048: Normal users cannot modify financial audit records.

## 8. Currency Rules

- BR-049: The initial release supports INR only.
- BR-050: Financial calculations must follow a consistent
  documented rounding policy.

## 9. Date and Time Rules

- BR-051: System timestamps must be stored consistently in UTC.
- BR-052: Business date calculations must respect the configured
  business timezone.