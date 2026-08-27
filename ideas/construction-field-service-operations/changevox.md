---
name: "ChangeVox"
slug: "changevox"
category: "Construction & Field Service Operations"
tags:
  - "construction"
  - "field-service"
buyer:
  name: "owner or operations lead at a 10-to-100-person specialty subcontractor (electrical, concrete, HVAC, drywall)"
why_now: "A change-order-pricing agent launched in closed beta only weeks before this idea surfaced, and it explicitly names sub-side rate-library matching as a feature"
market_signal:
  summary: "A competitor shipped a change-order-pricing agent enterprise-only, weeks before the cited market window, leaving the SMB sub side open"
  source: "Competitor product blog (clearstory.build)"
  date: "2026-05-29"
price_band: "$9,800–$19,800/month"
canonical_url: "https://saascode.ai/genesis/changevox"
---

# ChangeVox

> A voice-to-priced-change-order tool for SMB specialty subcontractors: the foreman records a 60-second voice note on-site, and it prices the work against the sub's own rate library and drafts a signed-ready change order before they pack up.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/changevox)

## 1. The opportunity

A specialty subcontractor does extra work in the field constantly — a torn-out section of
rotted sill plate, two more hours of labor, an unplanned box of material — and a surprising
amount of it never lands on a priced change order. The reason is human, not technical: a
foreman is not going to stop on a live job site to assemble paperwork, so the change gets
remembered hours later, priced from memory, or quietly absorbed. At a 10-to-40-person sub,
each absorbed change is pure margin walking out the door, and there is no one in the trailer
whose job is to chase it down. The smallest subs feel this worst: they run the thinnest
margins and have the least back-office capacity to recover what the field forgets.

The opening is a capture flow that matches how the field actually works — the foreman talks
for sixty seconds, and the work comes back as a fully priced, signed-ready change order
against the sub's own rates, before they leave the site. The buyer isn't being sold
"automation" in the abstract; they're being sold the margin they currently lose every week.

## 2. Why now

This became buildable very recently, and the timing is the point.

**The category got validated — enterprise-only.** A change-order-pricing agent launched in
closed beta only weeks before this idea surfaced, and it explicitly names sub-side rate-library
matching as a feature. That proves the shape of the product works — but it ships behind a
closed enterprise network with per-user, platform-fee pricing aimed at general contractors,
which leaves the SMB specialty sub completely unserved. (Source: competitor product blog,
clearstory.build — confirmed.) The category being proven on the enterprise side is exactly
what opens the SMB side.

**Field-grade voice AI got reliable.** Capturing a noisy, jargon-heavy field description and
turning it into structured line items is only recently dependable enough to build a workflow
on rather than a demo. Streaming speech-to-text and voice-agent platforms now exist at
commodity, pay-as-you-go pricing. (Source: market research — strong.)

**Field-service voice willingness-to-pay is proven.** Separate evidence in adjacent
field-service voice categories shows buyers in this space will pay for voice tooling at scale,
so the demand-side risk is lower than it would be for a brand-new behavior. (Source: market
research — strong.)

The window matters because the category is fresh: the enterprise side has been claimed, the
SMB sub side has not, and the sub's private pricing data only starts compounding for whoever
gets there first.

## 3. How it's solved today

Right now the change either gets written on a scrap of paper or a phone note in the field, or
it lives in the foreman's head until the end of the day. Back at the office someone — often the
owner — tries to reconstruct what happened, hunts for the right labor, material, equipment and
markup numbers, types up a change order or a time-and-materials tag, and emails or hands it to
the GC for sign-off, sometimes days later when the context is cold and the GC is less inclined
to approve. Plenty of changes never get written up at all because the effort isn't worth it in
the moment. The pricing knowledge — what this sub charges for what work — lives in spreadsheets
and memory, and it gets applied inconsistently. This is the manual reality any product here is
replacing, and it's why the leakage is recurring and concrete, not hypothetical.

## 4. The differential angle

The non-obvious insight: the durable value here isn't the voice capture — it's the sub's own
rate library that accumulates underneath it. Every change order priced makes the line-item
matching better, and the library becomes sticky precisely because re-entering all of those
rates somewhere else is the switching cost. A competitor can copy the workflow; it cannot copy
a given sub's accumulated private pricing data.

That is also why the validated enterprise incumbent structurally can't follow down-market: its
moat and its go-to-market are the general-contractor network it sits inside, sold at
enterprise terms. A flat, low-monthly, sub-side product conflicts with that network model
rather than extending it — so the 10-to-100-person specialty sub is wide open precisely because
it's the wrong customer for the enterprise player and too specific for generic field-service
or quoting tools. That mismatch is the wedge.

## 5. Who pays, and why

The buyer is the owner or operations lead at a 10-to-100-person specialty subcontractor — the
electrical, concrete, HVAC or drywall sub, not the GC and not the field PM. They are the person
who personally absorbs the cost of unpriced and under-priced changes, so the value lands
directly on the person who feels the pain. The foreman is the user; the owner is the buyer, and
that split is the whole psychology of the sale.

