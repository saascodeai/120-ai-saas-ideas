---
name: "Truepoint Compass"
slug: "truepoint-compass"
category: "Geospatial & Location Intelligence"
tags:
  - "geospatial"
  - "location-intelligence"
buyer:
  name: "RevOps, sales-operations, or data-quality lead at a mid-market company (roughly 100-1,000 employees)"
why_now: "A real-time place-data provider, Voygr, launched out of YC W26 and is confirmed live, with a public Launch HN thread; access starts around $49/mo and an enterprise change-feed is offered at the top of the range"
market_signal:
  summary: "Voygr (YC W26) confirmed live with public Launch HN thread; pricing from $49/mo (Shyft) to a $3K/mo enterprise change-feed"
  source: "Hacker News Launch HN + Shyft tracker + Beatable analysis"
  date: "2026-02"
price_band: "$499–$4,999/month"
canonical_url: "https://saascode.ai/genesis/truepoint-compass"
---

# Truepoint Compass

> A real-time place-freshness service that subscribes to any CRM or warehouse address column and continuously signals whether each location is open, closed, moved, or rebranded, with a confidence score and write-back through standard connectors.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/truepoint-compass)

## 1. The opportunity

Every mid-market company runs on an address table it has stopped trusting. The CRM, the ERP, the warehouse - all of them carry location records that were correct on the day they were entered and have been quietly decaying ever since. Stores close, accounts relocate, brands merge and rename, and the row in Salesforce or NetSuite keeps saying the place is open at the old address. The decisions stacked on top of that table - territory assignment, field routing, direct mail, account scoring - inherit the rot, and because no single stale record looks broken enough to act on, nobody ever schedules the cleanup.

The opening is a service that treats the address column itself as something to subscribe to: it watches each location continuously, signals when one has closed or moved or rebranded with a confidence score and a reason, and writes the corrected truth back through the connectors the company already uses. The buyer isn't being sold a one-time data-cleanse - they're being sold the end of silent decay on the table their quarter depends on. This is a company in the 100-1,000 employee band, big enough that the address table feeds real revenue motions and small enough that there is no internal data team continuously curating it.

## 2. Why now

The ingredients for this only landed recently, and the gap is wide right now.

**The place-truth layer became buyable.** A real-time place-data provider, Voygr, launched out of YC W26 and is confirmed live, with a public Launch HN thread; access starts around $49/mo and an enterprise change-feed is offered at the top of the range. (Source: Hacker News Launch HN + Shyft tracker - confirmed.) Adjacent suppliers exist and are priced in the open: Placekey offers a free tier of 10K lookups/day and paid plans from $200/mo for 500K/mo (Source: the cited source - confirmed), and Diffbot's Knowledge Graph enhances an entity for roughly $0.025/record on a $299/mo Startup plan (Source: the cited source - confirmed). For the first time the underlying signal of whether a place is open, moved, or gone is a service you can call rather than a dataset you have to assemble.

**But the supply is shaped wrong for the buyer.** Genesis market research found no product occupying the mid-market CRM write-back position - the existing players are API- and dataset-shaped, built for engineers integrating a mapping or enrichment endpoint, not for a RevOps lead who needs the truth pushed back into the column Salesforce already shows. (Source: Genesis market research - strong.) The convergence signal underneath this idea was four-of-four independent LLM agreement that 'place truth' is an emerging primitive. The window is the distance between place-truth becoming buyable and the obvious supplier deciding to ship the connector layer themselves.

## 3. How it's solved today

Today the address table rots until something downstream breaks loudly enough to notice - a batch of returned mail, a rep who reports the account moved, a territory review that finds half the accounts in a region are gone. The response is a one-time cleanse: someone exports the table, runs it against an enrichment vendor or a manual spot-check, fixes what they catch, and re-imports it. Six months later the same decay has set back in, because the cleanse was a snapshot and the world kept moving. There is no continuous signal and no closed loop - the knowledge that a specific location closed lives in one rep's memory and never makes it back into the system of record. This is the manual reality any product here is replacing, and it's why the pain is recurring rather than one-and-done.

## 4. The differential angle

The non-obvious insight: the durable value isn't the freshness check - it's the closed loop that compounds underneath it. The product marks a record stale; the operator confirms or rejects that call; and that confirmation feeds back as ground truth. Six months in, accuracy pulls ahead of any pure upstream feed, because the training signal is operator confirmations on the customer's own real records, not synthetic crawls over the open web. Every customer's corrections deepen the freshness model in a way a generalist data API structurally cannot replicate, because it never sees whether its answer was right on a specific account.

The positioning wedge is just as deliberate: be CRM-native where the incumbents are API-native. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. That is the gap the research confirmed - real and currently unoccupied. The honest tension, addressed head-on in section 6, is that the most natural builder of those same connectors is the upstream provider itself.

