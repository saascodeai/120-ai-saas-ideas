---
name: "Foglayer"
slug: "foglayer"
category: "Geospatial & Location Intelligence"
tags:
  - "geospatial"
  - "location-intelligence"
buyer:
  name: "indie or solo developer building a real-world / location game"
why_now: "The one named incumbent that sold a real-world-game / location SDK shut its dedicated product down in February 2026 and migrated its developers to a 3D-scanning and visual-positioning product that no longer competes in this space"
market_signal:
  summary: "Named incumbent (location-game SDK) shut down and migrated to a non-competing 3D-scanning product"
  source: "incumbent migration FAQ — verified live"
  date: "2026-06-02"
price_band: "$99–$299/month"
canonical_url: "https://saascode.ai/genesis/foglayer"
---

# Foglayer

> A consumer-game-grade location SDK for indie and solo developers building real-world games — fog-of-war rendering, geofence triggers, battery-aware GPS, and offline tile caching — on flat, predictable pricing instead of a per-user bill that explodes as the game grows.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/foglayer)

## 1. The opportunity

There is a missing layer between a map renderer and a finished real-world game. An indie or solo developer wants to build something Pokemon Go-shaped — a game that puts a fog-of-war over a real map, fires events when a player crosses a real-world boundary, tracks their position without murdering the battery, and keeps working when the signal drops. None of that ships as one piece. The open-source renderers draw a beautiful map and stop there; the platforms that sold a real-world-game layer were priced per active user, so the bill grew with the game until success became the thing that killed it. So the developer stitches the layer together by hand, badly — the community thread for exactly this buyer is one of them documenting four separate failed attempts.

The opening is a drop-in SDK that ships the whole game layer — fog-of-war rendering, geofence and region triggers, real-time GPS with battery-aware sampling, and offline tile caching — across the toolkits indie game devs actually use, on flat and predictable pricing. The buyer isn't being sold a map; they're being sold the four hard things they already tried and failed to build, in one package, on a bill that doesn't punish them for growing.

## 2. Why now

This was a bad idea to build a year ago, and then several things moved at once.

**The field emptied (the unlock).** The one named incumbent that sold a real-world-game / location SDK shut its dedicated product down in February 2026 and migrated its developers to a 3D-scanning and visual-positioning product that no longer competes in this space. For the first time the category has no named occupant — and it was vacated not by a competitor out-executing the incumbent, but by the incumbent walking away. (Source: incumbent migration FAQ — verified live.)

**The cost structure changed.** Serving map tiles used to mean either paying a metered provider per request or standing up and operating your own tile server. Open mapping data and serverless tile formats have matured to the point where tiles can be served at near-zero marginal cost — which is what makes flat pricing structurally possible rather than a loss-leader. This is the mechanism the whole idea rests on.

**The rendering core matured.** GPU-accelerated rendering on the web and in mobile toolkits has reached the point where performant fog-of-war over a live map is feasible — though, honestly, this is the least-settled of the three: the specific rendering stack is only partially verified and its ecosystem is still thin. Treat it as an enabler that has arrived, not as a solved dependency.

The window matters because the triggers are dated and close together: the incumbent's exit is months old, a state-level location-privacy law affecting minors goes live in mid-2026, and the open-data rendering pieces are landing now. Early movers accumulate the integration depth and the indie goodwill while the field is still empty.

## 3. How it's solved today

Right now the indie developer builds the layer themselves, one painful piece at a time. They pull in an open-source renderer for the map — which gives them a map and nothing else. They hand-roll a fog-of-war overlay and discover it tanks the frame rate on a mid-range phone. They write their own geofence logic and their own GPS polling, then watch player reviews complain that the game drains the battery in an hour. They bolt on some caching so the game survives a dead zone, and it half-works. Every one of these is a known-hard problem with subtle failure modes, and solving four of them well is most of a real engineering team's quarter. The community evidence for this is a single developer publicly reporting four failed implementations — that is the buyer, describing the manual reality in their own words. The alternative they reach for, a per-active-user platform, solves the engineering but introduces the cost wall instead.

## 4. The differential angle

The non-obvious insight: the value isn't any one of the four features — it's that packaging all four, well, on flat pricing is itself the moat, because the cost structure that makes flat pricing possible is one the obvious competitors structurally cannot adopt. A metered map giant cannot offer a flat price without cannibalizing the usage-based revenue that IS its business model; the per-user cost-cliff isn't a bug in their pricing, it's their pricing. By serving tiles off open data with no metered tile server underneath, marginal cost goes to near-zero and a flat price stops being a subsidy. On top of that, GPU-accelerated rendering is a perf lead measured in many months, and a working sample game plus a predictable bill is exactly the kind of thing that travels by indie word-of-mouth. The wedge is precise: the segment is too small and too unglamorous for the metered giants to chase down into, and the dedicated incumbent already left.

## 5. Who pays, and why + buyer psychology

