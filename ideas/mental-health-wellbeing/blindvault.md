---
name: "Blindvault"
slug: "blindvault"
category: "Mental Health & Wellbeing"
tags:
  - "mental-health"
  - "wellbeing"
buyer:
  name: "A regulated employer (healthcare, government, defense, regulated finance) buying employee mental-health support"
why_now: "This became buildable -- and buyable -- in 2026, and the trigger is recent"
market_signal:
  summary: "Documented 2026 SaaS-to-self-host shift plus a June 2026 state-law signal"
  source: "Market research"
  date: "2026-06"
price_band: "$1,999–$6,999/month"
canonical_url: "https://saascode.ai/genesis/blindvault"
---

# Blindvault

> A self-hosted employee assistance program where the employer is structurally blind to any individual's wellbeing data -- by architecture, not by policy promise.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/blindvault)

## 1. The opportunity

Every cloud employee-assistance program rests on a quiet assumption: that the support is
confidential. The uncomfortable truth is that it is only as confidential as the employer's
ability to be compelled to disclose it -- and a now well-documented court-order case showed
a full therapy transcript pulled into a legal proceeding, lawfully, because the
employer-provided tool was holding the data. No privacy policy overrides a subpoena. The
employers who feel this most are the regulated ones -- healthcare, government, defense,
regulated finance -- because they are the most likely to be subpoenaed and their people are
the ones who most need a channel that genuinely cannot be turned against them.

The opening is a wellbeing program where the employer is not merely promised they will not
read individual data, but is structurally incapable of it: employees get a private companion,
journaling, and crisis routing, while the employer only ever sees anonymized,
department-level aggregates. The buyer is not being sold features -- they are being sold a
confidentiality claim they can actually stand behind, and that a court cannot quietly
unwind.

## 2. Why now

This became buildable -- and buyable -- in 2026, and the trigger is recent.

**The precedent (the unlock).** An employer-subpoena case surfaced in spring 2026 in which a
full therapy transcript from an employer-provided app was disclosed by court order -- and the
disclosure was lawful. The case is real, well-documented, and widely cited (Source:
the cited source / the cited source -- confirmed). For the first time, "the employer
cannot read your data" stops being a marketing line and becomes a provable, purchasable
property -- *because a public case made the alternative concrete.* The thing that turns this
from a nice idea into a category is that the risk it answers is no longer hypothetical.

**The macro shift to self-hosting.** Enterprise appetite for running software on their own
infrastructure surged through 2026, and a state-law signal in June 2026 pointed the same
direction (Source: Market research -- moderate). Regulated buyers increasingly expect a
self-hosted or single-tenant option as a precondition, not a premium.

**A live, growing on-prem segment.** The EAP market was roughly $5.7B US / $9.3B global in
2025, and the on-premises segment specifically is growing around 17.86% CAGR, with
defense, government, and financial-sector demand cited (Source: Mordor Intelligence /
IBISWorld -- strong). The pull toward on-prem in exactly the regulated verticals this idea
targets is documented, not assumed.

The window matters because the precedent is fresh and the incumbents cannot quietly absorb
the answer: a confidentiality claim that depends on architecture is one a cloud-telemetry
business cannot make without dismantling itself.

## 3. How it's solved today

Today a regulated employer that wants to offer mental-health support buys a cloud EAP and
then manages the confidentiality problem with paperwork: a privacy policy, a business
agreement, an assurance that individual data is "only ever seen in aggregate." The data
itself still sits in a vendor's cloud, governed by terms that a court order can lawfully
override. When confidentiality is questioned, the honest answer is a promise, not a
guarantee -- and the subpoena case is precisely what exposes the gap between the two. Some
buyers respond by under-investing in support altogether, or by routing people to a generic
benefit no one trusts enough to use. That distrust -- employees declining to engage because
they are not sure who can read it -- is the quiet failure this replaces.

## 4. The differential angle

The non-obvious insight: **employer-blindness is a data-model commitment, not a feature you
bolt on.** A product built so the employer is structurally incapable of reading individual
data is making an architectural promise that competitors built on cloud telemetry cannot
retrofit -- their whole model depends on holding and analyzing that data. The durable edge is
that the confidentiality claim is *verifiable*: it holds because the system is constructed so
it cannot be otherwise, which is exactly what a regulated buyer can attest to and a court
cannot undo. Switching cost then compounds in a second, quieter way -- the org's own
historical aggregate baseline accumulates inside the deployment, so the longer a customer
runs it, the more their own trend data lives there and travels with the relationship.

The incumbents structurally can't follow: offering an employer-blind, self-hosted option
would destroy both their analytics value proposition and their SaaS pricing. That is the
wedge -- a claim a cloud business cannot make about itself without ceasing to be one.

## 5. Who pays & why

The buyer is a regulated employer -- healthcare, government, defense, regulated finance --
and specifically the person who owns benefits or internal risk and would personally answer
for a confidentiality failure. They have a real budget line: they are already spending on an
EAP or on the absence of one. The willingness-to-pay signal is legible because comparable
cloud EAPs are cloud-only with no self-hosted option, and this idea offers the one thing the
regulated buyer most wants and cannot get from them.

Market reference on price: comparable cloud EAPs sit around $19-36 per employee per year at
smaller headcounts (sliding down with scale), with enterprise tiers quoted near $7-15 per
employee per month (Source: the cited source / the cited source -- confirmed). Treat those as
reference points, not a model -- a self-hosted, verifiably-private appliance for a regulated
buyer is a different value proposition, and your pricing is yours to set against it.

