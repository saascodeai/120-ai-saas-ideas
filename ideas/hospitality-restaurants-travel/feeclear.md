---
name: "Feeclear"
slug: "feeclear"
category: "Hospitality, Restaurants & Travel"
tags:
  - "hospitality"
  - "restaurants"
  - "travel"
buyer:
  name: "operator or general manager of a New York hotel or restaurant"
why_now: "New York's junk-fee ban became enforceable on February 22, 2026, inside the Safe Hotels Act stack"
market_signal:
  summary: "New York junk-fee ban enforceable Feb 22, 2026 (Safe Hotels Act stack)"
  source: "the cited source primary source"
  date: "2026-02-22"
price_band: "$49–$1499/month"
canonical_url: "https://saascode.ai/genesis/feeclear"
---

# Feeclear

> An automated daily crawler that checks a venue's live booking, menu, and ordering surfaces for mandatory fees hidden from the displayed price, and produces a signed PDF certificate the operator can hand to a DCWP or FTC auditor.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/feeclear)

## 1. The opportunity

A New York hotel or restaurant operator believes they are compliant with the junk-fee
ban. But the price a guest actually sees is not a thing the operator types in once — it is
assembled live, every day, by a booking engine, a menu CMS, and a third-party ordering
widget, and any of those can quietly start adding a resort fee or a service charge onto
the back end of the flow without the operator ever touching the site. The first time they
find out a fee was buried is usually when an enforcement letter arrives, and by then they
have no record of what the page actually showed on the day in question.

The opening is a continuous, external watcher: it crawls every booking page, menu page,
and ordering surface a venue runs, compares the displayed price against the all-in total,
flags any mandatory fee that is not surfaced up front, and produces a signed PDF
certificate the operator can hand to an auditor. The buyer is not being sold a dashboard —
they are being sold the ability to prove, on demand and after the fact, that they were
clean.

## 2. Why now

This demand did not exist a year ago, and it switched on with a date.

**The enforcement date (the unlock).** New York's junk-fee ban became enforceable on
February 22, 2026, inside the Safe Hotels Act stack. Before that there was a rule on paper
but no operator was losing sleep; after it, displaying a mandatory fee that is not in the
advertised price is an enforceable violation, and the city has signalled it will act on it.
(Source: the cited source primary source — confirmed.)

**The market is confirmed empty.** A scan of the obvious adjacent players turns up no
automated booking-flow junk-fee scanner: HotelComply covers data-privacy obligations,
Avalara covers tax calculation, and the hotel-compliance vendors that do exist (Orvia,
Oxmaint) market OSHA, ADA, and fire compliance — none of them watches the booking flow for
hidden fees, and none of them produces the signed-evidence artifact an auditor wants.
(Source: Market scan — strong.)

The window is the gap between a live enforcement regime and an operator population that
has no tool pointed at the exact surface being enforced. That gap is open now and it is the
kind of gap that closes once one credible product names the category.

## 3. How it's solved today

Right now, if an operator checks at all, they open their own booking page like a guest,
click through to the price, and eyeball whether a fee looks disclosed — once, manually, on
one device, with no record kept. Most do not even do that: they assume the booking vendor
and the menu platform are handling it, because the operator never deliberately added the
fee. There is no monitoring of confirmation emails, no check of the third-party ordering
widget, and no archive of what any surface displayed on any past date. When an enforcement
question lands, the operator is reconstructing the past from memory and screenshots they
never took. This is the manual reality the product replaces, and it is why the pain is
concrete: the exposure is continuous and invisible, and the proof does not exist until
someone thinks to capture it.

## 4. The differential angle

The non-obvious insight: the durable value is not the crawler — crawling a page is a
commodity — it is the signed, dated, non-fakeable evidence chain the crawl produces, and
the extraction corpus that accumulates underneath it. An auditor does not care that a
vendor scanned a page; they care that there is a tamper-evident record of exactly what the
page displayed on a specific day, which the operator cannot manufacture after the fact and
which a competitor cannot retroactively backfill. Over time, the way each booking engine
and menu platform structures its pricing becomes a per-chain extraction corpus, so the
product gets better and faster at reading new surfaces than anything starting from zero —
and the rule corpus spans not just the New York ban but the FTC junk-fee rule and the
widening set of state pricing-transparency laws. The compounding asset is the evidence and
the corpus, not the act of scanning.

## 5. Who pays, and why

The buyer is the operator or general manager of a New York hotel or restaurant — the
person who personally carries the enforcement exposure, owns the booking and menu
surfaces, and has no way today to prove what those surfaces showed on a given date. The
willingness-to-pay is anchored against risk avoided rather than a salaried role: the cost
of a single enforcement action, and the cost of being unable to prove compliance, is the
number the product is measured against.

Market reference: an observed pricing point in this category sits around $99-499/mo per
venue — treat that as a reference, not a model. Your price is yours to set against the
audit exposure you remove and the buyer you land. Be honest with yourself here: per-venue
budgets in independent hospitality are small and, in the signal, not yet clearly stated, so
the pricing-to-value math is something to validate early rather than assume.

