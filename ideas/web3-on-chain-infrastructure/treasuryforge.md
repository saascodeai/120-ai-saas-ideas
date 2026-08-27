---
name: "Treasuryforge"
slug: "treasuryforge"
category: "Web3 & On-chain Infrastructure"
tags:
  - "web3"
  - "on-chain-infrastructure"
buyer:
  name: "managing partner or controller at a professional-services firm that takes on-chain client payments"
why_now: "SMB firms accepting stablecoins is new enough -- driven by the 2025-26 wave of regulated stablecoin pilots -- that the accounting tooling underneath it genuinely lags"
market_signal:
  summary: "Regulated stablecoin pilot plus a major agentic-payments suite launch (May 2026) signal SMB stablecoin adoption, though without a forcing event"
  source: "market research"
  date: "2026-05"
price_band: "$199/month"
canonical_url: "https://saascode.ai/genesis/treasuryforge"
---

# Treasuryforge

> A USDC and stablecoin treasury manager for professional-services firms with on-chain clients: automated reconciliation against QuickBooks and Xero, a multi-sig partner approval queue, FX cost-basis tracking, and an accountant-ready export.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/treasuryforge)

## 1. The opportunity

A growing band of small professional-services firms -- agencies, consultancies, dev shops
in the roughly $10K-$200K/yr range -- has started taking client payments in USDC and other
stablecoins. The money arrives fine. The accounting does not. Their ERP files every
on-chain receipt as an undifferentiated "other currency" line, so the controller ends up
hand-matching wallet activity to off-chain invoices in a spreadsheet, reconstructing cost
basis at tax time, and routing outbound firm payments through whatever side channel the
partners can agree on. The smallest firms feel this worst: they have the same close-the-books
and approve-the-payment obligations as a large firm, but none of the finance staff to absorb
the mismatch, and an accountant at year-end who has to make two stories agree.

The opening is a treasury layer that sits between the wallet and the ERP: it reconciles each
stablecoin receipt to its client invoice automatically, runs outbound payments through a
multi-sig partner approval queue, tracks FX cost basis as it goes, and produces a month-end
statement the firm's accountant can actually sign off on. The buyer isn't being sold
"crypto treasury" -- they're being sold a clean close and a tax season that is a report
instead of a reconstruction.

## 2. Why now

This sits on an adoption trend rather than a deadline, and the trend has dated datapoints. SMB firms accepting stablecoins is new enough -- driven by the 2025-26 wave of regulated
stablecoin pilots -- that the accounting tooling underneath it genuinely lags. Concrete
markers in mid-2026 include a regulated stablecoin pilot from a licensed institution and a
major agentic-payments suite launch around May 2026, both pointing the same direction: small
firms are about to be paid this way at scale before the tooling to account for it exists.

Be honest about the shape of this window, because it changes how you play it. There is **no
forcing event** -- no regulation compelling the other side of the transaction to be ready by
a fixed date, the way some categories get a hard deadline. This is an adoption curve, not a
cliff. That means the urgency is real but soft: you are early to a lag that is opening, not
racing a countdown. The advantage of moving now is accumulation -- reconciled ledger history
and accountant relationships that compound -- not beating a clock.

## 3. How it's solved today

Right now the firm's controller does this by hand. Stablecoin receipts land in a wallet; the
controller exports them, opens the ERP, and matches each one to the client invoice it was
meant to pay -- a manual join across two systems that don't know about each other. QuickBooks
books the receipt as "other currency," so the USD value, the FX gain or loss, and the cost
basis all get reconstructed in a spreadsheet, usually under tax-season pressure. Outbound
payments from firm funds have no native approval path, so partner sign-off happens over chat
or email and is reconciled after the fact, if at all. The whole thing is legible only to the
person who built the spreadsheet, and when that person is busy or gone, the firm's on-chain
finances become opaque. This is the manual reality any product here is replacing -- and it's
why the pain is recurring and concrete, not hypothetical.

## 4. The differential angle

The non-obvious insight: **the durable value isn't the reconciliation engine -- it's the
reconciled ledger history and the accountant relationship that build up underneath it.** Any
competent team can match receipts to invoices. What compounds is a firm-by-firm record of
clean, signed-off books, and -- critically -- the accountant who signs the year-end. Once an
accountant trusts your export format, they stop fighting it, and they recommend it to their
other firm clients. That is a network-effect moat that runs through the accountant, not the
end user: the people who certify the books become a distribution channel, and a firm whose
accountant already accepts the format does not switch.

The market shape supports the wedge. Incumbents cover adjacent pieces, but their platform boundaries leave the cross-platform combination unoccupied. The enterprise payments incumbents aim at PSPs, and the creator
tools aim at individuals. The small firm paid $10K-$200K/yr in stablecoins sits structurally
unserved in the middle -- too small for the enterprise tier, too complex for a generic tool. That gap is the opening.

## 5. Who pays, and why

