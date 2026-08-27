---
name: "Cohesa"
slug: "cohesa"
category: "Legal, Compliance & RegTech"
tags:
  - "legal"
  - "compliance"
  - "regtech"
buyer:
  name: "compliance, risk, or AI-governance officer at a 1,000+ employee enterprise that ships AI agents"
why_now: "The EU AI Act's Article 50 transparency obligations enforce as of August 2, 2026 -- confirmed by EU Commission guidelines published May 8, 2026"
market_signal:
  summary: "EU AI Act Article 50 transparency obligations enforce Aug 2, 2026 (Article 50(2) synthetic-content watermarking delayed to Dec 2, 2026 for pre-August systems only); confirmed by EU Commission guidelines published May 8, 2026"
  source: "EU Commission AI Act guidelines (an open-source implementation)"
  date: "2026-08-02"
price_band: "$99–$499/month"
canonical_url: "https://saascode.ai/genesis/cohesa"
---

# Cohesa

> A compliance-as-a-dependency library that makes EU AI Act, GDPR, and DORA obligations the default path for enterprise AI agent development, with a hosted dashboard for the compliance officer who has to sign off.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cohesa)

## 1. The opportunity

Large enterprises now ship AI agents faster than any governance function can keep up with, and
the regulatory side of that equation just stopped being optional. The EU AI Act's transparency
obligations went live on August 2, 2026 with no grace period for newly deployed systems, and
GDPR and DORA already sit on top of the same AI work. The pain concentrates on one person: the
compliance, risk, or AI-governance officer who is personally accountable for the company's
exposure but who does not write the code that creates it. They are chasing engineering teams
for evidence -- did this model call keep a risk record, an audit trail, a human-oversight path,
a transparency marking? -- across dozens of agents they did not build and cannot see into.

The opening is to move compliance out of the review meeting and into the build itself: a
library the developer installs that makes the compliant path the easiest path, plus a hosted
dashboard where the compliance officer can verify continuous compliance across every deployed
agent at once. The buyer isn't being sold "governance" in the abstract; they're being sold the
end of chasing teams for evidence that should have existed from the first line of code.

## 2. Why now

This became buildable only recently, and the forcing function is a dated regulation, not a
trend.

**The deadline (the unlock).** The EU AI Act's Article 50 transparency obligations enforce as
of August 2, 2026 -- confirmed by EU Commission guidelines published May 8, 2026. One narrow
carve-out exists: Article 50(2) synthetic-content watermarking is delayed to December 2, 2026,
and only for systems that predate August; the rest of Article 50 is live on the August date. For the first time, "we'll get to AI governance eventually" carries a concrete legal date
instead of a vague intention. (Source: EU Commission AI Act guidelines --
an open-source implementation, confirmed.)

**The pattern is already validated in the open.** An open-source EU AI Act platform exists and
proves the architecture works -- risk classification, an LLM guard layer, and supporting
intelligence -- but it ships no commercial hosted tier; commercial licensing means contacting
the author directly. A separate commercial policy-control-plane project exists under a
source-available license. So the demand is demonstrated and the gap is specific: a
developer-first SDK paired with a hosted control plane built for the compliance officer, with
the enterprise checklist (single sign-on, role-based access, an SLA, audit support) that the
OSS projects don't carry. (Source: an open-source implementation, aegisai.systems --
confirmed.)

**The compliance burden is now per-call, not per-project.** A reported scan of open-source AI
projects found that 97% of their Python files fail EU AI Act Article 9 -- a signal that the
obligations bite at the level of individual model calls, which is exactly where a library can
intervene and a one-time review cannot. (Source: HN Show HN origin scan -- treat as an
unverified directional signal, not a measured fact about your buyers.)

The window matters: the August date is hard, the OSS field is moving, and whoever becomes the
default dependency accumulates audit history -- and switching cost -- with every project that
adopts it.

## 3. How it's solved today

Right now compliance happens after the fact and by hand. The compliance officer maintains a
spreadsheet or a wiki of which AI systems exist, pings engineering leads for screenshots and
log exports as evidence, and tries to reconcile what was claimed in a review with what the
system actually does in production. Engineering teams bolt on logging and human-in-the-loop
checkpoints late, inconsistently, and differently per team. When an auditor or regulator asks
for proof that a specific deployment kept a risk record or a transparency marking, someone
reconstructs it from scattered logs -- if it exists at all. The knowledge of "what this agent
does and whether it's compliant" lives in the heads of whoever shipped it, and walks out the
door when they leave. This is the manual reality any product here is replacing, and it's why
the pain is recurring rather than a one-time fix.

## 4. The differential angle

The non-obvious insight: **the durable value isn't the compliance features -- it's the
verifiable audit history that accumulates underneath them.** A library that makes the compliant
path the easiest path gets adopted call by call, and every adopting project leaves behind a
tamper-evident record of what it did and when. Over time that history becomes the asset: it is
what an auditor trusts, what a compliance officer relies on across the whole fleet, and what no
team wants to abandon by ripping the dependency out. There is a network dimension too -- once
adoption spreads, an organization can verify the compliance posture of the AI vendors and
downstream projects it depends on by checking their records, not their promises. The
open-source layer can validate the market and earn the developer's trust; the defensible,
revenue-bearing layer is the hosted control plane plus the enterprise checklist that a
regulated buyer cannot ship without. The free part proves it works; the paid part is what the
accountable person actually buys.

## 5. Who pays, and why