## 5. Who pays, and why

The buyer is the RevOps, sales-operations, or data-quality lead at a mid-market company - the person who owns the CRM or ERP address table and is personally accountable when territory maps, field routing, and outreach are run off stale location data. The willingness-to-pay logic is legible: the alternative is recurring manual cleanses plus the unmeasured revenue lost to decisions made on rotten records, and this replaces both with a subscription. Pricing reference points in the underlying category run from about $49/mo for basic place-data access up to a $3K/mo enterprise change-feed, with adjacent enrichment vendors landing in between (Placekey from $200/mo, Diffbot from $299/mo). Treat that whole range as market reference, not a model - your price is yours to set against the value of a never-rotting address table and the buyer segment you land.

**Buyer psychology:** this is a buyer who has been burned by the snapshot cleanse and is quietly resigned to the table decaying again. They don't want another enrichment endpoint to integrate - they want to stop being the person whose territory data was wrong in the QBR. Sell continuity and accountability: the column stays true on its own, and when it flags something, it tells them why. Speak to the relief of never running a manual re-cleanse again, not to the underlying data science.

## 6. Domain constraints & messy reality

The realities here are about dependency and trust, and they're load-bearing:

- **The upstream dependency is the central risk.** The core place data is sourced from a provider whose enterprise change-feed starts at $3K/mo. That puts both your margin and your platform stability in someone else's hands - a price change or a terms change upstream lands directly on your unit economics. Designing for this means thinking early about multi-source resilience (Placekey, Diffbot, and others sit in the same space) and about how much of the value lives in your closed-loop signal versus the raw feed.
- **The most natural competitor is your supplier.** The upstream place-data provider is the single most likely party to ship CRM connectors itself, which would collapse the wedge. The defensibility has to come from the compounding operator-confirmation signal, not from the connector being hard to build - because for the incumbent it isn't.
- **The messy edges of place data.** A location that is closed for renovation but not gone; a chain that rebranded but kept the address; a record that never existed; a confidence score that has to be honest about ambiguity rather than overstating certainty. A product that returns binary open/closed without a calibrated confidence and a reason chain will erode the buyer's trust the first time it writes a wrong correction back into their system of record.
- **Write-back is consequential.** Pushing a change into Salesforce or NetSuite mutates the customer's source of truth. The bar for a wrong write is far higher than for a wrong read - the handling of confirmation thresholds, reversibility, and audit is a trust constraint, not a nicety.

## 7. What "working" looks like

The product is succeeding when a customer's address table simply stays true on its own - stale records surface with a confidence score and a reason before anyone downstream trips over them, and corrections flow back into the system of record without a manual cleanse cycle. Concretely: the buyer stops scheduling periodic re-cleanses, territory and routing decisions stop inheriting dead locations, and the freshness accuracy on a given customer measurably climbs over the first months as their operators confirm and reject flags. If the table still has to be manually re-audited every two quarters, or if the write-backs aren't trusted enough to let run unattended, it isn't working - however clean the dashboard looks.

## 8. Adjacent variants

The same foundation - a continuously maintained canonical place record with a confidence signal - points at neighboring opportunities. Adjacent directions include:
- a neighboring way to organize and serve the same canonical place data at scale, useful when the question shifts from one column's freshness to a whole geography's structure.
- the entity layer that sits above individual addresses, modeling how locations, brands, and parent companies relate, so a rebrand or acquisition can be reasoned about rather than just flagged.
- the same subscribe-and-write-back pattern applied to neighboring rotting columns (company firmographics, contact validity) for the same RevOps buyer who already trusts you with the address table.

The core stays - a compounding, operator-confirmed freshness signal - while the column, the buyer sub-segment, or the shape of the place model changes.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work - and they're yours.

- **The upstream sourcing strategy.** Which place-data provider(s) you build on, whether you start single-source for speed or design multi-source from day one, and how you insulate your margin and your buyer from an upstream price or terms change - this is the defining commercial decision, given the $3K/mo enterprise-feed dependency.
- **Where the moat actually lives.** The compounding asset is the operator-confirmation loop, but you have to design how it accumulates: how a confirm/reject is captured, how it feeds back into the freshness scoring, and how much of your accuracy edge comes from that loop versus the raw feed. If the answer is "mostly the feed," the wedge is thin - so design the loop to carry the value.
- **The write-back contract.** What confidence threshold justifies an automatic write versus a queued suggestion, how a wrong write is reversed and audited, and how much autonomy a customer will grant over their system of record. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Pick the slice where the pain is most quantified and the write-back trust is easiest to earn.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or pick connectors and a data provider on its first pass. First have it restate, in its own words, who the buyer is and exactly which decay they're feeling. Then work through the open questions in section 9 - especially the upstream dependency and the write-back contract - making your assumptions explicit and deciding each one deliberately before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