The willingness-to-pay signal in this segment points at a flat monthly price rather than the
per-seat, platform-fee structure the enterprise incumbent uses — and per-seat creep is itself a
named churn complaint in the category, which is a gift to a flat-priced challenger. An observed
SMB-wedge reference sits around $29-149/mo per sub; treat that as a market reference point, not
a fixed model — your pricing is yours to set against the leakage you actually recover and the
sub you actually land.

**Buyer psychology:** this is a "sell to the margin you're losing" buyer. The owner doesn't
want a software platform; they want the changes their crews do in the field to stop disappearing
before they get billed. Speak to dollars recovered and to the field finally being effortless,
not to transcription accuracy or AI. And respect the foreman: if the capture isn't faster and
easier than a paper note, it won't get used, and nothing downstream matters.

## 6. Domain constraints & messy reality

The field is unforgiving and the realities here are non-negotiable:

- **Voice accuracy in real field conditions is the whole risk.** Compressors, saws, wind and
  trade jargon are the environment, not the exception. A foreman gives the tool exactly one
  chance; if a noisy site produces a garbled or mis-priced change, adoption is gone. This is the
  edge that decides the product, and it is unproven until validated on real sites.
- **A competitor can move down-market.** The validated enterprise player could ship a cheaper
  tier off its existing network position. The defense is the sub's private rate library and a
  flat price that the incumbent's network model resists — not a feature head-start.
- **The messy edges:** the change a foreman half-describes and gets wrong, the line item with no
  matching rate in the library yet, the GC who disputes the price, the connectivity dead zone on
  a site where the "before they leave" promise has to degrade gracefully to offline-and-sync. A
  product that only handles the clean dictation in the parking lot doesn't survive a real crew.
- **It's a financial document.** A priced, signed-ready change order is money and a contract
  artifact, so e-signature, an audit trail of what was captured and how it was priced, and the
  ability to correct a bad line before it's sent all matter more here than in a low-stakes note
  app.

## 7. What "working" looks like

The product is succeeding when a foreman can stand on a site, talk for a minute, and walk away
having sent a correctly priced, signed-ready change order — and when the owner watches monthly
recovered change-order revenue go up because changes that used to vanish now get billed. Concretely: capture-to-priced-document measured in minutes on-site, line-item pricing that
matches the sub's own rates accurately enough that the foreman trusts it without re-checking,
and a rate library that gets sharper with every change run. If the field doesn't adopt it or the
leakage doesn't shrink, it isn't working — however polished the output PDF looks.

## 8. Adjacent variants

The same core — capture in the field by voice, price against an accumulating private cost model —
points at neighboring opportunities. Adjacent directions include:
- **A cross field-service voice writer (Sitescribe)** — the same field-voice capture aimed at
  field documentation and PM data rather than a priced financial document. The user is the field
  PM, not the owner eating leakage — a different buyer on a shared capability.
- **An embeddable ballpark-quote widget (Quotehail)** — the same cost-model engine surfaced as a
  self-serve estimate tool, pricing work up front instead of changes after the fact.
- daily logs, time tracking, billing — that can plug into the same
  trusted field relationship and the same accumulated rate library.

The core stays — the sub's private pricing data as the compounding asset; the capture moment and
the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of
the actual work — and they're yours.

- **Field voice reliability.** Everything rests on capturing a noisy, jargon-heavy field
  description accurately. Which speech and voice-agent approach you use, how you confirm a
  capture back to the foreman before it becomes a priced line, and how you handle the
  inevitable mis-hear are core decisions — and the choice of any particular voice or
  speech-to-text provider is an open question to validate on real sites, not a given.
- **The rate library.** The compounding asset is real but it has to be built: how a sub seeds
  its rates without a painful setup, how the matching improves per change, how you handle a
  line with no rate yet, and how you keep the library current as the sub's pricing moves. This
  is your moat — design how it accumulates and how cheap it is to start.
- **The signature and document path.** A priced change order is a contract artifact. Whether you
  integrate an e-signature provider, and which one, is an open question with real cost and
  reliability trade-offs to weigh — frame it as a decision, not a default.
- **Accounting and system-of-record fit.** Subs already run their numbers somewhere. How far the
  change order flows into the sub's existing billing or accounting, and whether you integrate or
  stay standalone at first, shapes the product — decide it deliberately rather than assuming a
  connector.
- **The offline and "before they leave" promise.** Sites have dead zones. Decide what the
  experience is when there's no signal, how capture and pricing degrade and sync, and how literal
  the "before the foreman leaves" claim can honestly be.
- **Where you start.** One trade, one common change type, one region is the sane beachhead — but
  which trade, and how you expand (by trade? by change type? by region?), shapes the whole
  product. Pick the slice with the most leakage and the cleanest pricing.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it
jump straight to architecture or a vendor list. First have it restate the buyer and their pain
in its own words — the owner losing margin, the foreman who won't do paperwork. Then work through
the open questions in section 9 — make your assumptions about voice reliability, the rate
library, and the signature path explicit and decide each one deliberately before any code or
schema. The value here is the opportunity and the angle; the build is yours to own, and the
decisions you make against these open questions are what make it yours and not a clone.
