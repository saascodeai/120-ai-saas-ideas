---
name: "Sitescribe"
slug: "sitescribe"
category: "Construction & Field Service Operations"
tags:
  - "construction"
  - "field-service"
buyer:
  name: "owner or operations lead of a 10-100 employee trade shop or small general contractor already running on a"
why_now: "An open-source release in April 2026 demonstrated the SMS-based, no-install distribution path working in practice — meaning the hardest adoption assumption (that you can reach field workers without an app-install funnel) has a public proof"
market_signal:
  summary: "Voice-first multilingual field tool live in this category, free-to-start, integrating the major field-service platforms"
  source: "Competitor product (Conkoa, launched Nov 2025)"
  date: "2025-11"
price_band: "$49–$899/month"
canonical_url: "https://saascode.ai/genesis/sitescribe"
---

# Sitescribe

> An SMS-first, voice-to-field-management writer for small trade shops: a worker texts a number, speaks an update, and it lands in the shop's field-service system with a geo-tagged photo attached — no app to install.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/sitescribe)

## 1. The opportunity

Every small trade shop and general contractor runs on a field-service platform the office trusts and the field ignores. The 10-100 employee shop has the same need for a clean, structured jobsite record as a large builder, but none of the back-office staff to reconstruct it — and a crew that will not stop work to open an app, hunt for the right work order, and type on a roof. So the update that matters travels by shouted aside or text to the foreman, and the system of record fills in with delay, gaps, and guesswork. The pain is sharpest at the smallest shops: they carry the same per-update friction as an enterprise builder and absorb it least efficiently, because the structured-data tooling that exists is priced and shaped for the enterprise.

The opening is a capture channel the field will actually use because it asks for nothing new — the worker texts a number and speaks a one-line update, and it gets written to the right place in the shop's existing system with a geo-tagged photo attached and the office notified. The buyer isn't being sold voice AI in the abstract; they're being sold a field that finally feeds the system they already pay for.

## 2. Why now

This was impractical to build until very recently, and the pieces lined up at once.

**The voice stack went commodity.** Reliable, multilingual speech-to-text is now a pay-as-you-go utility rather than a research project — sub-$1/hr, 100+ languages, with the security certifications a business buyer expects (Source: transcription API pricing — confirmed). The cost floor that used to make per-minute field ingestion uneconomic is gone, and the model consensus across runs is that this is genuinely commodity now, not a one-vendor anomaly.

**The no-app distribution pattern was proven in the open.** An open-source release in April 2026 demonstrated the SMS-based, no-install distribution path working in practice — meaning the hardest adoption assumption (that you can reach field workers without an app-install funnel) has a public proof, not just a hypothesis (Source: open-source project, Apache-2.0 — strong).

**The category is forming but the SMB seat is empty.** A voice-first multilingual field tool launched in this exact space in late 2025, integrating the major field-service platforms — the category is real and being validated. Enterprise site-walk documentation sits at $1,000/site/month with no SMS-first path. The SMB band beneath it is unoccupied (Source: competitor pricing — confirmed).

The window matters because a major field-service platform made a board-level AI move in early 2026, which puts a rough 12-18 month clock on the single-platform slice of this wedge. An early mover accumulates trade-vocabulary depth and cross-platform coverage before the incumbents react — and the part of the wedge that survives their reaction is the part that doesn't depend on any one platform.

## 3. How it's solved today

Right now the field update is verbal or it doesn't happen. The worker tells the foreman, the foreman remembers (or doesn't), and at the end of the day someone in the office opens the field-service platform and types in what they can reconstruct. Photos live on personal phones and get texted around or never attached to the right job. Delays and change-conditions — water damage found, a line item that needs two more days — surface late because logging them in the moment costs more attention than a jobsite affords. The shops that try to enforce app discipline fight a losing adoption battle: the crew downloads the app, uses it for a week, and drifts back to talking. This is the manual reality any product here is replacing, and it's why the pain is recurring and concrete rather than hypothetical — the data the office needs is generated every hour and captured almost none of it.

## 4. The differential angle

The non-obvious insight: **the durable value isn't the voice transcription — that's the commodity layer everyone will have — it's the writer that lands a spoken update correctly inside whichever field-service system the shop already runs, and the trade-specific understanding that makes the write accurate.** Two things compound underneath the workflow. First, a construction-and-trades vocabulary corpus across many languages and many trades: a generalist voice tool hears "punch list" and "NW corner demo" as noise, and closing that gap is a sustained effort a competitor can't shortcut. Second, the cross-platform router itself — the ability to write into one system today and a different one tomorrow without losing history.

That router is the structurally defensible piece. A field-service platform that ships its own native voice layer can only write into its own system — it can never credibly claim to support a competitor's. So the moment a shop wants the option to switch platforms without abandoning its capture habit and audit trail, the cross-platform writer is the only thing that can offer it, and that switching cost runs in the customer's favor instead of the incumbent's. The enterprise tooling, meanwhile, is priced for site-by-site enterprise budgets and structurally can't reach down to a $49-149/mo SMB shop. That double gap — incumbents locked to their own platform, enterprise locked to enterprise pricing — is the wedge.

## 5. Who pays & why + buyer psychology

The buyer is the owner or operations lead of a 10-100 employee trade shop or small general contractor that already runs on a field-service platform. They are the person who signed up for that system, who pays for it monthly, and who personally feels the cost of a field that won't feed it — the missed change-condition, the photo on someone's phone, the day reconstructed from memory. The willingness-to-pay signal is legible because the swap is concrete: a modest monthly tool against the cost of bad and late field data, sold to someone who already proved they'll pay for field-service software.

