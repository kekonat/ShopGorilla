# Domain Model

Every table below (except `shop`) carries a non-null `shop_id` and is protected by RLS.
Money is stored as **integer cents**. Timestamps are `timestamptz`.

## Why Estimate and Invoice are separate objects

A repair shop's quote and final bill routinely differ (approved extras, declined items, parts price
changes). Modeling them as one object with a status flag would overwrite the quote and destroy the
"quoted vs billed" history. They also have different rules:

| | Estimate | Invoice |
|---|---|---|
| Mutable? | Yes — freely revised, multiple versions | **No** — immutable once issued |
| Numbered for accounting? | No | Yes — sequential, gap-free |
| Lifecycle | draft → sent → approved/declined/expired | open → partial → paid / void |
| Belongs to | RepairOrder | RepairOrder (+ `source_estimate_id`) |

Both hang off **RepairOrder** (the job), not each other.

## Entities

### Tenancy & people
- **shop** — tenant root. name, address, phone, timezone, default tax rate, default labor rate, settings (jsonb).
- **membership** — links Supabase `auth.users` ⇄ `shop` with `role` (`owner|manager|advisor|tech`) + display name.
- **customer** — first/last name, company?, email, phone, address, notes.
- **vehicle** — belongs to customer. year, make, model, trim, vin, license_plate, color, current_mileage, engine, notes.

### The job
- **repair_order** — the operational spine. `ro_number` (per-shop sequential), customer_id, vehicle_id,
  `status`, assigned_tech (membership), mileage_in, concern/complaint, promised_at, timestamps.
  - Default status flow: `new → estimating → awaiting_approval → approved → in_progress → completed → invoiced → paid → closed` (configurable later).

> **Labor-hours flywheel (build this in from V1).** Capture *actual* labor hours on completed work
> (`actual_hours` per `estimate_service`/`invoice_service`, or via time tracking), alongside the
> `hours` quoted on the line. Storing estimated-vs-actual from day one builds a proprietary
> labor-time dataset that later powers **AI estimating** (see `flows/ai-estimating.md`) and becomes
> a data moat — your own history predicts labor better than a generic guide over time.

### Sales doc (estimate)
Mirrors Shopmonkey's structure: an estimate groups lines into **services**, and the customer
authorizes/declines at the **service** level (not line-by-line).

- **estimate** — belongs to repair_order. `estimate_number`, `version`, `status`
  (`draft|sent|approved|partially_approved|declined|expired`), subtotal/tax/discount/total (cents),
  valid_until, approved_at, approved_by_name.
- **estimate_service** — belongs to estimate. A unit of work the customer authorizes as a whole
  (Shopmonkey "service" / "job"), e.g. "Front brake replacement". `name`, `authorization`
  (`pending|authorized|declined`), subtotal_cents, sort_order.
  *Estimate total = sum of authorized services.*
- **estimate_line** — belongs to **estimate_service**. `kind` (`labor|part|fee|sublet|tire`),
  description, quantity, unit_price_cents, hours, labor_rate_cents, taxable, total_cents, sort_order.

### Financial doc (invoice)
- **invoice** — belongs to repair_order, optional `source_estimate_id`. `invoice_number` (sequential,
  immutable), `status` (`open|partial|paid|void`), subtotal/tax/discount/total/amount_paid/balance (cents),
  issued_at, due_at. **Immutable once issued** (changes happen via new invoice or credit).
- **invoice_service** — snapshot of the billed services at issue time (name, subtotal_cents, sort_order).
- **invoice_line** — belongs to **invoice_service**. Snapshot of the billed lines (same shape as estimate_line).
- **payment** — belongs to invoice. amount_cents, method (`cash|card|check|other`), reference,
  processor (`stripe`?), processor_ref, status, received_at, recorded_by. Many payments per invoice
  (deposits / partials).

### Inspections (DVI)
- **inspection** — belongs to repair_order. template?, status, performed_by (membership).
- **inspection_item** — belongs to inspection. category/name, condition (`green|yellow|red`), notes, recommended (bool).
- **inspection_photo** — belongs to inspection_item. storage_path (Supabase Storage), caption.
  - A `red`/`yellow` recommended item can be converted into an `estimate_line`.

### Communication
- **message** — channel (`sms|email`), direction (`out|in`), customer_id, repair_order_id?, body,
  status, external_id, created_at. V1: outbound link send. V2: two-way threads.

### Cross-cutting
- **migration_import** — source (`shopmonkey`), status, file_ref, stats (jsonb). Drives the importer (see flows).
- **audit_log** — actor, entity_type, entity_id, action, before/after (jsonb). Required for all money mutations.

## ER diagram

```mermaid
erDiagram
    SHOP ||--o{ MEMBERSHIP : has
    SHOP ||--o{ CUSTOMER : has
    SHOP ||--o{ REPAIR_ORDER : has
    CUSTOMER ||--o{ VEHICLE : owns
    CUSTOMER ||--o{ REPAIR_ORDER : for
    VEHICLE  ||--o{ REPAIR_ORDER : for

    REPAIR_ORDER ||--o{ ESTIMATE : quotes
    REPAIR_ORDER ||--o{ INVOICE : bills
    REPAIR_ORDER ||--o{ INSPECTION : inspects
    REPAIR_ORDER ||--o{ MESSAGE : about

    ESTIMATE ||--o{ ESTIMATE_SERVICE : groups
    ESTIMATE_SERVICE ||--o{ ESTIMATE_LINE : contains
    ESTIMATE ||--o| INVOICE : "source of"
    INVOICE  ||--o{ INVOICE_SERVICE : groups
    INVOICE_SERVICE ||--o{ INVOICE_LINE : contains
    INVOICE  ||--o{ PAYMENT : "paid by"

    INSPECTION ||--o{ INSPECTION_ITEM : has
    INSPECTION_ITEM ||--o{ INSPECTION_PHOTO : shows
```
