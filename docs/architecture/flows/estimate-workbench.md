# Flow: Estimate confidence workbench (evidence-backed estimating)

> **Status:** Design intent — for partner review (not yet built). Once you and your partner agree
> on this flow, mark it `Agreed / frozen` and stop updating until it's built.

**Partner's #1 pain point.** The value isn't the number — it's the *evidence behind it*. The mechanic
must be able to vet and adjust an estimate with confidence before it goes out. We show our work:
recent similar jobs, part options + prices, and a source/confidence label on every suggested number.

## Key framing
- This is a **V1/V2 feature, independent of AI.** Even a fully manual estimate benefits from
  "similar past jobs + live parts prices." The V3 AI just pre-fills this same panel later.
- **Similar-jobs evidence** runs on our own data — seeded by migration import, grown by the
  labor-hours flywheel (actual hours captured from V1).
- **Parts pricing** needs the parts API integration (PartsTech-style) — the real licensed cost.
- **Adjustment deltas are captured** — when the mechanic overrides a suggestion, that correction
  feeds the flywheel.

```mermaid
sequenceDiagram
    actor Mechanic
    participant App as ShopGorilla
    participant DB as Postgres (job history)
    participant Parts as Parts API

    Mechanic->>App: Add a service to the estimate (e.g. front brake replacement)
    App->>DB: find recent similar jobs (same service, similar vehicle)
    DB-->>App: past jobs (description, actual hours, line breakdown)
    App->>Parts: look up parts and prices for this vehicle
    Parts-->>App: part options (price, vendor, availability)
    App-->>Mechanic: Evidence panel (suggested hours + similar jobs + part options + sources)
    Note over Mechanic,App: Mechanic vets evidence, adjusts hours/parts with confidence
    Mechanic->>App: Accept or edit lines
    App->>DB: save estimate_service + lines, record adjustment delta
    Note over App,DB: adjustment delta feeds the labor-hours flywheel
    Mechanic->>App: Send (hands off to estimate-to-invoice flow)
```

## Evidence shown per service
- **Similar jobs:** recent ROs with the same service on a similar vehicle — description, *actual*
  hours, and the line breakdown. Matching starts simple (same service + same make/model/year), can
  improve later (semantic match on complaint text).
- **Parts:** options from the parts API with price, vendor, and availability — not one price, a choice.
- **Source/confidence:** each suggested number labeled with where it came from (own history vs guide
  vs AI) so the mechanic knows how much to trust it.

## Dependencies
- Similar-jobs half: own job history (migration seeds it, flywheel grows it) — buildable early.
- Parts-pricing half: parts API integration (licensed) — the gating cost.
