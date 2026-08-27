---
name: "Geocompass Vault"
slug: "geocompass-vault"
category: "Geospatial & Location Intelligence"
tags:
  - "geospatial"
  - "location-intelligence"
buyer:
  name: "compliance lead at a U.S"
why_now: "This market did not exist sixty days before the market window opened, and the reason is unusually concrete: three things became law at almost the same moment"
market_signal:
  summary: "VA SB338 signed April 13 2026, effective July 1 2026 - bans sale of precise geolocation (within a 1,750-foot radius) without consent"
  source: "Proskauer New Media & Technology Law"
  date: "2026-04-13"
price_band: "$499–$4,999/month"
canonical_url: "https://saascode.ai/genesis/geocompass-vault"
---

# Geocompass Vault

> A compliance workbench that inventories a location-data company's data flows, maps each one to the state laws now in force, and generates the consumer-disclosure exports and signed audit packets those laws demand.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/geocompass-vault)

## 1. The opportunity

A U.S. company that buys, sells, or routes precise location data is suddenly carrying obligations it had no tooling for. Location flows hide everywhere in these businesses - server logs, mobile SDKs, transaction-merchant geo, IP-to-state mapping - and a new wave of state privacy law now attaches consent, disclosure, and audit duties to those flows specifically. The compliance lead who owns the answer when a regulator asks "list every third party that received this consumer's location" is, right now, assembling that answer by hand against deadlines that have already begun to land.

The opening is a purpose-built workbench: inventory every location data flow a company holds, map each flow to the state laws that apply to it, generate the consumer-disclosure exports the new rules require, and keep a per-customer vault of signed audit packets defensible at investigation tempo. The buyer is not being sold abstract "privacy" - they are being sold a defensible answer to a question they will be asked under oath.

## 2. Why now

This market did not exist sixty days before the market window opened, and the reason is unusually concrete: three things became law at almost the same moment.

**The state ban (the dated anchor).** Virginia SB338 was signed on April 13, 2026 and takes effect July 1, 2026; it bans the sale of precise consumer geolocation data - location within a roughly 1,750-foot radius - without consent. Virginia joins Maryland and Oregon, with California and other states pending. For the first time, "selling location data" carries a specific, dated, state-level prohibition rather than a general privacy principle. (Source: Proskauer New Media & Technology Law - confirmed.)

**A federal enforcement template.** The FTC's Kochava final order established a concrete shape for what a location-data company must be able to disclose - in effect, the obligation to enumerate every third party that received a consumer's location. That template gives the market a default format to converge on. (Source: regulatory tracking - reported.)

**A pending federal bill.** The Secure Data Act sits behind the state activity as a federal direction of travel, signalling that the obligation is widening rather than localized. (Source: regulatory tracking - reported.)

The window matters because the deadlines are stacked - three of them inside roughly sixty days - and because the dedicated tooling tier is, as of this writing, empty. A dedicated geolocation-compliance SaaS tier in the $499-$4,999/mo range was confirmed unoccupied as of May 2026. (Source: Digital Policy Alert - strong.) Whoever maps the state-law corpus first accumulates that intelligence before the category is contested.

## 3. How it's solved today

Right now the work is manual and improvised. The compliance lead pulls together a data-flow inventory in a spreadsheet - tracing which SDKs, logs, and merchant feeds touch location, and which downstream parties receive it. They read each new state bill (or a law-firm summary of it) and try to reconcile their flows against it by hand. When a disclosure or an audit record is required, they assemble it bespoke, formatted however seems defensible at the time. The general-purpose privacy platforms a company of this kind already pays for were built for broad data-subject-request and consent management; they do not carry location-specific, state-by-state workflows, so this entire category of work falls outside the tool and onto a person. The knowledge lives in that person's head and their documents - and it has to be rebuilt every time a new bill lands.

## 4. The differential angle

The non-obvious insight is where the durable value sits: not in the workbench UI, but in the per-state law-mapping corpus that accumulates underneath it. Tracking dozens of state bills, each with its own effective-date deltas and its own definition of what counts as a covered location flow, is a genuinely non-reproducible asset - a generalist competitor would have to start it from zero and keep it current forever. Two further things compound alongside it. First, the SDK-to-app-to-data-flow supply-chain graph deepens with every customer onboarded, because each onboarding adds real-world mappings of which SDKs carry which flows. Second, the disclosure format itself - modeled on the Kochava template - can become the de facto shape an AG investigation expects to receive, which is a soft standard that accrues to whoever sets it first.

It is worth being honest about the limit of this angle, because the scoring was: this is a niche-priority moat, not a structural one. There is no technical reason OneTrust, Transcend, or DataGrail cannot add these workflows - the research confirms only that they have not. The edge is the head start and the depth of the corpus, not a wall the incumbents cannot climb. That changes how you should think about the build: speed to a deep, current, defensible corpus is the whole game, and a shallow me-too version is exposed.

## 5. Who pays, and why

