---
name: "Scopewatch"
slug: "scopewatch"
category: "Project & Workflow Operations"
tags:
  - "project-management"
  - "workflow-operations"
buyer:
  name: "agency owner or operations lead at a small professional-services shop"
why_now: "Rocketlane raised a $60M Series C in March 2026 and stated its average deal size jumped several-fold; Certinia, Agileday, and Laurel (a $100M raise) are all positioned at larger firms"
market_signal:
  summary: "Funded PSA incumbents explicitly moving upmarket, widening the sub-$500/mo agency gap (Rocketlane $60M Series C, Mar 2026)"
  source: "Insight Partners"
  date: "2026-03"
price_band: "$25K one-time"
canonical_url: "https://saascode.ai/genesis/scopewatch"
---

# Scopewatch

> A retainer-compliance agent that watches the work channels against the signed statement of work, flags scope drift as it happens, and turns it into a redlined, signed change order before the margin is already gone.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/scopewatch)

## 1. The opportunity

Every fixed-scope retainer leaks. A small agency signs a statement of work, and then the
client keeps asking for "one small thing" in Slack, a ticket, a passing message -- none of
it in the SOW, all of it real work. The owner or ops lead either eats the margin to keep
the relationship warm or polices the client and strains it, and most of them quietly eat
it. Scope creep is the tax every retainer pays, and the smallest shops pay it worst: they
have the same per-account drift as a large firm and none of the dedicated project
management to catch it.

The opening is an agent that watches the work as it happens, recognizes when a request
falls outside the signed scope, prices the impact, and drafts the change order -- so the
conversation about money happens the day the extra work appears, not three months later
when the account is already underwater. The buyer isn't being sold project software; they
are being sold the recovery of revenue they earned and never invoiced.

## 2. Why now

This became buildable recently, and the market opened at the same time.

**The incumbents are leaving the floor.** The funded professional-services-automation
platforms are explicitly moving upmarket. Rocketlane raised a $60M Series C in March 2026
and stated its average deal size jumped several-fold; Certinia, Agileday, and Laurel
(a $100M raise) are all positioned at larger firms. As they climb, the sub-$500/mo agency
tier they vacate widens into open space. (Source: Insight Partners on the Rocketlane raise
-- confirmed.)

**There is no standalone product in the gap.** The closest thing is Salesforce-native: a
scope agent sold at roughly $1,000 one-time plus a per-user monthly subscription and
platform credits, usable only by agencies already living inside Salesforce. For the much
larger population of non-Salesforce shops, nothing standalone and sub-$500/mo exists.
(Source: Klient PSA agent catalog -- confirmed.)

**The demand is validated on the mirror side.** A buyer-side product aimed at homeowners
policing their contractors' scope has shipped and found traction -- the same job from the
other end of the table, with no agency-facing equivalent. That the symmetric product
exists is a strong signal the underlying pain is real. (Source: RemodelerIQ on BetaList --
strong.)

**And the technology only just caught up.** Reading a stream of working conversations and
reliably telling in-scope work from drift is something language models can do well only
recently; before that it was a human's judgment or a brittle keyword rule. That capability
is what makes passive monitoring viable at all.

The window matters because the gap is widening now and there is no one standing in it yet. Early movers accumulate per-client scope and drift data before the category fills in.

## 3. How it's solved today

Right now the agency polices scope by memory and goodwill. Someone -- usually the owner or
the account lead -- holds a rough sense of what the SOW covered, notices when a request
feels like extra, and then has to decide whether it's worth the awkward conversation to
raise it. Most of the time it isn't, so the work just gets done. The drift that does get
caught is reconstructed after the fact, by scrolling back through months of messages and
tickets trying to assemble proof that the work fell outside scope, usually when an account
has already gone unprofitable. There is no running ledger of what was agreed versus what
was delivered, and when the person who carried that knowledge leaves, it leaves with them. This is the manual reality any product here replaces, and it's why the pain is recurring
rather than hypothetical -- it happens on every retainer, continuously.

## 4. The differential angle

The non-obvious insight: the durable value isn't the drift detection -- it's the
per-customer corpus of SOW clauses and drift events that accumulates underneath it. Every
retainer ingested teaches the system what a clause looks like and where the boundary sits;
every flagged drift and every accepted or rejected change order teaches the pattern of how
this agency's work actually strays from its contracts. A competitor starting cold has
nothing here and faces months of live accounts before catching up. Pair that with a
tamper-evident, cryptographically signed evidence receipt on every change order, and the
product owns a legal-defense narrative -- "here is signed proof of what was agreed and when
it changed" -- that the upmarket incumbents have never built because their buyers never
needed it.

The structural gap is the wedge: the funded platforms are too expensive and too
Salesforce-bound for the small non-Salesforce agency, and generic project tools don't
understand scope at all. The sub-$500/mo retainer-compliance job sits in the space between
them, wide open.

## 5. Who pays, and why

The buyer is the agency owner or operations lead at a small professional-services shop --
the person who signs the retainer, owns the account margin, and personally eats every
unbilled extra. The willingness-to-pay signal is direct: this buyer was named in the
source signal with an existing tool budget in the $200-500/mo range, and the alternative
they're living with is policing the SOW by hand. The ROI line is legible -- one recovered
change order on one account can cover the tool for the year -- which is exactly the kind of
math this buyer does in their head.

