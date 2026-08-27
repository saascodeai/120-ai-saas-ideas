---
name: "Vaultattest"
slug: "vaultattest"
category: "Finance, Accounting & Spend"
tags:
  - "finance"
  - "accounting"
  - "spend-management"
buyer:
  name: "quality-control / methodology partner at a PCAOB-registered audit firm"
why_now: "The PCAOB amendments to the audit-documentation standard (AS 1215) are effective for fiscal years beginning on or after December 15, 2025"
market_signal:
  summary: "Audit workpaper-documentation standard (AS 1215) amendments effective for fiscal years beginning on or after Dec 15, 2025; companion technology-assisted-analysis amendments effective the same date"
  source: "PCAOB"
  date: "2025-12-15"
price_band: "$50K/year"
canonical_url: "https://saascode.ai/genesis/vaultattest"
---

# Vaultattest

> An AI-documentation layer that watches whatever AI tools an audit firm already uses and auto-generates per-procedure evidence binders mapped to the workpaper documentation standard inspectors now demand.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/vaultattest)

## 1. The opportunity

Audit firms are starting to let their staff use AI inside engagements, and the standard that
governs audit workpapers now requires them to document it: which AI tool was used, what was
fed in, what came out, how the human auditor exercised professional judgment on top of it, and
what supports the conclusion. Almost none of that exists as a record today. The firms feeling
this most are not the Big-4 — they build internally — but the mid-tier firms that have neither
an in-house tooling team nor any way to satisfy an inspector who asks how AI touched the file.

The opening is a layer that sits beside whatever AI a firm already runs, captures each
AI-assisted procedure as it happens, and turns it into a per-engagement evidence binder mapped
to the documentation standard. The buyer is not being sold AI — they are being sold the ability
to adopt it without failing their next inspection.

## 2. Why now

This became a real obligation only very recently, and the timing is the whole story.

**The standard went live (the unlock).** The PCAOB amendments to the audit-documentation
standard (AS 1215) are effective for fiscal years beginning on or after December 15, 2025, and
the companion amendments covering technology-assisted analysis (AS 1105 and AS 2301) carry the
same effective date. The obligation to document how AI was used in an engagement is in force
now, not pending. (Source: PCAOB — confirmed,
the cited source open-source implementation/an open-source implementation.)

**Inspectors are already looking.** The pressure is not theoretical — inspection attention to
how firms use and document AI is active, and March 2026 guidance from the UK assurance
regulator (FRC) reinforces the same documentation expectation in another major market. (Source:
FRC UK — moderate.) A firm that adopted AI in 2025 has files coming up for inspection with
nothing in them about it.

**The category is empty.** A scan turned up no commercial product that maps AI-activity traces
to the workpaper-documentation schema, and the two named audit-tech platforms have no
AI-procedure-specific module in their public documentation. (Source: public-product review —
strong.) The obligation is new enough that the tooling to satisfy it has not formed yet, which
is exactly the window.

The window matters because the obligation has a hard, already-passed start date and the demand
shows up on the inspection clock. Early movers accumulate inspection-tested evidence before a
category forms.

## 3. How it's solved today

Right now this is solved by hand, badly, or not at all. A staff auditor uses an AI tool inside
a procedure and then — if anyone remembers — writes a paragraph into the workpaper describing
what they did, from memory, after the fact. There is no capture of the actual prompt, the
actual inputs, or the actual output, and no consistent structure across engagements or across
staff. When an inspector asks how AI was used on a specific procedure, the firm reconstructs it
from whatever notes exist, or concedes it cannot. The knowledge of "how we're supposed to
document this" lives in the methodology partner's head and in scattered memos. This is the
reality any product here is replacing, and it is why the pain is concrete and recurring rather
than hypothetical: every AI-assisted procedure that goes undocumented is a future inspection
finding.

## 4. The differential angle

The non-obvious insight: the durable value is not the binder-generation pipeline — it is the
mapping schema and the inspection-tested evidence corpus that accumulate underneath it. The
first real edge is being the first to encode a defensible mapping from raw AI activity to the
specific clauses of the documentation standard; that schema is the product's spine. The second,
compounding edge is the corpus: per-firm engagement evidence plus the history of which binders
actually survived prior inspections becomes an asset a later entrant cannot reconstruct, because
it is made of real engagements and real inspection outcomes. A firm whose AI documentation keeps
passing inspection does not rip it out — and the switching cost compounds every quarter as more
engagements land in the corpus.

There is a further reuse angle worth naming: the same documentation discipline maps across
adjacent assurance regimes — peer review, other national audit regulators, internal-controls
attestation, emerging AI-governance obligations — so the schema built for one standard becomes
the spine for the next. The honest caveat sits in the scoring: the competitive landscape here
was asserted, not mapped. Whether the Big-4's internal tooling or an existing audit-tech
platform quietly closes this gap is an open risk, not a settled fact.

## 5. Who pays, and why

The buyer is the quality-control or methodology partner at a PCAOB-registered audit firm — the
person who owns the firm's audit methodology and personally answers to inspectors for how the
firm documented its work. This is a regulated professional whose purchase is driven by a named
standard, which is the cleanest kind of buyer: the reason to buy is written into the rules they
are bound by. The practical addressable buyer is mid-tier firms, because the Big-4 build their
own internal tooling — that narrows the market but also defines a wedge the giants are not
serving.

