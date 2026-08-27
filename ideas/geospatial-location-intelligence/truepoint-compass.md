---
name: "Truepoint Compass"
slug: "truepoint-compass"
category: "Geospatial & Location Intelligence"
tags:
  - "geospatial"
  - "location-intelligence"
buyer:
  name: "The RevOps, sales-operations, or data-quality lead at a mid-market company (roughly 100-1,000 employees) who owns the CRM or ERP address table and is accountable when territory, routing, and outreach decisions are made off stale location data."
why_now: "The ingredients for this only landed recently, and the gap is wide right now. **The place-truth layer became buyable.** A real-time place-data provider, Voygr, launched out of YC W26 and is confirmed live, with a public Launch HN thread; access starts around $49/mo and an enterprise change-feed is offered at the top of the range. (Source: Hacker News Launch HN + Shyft tracker - confirmed.) Adjacent suppliers exist and are priced in the open: Placekey offers a free tier of 10K lookups/day and paid plans from $200/mo for 500K/mo (Source: placekey.io/pricing - confirmed), and Diffbot's Knowledge Graph enhances an entity for roughly $0.025/record on a $299/mo Startup plan (Source: diffbot.com/pricing - confirmed). For the first time the underlying signal of whether a place is open, moved, or gone is a service you can call rather than a dataset you have to assemble. The window is the distance between place-truth becoming buyable and the obvious supplier deciding to ship the connector layer themselves."
market_signal:
  summary: "Voygr (YC W26) confirmed live with public Launch HN thread; pricing from $49/mo (Shyft) to a $3K/mo enterprise change-feed"
  source: "Hacker News Launch HN + Shyft tracker + Beatable analysis"
  date: "2026-02"
price_band: "Budget: data-quality line ($30K-$120K/yr currently spent on Melissa/Loqate batch cleansing).; Price tier: $499/mo (up to 50K records, weekly refresh) → $1,999/mo (250K records, daily refresh) → $4,999/mo enterprise"
canonical_url: "https://saascode.ai/genesis/truepoint-compass"
---

# Truepoint Compass

A real-time place-freshness service that subscribes to any CRM or warehouse address column and continuously signals whether each location is open, closed, moved, or rebranded, with a confidence score and write-back through standard connectors.

[Read Truepoint Compass on SaaSCode](https://saascode.ai/genesis/truepoint-compass)

## The opportunity

A mid-market sales or RevOps team is making routing, territory, and outreach decisions off a Salesforce or NetSuite address table that nobody has audited in years. Stores have closed, accounts have moved, brands have merged, and the CRM still says they're open at the old address. Reps drive to dead locations, mailers bounce, and territory maps are quietly wrong, but no single record looks broken enough to trigger a cleanup, so the rot accumulates account by account until a quarter's numbers are built on stale ground.

## Why now

The ingredients for this only landed recently, and the gap is wide right now. **The place-truth layer became buyable.** A real-time place-data provider, Voygr, launched out of YC W26 and is confirmed live, with a public Launch HN thread; access starts around $49/mo and an enterprise change-feed is offered at the top of the range. (Source: Hacker News Launch HN + Shyft tracker - confirmed.) Adjacent suppliers exist and are priced in the open: Placekey offers a free tier of 10K lookups/day and paid plans from $200/mo for 500K/mo (Source: placekey.io/pricing - confirmed), and Diffbot's Knowledge Graph enhances an entity for roughly $0.025/record on a $299/mo Startup plan (Source: diffbot.com/pricing - confirmed). For the first time the underlying signal of whether a place is open, moved, or gone is a service you can call rather than a dataset you have to assemble. The window is the distance between place-truth becoming buyable and the obvious supplier deciding to ship the connector layer themselves.

## Who buys

The RevOps, sales-operations, or data-quality lead at a mid-market company (roughly 100-1,000 employees) who owns the CRM or ERP address table and is accountable when territory, routing, and outreach decisions are made off stale location data.

## Product direction

A real-time canonical place-record SaaS for mid-market companies whose CRM/ERP address tables silently rot. Subscribes any address column (Salesforce, HubSpot, Netsuite, Snowflake) and returns a continuous freshness signal — open/closed/moved/rebranded/never-existed — with confidence score and reason chain. Differs from Voygr by being CRM-native (write-back through standard connectors) instead of an enterprise mapping API.

- A CRM-native wedge into mid-market location data that the existing place-data players have left open because they ship APIs and datasets, not connectors
- A compounding freshness asset: every operator confirm/reject on a flagged record is ground-truth training signal the underlying crawls don't have
- A foothold buyer relationship (the address table) that adjacent place-intelligence workflows can plug into later

## Proposed price band

Budget: data-quality line ($30K-$120K/yr currently spent on Melissa/Loqate batch cleansing).; Price tier: $499/mo (up to 50K records, weekly refresh) → $1,999/mo (250K records, daily refresh) → $4,999/mo enterprise

## Market signal

Voygr (YC W26) confirmed live with public Launch HN thread; pricing from $49/mo (Shyft) to a $3K/mo enterprise change-feed

Source: Hacker News Launch HN + Shyft tracker + Beatable analysis

Signal date: 2026-02

## Full page

[Explore the complete Truepoint Compass page on saascode.ai](https://saascode.ai/genesis/truepoint-compass).
