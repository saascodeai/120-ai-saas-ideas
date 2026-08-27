---
name: "Tarn"
slug: "tarn"
category: "Fintech & Payments"
tags:
  - "fintech"
  - "payments"
buyer:
  name: "operator of an agent-to-agent marketplace -- the team that runs the platform where buyer-agents transact with"
why_now: "Agent-native payments crossed from idea to real volume only in early 2026 -- the x402 Foundation launched under the Linux Foundation, and one operator alone (CrowPay) is running roughly $600M in annualized volume on the rail"
market_signal:
  summary: "Closest live competitor Zoneless is payouts-only -- no escrow, tax-withholding, or KYB (450 sellers, Apr 2026)"
  source: "Zoneless (an open-source implementation)"
  date: "2026-04"
price_band: "$999/month + 15–25 bps"
canonical_url: "https://saascode.ai/genesis/tarn"
---

# Tarn

> A multi-tenant payout, escrow, fee-collection, and tax-withholding SDK that marketplace operators drop in to move USDC between buyer-agents and seller-agents, with 1099/1042-S export built in.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/tarn)

## 1. The opportunity

A new payment rail came online for agent-to-agent commerce, and the operators building marketplaces on top of it all hit the same wall at the same moment: moving USDC is the easy part, and everything that has to wrap a payout is the hard part. An operator can settle a payment. What an operator cannot do alone, cleanly, is split that payment across many sellers, retain a platform fee, hold disputed funds in escrow, collect the right tax form from a seller in another jurisdiction, keep an FX record for it, and produce a 1099 and a 1042-S when the year closes. Today the evidence shows several operators each rebuilding this same withholding-and-escrow plumbing independently -- which is the clearest possible signal that the layer is missing and wanted.

The opening is to be that layer: the piece an operator embeds instead of building, so the worst, most regulated part of running a marketplace becomes a dependency rather than a project. The buyer is not being sold a payment feature -- the payment already works. They are being sold the removal of the compliance burden that the payment drags behind it.

## 2. Why now

This was not buildable a year ago, and the reason is specific: the rail underneath it did not exist at scale.

**The substrate arrived (the unlock).** Agent-native payments crossed from idea to real volume only in early 2026 -- the x402 Foundation launched under the Linux Foundation, and one operator alone (CrowPay) is running roughly $600M in annualized volume on the rail. Until that happened there was nothing to wrap; the multi-tenant payout problem couldn't exist before there were multi-tenant marketplaces moving real money. Both of those facts are confirmed and only weeks old at the time of the cited research.

**Operators are already building it themselves.** The evidence identifies five agent-to-agent marketplace operators independently building their own payout plumbing right now. That is the demand showing up before the supply -- the moment a horizontal layer is most obviously needed and least obviously owned.

**The competitive ground is split in a revealing way.** The closest live competitor, an open-source implementation, is open-source and real (around 450 sellers onboarded as of April 2026) but it is payouts-only -- no escrow, no tax-withholding, no KYB. Incumbents cover adjacent pieces, but their platform boundaries leave the cross-platform combination unoccupied.

The window matters because it is a land-grab with a short fuse: the operators feeling the pain are building stopgaps now, and whoever becomes the layer they embed before they finish their own gets the position. But read the window honestly -- it is early enough that the buyer population is still tiny, and the bet is partly that the ecosystem keeps growing into the gap.

## 3. How it's solved today

Right now each operator solves this alone. They wire up USDC settlement -- the part that works -- and then hand-build the rest: logic to split one inflow across many seller payouts, a way to keep the platform's fee back, a hold mechanism so disputed funds don't move, a flow to collect a W-8BEN or W-9 from each seller, a record of the FX at settlement, and, eventually, the year-end machinery to emit a 1099 and a 1042-S. Each operator's version is slightly different, none of it is their core product, and all of it is regulated work they'd rather not own. When a second operator launches, the same plumbing gets built a second time from scratch. This duplicated, compliance-heavy rebuild is the manual reality the product replaces -- and the fact that it's being rebuilt in parallel, today, is what makes the pain concrete rather than speculative.

## 4. The differential angle

The non-obvious insight: the durable value isn't the payout SDK -- it's what accumulates underneath it once an operator embeds it. Every payout builds a payout-history record. Every onboarded seller adds to a KYB roster. Every year-end adds to a tax-record archive. An operator who has run a year of commerce through the layer cannot cheaply leave it -- their history, their seller verifications, and their filing trail all live there. Switching cost compounds with use, and the operator that embedded first becomes the default the next operator copies. That is the path to becoming the de facto payout layer of agent commerce: not a better SDK, but an accumulating record that gets more expensive to abandon every month.

The seam in the market is real but contested. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. The honest caution: the seam is open partly because it's narrow today, and a well-positioned ecosystem founding member could ship native payout tooling and close it. The value here is the operator-facing combination plus the accumulating record, not a technology no one else could replicate.

## 5. Who pays, and why

The buyer is the operator of an agent-to-agent marketplace -- the team that runs the platform where buyer-agents and seller-agents transact, and that therefore owns the legal duty to pay sellers correctly, withhold where the rules require it, and file the forms. They feel the cost directly and personally: every payout they ship is a compliance surface they're currently hand-building, and every regulated obligation they get wrong is their liability, not the rail's.

The willingness-to-pay read is honest but unproven. There is no budget data for this segment yet -- it's too new -- so the WTP signal comes from behavior, not a line item: operators are spending engineering time building this themselves right now, which is the most expensive way to pay for it. The natural pricing shape in the category is usage-metered (a fee on payout volume, plus per-event charges for escrow), and the closest fiat comparable, Trolley, lists $49/mo base + $149/mo tax module + ~$10/wire (the cited source). Treat all of that as a market reference, not a model -- your pricing is yours to set against the volume you carry and the operators you land.