**Buyer psychology:** this is a "sell to the person who is exposed" buyer, not a
feature buyer. They do not want a compliance platform — they want to not get fined, and
they want a document they can hand to a regulator that ends the conversation. Speak to
liability removed and to proof in hand, not to crawling technology. The emotional sell is
the relief of knowing a surface they cannot personally watch is being watched.

## 6. Domain constraints & messy reality

This sits on top of a live enforcement regime and a hostile, ever-changing target, and the
realities are non-negotiable:

- **The evidence has to be trustworthy, not just present.** The entire value proposition is
  that the certificate stands up in an audit, so the signing, dating, and tamper-evidence of
  the record are the load-bearing design constraint, not a feature to add later. A record an
  operator could have edited is worthless.
- **The surfaces fight back.** Booking engines, menu platforms, and ordering widgets change
  layouts, render prices through scripts, gate flows behind dates and availability, and
  sometimes detect and block automated access. Reading the real all-in price reliably across
  dozens of platforms is the actual difficulty, and a build that assumes one clean page does
  not survive contact with real venues.
- **The messy edges:** the fee that only appears at the final confirmation step, the price
  that changes with season or occupancy, the third-party widget the operator forgot they
  embed, the surface that is up one day and down the next. A product that only checks the
  obvious landing page misses exactly the cases enforcement is about.
- **Concentration is the standing risk.** The whole demand driver today is one city's
  enforcement posture. That is what makes the opportunity real and current, and also what
  makes it fragile — a credible product has to have a view on how it broadens beyond a single
  jurisdiction before that jurisdiction's intensity is the only thing holding it up.

## 7. What "working" looks like

The product is succeeding when an operator can, at any moment, produce a signed certificate
that proves their live booking, menu, and ordering surfaces displayed all-in prices on a
given date — and when, if a surface drifts into a hidden fee, the operator hears about it
from the product before they hear about it from a regulator. Concretely: every surface a
venue runs is watched daily, a buried fee is flagged the day it appears, and the evidence to
defend any past date already exists without anyone having scrambled to capture it. If the
crawl misses surfaces, or the certificate would not satisfy an auditor, it is not working —
however polished the dashboard looks.

## 8. Adjacent variants

The same engine — watch an external surface continuously and produce signed, dated
evidence — points at neighboring markets. Adjacent directions include:
- **Privilocity** is the evidence-vault neighbor — the durable, access-controlled home for the
  signed records this product generates, a natural companion to a compliance-proof workflow.
- **Compliancecast** is the compliance-calendar neighbor aimed at the same operator: the
  deadline-and-obligation side of the relationship that pairs with continuous verification.
- **A-1 Dcwpdeck** overlaps directly on the New York enforcement surface, a different cut at
  the same DCWP-facing buyer.

The core stays — continuous external verification plus a non-fakeable evidence chain as the
compounding asset; the regulation, the surface, and the operator sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most
of the actual work — and they are yours.

- **The crawling approach.** Reliably reading the real all-in price across booking engines,
  menu CMSs, and ordering widgets — through scripted rendering, layout changes, and
  anti-automation defenses — is the hardest technical question. Which surfaces you cover
  first, how you keep extraction working as they change, and what your headless-browsing
  infrastructure and its running cost look like are all yours to source and validate. (The
  signal flags the crawling stack as unverified, so treat tooling and unit economics as an
  open question, not a settled choice.)
- **The evidence chain.** The certificate is the moat, so how you make it tamper-evident,
  how you sign and date it, what exactly a record captures (rendered page, all-in price,
  fee breakdown, timestamp), and what an auditor will actually accept are core design
  decisions with legal weight. Decide this early; it is not retrofittable.
- **What counts as a violation.** "A mandatory fee not surfaced in the displayed price"
  sounds crisp but is full of judgment calls — taxes versus fees, optional versus mandatory,
  the fee disclosed three clicks deep. Where you draw the line, and how confident you are
  before you flag, determines whether operators trust the alerts or learn to ignore them.
- **Beyond one city.** The New York ban is the beachhead, but the FTC junk-fee rule and
  state pricing-transparency laws are the path off single-jurisdiction risk. How you model
  rules so a second jurisdiction is configuration rather than a rewrite shapes whether this
  is a New York tool or a category.
- **Where you start.** Hotels or restaurants, chains or independents, booking pages or
  ordering surfaces first — the slice with the most enforcement pain and the cleanest,
  most-repeatable surfaces is the sane beachhead. Pick it deliberately; it shapes the whole
  product.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not
let it jump straight to architecture or a crawling stack. First have it restate the buyer
and their exposure in its own words. Then work through the open questions in section 9 —
make your assumptions about the crawling approach, the evidence chain, and what counts as a
violation explicit, and decide each one deliberately before any code or schema. The value
here is the opportunity and the angle; the build is yours to own, and the decisions you make
against these open questions are what make it yours and not a clone.
