---
name: "Cmmckit"
slug: "cmmckit"
category: "Cybersecurity, Identity & Threat Intelligence"
tags:
  - "cybersecurity"
  - "identity"
  - "threat-intelligence"
buyer:
  name: "independent security consultant (solo or 2-5 person shop)"
why_now: "CMMC 2.0 Phase 1 enforcement is active as of November 10, 2025, with the DFARS 252.204-7021 clause now appearing in live defense contracts"
market_signal:
  summary: "Phase 2 (C3PAO mandatory) begins Nov 2026; an estimated 33,000-44,000 companies projected to exit the DIB"
  source: "TekRamp"
  date: "2026-11"
price_band: "$150–$250/month"
canonical_url: "https://saascode.ai/genesis/cmmckit"
---

# Cmmckit

> A white-label CMMC 2.0 Level 2 evidence kit that lets a solo security consultant run compliance for up to eight DoD-contractor clients from a single seat — auto-collected MFA evidence, OSCAL artifacts, and a one-click assessor packet.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/cmmckit)

## 1. The opportunity

A Department of Defense supplier can't win or keep the contract without a CMMC Level 2 certification, and the small ones can't reach it alone — so they hire an independent security consultant to take them through it. That consultant is the real worker in this market, and the market has left them empty-handed. They assemble identity-control evidence by hand, per client, in spreadsheets and folders of screenshots, then hand it to one of roughly 600 accredited assessors that tens of thousands of contractors are all queued behind. The smallest suppliers feel this worst: they carry the same per-control evidence burden as a defense prime but have none of the internal security staff to absorb it, so the whole weight lands on the consultant they retained.

The opening is a kit that arms that consultant instead of the contractor: collect the evidence automatically, render it in the format the assessor and the framework expect, and let one seat carry a whole book of clients. The consultant isn't being sold "compliance software" — they're being sold the ability to take on more clients without the manual evidence work scaling linearly against them.

## 2. Why now

This became a real opening only recently, and the timing is the point.

**Enforcement is live (the unlock).** CMMC 2.0 Phase 1 enforcement is active as of November 10, 2025, with the DFARS 252.204-7021 clause now appearing in live defense contracts. The requirement stopped being a future planning item and became a thing contractors have to satisfy to keep working — which is what turns a consultant's evidence work from optional hygiene into billable, deadline-driven demand. (Source: the cited source / the federal CMMC program — confirmed.)

**A harder deadline is right behind it.** Phase 2, which makes a third-party assessment (C3PAO) mandatory, begins November 2026; one industry estimate puts 33,000-44,000 companies at risk of exiting the defense supply base as it lands. That second wall is what compresses the timeline and sends contractors looking for help now, not later. (Source: TekRamp — strong.)

**A supply bottleneck the channel can't widen by itself.** There are on the order of 600 accredited assessors against tens of thousands of contractors needing certification. You cannot manufacture more assessors on the timeline, and you cannot make the contractor's IT lead into a compliance expert overnight — but you can make the consultant who already does this work dramatically more productive, which is the only lever that actually moves against the scarcity.

The window matters because the demand and the deadline are both already real, and the consultant channel is — at the time of this read — unoccupied. Early movers accumulate per-client compliance history and consultant relationships before the category fills in.

## 3. How it's solved today

Right now the consultant does it by hand, per client. Teams currently assemble this workflow across multiple vendor platforms and manual steps; no single product covers the full job. They map what they find to the NIST 800-171 controls CMMC is built on, write the System Security Plan and the Plan of Action & Milestones in whatever document template they've cobbled together, and assemble a package to hand to the assessor. Multiply that by every client on the books, and re-do it whenever a control lapses, an employee changes, or the assessment date approaches. The control knowledge lives in the consultant's head and their private folder structure; it does not compound, it does not travel cleanly between clients, and it does not survive the consultant being busy. This is the manual reality any product here is replacing — and it is why the pain is concrete and recurring rather than hypothetical.

## 4. The differential angle

The non-obvious insight is **where the lock-in actually lives: in the consultant, not the contractor.** Per-org compliance platforms are priced and shaped around a single organization; this is shaped around a single consultant carrying many organizations. Three things compound from that. First, the per-client CUI-flow picture deepens month over month, so a client's switching cost starts to resemble the cost of standing up a fresh assessment engagement from scratch. Second — and counterintuitively — emitting evidence in the open OSCAL format makes the artifacts *portable* to any assessor, which lowers the contractor's fear of lock-in and therefore lowers the barrier to adopting the tool, while the accumulated history still raises its value. Third, and strongest: once a consultant has sold several clients on evidence shaped this way, leaving means breaking several audits at once. The defensibility is the channel relationship and the accumulated per-client history, not any single technical feature.

The incumbents have a structural reason to stay away. The named contractor-side platforms — a CMMC module around ten thousand dollars a year, a competitor around seven and a half — sell to the contractor's IT lead, one organization at a time. They cannot offer one inexpensive seat that manages eight client orgs without cannibalizing their own per-org pricing. The closest thing aimed at the consultant profile does multi-client plan generation but, per the research, has no white-labeling, no automated evidence scanner, and no assessor-ready packet export. The consultant-facing, white-label, automated-evidence tier at this price point is the wedge precisely because it is awkward for everyone already in the market to occupy.

## 5. Who pays, and why

