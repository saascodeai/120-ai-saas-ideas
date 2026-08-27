---
name: "Foglayer"
slug: "foglayer"
category: "Geospatial & Location Intelligence"
tags:
  - "geospatial"
  - "location-intelligence"
buyer:
  name: "The indie or solo developer building a real-world / location game — the person who personally eats the map bill and personally hit the wall the existing tools build. Their 'budget line' is the cost ceiling they are fleeing: the per-user metered map cost that turns a growing game into an unsustainable one. A self-serve developer product by construction — the buyer evaluates it themselves, by dropping it in."
why_now: "This was a bad idea to build a year ago, and then several things moved at once. **The field emptied (the unlock).** The one named incumbent that sold a real-world-game / location SDK shut its dedicated product down in February 2026 and migrated its developers to a 3D-scanning and visual-positioning product that no longer competes in this space. For the first time the category has no named occupant — and it was vacated not by a competitor out-executing the incumbent, but by the incumbent walking away. (Source: incumbent migration FAQ — verified live.) **The cost structure changed.** Serving map tiles used to mean either paying a metered provider per request or standing up and operating your own tile server. Open mapping data and serverless tile formats have matured to the point where tiles can be served at near-zero marginal cost — which is what makes flat pricing structurally possible rather than a loss-leader. This is the mechanism the whole idea rests on. **The rendering core matured.** GPU-accelerated rendering on the web and in mobile toolkits has reached the point where performant fog-of-war over a live map is feasible — though, honestly, this is the least-settled of the three: the specific rendering stack is only partially verified and its ecosystem is still thin. Treat it as an enabler that has arrived, not as a solved dependency. The window matters because the triggers are dated and close together: the incumbent's exit is months old, a state-level location-privacy law affecting minors goes live in mid-2026, and the open-data rendering pieces are landing now. Early movers accumulate the integration depth and the indie goodwill while the field is still empty."
market_signal:
  summary: "Named incumbent (location-game SDK) shut down and migrated to a non-competing 3D-scanning product"
  source: "incumbent migration FAQ — verified live"
  date: "2026-06-02"
price_band: "Price anchor: flat $99/mo up to 50K MAU, $299/mo to 250K MAU"
canonical_url: "https://saascode.ai/genesis/foglayer"
---

# Foglayer

A consumer-game-grade location SDK for indie and solo developers building real-world games — fog-of-war rendering, geofence triggers, battery-aware GPS, and offline tile caching — on flat, predictable pricing instead of a per-user bill that explodes as the game grows.

[Read Foglayer on SaaSCode](https://saascode.ai/genesis/foglayer)

## The opportunity

An indie dev builds a Pokemon Go-style real-world game, gets it to a few thousand players, and then watches the map bill turn into a wall. The location features they need — fog-of-war rendering, geofencing, GPS tracking that doesn't drain the phone, offline tiles — don't exist as one package, so they stitch them together; the community thread for this exact buyer is a developer documenting four failed implementations. And the one platform that did sell a real-world-game layer just shut its doors.

## Why now

This was a bad idea to build a year ago, and then several things moved at once. **The field emptied (the unlock).** The one named incumbent that sold a real-world-game / location SDK shut its dedicated product down in February 2026 and migrated its developers to a 3D-scanning and visual-positioning product that no longer competes in this space. For the first time the category has no named occupant — and it was vacated not by a competitor out-executing the incumbent, but by the incumbent walking away. (Source: incumbent migration FAQ — verified live.) **The cost structure changed.** Serving map tiles used to mean either paying a metered provider per request or standing up and operating your own tile server. Open mapping data and serverless tile formats have matured to the point where tiles can be served at near-zero marginal cost — which is what makes flat pricing structurally possible rather than a loss-leader. This is the mechanism the whole idea rests on. **The rendering core matured.** GPU-accelerated rendering on the web and in mobile toolkits has reached the point where performant fog-of-war over a live map is feasible — though, honestly, this is the least-settled of the three: the specific rendering stack is only partially verified and its ecosystem is still thin. Treat it as an enabler that has arrived, not as a solved dependency. The window matters because the triggers are dated and close together: the incumbent's exit is months old, a state-level location-privacy law affecting minors goes live in mid-2026, and the open-data rendering pieces are landing now. Early movers accumulate the integration depth and the indie goodwill while the field is still empty.

## Who buys

The indie or solo developer building a real-world / location game — the person who personally eats the map bill and personally hit the wall the existing tools build. Their 'budget line' is the cost ceiling they are fleeing: the per-user metered map cost that turns a growing game into an unsustainable one. A self-serve developer product by construction — the buyer evaluates it themselves, by dropping it in.

## Product direction

A consumer-game-grade location SDK for indie/solo game devs building real-world games (Pokémon Go-style) — the missing layer between MapLibre (rendering only) and a finished game. Ships: performant fog-of-war rendering, geofence/region triggers, real-time GPS tracking with battery-aware sampling, offline tile caching, and — critically — predictable FLAT pricing with no per-request Google Maps cost-cliff at scale. Drop-in for Unity, React Native, and Flutter.

- A flat-priced location-game layer in a field where the only named incumbent just exited — a vacated category, not a crowded one.
- A four-features-in-one package (fog-of-war, geofencing, battery-aware GPS, offline tiles) aimed at a buyer who has documented that each one fails alone.
- A cost structure — open-data tile serving with no metered tile server underneath — that the metered incumbents structurally cannot copy without cannibalizing their own revenue.
- A self-serve developer wedge where a sample game plus predictable pricing turns indie word-of-mouth into distribution.

## Proposed price band

Price anchor: flat $99/mo up to 50K MAU, $299/mo to 250K MAU

## Market signal

Named incumbent (location-game SDK) shut down and migrated to a non-competing 3D-scanning product

Source: incumbent migration FAQ — verified live

Signal date: 2026-06-02

## Full page

[Explore the complete Foglayer page on saascode.ai](https://saascode.ai/genesis/foglayer).
