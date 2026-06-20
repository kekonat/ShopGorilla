# Flow: Digital inspection → estimate line

> **Status:** Design intent — for partner review.

A tech performs a digital vehicle inspection (DVI) on a repair order. Red/yellow findings with photos
are sent to the customer and can be turned into recommended estimate lines — the upsell engine.

```mermaid
sequenceDiagram
    actor Tech
    participant App as ShopGorilla
    participant Store as Supabase Storage
    participant DB as Postgres (RLS)
    actor Customer

    Tech->>App: Start inspection on repair order
    App->>DB: insert inspection (status=in_progress) + inspection_item[]

    loop Each item
        Tech->>App: Set condition (green/yellow/red) + notes
        Tech->>App: Attach photo(s)
        App->>Store: upload photo
        App->>DB: insert inspection_photo (storage_path)
    end

    Tech->>App: Finish inspection
    App->>DB: inspection.status = complete
    App-->>Customer: view link (findings + photos)

    Note over App,DB: Advisor converts recommended findings to estimate lines
    App->>DB: insert estimate_line[] from red/yellow recommended items
```

## Rules
- Photos live in Supabase Storage, referenced by `storage_path`; access is tenant-scoped.
- Converting a finding to an estimate line copies a snapshot (description, recommended price) — the
  estimate owns its lines independently afterward.
```
