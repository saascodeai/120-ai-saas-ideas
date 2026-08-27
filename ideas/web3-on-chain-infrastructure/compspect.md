---
name: "Compspect"
slug: "compspect"
category: "Web3 & On-chain Infrastructure"
tags:
  - "web3"
  - "on-chain-infrastructure"
buyer:
  name: "compliance officer at a Crypto Asset Service Provider or broker-dealer that permits autonomous agents to initiate"
why_now: "The new category exists in the space between those products: the transaction is monitored, the AI may be governed, but the full supervisory chain is still missing"
market_signal:
  summary: "The EU AI Act compliance market was estimated at $609 million in 2026"
  source: "Dimension Market Research"
  date: "2026"
price_band: "$1,499–$4,999/month"
canonical_url: "https://saascode.ai/genesis/compspect"
---

# Compspect

> Continuous monitoring for regulated firms running autonomous on-chain agents, joining agent decisions to transactions and mapping the evidence across MiCA, the EU AI Act, and FINRA supervision.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/compspect)

## 1. The opportunity

A regulated firm can see the transaction its autonomous agent placed on-chain, but that is only half the supervisory story. The decision context, risk threshold, approval, originator and beneficiary record, and responsible checkpoint often live in different systems or not at all. The compliance officer is left reconstructing a machine-initiated action after the fact across MiCA, the EU AI Act, and FINRA supervision. The opening is a continuous evidence layer that joins what the agent decided to what settled on-chain, then maps that record across the frameworks asking overlapping questions. The buyer is not paying for one more transaction alert; they are paying to keep autonomous activity explainable to a regulator.

## 2. Why now

The buyer population and the compliance demand are appearing at the same time. Dimension Market Research estimated the EU AI Act compliance market at $609 million in 2026 and projected 37.3% compound annual growth through 2035, evidence that AI-specific compliance is becoming an active budget rather than a future concern (Dimension Market Research, April 2026). The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. The new category exists in the space between those products: the transaction is monitored, the AI may be governed, but the full supervisory chain is still missing.

## 3. How it's solved today

Today the compliance officer pieces together a transaction explorer or surveillance alert, an agent log, a risk-policy record, and the internal evidence of who approved the workflow. The systems use different identifiers and preserve different slices of the event. A Travel Rule record may explain originator and beneficiary data without showing why the agent initiated the transfer; an agent trace may preserve a decision without proving what actually settled; a FINRA supervisory checkpoint may exist as a manual sign-off detached from both. When a regulator asks for the story, the firm reconciles these fragments by hand and hopes the timestamps, identities, and thresholds line up.

## 4. The differential angle

The non-obvious value is the combined evidence schema. A single well-formed record can satisfy overlapping pieces of MiCA Travel Rule, EU AI Act record-keeping, and FINRA supervision without pretending the frameworks are identical. Every transaction and every regulator question deepens the firm's evidence corpus: which fields were requested, which interpretation was accepted, and where a gap appeared. A competitor entering later does not merely need connectors; it needs the accumulated mapping between agent context, on-chain fact, and supervisory expectation. Legacy trade-surveillance vendors face a model mismatch because their core event begins with a human or centralized venue, not an autonomous decision trace.

## 5. Who pays, and why

The buyer is the compliance officer at a Crypto Asset Service Provider or broker-dealer that allows autonomous agents to initiate on-chain activity. This is a named, regulated owner with an existing compliance and surveillance budget, not an innovation team searching for a use case. The buyer is the operator accountable for this workflow at an organization outside the dominant vendor ecosystems. Those figures are market context, not a pricing prescription; the product's value must be set against the regulated exposure and volume of the buyer it actually serves.

**Buyer psychology:** the buyer wants autonomy to remain defensible. They are not looking for an AI story; they want to know that every machine-initiated transfer can be explained with the same seriousness as a supervised human action. The product earns trust by preserving ambiguity and exceptions, not by making every record look compliant.

## 6. Domain constraints & messy reality

Supervisory documentation is high-liability output. A joined record can still be wrong if an agent identity is shared, a trace is incomplete, a transaction is replaced, or a rule is mapped too confidently across jurisdictions. The EU and U.S. frameworks do not collapse into one checklist, and a record that helps satisfy one obligation may be insufficient for another. The current buyer population is also narrow: only a subset of regulated firms is running autonomous on-chain agents at material volume. The product must handle threshold changes, partial traces, manual intervention, chain reorganization, delayed settlement, and decisions whose reasoning contains sensitive or privileged material. Immutable storage can preserve a bad record just as faithfully as a good one.

## 7. What "working" looks like

The product is working when a compliance officer can start from an AI-initiated transaction and retrieve one attributable chronology: agent identity, decision context, applicable risk threshold, approvals or interventions, originator and beneficiary evidence, final on-chain result, and the supervisory checkpoints relevant to the firm. The same underlying facts should be reusable across frameworks without erasing their differences. Success means fewer manual reconciliations, fewer missing links during examination, and a growing body of precedent the firm can use when the next regulator question arrives. If the output is a generic compliance report detached from the actual transaction and trace, it is not working.

## 8. Adjacent variants

The same evidence model points toward neighboring markets. **Vendorprov** attaches governance evidence to the acting vendor or agent, extending accountability beyond a single transaction. **Concierto** explores confidence-gated audit for similarly regulated decisions. **Agentledger** treats the agent's attributable activity as the foundational record, while **Postern** sits near the lineage and control problem. The shared opportunity is not a bundle of compliance features; it is making the actor, decision, and consequential event legible as one chain.

## 9. Open questions to resolve before you build

- **The first jurisdiction.** Decide whether the initial product proves value inside one framework and buyer type or attempts a cross-jurisdiction record from the start. The breadth of the promise changes the liability and evidence burden.
- **The canonical event.** Define which identity, trace, transaction, approval, and policy facts must be joined, and how the system represents a missing or contradictory link without inventing certainty.
- **Regulatory interpretation.** Determine who owns the mapping from evidence fields to each framework, how changes are reviewed, and how the product distinguishes helpful documentation from a claim of compliance.
- **The threshold model.** Establish which agent actions require full preservation or human review, who can configure that boundary, and how a change remains attributable over time.
- **Sensitive reasoning.** Decide how much of an agent's trace can be retained, who can see it, and how privileged, personal, or security-sensitive material is handled without breaking the supervisory chain.
- **Buyer maturity.** Validate how many CASPs and broker-dealers are operating autonomous on-chain agents today, at what volume, and whether the pain is acute enough before the category broadens.

## 10. How to use this with your AI

This is a direction brief, not a build spec or a compliance determination. When you take it to your AI assistant, do not let it jump straight to architecture. First have it restate the compliance buyer, the split evidence problem, and the limits of a unified record. Then work through the open questions in section 9 — choose the first jurisdiction, canonical event, interpretation owner, and trace boundary before any code or schema. The value here is the opportunity and the combined evidence model; the build and regulatory judgments are yours to own.