Market reference points, not a model: the closest Salesforce-native agent sits near $1,000
one-time plus per-user subscription, and the signal aggregation layer some builds use
costs on the order of a low monthly base plus a per-connected-account fee. The named buyer
tier is $200-500/mo. Treat all of these as reference points -- your pricing is yours to set
against the value you deliver and the agencies you land.

**Buyer psychology:** this is a "sell to the person watching margin leak" buyer. They don't
want a project-management feature; they want to stop losing money they already earned, and
they want to have the change-order conversation without being the bad guy. The agent is
attractive precisely because it depersonalizes the confrontation -- the system flags the
drift, so the owner isn't the one nickel-and-diming a client they like. Speak to recovered
revenue and to a preserved relationship, not to monitoring technology.

## 6. Domain constraints & messy reality

This lives in other people's private conversations, and that shapes everything:

- **Consent is the load-bearing risk.** The agent only works by reading the agency's shared
  communications, and a meaningful share of those threads include the client. Whether and
  how a client consents to an agent watching the channel is the single biggest adoption
  barrier, and it is unexamined in the evidence -- treat it as a first-order design problem,
  not a footnote. Monitoring that the client hasn't agreed to is both a trust and a legal
  hazard.
- **False positives damage the thing you're protecting.** An over-eager agent that drafts a
  change order for work that was actually in scope hands the client a reason to distrust
  both the tool and the agency. The cost of a wrong flag is not symmetric with a missed one;
  a naive build that optimizes for catching everything will surface awkward, relationship-
  damaging drafts.
- **SOWs are unstructured and inconsistent.** Every agency writes scope differently -- some
  precise, most vague -- and the boundary between covered and extra is often genuinely
  ambiguous. A product that assumes clean, machine-readable scope doesn't survive contact
  with real contracts.
- **The evidence has to actually hold up.** If the product's promise is signed, tamper-
  evident proof, then the signing and the chain of custody have to be real enough to mean
  something when an agreement is disputed. Half-measures here undercut the whole legal-
  defense narrative.

## 7. What "working" looks like

The product is succeeding when drift gets caught the day it appears instead of at
quarter-end, when the agency can produce a signed record of exactly what was agreed and
when it changed, and when change orders that used to go unspoken now get raised, priced,
and accepted as a normal part of the relationship. Concretely: accounts that used to slide
underwater stay profitable because the extra work got billed, the owner stops being the
person who has to police clients, and the relationship survives the conversation because
the system -- not the agency -- surfaced the drift. If margins aren't recovered and the
awkwardness isn't removed, it isn't working, however much it watches.

## 8. Adjacent variants

The same engine -- accumulate scope-and-evidence intelligence underneath a passive
monitoring layer -- points at neighboring opportunities. Adjacent directions include:
- **Salience** shares the workspace-watch lineage: the same passive-monitoring foundation
  pointed at a different surface and a different question.
- **Scopecheck** sits on the adjacent scope-policing angle -- a neighboring take on the same
  in-scope-versus-extra judgment.
- **Workdiaryproof** shares the tamper-evident evidence-receipt approach, applied to proving
  work was done rather than proving scope changed.
- **GxP Evidence Core** carries the signed-evidence corpus into a regulated-proof setting,
  where the chain of custody is the product.

The core stays -- accumulated scope and signed-evidence intelligence as the compounding
asset; the surface being watched and the buyer sub-segment change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is
most of the actual work -- and they're yours.

- **The consent model.** How does a client agree to be monitored, what exactly gets read,
  and where is the line between the agency's internal channels and shared client threads? This is the make-or-break adoption question and it has legal weight -- design it first,
  not last.
- **Which surfaces, and how to read them.** The work happens across chat, code, task
  trackers, and email. Which to start with, how to connect to them, and whether to build
  those integrations directly or route them through an aggregation layer is a core technical
  decision -- name it as a question, not a default.
- **Drift detection's precision-versus-recall dial.** A false positive is more costly than a
  miss here. Where you set the threshold, how much human confirmation you require before a
  draft reaches a client, and how the system learns from accepted-versus-rejected change
  orders is the heart of the product's judgment.
- **The signing and evidence chain.** If the promise is tamper-evident proof, decide what
  signing it actually rests on and how the chain of custody is established and verified --
  whether you build it, adopt an open provenance standard, or integrate a signing service is
  yours to evaluate against how much legal weight you want the receipt to carry.
- **The scope-and-drift corpus.** The compounding asset is real but it has to be built: how
  you ingest and structure each agency's SOWs, how you capture drift events, and how the
  system gets better at the boundary over time. This is your moat -- design how it
  accumulates.
- **Where you start.** One agency type, one or two work surfaces, one common drift pattern
  is the sane beachhead -- but which one, and how you expand from there, shapes the whole
  product. Pick the slice with the most margin bleeding and the cleanest scope to read.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't
let it jump straight to architecture or pick a stack. First have it restate the buyer and
their pain in its own words -- the agency owner watching margin leak, who needs the
change-order conversation depersonalized. Then work through the open questions in section 9,
starting with consent, and make every assumption explicit and decided before any code or
schema. The value here is the opportunity and the angle; the build is yours to own, and the
decisions you make against these open questions are what make it yours and not a clone.