Market signal: enterprise site-walk documentation in this category is priced at $1,000/site/month with no SMS-first path, and the SMB band beneath it — roughly $49-149/mo per shop — is unoccupied (Source: competitor pricing — confirmed). Treat that band as a market reference point, not a fixed model; your pricing is yours to set against the value you deliver and the buyer you land.

**Buyer psychology:** this is a "sell to the person tired of nagging the crew" buyer. They've already tried to get the field to use an app and lost. They don't want another tool the crew will abandon — they want the data to show up without a fight. Speak to adoption that actually sticks and to the jobsite record finally being complete, not to the voice technology underneath. The deepest objection isn't price; it's "my guys won't use it," and the whole pitch is that this is the one channel they already use every day.

## 6. Domain constraints & messy reality

This lives in a space with real integration and reliability constraints, and the realities are non-negotiable:

- **Write-access is the load-bearing assumption.** Reading from a field-service platform is one thing; writing back into work orders, punch lists, and schedules is another, and write-access to some systems may be partner-gated or only partially available. If the write side of the loop is blocked for a platform, the core promise breaks for that platform — this has to be validated per system, not assumed.
- **The integration surface for v1 is wide.** Supporting multiple field-service platforms plus voice plus photo capture is a broad surface to stand up at once; most of those integrations are uncatalogued territory. Scope discipline about which platforms to support first is a survival decision, not a nicety.
- **Field audio is hostile.** The input is a person on a roof or in a mechanical room with wind, machinery, and an accent the model may not expect, speaking trade jargon. The happy-path demo ("third floor demo done, water damage NW corner") is the easy case; the product has to degrade gracefully on the noisy, ambiguous, half-cut-off ones.
- **A wrong write is worse than no write.** If the system attaches a photo to the wrong job or marks the wrong line item complete, it has corrupted the record the office trusts — and trust, once lost on a jobsite, doesn't come back. The bar for write confidence is higher than for read-only tooling.
- **The single-platform slice has an expiry.** A major platform's board-level AI move puts a rough 12-18 month clock on the part of the wedge that depends on any one system. The cross-platform router is what's meant to outlast that; the single-platform convenience is not the moat.

## 7. What "working" looks like

The product is succeeding when a field worker can speak a one-line update from a jobsite and have it land — correctly — in the right place in the shop's system within moments, photo attached, office notified, with no app opened and no fight to get the crew to do it. Concretely: the field record fills itself during the day instead of being reconstructed at night, change-conditions surface in the moment rather than days late, and adoption holds past the first week because the channel is the one the crew already lives in. The proof is in the data that shows up and the office's confidence in it — if the back office still distrusts the field record and re-checks everything by hand, it isn't working, however clean the demo sounded.

## 8. Adjacent variants

The same engine — voice-and-SMS ingestion plus an accurate, trade-aware writer into existing systems — points at neighboring markets. Adjacent directions include:
names a few:

- the predecessor concept this realizes: the same cross-platform field-data writer, here pulled down to SMB pricing with the SMS-no-app distribution leap that makes field adoption actually stick. A different buyer sub-segment, same core.
- the multilingual trade-glossary lineage: the language layer that makes the writer accurate, valuable in its own right to anyone parsing trade and construction speech across languages.
- an engine sibling on the customer-facing side: the same ingestion engine pointed at a shop's end customers rather than its field crew, capturing voice events from the demand side instead of the supply side.
- consumes the voice-event telemetry this produces: the per-write field events turned into operational dashboards and reporting for the office.

The core stays — trade-aware voice-to-system writing as the compounding asset; the buyer sub-segment and the surface change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **Which platforms, in which order, and proven how.** Write-access varies and may be partner-gated. Which field-service platform you support first, how you confirm its write API actually lets you create and update records (not just read), and what you do for the platforms where the write side is blocked — all yours to validate before you commit a roadmap. Don't assume the write loop; prove it per system.
- **The voice layer is a buy decision, not a given.** Transcription is commodity, but which provider, how you handle field-grade noise and trade jargon, how much you trust the transcript versus confirm it back to the worker, and where you draw the human-confirmation line per update type — these are core design choices with real consequences for trust.
- **How the write stays correct.** The whole value rests on landing the update in the right job, the right line item, the right photo. How you disambiguate which work order an update belongs to, how you confirm before writing, and how you fail safe when you're unsure — design this deliberately; a confident wrong write is the failure mode that ends the relationship.
- **How the moat actually accumulates.** The trade-vocabulary corpus and the per-shop voice patterns are the defensible asset, but they have to be built: how you capture and improve the glossary across trades and languages, how you learn from corrections, and how you keep it fresh. This is your edge — design how it compounds.
- **Distribution and the no-app promise.** The no-app, text-a-number path is the adoption unlock, but how you onboard a shop, route a given worker's message to the right job context, and handle the realities of SMS at scale (cost, deliverability, identity) is yours to figure out.
- **Where you start.** One trade, one platform, one high-frequency update type is the sane beachhead — but which trade, which platform, and how you expand (by platform? by trade? by update type?) shapes the whole product. Pick the slice with the most pain and the cleanest write path.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or pick a transcription vendor and a schema in the first reply. First have it restate the buyer and their pain in its own words — the trade-shop owner who's lost the app-adoption fight and wants the field data to show up without nagging. Then work through the open questions in section 9, making your assumptions explicit and deciding each one deliberately before any code: which platform's write API you can actually prove, where the human-confirmation line sits, how the write stays correct, how the vocabulary moat accumulates. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
