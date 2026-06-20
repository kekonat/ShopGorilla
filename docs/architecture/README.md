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
  licensed parts catalogs + labor guides, **AI estimating** (call → auto-drafted estimate;
  see [`flows/ai-estimating.md`](./flows/ai-estimating.md)).

### Build-with-this-in-mind (decisions that serve the V3 AI vision now)
- **Labor-hours flywheel:** capture *actual* labor hours on completed work from V1, not just
  estimated hours. This builds a proprietary labor-time dataset that powers AI estimating and
  becomes a data moat. (See domain model.)
- **Estimate as a populatable structure:** the `estimate → service → line` model is the target the
  AI fills in. No rework needed later — AI estimating is just another input method.
- **Human-in-the-loop:** AI drafts, an advisor always reviews/edits before anything is sent.

## Diagram discipline (worth the tax, kept deliberately small)

Diagrams are a maintenance tax. We only pay it where value clearly exceeds cost. Comprehensive
"every component has a diagram" coverage is a trap that becomes unpayable — we don't do that.

**Diagram these (flagship flows only — complex, cross-cutting, or external deps):**
the core money flow, migration, AI estimating, and anything with webhooks / ordering / idempotency.

**Do NOT diagram:** simple CRUD, single-component logic, anything obvious from one file. Forcing a
diagram there is pure tax that won't be maintained.

Rules:
1. **Flow-level, never function-level** (function diagrams rot instantly).
2. **Updating the relevant diagram is Definition-of-Done** for any change to that flow.
3. **The agent regenerates/verifies** diagrams against code on demand; drift is fixed in periodic
   batches, not pretend-continuous-perfection. Some drift is expected.
4. **Diagrams are primarily a design tool** — highest value is before/while building a flow.

**Flow doc status** (so we're honest about what's maintained):
- `Design intent — for partner review` — drawn to align on the flow; not built yet.
- `Agreed / frozen` — partner signed off; a decision record, no longer updated until built.
- `Living` — flagship flow kept in sync with shipped code.

Most flows are alignment artifacts that get frozen once agreed. Only flagship flows go `Living`.

Current flows:
- [`flows/estimate-to-invoice.md`](./flows/estimate-to-invoice.md) — RO → estimate → approval → invoice → payment
- [`flows/estimate-workbench.md`](./flows/estimate-workbench.md) — **(partner's #1 pain)** evidence-backed estimating: similar jobs + parts prices so the mechanic can vet the number
- [`flows/migration-import.md`](./flows/migration-import.md) — one-button Shopmonkey CSV import
- [`flows/inspection-to-estimate.md`](./flows/inspection-to-estimate.md) — DVI findings become estimate lines
- [`flows/ai-estimating.md`](./flows/ai-estimating.md) — **(future, V3)** call → transcript → auto-drafted estimate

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
