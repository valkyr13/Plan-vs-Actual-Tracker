# Architecture Decision Log — v0.1

## AD-01 — Plan uniqueness

### Decision: A user can have only one Plan for a given Category + Month.

Chosen approach: Treat (User, Category, Month) as unique.

Why: A monthly target represents one target amount for that category/month.

Enforcement:

Server can check and return a meaningful conflict.
Database unique constraint is the final guarantee, especially under concurrent requests.

Alternative considered: Allow multiple plans and aggregate them.

Trade-off: We sacrifice multiple target entries in exchange for a much simpler domain model.


## AD-02 — Actual representation

### Decision: Store one Actual per User + Category + Month.

Chosen approach: Actual represents the monthly aggregated spending amount.

Why: The assignment describes actual spending by category and month and does not require individual spending transactions. This keeps the take-home simple.

Alternative considered: Multiple individual Actual entries aggregated when reporting.

Trade-off: No transaction-level spending history, but substantially less complexity.

## AD-03 — Actual uniqueness

### Decision: (User, Category, Month) must be unique for Actual.

Chosen approach: Database unique constraint.

Why: This directly follows from AD-02 and guarantees the invariant even with concurrent requests.

## AD-04 — Category and Month are editable

### Decision: A user can change the Category or Month of an existing Plan/Actual.

Why: Users can make mistakes when entering data. We want normal editing to allow correction.

Constraints:

User must own the record.
Relevant periods must be open.
The resulting (User, Category, Month) must remain unique.
A record cannot be moved into a locked period.

Alternative considered: Make Category/Month immutable.

Trade-off: Editable fields introduce more validation, but avoid requiring a separate correction workflow.

## AD-05 — Locked period

### Decision: Locking applies to the period/month, not individual Plan or Actual records.

Chosen approach:

Open month   → Plan/Actual can be created/updated
Locked month → Plan/Actual is read-only

Why: The requirement defines locked periods as read-only.

Important: We are not storing a locked flag on every Plan/Actual merely to implement this rule.

## AD-06 — Lock enforcement

### Decision: The application/server must enforce the locked-period business rule.

Why: The client/UI cannot be trusted. A user can bypass the UI and call the API directly.

The database stores the authoritative lock state, while the application applies the business rule.

Concurrency: Locking a period concurrently with an update/create needs appropriate transaction/consistency handling.

## AD-07 — Negative amounts

### Decision: Plan/Actual amounts cannot be negative.

Classification: Input validation.

Why: A negative spending target/amount would produce nonsensical financial calculations.

Enforcement: Server-side validation.

Note: This is currently an assumption, because the assignment doesn't explicitly specify the allowed numeric range.

## AD-08 — Month representation

### Decision: Treat Month as a calendar period represented as YYYY-MM.

Example:

2026-01
2026-02

Why: This matches the assignment's monthly reporting model.

Validation: Invalid month format → server-side input validation.

## AD-09 — Ownership / authorization

### Decision: An authenticated user can operate only on their own resources.

Chosen approach: Server-side authorization/ownership checks.

Important distinction:

Does the user exist?
        ↓
validation/authentication concern

Can this user access THIS Plan?
        ↓
authorization

The second is the critical security rule.

## AD-10 — Concurrent Create

### Decision: Application checks are not sufficient to prevent duplicate Plans/Actuals.

Problem:

Request A → check → doesn't exist
Request B → check → doesn't exist
Request A → create
Request B → create

Guarantee: Database uniqueness constraint.

This is one of the places where we've explicitly learned:

Application validation improves behavior; database constraints protect invariants.

## AD-11 — Lock/Create or Lock/Update concurrency

### Decision: Treat simultaneous locking and mutation as a transaction/consistency problem.

Problem:

Lock Month
     ↕
Update Plan / Actual

We have not yet finalized the exact transaction strategy.

That's intentionally still open.

## AD-12 — Missing Plan/Actual in Report

### Decision: Treat a missing Plan or Actual as zero when calculating the report.

Why: Keeps variance calculation simple and makes unplanned spending visible.

Trade-off: Cannot distinguish "zero spending" from "no Actual recorded" in the report.


