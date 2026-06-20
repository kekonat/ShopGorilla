# Flow: AI estimating — call → transcript → auto-drafted estimate  (FUTURE, V3)

> **Status: future / not built.** Documented now so V1 leaves the seams. The big differentiator:
> draft an estimate from a live customer call so the advisor barely types.

## Why this is the wedge
Shopmonkey doesn't build estimates from a conversation. An AI service-advisor that drafts a quote
during the call is a genuine reason to switch. It rides on the licensed parts/labor data — i.e. we
buy that data to power *this*, not just to match Shopmonkey.

## Phasing
1. **Phase A (first):** post-call draft. Record/transcribe, then ~seconds later a draft estimate is
   waiting. ~90% of the value, ~30% of the complexity.
2. **Phase B (later):** true live-during-call drafting (streaming, low latency).

## Non-negotiables
- **Human-in-the-loop:** AI drafts, an advisor always reviews/edits before sending. Never auto-send.
- **Reuses the existing estimate model:** AI just populates `estimate → service → line`. No rework.
- **Feeds + uses the labor-hours flywheel:** labor hours come from licensed guide *and* our own
  actual-hours history (which improves over time).

```mermaid
sequenceDiagram
    actor Customer
    actor Advisor
    participant App as ShopGorilla
    participant STT as Transcription
    participant AI as Claude (extract + assemble)
    participant Parts as Parts API (e.g. PartsTech)
    participant Labor as Labor times (guide + own history)
    participant DB as Postgres

    Customer->>Advisor: Calls about a problem
    Advisor->>App: Start call capture
    App->>STT: stream audio
    STT-->>App: transcript

    App->>AI: extract vehicle and symptoms from transcript
    AI-->>App: structured (year, make, model, complaint)
    App->>DB: match or create customer and vehicle

    App->>AI: propose repair services for the symptoms
    AI-->>App: candidate services and parts needed
    App->>Parts: look up parts and prices
    Parts-->>App: parts and cost
    App->>Labor: estimate hours per service
    Labor-->>App: hours
    App->>App: assemble draft (hours x labor rate + parts + tax)

    App-->>Advisor: DRAFT estimate (services and lines)
    Note over Advisor,App: Human-in-the-loop — advisor reviews and edits
    Advisor->>Customer: confirm and send (existing estimate flow takes over)
```

## Component difficulty (so we sequence it sanely)
- Transcription (STT): easy, commodity.
- Extraction + service proposal (Claude): easy-medium.
- Assemble + price math: easy (data we already model).
- **Parts catalog + labor guide: hard, licensed, the real cost.** This is the gate.
- Live (Phase B) latency/UX: medium-hard — earn it after Phase A.