The buyer is the independent security consultant — solo, or a 2-5 person shop — who already earns their living taking DoD contractors through CMMC. This matters: they don't have to justify a new budget line, because the tool slots directly against revenue they already bill. The willingness-to-pay signal is legible — a single seat that lets them carry more clients pays for itself the moment it lets them take on even one additional engagement they'd otherwise have turned away.

Market signal: the idea names a $299/mo-per-seat, eight-client-capacity shape, and the competitor scan finds that specific tier — consultant-facing, white-label, automated MFA evidence — genuinely unoccupied, with the nearest priced alternatives sitting an order of magnitude higher and pointed at the contractor instead. Treat $299/mo as a market reference point carried by the idea, not a fixed model; your pricing is yours to set against the value you deliver and the consultants you land.

**Buyer psychology:** this is a sell-to-the-multiplier buyer, not a sell-to-the-drowning-user one. The consultant's constraint is their own time per client; what they want is capacity and the credibility of clean, assessor-ready output in front of their clients. Speak to how many more clients a seat lets them carry and to how much less manual evidence work each one costs them — not to the technology underneath.

## 6. Domain constraints & messy reality

This lives in a regulated, audited space, and the realities are non-negotiable:

- **You are handling CUI by proxy.** The evidence you collect describes how clients protect Controlled Unclassified Information for the Department of Defense. The handling, storage, and access obligations around that data are a design constraint from day one, not an afterthought — and the buyer's own clients will ask about your posture.
- **The output has to satisfy an assessor, not just look right.** Evidence is judged by an accredited third party against a published framework. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Read-only OAuth into those systems means living with their permissions, their gaps, and their drift. A naive build assumes one clean environment; the real world is many, each slightly wrong in its own way.
- **The messy edges:** the client whose MFA coverage lapsed mid-cycle, the credential or integration that breaks the day before an assessment, the control that's only partially met and needs a plan-of-action entry rather than a pass, the contractor that exits the supply base entirely and takes an engagement with it. A product that only handles the clean path doesn't survive contact with a real consulting practice.
- **White-label trust is load-bearing.** The consultant is putting their own name on your output in front of their clients. Anything wrong in an artifact is wrong with *their* reputation and an audit attached — so reliability matters more here than in a low-stakes category.

## 7. What "working" looks like

The product is succeeding when a consultant can stand up a new client, connect their identity systems read-only, and produce an assessor-ready evidence package in a fraction of the manual time — and then carry several such clients from one seat without the work scaling linearly. Concretely: MFA-enrollment evidence collected automatically rather than screenshotted by hand, SSP and POAM artifacts generated in OSCAL rather than hand-written, a packet a consultant can hand to a C3PAO with one action, and a per-client history that gets richer (and stickier) every month. If a consultant can't take on meaningfully more clients per unit of their own time, it isn't working — however polished the portal looks.

## 8. Adjacent variants

The same core — accumulate per-client compliance evidence under a multi-client consultant workflow — points at neighboring opportunities. Adjacent directions include:
- **The contractor-tier sibling (selfcmmc):** the same framework and the same evidence, but sold directly to the contractor instead of the consultant. A different buyer and a different go-to-market off the same compliance spine.
- **A fractional-compliance marketplace (compspect / compcompass):** rather than sell the kit standalone, place it as a paid tool inside a marketplace where contractors already go to find compliance help — the consultant relationship arrives pre-assembled.
- **Other CMMC-adjacent concepts (cmmchero):** neighboring tools in the same regulatory category that could share the evidence foundation or the consultant relationship.

The core stays — per-client compliance evidence as the compounding asset, and the consultant as the multiplier; the buyer sub-segment and the distribution change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **Evidence collection across systems.** The pitch is read-only collection from clients' identity providers. How deep that automation reliably goes, where it stops and needs human confirmation, and how you handle the client whose environment is incomplete or drifting — all yours to source and validate. Which providers you support first, and in what order, is a real scoping call.
- **Artifact conformance.** OSCAL is public, but producing artifacts that an assessor actually accepts is a different bar than producing schema-valid files. How you validate that your output survives a real assessment — and how you keep up as the framework and assessor expectations move — is core, not cosmetic.
- **The compounding asset.** The per-client evidence history is the moat, but it has to be built deliberately: how you capture each client's control state, how it stays fresh as their environment changes, and how it travels (or deliberately doesn't) between engagements. Design how it accumulates.
- **CUI handling posture.** You're handling data about how DoD information is protected. Your own storage, access, and audit architecture is a build decision with legal and reputational weight — and a question your buyer's clients will ask. Decide it early; it is not retrofittable.
- **White-label boundaries.** "White-label" can mean a logo swap or a fully consultant-owned surface. How far you take it, what the consultant controls versus what stays standard, and how you keep quality consistent when your name is hidden — shapes the whole product and the trust it carries.
- **Where you start.** One client-system stack, one slice of the control set, one consultant profile is the sane beachhead — but which one, and how you expand (by integration? by control family? by consultant size?), shapes everything after. Pick the slice with the most pain and the cleanest path to assessor-acceptable output.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or start naming a stack. First have it restate the buyer — the independent consultant, not the contractor — and their pain in its own words. Then work through the open questions in section 9: make your assumptions explicit and decide each one deliberately before any code, schema, or integration choice. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
