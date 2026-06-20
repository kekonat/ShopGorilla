# ShopGorilla — Architecture

Multi-tenant SaaS for auto repair shops (a leaner, cheaper, friendlier Shopmonkey).
This folder is the **source of truth** for how the system is shaped. Tickets derive from
here — not the other way around.

## Principles

1. **Design for V1, leave seams for V2/V3.** Don't build V2 now; don't make V2 impossible either.
2. **Multi-tenant from row one.** Every row carries a `shop_id`; isolation is enforced in the DB.
3. **Modular monolith, not microservices.** Clean domain modules in one deployable. Split later only if forced.
4. **Money is sacred.** Integer cents everywhere, invoices immutable once issued, every money change audited.
5. **Diagrams are contracts.** Every cross-component flow has a Mermaid sequence diagram in `flows/`,
   kept current as part of Definition-of-Done (see "Diagram discipline").

## Stack

| Concern        | Choice                          | Notes |
|----------------|---------------------------------|-------|
| Frontend       | Next.js (App Router) + TypeScript | SSR + server actions |
| Backend        | Next route handlers / server actions | modular monolith; domain modules |
| DB             | Postgres via **Supabase**        | RLS for tenant isolation |
| Auth           | Supabase Auth                    | maps to `membership` + role |
| File storage   | Supabase Storage                 | inspection photos |
| Payments       | **Stripe** (V2)                  | offloads most PCI scope |
| SMS            | Twilio (V2)                      | outbound link in V1 |
| Email          | Resend (V2)                      | outbound link in V1 |
| Hosting        | Vercel                           | already wired |

Supabase + Vercel MCP connectors are already configured in this environment.

## Multi-tenancy & security

- **Tenant = `shop`.** Every domain table has a non-null `shop_id` FK to `shop`.
- **Row-Level Security (RLS) on every table.** A request can only read/write rows whose `shop_id`
  matches the caller's active shop. This is the primary isolation boundary — never rely on app code alone.
- **Membership** links a Supabase auth user to a shop with a `role`. A user may belong to multiple shops.
- **Roles:** `owner`, `manager`, `advisor` (front desk / service writer), `tech`. Role gates both
  UI and RLS policies (e.g. a `tech` can't void an invoice).

## Domain model

See [`domain-model.md`](./domain-model.md) for the full entity list and ER diagram.

Spine: **RepairOrder** is the operational job. **Estimate** (sales doc) and **Invoice** (financial doc)
are separate objects that both belong to a RepairOrder. They are intentionally distinct because the
quote and the final bill routinely differ, and an invoice must be immutable while an estimate is freely
revised. `invoice.source_estimate_id` preserves traceability.

## Phasing

- **V1 (MVP):** shops/users/roles, customers, vehicles, repair orders + board, estimates, invoices,
  payments (record-only), outbound messaging (send a view link), inspections (model + capture).
- **V2 (sellable):** Stripe payments, two-way SMS/email, scheduling/calendar, full DVI flow,
  **one-button migration**, free-trial flow, basic reporting.
- **V3 (depth):** inventory & POs, time tracking & commissions, QuickBooks, auto VIN decode,
  licensed parts catalogs + labor guides.

## Diagram discipline (how diagrams stay true)

The whole point is to stop "one-off random stuff." Rules:

1. **Every cross-component flow has a sequence diagram** in `flows/<flow>.md` (Mermaid).
2. **Flow-level, not function-level.** Diagram meaningful interactions across modules/services,
   not individual functions (those rot instantly).
3. **Updating the diagram is Definition-of-Done.** Any PR that changes a flow's behavior updates
   its diagram in the same PR. Reviewers check diagram-vs-code.
4. **Periodic drift audit.** The diagrams can be regenerated/verified against the actual code on
   demand; drift gets flagged and fixed.

Current flows:
- [`flows/estimate-to-invoice.md`](./flows/estimate-to-invoice.md) — RO → estimate → approval → invoice → payment
- [`flows/migration-import.md`](./flows/migration-import.md) — one-button Shopmonkey CSV import
- [`flows/inspection-to-estimate.md`](./flows/inspection-to-estimate.md) — DVI findings become estimate lines

## System context (C4-ish)

```mermaid
flowchart TB
    advisor["Shop staff<br/>(owner / advisor / tech)"]
    customer["Vehicle owner<br/>(customer)"]

    subgraph SG["ShopGorilla (Vercel)"]
        web["Next.js app<br/>(UI + server actions)"]
    end

    subgraph SUPA["Supabase"]
        db[("Postgres + RLS")]
        auth["Auth"]
        storage["Storage<br/>(inspection photos)"]
    end

    stripe["Stripe (V2)"]
    twilio["Twilio SMS (V2)"]
    resend["Resend email (V2)"]

    advisor --> web
    customer -->|view estimate/invoice link| web
    web --> auth
    web --> db
    web --> storage
    web -->|charges| stripe
    web -->|texts| twilio
    web -->|emails| resend
```
