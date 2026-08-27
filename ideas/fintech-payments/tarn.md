---
name: "Tarn"
slug: "tarn"
category: "Fintech & Payments"
tags:
  - "fintech"
  - "payments"
buyer:
  name: "The operator of an agent-to-agent marketplace -- the team that runs the platform where buyer-agents transact with seller-agents and now owns the legal obligation to pay sellers correctly, withhold where required, and file the forms. They feel the cost directly: every payout they ship is a compliance surface they currently hand-build."
why_now: "This was not buildable a year ago, and the reason is specific: the rail underneath it did not exist at scale. **The substrate arrived (the unlock).** Agent-native payments crossed from idea to real volume only in early 2026 -- the x402 Foundation launched under the Linux Foundation, and one operator alone (CrowPay) is running roughly $600M in annualized volume on the rail. Until that happened there was nothing to wrap; the multi-tenant payout problem couldn't exist before there were multi-tenant marketplaces moving real money. Both of those facts are confirmed and only weeks old at the time of the cited research. **Operators are already building it themselves.** The evidence identifies five agent-to-agent marketplace operators independently building their own payout plumbing right now. That is the demand showing up before the supply -- the moment a horizontal layer is most obviously needed and least obviously owned. **The competitive ground is split in a revealing way.** The closest live competitor, Zoneless, is open-source and real (around 450 sellers onboarded as of April 2026) but it is payouts-only -- no escrow, no tax-withholding, no KYB. Stripe offers stablecoin payouts but stays fiat-primary, with no agent-payment-proof verification and no multi-tenant marketplace escrow. Routable covers 220+ countries with W-8/W-9 handling and 1099/1042-S, and Trolley generates 1099/1042-S as well -- but both are fiat-rails only, with no USDC settlement. The gap that no one occupies is the combination: agent-payment-proof verification plus multi-tenant escrow plus USDC tax-withholding in a single SDK. (Sources: Zoneless, github.com/zonelessdev/zoneless; Stripe stablecoin-payout docs; Routable, routable.com; Trolley, trolley.com -- all confirmed.) The window matters because it is a land-grab with a short fuse: the operators feeling the pain are building stopgaps now, and whoever becomes the layer they embed before they finish their own gets the position. But read the window honestly -- it is early enough that the buyer population is still tiny, and the bet is partly that the ecosystem keeps growing into the gap."
market_signal:
  summary: "Closest live competitor Zoneless is payouts-only -- no escrow, tax-withholding, or KYB (450 sellers, Apr 2026)"
  source: "Zoneless (github.com/zonelessdev/zoneless)"
  date: "2026-04"
price_band: "25bps platform fee + $0.10/escrow event metered, or $999/mo flat for <$200K monthly USDC volume + 15bps over"
canonical_url: "https://saascode.ai/genesis/tarn"
---

# Tarn

A multi-tenant payout, escrow, fee-collection, and tax-withholding SDK that marketplace operators drop in to move USDC between buyer-agents and seller-agents, with 1099/1042-S export built in.

[Read Tarn on SaaSCode](https://saascode.ai/genesis/tarn)

## The opportunity

An agent-to-agent marketplace operator stands up payouts for the first time and discovers the easy part was the payment and the hard part is everything that wraps it. They can move USDC. What they can't do alone is split it across sellers, hold platform fees, freeze disputed funds in escrow, collect a W-8BEN from a seller in another country, keep an FX record, and produce a 1099 and a 1042-S at year end. Every operator hits the same wall and most are rebuilding the same withholding-and-escrow plumbing from scratch right now.

## Why now

This was not buildable a year ago, and the reason is specific: the rail underneath it did not exist at scale. **The substrate arrived (the unlock).** Agent-native payments crossed from idea to real volume only in early 2026 -- the x402 Foundation launched under the Linux Foundation, and one operator alone (CrowPay) is running roughly $600M in annualized volume on the rail. Until that happened there was nothing to wrap; the multi-tenant payout problem couldn't exist before there were multi-tenant marketplaces moving real money. Both of those facts are confirmed and only weeks old at the time of the cited research. **Operators are already building it themselves.** The evidence identifies five agent-to-agent marketplace operators independently building their own payout plumbing right now. That is the demand showing up before the supply -- the moment a horizontal layer is most obviously needed and least obviously owned. **The competitive ground is split in a revealing way.** The closest live competitor, Zoneless, is open-source and real (around 450 sellers onboarded as of April 2026) but it is payouts-only -- no escrow, no tax-withholding, no KYB. Stripe offers stablecoin payouts but stays fiat-primary, with no agent-payment-proof verification and no multi-tenant marketplace escrow. Routable covers 220+ countries with W-8/W-9 handling and 1099/1042-S, and Trolley generates 1099/1042-S as well -- but both are fiat-rails only, with no USDC settlement. The gap that no one occupies is the combination: agent-payment-proof verification plus multi-tenant escrow plus USDC tax-withholding in a single SDK. (Sources: Zoneless, github.com/zonelessdev/zoneless; Stripe stablecoin-payout docs; Routable, routable.com; Trolley, trolley.com -- all confirmed.) The window matters because it is a land-grab with a short fuse: the operators feeling the pain are building stopgaps now, and whoever becomes the layer they embed before they finish their own gets the position. But read the window honestly -- it is early enough that the buyer population is still tiny, and the bet is partly that the ecosystem keeps growing into the gap.

## Who buys

The operator of an agent-to-agent marketplace -- the team that runs the platform where buyer-agents transact with seller-agents and now owns the legal obligation to pay sellers correctly, withhold where required, and file the forms. They feel the cost directly: every payout they ship is a compliance surface they currently hand-build.

## Product direction

Stripe Connect for x402 marketplace operators — the multi-tenant payout, escrow, fee-collection, and tax-withholding layer that sits between buyer-agent USDC inflows and seller-agent USDC payouts. Marketplace operators (PayanAgent, agent-commerce-framework, AgoraGentic, future operators) drop in Tarn's SDK and get split-payout, platform-fee retention, escrow holds, dispute-frozen funds, per-seller W-8BEN/W-9 collection, FX records, and 1099/1042-S export. Charges 25-50bps platform fee on every USDC payout plus $0.10 per escrow event.

- An opportunity in a payment category that is being rebuilt from zero right now, before any incumbent owns the operator-facing layer
- A buyer that already exists and is already feeling the pain (operators independently building payout plumbing today), not a market you have to create
- A compounding-asset thesis: payout history, tax-record archive, and a KYB roster that get harder to leave the longer an operator stays
- A clear-eyed read on the bet's real risk -- a tiny TAM today and an unaddressed licensing question -- so you size it honestly before committing

## Proposed price band

25bps platform fee + $0.10/escrow event metered, or $999/mo flat for <$200K monthly USDC volume + 15bps over

## Market signal

Closest live competitor Zoneless is payouts-only -- no escrow, tax-withholding, or KYB (450 sellers, Apr 2026)

Source: Zoneless (github.com/zonelessdev/zoneless)

Signal date: 2026-04

## Full page

[Explore the complete Tarn page on saascode.ai](https://saascode.ai/genesis/tarn).