The buyer is the indie or solo developer building a real-world or location game — the person who writes the code, ships the game, and personally receives the map bill. Their budget line isn't a salary to displace; it's a ceiling they're running from. The willingness-to-pay signal is unusual and strong: the buyer has publicly documented both the pain (four failed implementations) and the cost they consider unacceptable (a per-user bill that, at meaningful scale, runs into five figures a month). That cost-cliff — on the order of $8,000-25,000/mo once a game reaches a hundred thousand daily players on metered pricing — is a market signal of what the pain is worth escaping, not a price for you to charge. This is a self-serve developer product by construction: the buyer evaluates it by dropping it into their project, not by taking a sales call, so the price has to be legible and the free-to-try path frictionless. Your own pricing is yours to set against the value the SDK delivers — the cost-cliff just tells you how much room you have.

**Buyer psychology:** this is a builder who has already been burned — once by the engineering difficulty and once (or in fear of) by a bill that scaled with their own success. They are skeptical of platforms by default, because the platform they trusted either priced them out or, in the named case, shut down under them. Speak to predictability and to control: a price they can reason about before they grow, a layer they can drop in and own, and proof — a real sample game — that the hard parts actually work. Do not sell them a vision; sell them the four things that failed, working.

## 6. Domain constraints & messy reality

This is a developer product over real-world location data, and the realities bite in specific ways:

- **The incumbent's exit cuts both ways.** The one named player found this market unable to sustain per-user pricing and left. That is the clearest validation of the gap and the clearest warning attached to it: a flat-priced product has to be viable where a metered one died, which means the cost-structure claim is load-bearing and has to actually hold at scale, not just in a pitch.
- **Part of the stack is immature.** The GPU rendering core is only partially verified and its ecosystem is thin. A naive plan treats it as a solved dependency; the real world is that it may need real investment, fallbacks, or contribution upstream, and that risk should be priced into where you start.
- **Location data about people is regulated, and increasingly so for minors.** A state-level location-privacy law affecting minors is landing in mid-2026, and real-world games skew young. Consent, retention, and what you do with a child's location are design constraints, not afterthoughts — and the regulatory surface is widening, not shrinking.
- **Battery and offline are where games die.** Battery-aware sampling and graceful behavior in dead zones aren't features, they're survival: players abandon a real-world game that drains the phone or freezes when the signal drops. A layer that only works on a full battery in good coverage doesn't survive contact with real players in the real world.

## 7. What "working" looks like

The product is succeeding when an indie developer can drop the SDK into their toolkit of choice and have a working real-world game layer — fog-of-war that holds frame rate, geofences that fire reliably, GPS that tracks without wrecking the battery, tiles that survive a dead zone — in a fraction of the time it took them to fail at building it themselves. Concretely: the four-failed-implementations developer ships, the bill stays flat and predictable as their player count climbs past the point where a metered platform would have become unaffordable, and a sample game proves the hard parts work before they commit. If the rendering stutters on real phones, or the bill turns out to scale with usage after all, it isn't working — however complete the feature list reads.

## 8. Adjacent variants

The same foundation — a location/game layer served on a flat-cost open-data backend — points at neighboring opportunities. Adjacent directions include:
- **A shared-backend mapping product** (the neighbor idea Mapmend) that sits on the same map backend but serves a different mapping job — the infrastructure is reusable beyond games.
- **A minors-location-compliance product** (the neighbor idea Radiusguard) aimed at exactly the regulatory edge real-world games run into — the consent-and-safety layer as its own offering for the same data.
- **The lower mapping module this idea's render path extends** — the layer Foglayer's rendering builds on top of, which is a product in its own right for buyers who need the map without the game features.
- **Other indie-developer SDK gaps** in and around location — analytics, multiplayer presence, anti-spoofing — that can plug into the same developer relationship and the same flat-cost serving foundation.

The core stays — a consumer-grade location layer on a cost structure the metered incumbents can't match; the surface and the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **The flat-pricing viability.** The whole idea rests on serving tiles at near-zero marginal cost so a flat price isn't a subsidy. How you serve and cache tiles, what your real cost curve looks like at a hundred thousand and a million daily players, and where the flat price stops being sustainable — all yours to model and prove. The incumbent's exit means this is the question that matters most.
- **The rendering core.** Performant fog-of-war over a live map is the technical heart, and the GPU rendering stack you'd lean on is only partially verified with a thin ecosystem. Whether you adopt it, build a fallback, contribute upstream, or scope the rendering ambition down at launch is a core decision with real risk attached — decide it deliberately, not by default.
- **Which toolkits, in what order.** Indie game devs are spread across several engines and frameworks. Shipping a drop-in for all of them at once is a trap; which one you lead with, and how cleanly the SDK abstracts across them, shapes the whole product and your first audience.
- **The minors-location posture.** Real-world games attract young players, and location-privacy law for minors is tightening. Your consent model, retention policy, and safety defaults are a build decision with legal weight and aren't retrofittable — decide your posture before you collect a single coordinate.
- **Where you start.** One game genre, one engine, one canonical sample game is the sane beachhead. Which slice has the most pain and the cleanest path to a working demo — and how you expand from it (by engine? by feature depth? by genre?) — is yours to choose, and it sets the trajectory.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or to a stack. First have it restate the buyer and their pain in its own words — the indie developer fleeing a cost-cliff, who has already failed at building this themselves. Then work through the open questions in section 9: make your assumptions explicit and decide each one deliberately — especially the flat-pricing viability and the immature rendering core — before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