There is no observed market-reference price for this yet — the category is only months old and
nothing comparable is on sale to benchmark against. That is a fact to respect, not a gap to fill
with an invented number: price against the inspection risk you remove and the methodology time
you save, and let an early design-partner firm reveal what that is worth.

**Buyer psychology:** this is a conservative, risk-averse buyer who is not chasing features. They are chasing the ability to say "yes" to AI without it becoming an inspection liability. They adopt slowly, they trust standards over vendors, and they will judge the product by whether
it produces something an inspector accepts. Speak to defensibility and to surviving inspection,
not to automation or speed.

## 6. Domain constraints & messy reality

This lives in a regulated, conservative space and the realities are non-negotiable:

- **The standard is the spec, and it is exacting.** The documentation has to satisfy a specific
  audit-documentation standard, not a generic "log everything" instinct. Getting the mapping
  wrong is worse than not having one, because it creates a false sense of compliance.
- **Conservative buyers, slow trust.** Audit firms are cautious adopters who trust standards
  over vendors and move on inspection cycles, not sales cycles. The Big-4 building internally
  narrows the realistic market to mid-tier firms.
- **The messy edges:** the AI tool a firm uses that exposes no clean record of what it did; the
  procedure where a human edited the AI output and that judgment has to be captured, not just
  the machine step; the binder that has to be reproducible months later when an inspector asks;
  the firm that uses five different AI tools across one engagement. A product that only handles
  a single cooperative tool does not survive a real firm.
- **Trust and integrity are load-bearing.** An evidence binder that cannot be shown to be
  tamper-evident and faithful to what actually happened is worthless to an inspector. Some of
  the tamper-evidence substrates floated around this idea are immature or unproven, so the
  integrity guarantees a real product makes are themselves a decision to get right, not a given.

## 7. What "working" looks like

The product is succeeding when a firm can hand an inspector a per-engagement binder that shows,
procedure by procedure, exactly how AI was used and how a human auditor exercised judgment over
it — and the inspector accepts it. Concretely: every AI-assisted procedure in an engagement has
a faithful, reproducible record mapped to the documentation standard; the methodology partner
stops reconstructing AI usage from memory; and the firm passes inspection on the AI-documentation
dimension. If an inspector does not accept the output, it is not working, however clean the
binder looks.

## 8. Adjacent variants

The same engine — accumulate inspection-mapped evidence underneath a documentation workflow —
points at neighboring opportunities. Adjacent directions include:
- **Vendorprov** points the same engine at a commercial-regulator buyer rather than the audit
  inspector — the documentation discipline travels, the regime changes.
- **Aegistrail** is the tamper-evident audit-log substrate the binders rest on — a neighboring
  layer for anyone who needs the integrity guarantee more than the mapping.
- **Aiusepad** is the broader AI-use documentation angle — the same need to record how AI was
  used, aimed at a wider buyer than the audit partner.
- **Brieftrail** is an adjacent evidence-trail idea in the same family — a different surface for
  the same underlying "prove what happened" demand.

The core stays — inspection-tested evidence as the compounding asset; the regime, the buyer,
and the surface change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of
the actual work — and they're yours.

- **Tracing AI activity.** You need a faithful record of what each AI tool did inside a
  procedure, but the tools a firm uses vary and some expose little. Which AI surfaces you can
  capture cleanly, how you instrument them, and what you do when a tool gives you nothing — all
  yours to source and validate. Treat any specific tracing or logging technology as a candidate
  to evaluate, not a settled choice.
- **The mapping schema.** The spine of the product is the mapping from raw AI activity to the
  clauses of the documentation standard. How granular it is, how you keep it correct as the
  standard and inspector expectations evolve, and how you prove it to a skeptical partner is the
  core design decision. This is your first-mover asset — design how it holds up.
- **Capturing human judgment.** The standard cares about how the human auditor exercised
  professional judgment over the AI output, not just the machine step. How you capture that
  judgment without making the auditor's workflow miserable is a hard product question with no
  obvious answer.
- **Tamper-evidence and integrity.** A binder is only worth something if it is demonstrably
  faithful and tamper-evident. Some of the substrates floated for this are immature; which
  integrity guarantees you make, and how you implement them so an inspector trusts them, is a
  decision with real weight — decide it deliberately, not by defaulting to whatever is handy.
- **Where you start.** One firm size, one set of AI tools, one slice of the standard is the sane
  beachhead. Which mid-tier firm profile, which AI surfaces, and which procedures you cover
  first shapes the whole product — pick the slice with the most inspection pressure and the
  cleanest record to capture.
- **The competitive risk.** The landscape here is asserted, not mapped. Before you commit,
  validate whether a Big-4 internal tool or an existing audit-tech platform is about to close
  this gap — that question is part of the build, not a footnote to it.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it
jump straight to architecture or to naming a stack. First have it restate the buyer — the
methodology partner answering to an inspector — and their pain in its own words. Then work
through the open questions in section 9: make your assumptions explicit and decide each one
deliberately before any code, schema, or tool choice. The value here is the opportunity and the
angle; the build is yours to own, and the decisions you make against these open questions are
what make it yours and not a clone.