The buyer is the managing partner or controller at a professional-services firm that takes
on-chain client payments -- the person who owns the month-end close and the relationship with
the firm's accountant, and who personally absorbs the reconciliation and tax-season pain. The
budget logic is legible: they are already spending real hours (their own or a controller's)
on a process this replaces, and they already pay an accountant who is currently doing
reconstruction work the product removes.

Market signal: the only adjacent product with confirmed pricing, Request Finance, sits at
$9,000/mo and serves enterprise -- which tells you both that the willingness-to-pay for
solving this exists and that nothing addresses the SMB firm at a sane price. Treat that
$9,000/mo as a market reference point for a different (larger) buyer, not a model to copy --
your price is yours to set against the small firm you actually land and the value of a clean
close to them. (Source: Request Finance pricing -- confirmed.)

**Buyer psychology:** this is a buyer who wants to stop being scared of their own books. They are not crypto-native maximalists; they are operators who took stablecoin payments
because clients asked, and who now have a quiet dread about what the accountant will say at
year-end. Sell the clean close, the partner-approved payment, and the export the accountant
accepts without complaint -- relief and defensibility, not blockchain.

## 6. Domain constraints & messy reality

This touches client money flows and tax-relevant records, and the realities are
non-negotiable:

- **AML and compliance exposure is real and unresolved.** The moment you touch client
  stablecoin flows you inherit anti-money-laundering and compliance questions that the raw
  opportunity does not answer for you. This is flagged as an open exposure, not a solved one
  -- treat your compliance posture as a first-class design decision, not an afterthought.
- **The accountant is the gatekeeper, not the user.** Your export has to satisfy a
  professional who certifies books and carries liability for them. A format the controller
  likes but the accountant rejects is a dead product. The accountant's acceptance is the
  success condition.
- **Cost basis and FX are where it gets ugly.** Stablecoins are not always exactly one
  dollar, receipts arrive across currencies (USD/EUR/GBP/BRL all show up in the off-ramp
  rails), and tax treatment of FX gain or loss has to be defensible. The naive build assumes
  one-to-one; the real world has rounding, slippage, and jurisdictions.
- **Integration breadth is earned, not assumed.** A real firm runs QuickBooks or Xero (or
  NetSuite), uses some custody arrangement, and off-ramps through some provider -- and each
  of those is a surface that can be slow, rate-limited, or down on the day a close is due. A
  product that only handles the happy path doesn't survive a real month-end. (Note: several
  of the supporting APIs around this idea are unverified, with thin catalogue descriptions --
  validate every integration before you depend on it.)

## 7. What "working" looks like

The product is succeeding when the firm closes the month in minutes instead of a weekend:
every stablecoin receipt is matched to its invoice, FX and cost basis are computed and
defensible, outbound payments carry a real partner approval, and the month-end export drops
out in a form the accountant accepts without rework. Concretely: a controller who no longer
keeps a reconciliation spreadsheet, a tax season that is a report rather than a
reconstruction, and an accountant who signs off -- and then mentions the tool to another
firm client. If the books still need hand-fixing and the accountant still pushes back on the
format, it isn't working, however polished the dashboard.

## 8. Adjacent variants

The same foundation -- a reconciled on-chain ledger plus an accountant relationship under a
firm-treasury workflow -- points at neighboring opportunities. Adjacent directions include:
- a payouts surface that feeds the reconciliation layer with structured
  payment data, so the receipts arrive already legible.
- compliance-receipt tooling for the same flows, addressing the AML and
  audit-trail side as its own product.
- a different pain for the same professional-services firm buyer, reachable
  through the relationship this product establishes.

The core stays -- reconciled-ledger history and accountant trust as the compounding asset;
the workflow and the adjacent buyer change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most
of the actual work -- and they're yours.

- **Compliance and AML posture.** Touching client stablecoin flows pulls you into AML and
  compliance obligations that nothing here resolves for you. What flows you will and won't
  touch, where money custody actually sits, and what your legal architecture is -- decide
  this first, because it is not retrofittable and it gates everything else.
- **The reconciliation source of truth.** When the on-chain receipt and the off-chain invoice
  disagree, which wins, and how does a human resolve the exception? How much you trust
  automated matching versus require confirmation, and where you draw that line, is a core
  design decision with real money consequences.
- **The accountant-export format.** This is your moat and your gate at once. What format wins
  an accountant's trust, how you keep it acceptable across firms and jurisdictions, and how
  you turn a satisfied accountant into a referral -- design how that trust accumulates, don't
  assume it.
- **Custody and the multi-sig flow.** Where do firm funds live, what does "partner approval"
  mean technically, and how do outbound payments clear safely? The approval queue is a
  trust-and-governance surface -- its shape is a deliberate decision, not a default.
- **Which integrations, and in what order.** QuickBooks, Xero, NetSuite, a custody provider,
  an off-ramp rail -- you cannot build all at once, and several supporting APIs are
  unverified. Which one firm profile, one ERP, and one off-ramp you start with shapes the
  whole product. Pick the slice with the most pain and the cleanest integration.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't
let it jump straight to architecture or to picking a chain, a custody SDK, or an ERP
connector. First have it restate the buyer and their pain in its own words -- the small-firm
controller dreading year-end, not "a crypto user." Then work through the open questions in
section 9, starting with compliance posture, and make each assumption explicit and decided
before any code or schema. The value here is the opportunity and the angle; the build is
yours to own, and the decisions you make against these open questions are what make it yours
and not a clone.
