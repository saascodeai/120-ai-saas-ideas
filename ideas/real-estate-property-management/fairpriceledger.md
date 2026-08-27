---
name: "FairPriceLedger"
slug: "fairpriceledger"
category: "Real Estate & Property Management"
tags:
  - "real-estate"
  - "property-management"
buyer:
  name: "multifamily landlord or property-management operator responsible for 50 or more units and already exposed to legal"
why_now: "On November 24, 2025, the U.S"
market_signal:
  summary: "Reported RealPage-related class-action settlements reached approximately $360 million by May 2026"
  source: "Multifamily Dive"
  date: "2026-05"
price_band: "$149–$499/month"
canonical_url: "https://saascode.ai/genesis/fairpriceledger"
---

# FairPriceLedger

> A tamper-evident evidence ledger that documents independent rent decisions and turns their inputs, overrides, and rationale into litigation-ready exhibits.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/fairpriceledger)

## 1. The opportunity

Landlords and property managers are being asked a question their ordinary pricing records were never designed to answer: can you prove this rent was set independently? A rent-roll history or pricing-tool export may show the final number, but not the contemporaneous comps, human override, and rationale that produced it. The opening is a tamper-evident evidence ledger that captures those facts when the decision is made and can later assemble them into a coherent defense exhibit. This is not another tool for recommending rent. It is a record of how the operator reached the decision without relying on coordinated pricing, built before the claim or inquiry arrives.

## 2. Why now

The RealPage enforcement wave turned pricing independence from a policy concern into an active litigation question. On November 24, 2025, the U.S. Department of Justice filed a proposed consent judgment requiring RealPage to stop using competitors' nonpublic data in runtime pricing (U.S. Department of Justice). Reported class-action settlements reached approximately $360 million by May 2026, combining a first group reported in October 2025 with another reported in May 2026 (a cited market source; a cited market source). At the same time, open-source attestation infrastructure has matured enough to support large-scale, off-chain evidence records without making a public chain the product; Ethereum Attestation Service reports more than 9.5 million attestations and 450,000 schemas (a cited market source). The enforcement event created the demand, while mature evidence primitives make the record feasible. Neither decides whether a particular exhibit is legally sufficient — that remains a question the product must earn.

## 3. How it's solved today

Today a property operator can reconstruct a rent decision from a mixture of spreadsheets, emails, comparable listings, software exports, and a manager's memory. The final price is easy to find; the independent reasoning is not. Human overrides often exist only as a changed cell, and the inputs available on the decision date can later move or disappear. When counsel needs a defensible chronology, the operator assembles it after the fact, exactly when missing context and disputed provenance are most damaging. Traditional revenue-management systems document their own output, not the independent chain of judgment an operator may need to demonstrate.

## 4. The differential angle

The non-obvious asset is the accumulated history, not the exhibit generator. A landlord with two years of time-stamped, attested pricing receipts can show a pattern of independent decisions that a new customer cannot retroactively manufacture. Each record joins the comps considered, the person who decided, any algorithmic suggestion that was rejected or overridden, and the stated rationale at that moment. That chronology compounds into a switching cost: leaving does not merely replace software, it interrupts the continuity of the evidence. Pricing incumbents are poorly positioned to own this category because a product centered on independence from coordinated algorithms cuts against the value proposition under enforcement.

## 5. Who pays, and why

The buyer is the multifamily landlord or property-management operator responsible for 50 or more units and exposed to legal questions about how rents are set. The budget signal is concrete: litigation-defense and compliance work already consume real money once a demand, inquiry, or class action arrives. The product makes a preventive trade visible — create the record during ordinary operations rather than pay professionals to reconstruct an incomplete one under pressure.

**Buyer psychology:** this buyer does not want to be told that every rent decision was perfect. They want to know that they can explain it. The promise has to feel evidentiary and sober: a trustworthy chronology, explicit human judgment, and fewer gaps for counsel to fill later. Overclaiming that the ledger itself proves legal compliance would destroy the trust the product depends on.

## 6. Domain constraints & messy reality

Legal sufficiency is the central constraint. A tamper-evident record can strengthen provenance, but only the relevant forum and counsel can determine what establishes independence in a specific matter. The product must handle the mundane failures that later become material: comps that changed, a reason added after the decision, a human override made under a shared account, an imported recommendation whose source is unclear, or an operator who cannot document why one property was treated differently from another. Demand may also be concentrated in the present enforcement window, and integration coverage is not yet broadly verified. The system cannot turn weak inputs into strong evidence; it can only make the limits and timing of those inputs explicit.

## 7. What "working" looks like

The product is working when an operator can open any rent decision and see a contemporaneous, attributable chain from the available comps through human judgment to the final number. Counsel should be able to assemble a coherent chronology without starting from scattered exports and recollections, while the operator can distinguish a genuinely independent process from an unexplained output. Success compounds over time: more decisions documented, fewer provenance gaps, and a longer uninterrupted record. If the product merely archives final rents or produces a polished PDF without trustworthy inputs, it has not created the defense asset.

## 8. Adjacent variants

The same evidence logic points at neighboring opportunities. **Pricetrail** follows pricing decisions through a related provenance lens, while **Adverseledger** applies an attested history to other consequential business events. **PMLicenseCanon** brings changing state rules into the picture, giving property operators a neighboring source of legal context against which their decision records may need to be understood. These are not feature cuts of one product; they are adjacent markets built around the same realization that a decision's future value depends on what was recorded when it happened.

## 9. Open questions to resolve before you build

- **What the record can honestly establish.** Work with the relevant legal standard to define which facts support independent decision-making and which claims the product must never make about legal sufficiency.
- **The attestation boundary.** Decide what is fixed at decision time, who attests to it, how corrections remain visible, and how late-added context is distinguished from contemporaneous evidence.
- **The source of comps.** Determine which inputs can be captured reliably, how their availability on the decision date is preserved, and how unverifiable or manually entered data is represented without laundering it into certainty.
- **Human judgment.** Define what a meaningful rationale looks like without turning every rent change into burdensome paperwork or encouraging boilerplate that weakens the record.
- **The first buyer slice.** Choose whether the clearest entry is independent operators, larger multifamily landlords, or counsel-led deployments, and validate whose workflow creates the record consistently enough for it to compound.
- **The duration of the window.** Test whether the product remains valuable after the current enforcement wave and whether adjacent regulatory or evidentiary uses create durable demand without diluting the core promise.

## 10. How to use this with your AI

This is a direction brief, not a build spec or a legal opinion. When you take it to your AI assistant, do not let it jump straight to architecture. First have it restate the buyer, the missing evidence, and the limits of what a ledger can prove. Then work through the open questions in section 9 — make the legal standard, attestation boundary, input provenance, and buyer wedge explicit before any code or schema. The value here is the opportunity and the compounding record; the build and the legal judgment are yours to own.
