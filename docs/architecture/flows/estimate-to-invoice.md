# Flow: Repair Order → Estimate → Approval → Invoice → Payment

> **Status:** Design intent — for partner review. Flagship flow → goes `Living` once built.

The core money flow. Shows why estimate and invoice are distinct objects: the invoice is generated
from the approved estimate plus any added work, and is immutable once issued.

```mermaid
sequenceDiagram
    actor Advisor as Service advisor
    participant App as ShopGorilla (Next.js)
    participant DB as Postgres (RLS)
    actor Customer

    Advisor->>App: Create repair order (customer + vehicle + concern)
    App->>DB: insert repair_order (status=estimating)

    Advisor->>App: Add services, each with labor + parts lines
    App->>DB: insert estimate (v1, draft) + estimate_service[] + estimate_line[]
    App->>DB: recompute service + estimate totals (cents)

    Advisor->>App: Send estimate
    App->>DB: estimate.status = sent
    App-->>Customer: view link (SMS/email)

    Customer->>App: Open link, authorize/decline each service
    App->>DB: estimate_service.authorization = authorized or declined
    App->>DB: estimate.status = approved or partially_approved, approved_at, approved_by_name
    App->>DB: repair_order.status = approved

    Note over Advisor,DB: Work happens — extra work may add a new estimate version

    Advisor->>App: Mark work complete, generate invoice
    App->>DB: insert invoice (source_estimate_id, status=open, immutable)<br/>snapshot invoice_service[] + invoice_line[] from authorized services
    App->>DB: repair_order.status = invoiced
    App->>DB: audit_log(invoice issued)

    Customer->>App: Pay (V1 advisor records, V2 Stripe)
    App->>DB: insert payment, recompute invoice.balance
    App->>DB: invoice.status = paid (or partial), repair_order.status = paid
    App->>DB: audit_log(payment recorded)
```

## Rules
- An invoice is **never edited** after `issued_at`. Corrections = void + reissue, or a credit.
- `invoice.source_estimate_id` records which approved estimate it came from (quoted-vs-billed reporting).
- Totals always recomputed server-side from lines in integer cents; never trust client totals.
- Every invoice/payment mutation writes an `audit_log` row.