**Buyer psychology:** this is a "sell to the builder who's been handed a compliance problem they didn't ask for" buyer. They are technical, they can build it themselves, and the pitch is not capability -- it's that they shouldn't have to. Speak to the obligation they get to stop owning and the liability they get to offload, not to the elegance of the SDK. The competing option in their head isn't a rival product; it's the version they're half-finished building.

## 6. Domain constraints & messy reality

This lives in a regulated, money-moving space and the realities are non-negotiable:

- **The licensing question is the elephant.** The evidence does not address the money-transmission and withholding licensing burden -- and a product that holds funds in escrow and withholds taxes is squarely in territory where licensing can apply. This is the single biggest unknown in the whole idea, and it has to be answered before, not after, you hold a dollar of someone else's money.
- **Tax-withholding is real legal machinery, not a feature.** W-8BEN, W-9, 1099, 1042-S, FX records for cross-border settlement -- each is a compliance obligation with consequences for getting it wrong, and the cross-border cases (a seller in another country) are the hard ones, not the edge ones.
- **The compliance APIs aren't fully proven.** The infrastructure you'd lean on for tax and KYB (the Trolleys and Sovoses of the world) is only partially verified in the evidence -- which means the integration layer you'd depend on is itself an open question, not a settled given.
- **It's a tiny market betting on a bigger one.** The honest framing: the addressable buyer set today is a handful of operators. This is a bet on ecosystem growth, and a build that needs scale to survive has to be designed to be lean enough to outlast a slow ramp.
- **The messy edges:** the disputed payout that has to freeze mid-flight, the seller whose tax form is missing or wrong, the operator who needs a clean archive when a regulator or an auditor asks, the FX rate that has to be the one captured at settlement and not a later one. A product that handles only the clean split-and-pay path doesn't survive contact with a real marketplace's accounting.

## 7. What "working" looks like

The product is succeeding when an operator can embed it and stop thinking about the compliance layer -- when a payout splits correctly across sellers, the platform fee is retained automatically, disputed funds sit in escrow until they're resolved, every seller has the right tax form on file, and the year-end 1099s and 1042-Ss generate from records that were captured correctly all along. Concretely: a second operator launches and embeds rather than rebuilds, an audit or a tax season is a non-event because the archive is clean, and an operator who has run real volume through the layer stays because leaving means recreating their entire payout-and-filing history. If operators still feel they have to hand-build the escrow-and-tax plumbing, or if the records aren't clean enough to file from, it isn't working -- no matter how smooth the happy-path payout looks.

## 8. Adjacent variants

The same core -- be the accumulating payout-and-compliance layer underneath agent commerce -- points at neighboring opportunities. Adjacent directions include:
- **The operator-facing toll layer (Tollchain).** This idea is the concrete, operator-facing form of a layer that was hinted at more abstractly; the same buyer, framed as the place tolls and fees are collected and accounted for.
- **Rail abstraction (Railstack).** One layer down: the rail-abstraction piece this would consume, serving the operator who wants to not care which underlying rail a payment settles on.
- **Seller-side policy (Cabinet).** The seller-facing counterpart -- the policy layer that governs what a seller can do and accept, which this would embed on the other side of the same transaction.
- **Ledger events (Protoledge).** The accounting-event neighbor this would emit into -- serving the operator (or their auditor) who needs every payout, hold, and fee as a clean, queryable ledger event.

The core stays -- the accumulating payout, escrow, and compliance record as the compounding asset; the surface and the adjacent buyer change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work -- and they're yours.

- **The licensing posture (answer this first).** Holding funds in escrow and withholding taxes can put you in money-transmission and withholding-agent territory. What licenses or partnerships you need, in which jurisdictions, and whether you hold funds yourself or route through a regulated partner -- this is a legal-architecture decision with real weight, it is unaddressed in the evidence, and it gates everything. Do not defer it.
- **Build vs. integrate the compliance stack.** The tax-form, KYB, and filing machinery can be built or bought, and the buy-side options are only partially verified. Which parts you own versus which you lean on a provider for -- and how exposed you are if that provider's coverage is thin -- is a core decision you have to source and validate yourself.
- **How the moat actually accumulates.** Payout history, the KYB roster, and the tax archive are the compounding asset, but they only compound if you design the capture for it. How you record each payout, how you make the archive clean enough to file and audit from, and how you make leaving expensive without trapping the buyer -- that's yours to architect.
- **Which operators to land first, and how.** The buyer set is small today. Which operators you start with, whether you go after the ones already mid-rebuild or the next wave that hasn't started, and how you make embedding cheaper than finishing their own build -- this shapes whether the thin TAM becomes a beachhead or a ceiling.
- **The settlement and escrow mechanics.** Splitting, fee-retention, dispute-freezing, and FX capture all involve choices about how funds are held and moved that have both engineering and regulatory consequences. Where funds rest, who controls them at each step, and how a freeze is enforced are decisions to make deliberately -- not defaults to inherit from whatever sample code is nearest.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or to picking a settlement library. First have it restate the buyer -- the marketplace operator -- and the obligation they're trying to offload, in its own words. Then make it sit with the open questions in section 9, the licensing posture above all, before any code or schema: in this category, the legal architecture comes before the technical one. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions -- especially the regulated ones -- are what make it yours and not a clone.
