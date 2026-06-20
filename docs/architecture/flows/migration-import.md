# Flow: One-button migration (Shopmonkey CSV import)

> **Status:** Design intent — for partner review. Flagship flow → goes `Living` once built.

A core differentiator. Shopmonkey lets a shop export its lists (customers, vehicles, history) to CSV.
We ingest those exports into staging, map columns, validate, then commit — **idempotently**, so a
re-run doesn't duplicate.

## Scope — generic pipeline, not a per-entity rebuild

The importer is **entity-agnostic**: every entity flows through the same path
(load → stage → map → validate → upsert). Adding an entity type later is **config + a column
mapping, not new architecture** — and every target table (customers, vehicles, repair orders,
invoices, inspection photos) already exists in the schema. So nothing here gets reimplemented later.

The one genuine prerequisite: **we need a real Shopmonkey export from the design-partner shop** to
see the actual column names before we can write each mapping. We import everything the export gives
us columns for. Likely order, by data availability: customers → vehicles → service history
(closed ROs/invoices) → photos/attachments.

```mermaid
sequenceDiagram
    actor Owner as Shop owner
    participant App as ShopGorilla
    participant Stage as Staging tables
    participant DB as Postgres (RLS)

    Owner->>App: Upload Shopmonkey export (CSV[s])
    App->>DB: insert migration_import (status=uploaded)
    App->>Stage: load raw rows (per file, untyped)

    App->>App: Detect & map columns to our schema
    App-->>Owner: Show mapping + preview + validation issues
    Owner->>App: Confirm mapping

    App->>Stage: validate rows (required fields, formats)
    App->>DB: upsert customers (dedupe by email/phone)
    App->>DB: upsert vehicles (dedupe by VIN/plate, link to customer)
    App->>DB: insert historical repair_orders/invoices (status=closed)
    App->>DB: migration_import.status = completed, stats jsonb
    App-->>Owner: Summary (imported / skipped / errors)
```

## Rules
- **Idempotent:** upsert on natural keys (customer email/phone, vehicle VIN/plate) so re-running is safe.
- **Staging first:** never write directly to live tables from a raw file; validate in staging.
- **Tenant-scoped:** all writes carry the importing shop's `shop_id`.
- **Column mapping is data, not code:** Shopmonkey may change export columns; mapping is editable per import.
- Get a **real export from the design-partner shop** to lock the actual column names before building.
```