**Buyer psychology -- and the honest complication.** This is a "sell to the person carrying
the risk" buyer: they want to be able to say, truthfully and under scrutiny, that they cannot
read their employees' wellbeing data. But there is a genuine paradox at the center of this
idea, and pretending it away would be dishonest -- someone inside the employer has to sponsor
a tool explicitly designed to blind that same employer. Whether that champion is benefits,
legal, internal risk, IT, or an internal-ops sponsor is unresolved, and resolving it is one
of the most important pieces of work this direction hands you. Sell to relief from liability
and to genuine trust earned with employees -- not to technology.

## 6. Domain constraints & messy reality

This lives in a regulated, high-trust space, and the realities are non-negotiable:

- **The privacy boundary is the whole product.** If the employer can read individual data
  through any path -- an admin override, a debug log, a support session, an aggregate that
  is too granular to be truly anonymous -- the central claim collapses. The aggregate the
  employer sees has to be genuinely non-identifying, which is a real and subtle constraint,
  not a checkbox.
- **Clinical data handling carries legal weight.** You are touching mental-health content;
  storage, access, and audit obligations are design constraints from day one, not an
  afterthought, and they are not retrofittable.
- **Self-hosted distribution is its own burden.** Shipping an appliance a customer runs on
  its own infrastructure means per-customer deployment, upgrades, and support -- a real
  operational cost the buyer will also weigh. A single-tenant managed option with a signed
  blindness attestation is a documented alternative, but each path has its own messy edges.
- **The champion paradox is a domain reality, not just a sales problem.** A tool designed to
  be unreadable by its buyer has to overcome the buyer's own instinct to retain visibility. Any naive build that assumes an eager sponsor will hit this wall.
- **Crisis routing has a duty of care.** A private wellbeing companion that handles people in
  distress carries real obligations around escalation and safety that a low-stakes tool does
  not -- and getting this wrong has human consequences, not just product ones.

## 7. What "working" looks like

The product is succeeding when a regulated employer can stand in front of its own people,
its own legal team, and -- if it ever comes to it -- a court, and say truthfully that it
cannot read any individual's wellbeing data, and have that be structurally true rather than
contractually asserted. Concretely: employees actually use it because they believe the
confidentiality, utilization is healthy, the employer gets aggregate insight it can act on
without ever touching an individual, and the privacy boundary holds under scrutiny. If
employees don't trust it enough to engage, or the employer can find a path to individual
data, it isn't working -- however polished the dashboard looks.

## 8. Adjacent variants

The same core -- confidentiality enforced by architecture rather than policy -- points at
neighboring opportunities. Adjacent directions include:
- **Clinical-governance integration** (Sessionwarden) -- a governance layer this can call to
  keep the private companion's clinical behavior within safe, accountable bounds.
- **Architectural-safety siblings** (Safehaven) -- the broader pattern that safety and
  privacy are properties of the data model, not features layered on top, applied to adjacent
  wellbeing surfaces.
- **Portable member identity** (Wellgraph) -- letting an individual's private wellbeing
  relationship travel with them across employers without the employer ever gaining read
  access.
- **Other regulated-vertical wellbeing surfaces** (Quietkin, Sessionspan) -- neighboring
  buyers in the same trust-first space where the same employer-blind foundation applies.

The core stays -- verifiable confidentiality as the compounding asset; the surface and the
buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most
of the actual work -- and they are yours.

- **Who is the champion.** The single hardest question: who inside a regulated employer
  sponsors, budgets, and signs for a tool designed to blind that employer -- benefits, legal,
  internal risk, IT, an internal-ops sponsor? Until you can name and validate that buyer with
  real conversations, the rest is theory. Start here.
- **The privacy boundary.** How you guarantee the employer genuinely cannot read individual
  data -- what the aggregate looks like, how coarse it has to be to stay non-identifying, how
  you prove and attest to the boundary -- is the core technical and trust decision. It is
  yours to design and yours to make defensible.
- **Distribution model.** Self-hosted appliance the customer runs, single-tenant managed
  instance with a signed blindness attestation, or both -- each carries different deployment,
  upgrade, support, and economic consequences. Which you lead with shapes the whole business.
- **The private companion's behavior.** What the employee-facing support actually does --
  companion, journaling, crisis routing -- and how it handles distress safely is a design
  decision with a duty of care attached. Decide where automation ends and human escalation
  begins.
- **Where you start.** One regulated vertical -- healthcare, government, defense, or finance
  -- with the sharpest confidentiality pain and the cleanest path to a real champion is the
  sane beachhead. Which one, and how you expand from it, shapes the product.
- **Verifying the claim.** A blindness attestation is only as good as what backs it. How a
  skeptical buyer (or their auditor) verifies that the employer truly cannot read the data is
  an open design problem -- and the answer is a meaningful part of the moat.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let
it jump straight to architecture or to a particular self-hosting stack. First have it restate
the buyer -- including the unresolved champion paradox -- and their pain in its own words. Then work through the open questions in section 9: make your assumptions explicit and decide
each one deliberately before any code or schema. The value here is the opportunity and the
angle -- a confidentiality claim made true by architecture; the build is yours to own, and
the decisions you make against these open questions are what make it yours and not a clone.
