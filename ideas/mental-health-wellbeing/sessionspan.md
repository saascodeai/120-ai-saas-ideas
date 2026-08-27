---
name: "Sessionspan"
slug: "sessionspan"
category: "Mental Health & Wellbeing"
tags:
  - "mental-health"
  - "wellbeing"
buyer:
  name: "benefits or HR lead at a mid-market employer (100–2,000 FTE)"
why_now: "Tava Health raised a $40M Series C and launched a zero-budget employer benefit aimed squarely at the employer market"
market_signal:
  summary: "Grow Therapy $150M Series D — outcome-based billing, 80% of clients show measurable symptom improvement within 30 days"
  source: "the cited source (Series D announcement, March 2026)"
  date: "2026-03"
price_band: "$79/employee/year + usage"
canonical_url: "https://saascode.ai/genesis/sessionspan"
---

# Sessionspan

> A between-session continuity layer that rides on top of any employer EAP — supervised AI check-ins keep care going between the plan's handful of annual sessions, track symptom trajectory, and bill the employer per verified engagement.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/sessionspan)

## 1. The opportunity

Every employee assistance program a mid-market employer buys ships with the same hard limit: a small number of counseling sessions a year — about six — and then the benefit goes dark. The weeks between sessions, and the stretch after the allotment runs out, are precisely where someone in care is most exposed, and they are exactly where the EAP offers nothing. Benefits leaders watch engagement collapse the moment the cap is hit, and the only lever they have today is to bolt on a second, redundant point solution.

The opening is a continuity layer that sits on top of whatever EAP the employer already has — opt-in for employees, supervised by a clinician, running proactive check-ins between sessions, tracking how symptoms move over time, and surfacing what it sees back to the assigned counselor. The buyer isn't being sold a new therapy platform to rip-and-replace; they're being sold the closing of the gap in a benefit they already pay for. The 100–2,000 FTE employer feels this most: large enough to have a real EAP and a benefits owner who answers for it, small enough that no vendor has built the overlay for them.

## 2. Why now

This was uneconomical to build until very recently, and several enabling pieces landed at roughly the same time.

**The cost floor dropped (the unlock).** A self-hosted, real-time voice stack is now confirmed composable at roughly $0.035 per minute, against $0.12–0.15 per minute for the managed equivalent. (Source: Groq LiveKit integration docs — confirmed.) Continuous, supervised between-session voice check-ins only pencil out once the per-interaction cost falls far enough that engagement can be priced and still leave margin — and the cited research is the first time that floor was confirmed.

**The employer-pays model got validated.** Tava Health raised a $40M Series C and launched a zero-budget employer benefit aimed squarely at the employer market. (Source: the cited source — confirmed.) Grow Therapy's $150M Series D, on an outcome-based billing thesis with 80% of clients showing measurable symptom improvement within 30 days, validates that buyers will pay against outcomes rather than seats. (Source: the cited source — confirmed.) Both confirm that employers will fund mental-health care directly; neither occupies the mid-market EAP overlay.

**A live micropayment rail exists.** An open-source micropayment protocol settling in USDC is now live and in production use. (Source: the cited source — confirmed.) That makes per-verified-engagement billing technically possible for the first time — though, critically, no HIPAA-compliant clinical variant of it exists yet, which is a build problem, not a solved one.

The window matters because the overlay slot is currently unoccupied: the research scan found no competitor at the mid-market EAP-overlay plus per-engagement outcome-billing layer. Early movers accumulate continuity-corpus depth before the category is contested.

## 3. How it's solved today

Today the employer buys the EAP, communicates it, and watches usage. An employee who needs help gets their allotted sessions with a counselor, and when the sessions run out — or in the gaps between them — they are on their own until the next cycle. The benefits lead has no visibility into how anyone is actually doing between sessions and no mechanism to extend care without procuring a second vendor. The counselor sees the employee only inside the session window and loses the thread in between. "Continuity of care" is something everyone agrees matters and nobody in this stack actually delivers. That is the manual reality any product here is replacing, and it is why the gap is concrete and recurring rather than hypothetical.

## 4. The differential angle

The non-obvious insight: the durable value isn't the voice agent or the billing rail — it's the per-employee continuity corpus that accumulates underneath them. Months of supervised between-session interactions, anchored to outcome-correlated engagement events, compound per customer in a way a competitor starting later cannot shortcut. An EAP network that decides to build this for itself faces the full multi-vendor lift at once — voice, memory, clinician oversight, a compliant billing rail — and the corpus only begins accruing after all of it works together. The defensibility is the depth of that record over time, not any single component of it.

The second-order effect is the same one the corpus implies: the more between-session history a product holds on an employee population, the harder it is for that employer to start over elsewhere, and the more useful the patterns it can surface back to clinicians. The wedge is the overlay position — too mid-market for the funded therapy platforms to prioritize and too integrated for a generic AI chatbot to replicate — and the moat is what the overlay quietly records while it sits there.

## 5. Who pays & why + buyer psychology

The buyer is the benefits or HR lead at a mid-market employer (100–2,000 FTE) who already owns the EAP line item and personally fields the complaint that the benefit runs out right when people need it most. The employer-pays model is not speculative here — it is the model a $40M-Series-C comparable is built on. The willingness-to-pay logic is legible: this is an extension to a benefit already being paid for, sold against the cost of the alternative (a second, redundant point solution) and the engagement the employer is currently losing at the cliff.