The buyer is the compliance lead at a U.S. location-data company - the person personally exposed to the new obligations and personally on the hook when a regulator comes asking. This is an industry-specific buyer, and an honest read of the signal is that it is not yet a fully-dimensioned one: the research gives a clear role but no firm size or budget anchor, so the willingness-to-pay is inferred from the cost of being unprepared rather than from a known existing line item. That is a real difference from a buyer with a salary line you can point at, and you should treat sizing as something to validate, not assume.

What the research does give is a price reference for the empty tier. A dedicated geolocation-compliance SaaS offering in the $499-$4,999/mo range was confirmed unoccupied as of May 2026, while OneTrust sits enterprise-only at $50K+ ACV with no public SMB pricing. Read the $499-$4,999/mo band as a market reference point for where a purpose-built tier could sit between "spreadsheet" and "six-figure enterprise platform" - not as a pricing model. Your pricing is yours to set against the value you deliver and the buyer you actually land.

**Buyer psychology:** this is a fear-and-exposure buyer, not an efficiency buyer. They are not optimizing a workflow - they are trying to not be the company that cannot answer the attorney general. Speak to defensibility, to having a signed record ready before it is demanded, and to the relief of a question that no longer keeps them up at night. The emotional center is liability, not productivity.

## 6. Domain constraints & messy reality

This lives in a regulated, adversarial space, and the realities are non-negotiable:

- **The corpus is only as good as it is current.** Coverage is earned state-by-state, and each bill has its own effective-date deltas and its own definitions. A snapshot taken today is wrong the moment the next state acts. Keeping the law map fresh is not a feature - it is the product's continuing obligation, and a stale map is worse than no tool because it produces confident, wrong answers.
- **AG-defensible is a high bar.** "Generates an export" and "produces a record that holds up under an investigation" are different claims. The audit packet has to be signed, complete, and trustworthy at the tempo a regulator works, which is where the HARD complexity and the expert-review gravity in the scoring come from. This is not a category where a plausible-looking output is good enough.
- **The data flows are genuinely messy.** Location hides in places the company itself may not have mapped - a third-party SDK that phones home, a merchant feed that carries coordinates, an IP-to-state inference that is itself a covered flow. A tool that only inventories the obvious flows gives false comfort.
- **The buyer pool may be narrow.** The absolute count of U.S. location-data companies is not large, and the red flags on this idea name TAM as a real risk. That is a constraint on the size of the opportunity, not on its validity - and it argues for being deliberate about whether the addressable set is big enough before committing.

## 7. What "working" looks like

The product is working when a location-data company can produce, on demand, a complete and signed answer to "show us every flow that touched this consumer's location and every party that received it" - and produce it in the format a regulator expects, current to the laws actually in force. Concretely: a maintained inventory of the company's location flows, each mapped to the applicable state laws; consumer-disclosure exports generated rather than hand-assembled; and a per-customer vault of audit packets that are defensible at investigation tempo. The honest failure test is the inverse: if the audit packet would not survive an actual AG inquiry, or if the law map is out of date when a new bill lands, the tool is not working however clean its dashboards look.

## 8. Adjacent variants

The same foundation - a current map of location-data law sitting under an inventory-and-disclosure workflow - points at neighboring opportunities. Adjacent directions include:
- a runtime sibling that operates on live geofence behavior rather than a periodic compliance review, for buyers who need enforcement at request time, not audit time.
- a developer-facing test/live mode on the same policy substrate, aimed at the engineers who build location features rather than the compliance lead who answers for them.
- the regulatory-feed pattern generalized: keeping a buyer current on a stream of changing rules, of which the location-law corpus here is one instance.

The core stays - a non-reproducible, continuously-refreshed map of obligations as the compounding asset; the workflow and the buyer sub-segment shift around it.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product, and how you answer them is most of the actual work. They are yours.

- **Sizing before building.** The single biggest open question for this idea is whether the addressable buyer set is large enough to be worth it - the TAM risk is named in the signals, and the buyer carries no firm size or budget dimension. Validate the count of real buyers and their willingness to pay before you commit; this is the question that should be answered first, not last.
- **The law-mapping corpus.** The moat is the per-state map, but it has to be built and kept current. How you source each bill, how you encode its effective-date deltas and its definition of a covered flow, and how you keep the whole thing fresh as states keep acting - that is the core, ongoing design problem, and it is your defensibility.
- **Defensibility of the audit packet.** "AG-defensible" is a bar you have to define and meet. How much of the packet can be generated versus requires expert review, what "signed" means in your architecture, and how you stand behind its completeness are decisions with legal weight, not UI choices.
- **Flow discovery depth.** How deeply you inventory location flows - and whether you can discover the hidden ones (third-party SDKs, merchant feeds, IP inference) rather than only catalog the declared ones - sets how much real comfort the product provides versus false comfort.
- **Where you start.** One state, one regime, one well-defined flow type is the sane beachhead - VA SB338 is the obvious dated anchor - but how you expand from there (by state? by flow type? by regime?) shapes the whole product. Pick the slice with the clearest obligation and the most exposed buyers.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not let it jump straight to architecture or schema. First have it restate the buyer and their exposure in its own words - who is on the hook, for what, and by when. Then work through the open questions in section 9, starting with whether the market is even big enough, and make each assumption explicit and deliberate before any code. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