The buyer is the compliance, risk, or AI-governance officer at a 1,000+ employee enterprise
that ships AI agents -- the person personally accountable for EU AI Act, GDPR, and DORA
exposure, who has budget for governance tooling and a board-level reason to spend it. Their
pain is legible: a missed transparency or audit obligation is a regulatory and reputational
event, and the August 2026 date makes "later" expensive. The willingness-to-pay signal is the
enterprise checklist itself -- single sign-on, role-based access, an SLA, audit support -- the
things a regulated organization is structurally required to pay for and that no free library
provides.

The research surfaces no observed pricing reference for this category, so there is no market
figure to anchor against -- price it yourself against the audit and review cost you remove and
the exposure you reduce, not against a number invented here.

**Buyer psychology, and the catch:** this is an accountability buyer, not an efficiency buyer. They want to be able to prove compliance on demand and to stop personally chasing teams for
evidence -- speak to assurance and to liability removed, not to developer ergonomics. But there
is a real structural wrinkle worth naming up front: the person who installs the library (the
developer) is not the person who pays for the dashboard (the compliance officer). A sale here
has to satisfy both -- frictionless enough that engineering adopts it without a fight, credible
enough that the accountable buyer trusts it with their signature. How you bridge that split is
one of the central problems of the business.

## 6. Domain constraints & messy reality

This lives in a regulated space and the realities are non-negotiable:

- **The claim has to survive an audit, not just a demo.** A library that drops in compliance
  hooks can imply more coverage than a real Article 9 risk assessment actually requires. Overpromising at the decorator level -- "install this and you're compliant" -- is the fastest
  way to lose the trust of exactly the buyer who reads the regulation closely. What the library
  genuinely guarantees versus what still needs human judgment has to be honest and explicit.
- **The OSS field is crowded and moving.** Existing open-source and source-available projects
  could add the commercial layer first. Coverage and credibility are earned, not assumed, and
  the moat is the accumulated audit history and the enterprise relationship -- not the code,
  which is copyable.
- **The regulation is layered and dated, not monolithic.** EU AI Act obligations phase in on
  specific dates (the Article 50(2) watermarking carve-out to December 2026 is one example),
  and GDPR and DORA each impose their own requirements on the same AI work. A product that
  treats "compliance" as a single switch misreads the terrain.
- **The messy edges:** the model call that legitimately can't surface a required field, the
  human-oversight hook that teams disable because it slows them down, the legacy agent shipped
  before the library existed, the auditor who wants evidence in a format the dashboard doesn't
  produce yet. A product that only handles the clean path doesn't survive contact with a real
  compliance function.

## 7. What "working" looks like

The product is succeeding when a compliance officer can open one dashboard and see, across every
deployed AI agent, that the required records and oversight paths exist -- without emailing a
single engineer. It's working when adopting the library is genuinely the easiest way for a
developer to ship a compliant agent, so adoption spreads without a mandate. And it's working
when, faced with an audit or a regulator's question, the organization can produce a verifiable
history in minutes instead of reconstructing it from logs over days. If the compliance officer
still has to chase teams for evidence, or if the audit trail doesn't hold up to scrutiny, it
isn't working -- however clean the developer experience feels.

## 8. Adjacent variants

The same engine -- accumulate verifiable compliance history underneath the developer's normal
workflow -- points at neighboring opportunities. Adjacent directions include:
the
closest neighbors are Gatekeeper, Detonator, Bastion, and Clausepatrol: variations that sit on
the same enterprise-AI-governance terrain but target different control points -- gating an
unsafe deployment before it ships, enforcing policy at the contract or clause level, hardening
the runtime boundary around an agent. Each reaches a different decision-maker (security,
legal, platform) on the same accountability problem, and each could plug into the same
audit-history foundation. The core stays -- verifiable compliance as the compounding asset; the
control point and the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of
the actual work -- and they're yours.

- **The two-headed buyer.** The developer installs it; the compliance officer pays for it. Who
  do you sell to first, what makes the developer adopt it willingly, and how do you make the
  compliance officer trust a developer-installed tool with their signature? This split shapes
  the whole go-to-market.
- **What you actually guarantee.** Decide -- per regulation, per article -- exactly what the
  library certifies automatically versus what it merely records for a human to judge. Drawing
  that line honestly is both a legal decision and the foundation of your credibility; getting
  it wrong in either direction (overclaiming or underdelivering) is fatal with this buyer.
- **The audit-history asset.** The compounding moat is real but it has to be designed: how the
  record is produced, how it stays trustworthy and tamper-evident, how it's exported in the
  formats auditors and regulators actually accept, and how it survives a team removing or
  forking the dependency. This is your defensibility -- decide deliberately how it accumulates.
- **Which obligations, in which order.** EU AI Act, GDPR, and DORA are three different regimes
  with different requirements and dates. Which one is your beachhead, which articles you cover
  first, and how you sequence the rest is a scoping decision with real consequences for how
  fast you reach a sellable v1.
- **The integration surface.** A drop-in library implies decisions about which languages,
  frameworks, and model providers you support first, how invasive the integration is, and how
  you keep it current as the AI stack and the regulations both move. Treat the specific
  technical choices here as questions to resolve against your target buyer -- not as defaults to
  inherit.
- **Where you start.** One regulation, one high-frequency obligation, one engineering pattern
  is the sane beachhead -- but which slice has the most acute pain and the cleanest, most
  defensible compliance claim? Pick that, and decide how you expand (by regulation? by
  framework? by enterprise function?) from there.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let
it jump straight to architecture or to a list of decorators and signing schemes. First have it
restate the buyer -- both heads of the split -- and their pain in its own words. Then work
through the open questions in section 9: make your assumptions explicit and decide each one
deliberately, especially what you do and do not certify, before any code or schema. The value
here is the opportunity and the angle; the build is yours to own, and the decisions you make
against these open questions are what make it yours and not a clone.