A pricing note worth stating plainly: the research surfaced no public mid-market per-employee figure for this overlay — the closest comparable launched a benefit with no published per-employee price. Treat per-verified-engagement billing as a pricing *direction* the evidence supports, not a number you can copy; what to charge, and per what unit, is yours to set against the value of the engagement you can verify.

**Buyer psychology:** this is a buyer who answers for an outcome they can't currently influence — utilization that craters after six sessions, and employees who fall through a gap the benefits lead can see but can't close. They aren't shopping for an AI feature; they want the embarrassing hole in a benefit they already bought to disappear, and they want to talk about it in the language of engagement and care continuity, not voice models and settlement rails. Sell the closed gap, not the technology that closes it.

## 6. Domain constraints & messy reality

This lives in a regulated, high-trust space, and several realities are non-negotiable:

- **The regulation can constrain the product itself, not just competitors.** Emerging AI-therapy rules — a multi-state regulatory cascade is part of why this idea scored where it did — could prohibit or heavily burden the AI check-in itself. This is the first constraint to scope, because it can shape what the agent is permitted to do and where a human must be in the loop.
- **Clinician supervision is load-bearing, and it is a services cost.** The check-ins are clinician-supervised by design; that human oversight is both the safety mechanism and a cost that scales with engagement volume, not a fixed overhead. It cannot be designed away without changing what the product is.
- **HIPAA-grade handling has to be built, not assumed.** The micropayment rail that makes per-engagement billing possible has no HIPAA-compliant clinical variant today, and at least one of the candidate memory components carries no business-associate agreement. The compliant wrapper around clinical data and any payment event is a build obligation, not an off-the-shelf input.
- **The hard parts are unproven, not just hard.** This is an ULTRA-complexity idea where only one of roughly six required capabilities is externally verified, and per-engagement micropayment billing to employers is unproven B2B buyer behavior. A product that assumes employers will adopt a novel billing motion, or that the regulatory and compliance pieces will fall into place, doesn't survive contact with a real benefits-procurement process.

## 7. What "working" looks like

The product is succeeding when an employer can see that care no longer stops at the session cap — when employees stay engaged in the weeks between and after sessions, when symptom trajectory is actually tracked and surfaced to the counselor instead of lost, and when the benefits lead can point to continued engagement past the point where utilization used to fall off a cliff. Concretely: the gap between sessions is covered by supervised check-ins, the assigned counselor gets useful between-session signal, and the employer renews because the benefit it bought finally behaves like continuous care. If engagement still collapses at the cap and the corpus isn't deepening per employee, it isn't working — however capable the agent sounds.

## 8. Adjacent variants

The same shape — a supervised continuity layer accumulating a per-customer corpus underneath an engagement-billed workflow — points at neighboring opportunities. Adjacent directions include:
several are nameable in plain language:

- the clinician-supervision and regulatory gateway as its own surface, which the more EAPs adopt, the more it tends to become the default compliance path for this kind of supervised AI care.
- **Adjacent mental-health surfaces** (the Empathycue and Resonox directions) — wellbeing and voice-interaction products that share the supervised-care posture but address a different moment or population.
- turning the same trajectory data into population-level signal for the employer rather than per-employee continuity.
- **A verified-engagement record**  and **a rule corpus**  — the proof-of-engagement and requirements-knowledge pieces that a per-engagement-billed, regulated workflow leans on.

The core stays the same — the continuity corpus as the compounding asset — while the buyer sub-segment and the workflow around it change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work — and they're yours.

- **The regulatory posture, first.** AI-therapy rules vary by state and are in flux; some could constrain the check-in itself. Which jurisdictions you can operate in, what the agent is permitted to do unsupervised versus with a clinician in the loop, and how you stay on the right side of an evolving cascade are decisions to source and validate before anything else — they shape the whole product surface.
- **The billing rail.** Per-verified-engagement billing is the thesis, but the rail that makes it possible has no HIPAA-compliant clinical variant today, and employer adoption of a novel micropayment motion is unproven. Whether you build the compliant variant, wrap the rail, or fall back to a conventional billing model until the behavior is proven is a core decision with real risk attached — yours to make.
- **What "supervised" actually means.** Clinician oversight is the safety mechanism and the scaling cost. How much the agent does autonomously versus where a human must review or intervene — and how that line moves per risk level — is a design decision with both clinical and unit-economic consequences. Define it deliberately.
- **The compliance and data architecture.** Clinical-data handling, storage, audit, and business-associate coverage for every component you touch are build decisions with legal weight, and they are not retrofittable. Decide the compliance architecture early, including which components can't be used as-is because they carry no BAA.
- **Where you start.** One employer profile, one EAP relationship, one tightly-scoped check-in cadence is the sane beachhead — but which segment, which EAP integration, and how you expand (by employer size? by EAP partner? by care type?) shapes everything downstream. Pick the slice with the most felt pain and the cleanest regulatory and integration path.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, don't let it jump straight to architecture or pick a voice stack and a billing protocol as the answer. First have it restate the buyer and the gap in its own words — the benefits lead, the EAP cliff, the lost engagement. Then work through the open questions in section 9, starting with the regulatory posture, and make each assumption explicit and decided before any code or schema. The value here is the opportunity and the angle; the build, and especially the calls on regulation, supervision, and billing, are yours to own — and those decisions are what make it yours rather than a clone.
