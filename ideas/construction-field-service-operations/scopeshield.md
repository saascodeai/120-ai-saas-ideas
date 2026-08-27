---
name: "ScopeShield"
slug: "scopeshield"
category: "Construction & Field Service Operations"
tags:
  - "construction"
  - "field-service"
buyer:
  name: "owner or office lead of an SMB subcontractor (roughly 10-100 employees)"
why_now: "On June 3 2026, Superlegal launched an AI contract-review service aimed squarely at construction, partnered with a major contractor trade association (AGC), and positioned it explicitly on the general-contractor / prime side"
market_signal:
  summary: "Superlegal launched an AI construction-contract review service with an AGC trade-association partnership, positioned explicitly GC/prime-side; the sub-receiving-a-contract side is unclaimed"
  source: "Markets Insider press release (June 3 2026)"
  date: "2026-06-03"
price_band: "$49–$99/month"
canonical_url: "https://saascode.ai/genesis/scopeshield"
---

# ScopeShield

> An AI contract-and-scope review tool for SMB subcontractors: photograph or upload a GC's subcontract and get a one-page plain-language risk score with flagged clauses and scripted redline-request questions before you sign.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/scopeshield)

## 1. The opportunity

A subcontractor lives or dies by contracts they did not write. The general contractor hands over a subcontract -- often a few days before the job starts, often as a PDF or a printout -- and the sub signs it, because the work is already promised and there is no lawyer on retainer to read it first. Inside that document the GC has quietly moved its own risk downhill: pay-when-paid clauses that make the sub's payment contingent on the owner paying the GC, no-damage-for-delay terms that strip the sub of recourse when the schedule slips, unlimited indemnity, retainage traps, and lien-waivers signed away on progress payments. None of it is visible as a threat at the moment of signing; it surfaces months later as an unpaid invoice or a delay claim the sub has no standing to fight.

The smallest subcontractors carry this worst. A large sub may have counsel or a contracts manager; a 10-100 employee shop has the owner signing on a clipboard between site visits. The opening is a tool that reads the subcontract before the sub commits -- flags the dangerous clauses in plain language, scores the overall risk on a single page, and hands back the exact redline questions to send to the GC -- all from a photo or an upload, asked by voice. The buyer is not being sold legal software; they are being sold the confidence to not sign something that will cost them.

## 2. Why now

The window opened with a specific, days-old market event. On June 3 2026, Superlegal launched an AI contract-review service aimed squarely at construction, partnered with a major contractor trade association (AGC), and positioned it explicitly on the general-contractor / prime side -- reviewing prime agreements, subcontractor agreements, and construction-management contracts on behalf of the party issuing them. (Source: Markets Insider press release, June 3 2026 -- confirmed.) That launch did two things at once: it validated that construction contract review is a real, fundable AI category, and it drew its line on the GC side -- leaving the complementary side, the subcontractor *receiving* a contract, explicitly unclaimed as a stated buyer.

The pricing line is just as telling. Superlegal's published plans start at $999/mo and run to $3,499/mo, billed annually, working out to roughly $117-$167 per contract at the cheapest tier. (Source: Superlegal published pricing, the cited source -- confirmed.) That is priced for a firm with a steady volume of contracts and a budget to match -- not for the small sub who needs to check one subcontract today. The general-purpose review tools (Spellbook, LegalOn) are not construction-sub-specific, and a scan turned up no instant, affordable, sub-side construction subcontract risk tool. (Source: competitor scan -- strong.) The category has just formed, the money has just arrived, and the most underserved seat at the table -- the sub holding a contract someone else wrote -- has no product pointed at it yet.

## 3. How it's solved today

For the small sub, the honest answer is: it mostly is not solved. The owner reads the subcontract themselves if there is time, skims it if there is not, and signs it because the GC relationship and the work matter more than the fine print in the moment. Sometimes a contract goes to an attorney -- but at a few hundred dollars a review and a multi-day turnaround, that only happens for the largest jobs, and the sub eats the per-contract cost and the delay. The institutional knowledge of which clauses are dangerous, and how a given state treats lien waivers and pay-when-paid, lives in the owner's scar tissue from past jobs that went wrong, if it lives anywhere. The result is that the riskiest contracts get the least review, and the cost of a missed clause shows up as a write-off long after anyone could have negotiated it.

## 4. The differential angle

The non-obvious insight: the durable value here is not the contract-reading feature -- a general LLM can flag a scary clause on day one. The compounding asset is the **construction-clause risk taxonomy plus a state-by-state lien-law corpus** sitting underneath the review. Lien law, retainage rules, and the enforceability of pay-when-paid and no-damage-for-delay clauses are *jurisdiction-specific* -- what is a dangerous-but-legal clause in one state is unenforceable in another -- so the value is in mapping the contract to the law of the place the work happens. Every reviewed contract sharpens the taxonomy; the corpus is what lets the tool tell a sub not just "this clause is bad" but "this clause is bad *and here, it is or is not enforceable*." A generalist contract-review tool cannot match that depth without building the same construction-and-lien-law corpus from scratch.

The second edge is distribution. The incumbent reached the GC side through a contractor trade association; the sub side has its own trade guilds and associations, and that channel is the analog wedge into a fragmented, hard-to-reach SMB base. And the incumbent has a structural reason not to follow: it sells to the party *issuing* the contract, so a sub-side mode that helps the receiving party push back is a channel conflict with its own buyer. The wedge is the seat the incumbent's business model makes awkward for it to take.

## 5. Who pays & why

The buyer is the owner or office lead of an SMB subcontractor -- a 10-100 employee shop -- who personally signs the GC's subcontracts and personally absorbs the loss when a buried clause turns a profitable job into an unpaid one. There is no in-house counsel and no standing legal budget, which is exactly why the review does not happen today and why a low-friction, per-contract tool fits where a law firm does not. The willingness-to-pay signal is legible: the cheapest reviewed alternative in the category lands around $117 per contract and is built for the other side of the table, while a sub-side advisory tool can sit well below that per-contract price. A market-reference figure observed in this space is around $39 per contract -- treat that as a reference point, not a fixed model; your pricing is yours to set against the value you deliver, and a per-contract or subscription shape is one of the decisions you own.

**Buyer psychology:** this is a fear-and-leverage buyer, not a features buyer. They are not buying "AI contract analysis" -- they are buying the nerve to send a redline request to a GC they do not want to annoy, backed by a plain-language reason they can stand behind. Speak to the contract that cost them last year and to the specific clauses that did it, not to the technology. The product wins when it turns "I have a bad feeling about this contract" into "here are the three clauses to push back on, and here is the email to send."

## 6. Domain constraints & messy reality

This idea lives against a hard legal boundary and a messy document reality:

- **The unauthorized-practice-of-law line is the central constraint.** The tool gives advisory risk triage, not a legal opinion, and that distinction shapes the entire product -- the language it uses, the disclaimers it carries, and how far the advice can go. It is what makes the product legally distinct from a law firm and viable without attorney sign-off; it is also a real ceiling on depth that has to be designed around, not wished away.
- **Jurisdiction is the whole game.** Lien law and clause enforceability vary state by state, so coverage is earned state-by-state, not all at once. A naive build assumes one body of law; the real world is fifty, each with its own treatment of the same clause.
- **The document is rarely clean.** A photographed subcontract is skewed, partial, or a scan of a scan; the dangerous term may be in an incorporated exhibit or a referenced prime agreement the sub never received; a flow-down clause may import obligations from a document not in hand. A tool that only reads a tidy PDF will miss the risk that lives in the attachments.
- **Trust is load-bearing in both directions.** A false sense of safety -- telling a sub a contract is fine when a buried exhibit is not -- is worse than no tool, and an over-cautious tool that flags everything trains the user to ignore it. Calibration is a feature, and the failure modes have real money attached.

## 7. What "working" looks like

The product is working when a sub, holding a subcontract they would otherwise have signed unread, can photograph it, get back a one-page risk score with the genuinely dangerous clauses surfaced in plain language, and send the GC a scripted redline request -- in minutes, before signing. Concretely: the clauses flagged are the ones that actually matter for that state, the plain-language explanation is something the owner can repeat to the GC without a lawyer, and the redline questions are specific enough to act on. Over time, it is working when the taxonomy and lien-law corpus are deep enough that the tool catches jurisdiction-specific traps a general tool would miss, and when subs come back for the next contract because the last review saved them a fight. If it only restates the contract or flags everything equally, it is not working -- however polished the one-pager looks.

## 8. Adjacent variants

The same foundation -- construction-clause and lien-law intelligence underneath a fast, sub-facing workflow -- points at neighboring opportunities on the same buyer. Adjacent directions include:
- **The deviation-pricing companion.** A sibling tool for the same subcontractor sits on the other end of the job: where ScopeShield protects the scope at signing, the companion prices the deviations from that scope as they happen on site -- the change-order and claims side of the same defensive posture. One protects the contract, the other defends against drift from it.
- **Other jobsite-ops workflows on the same relationship.** Once a sub trusts you to read their contracts, the adjacent SMB-subcontractor and field-service workflows -- intake, documentation, the operational paperwork around a job -- can plug into the same relationship and, where relevant, the same risk-and-compliance foundation.

The core stays the same -- construction-and-lien-law intelligence as the compounding asset; the workflow and the moment in the job change.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work -- and they are yours.

- **The advisory / legal-advice boundary.** Where exactly does triage end and legal advice begin, and how do you keep the product confidently on the advisory side -- in its language, its disclaimers, and its scope? This is the constraint that defines the whole product and it is a decision with legal weight; settle it before you design the output.
- **Jurisdiction coverage and the lien-law corpus.** Which states do you cover first, how do you source and keep current the lien-law and enforceability rules per state, and how do you handle a contract for a state you have not built out yet? The corpus is the moat -- design how it accumulates and how it stays fresh as laws change.
- **The messy-document reality.** How much do you trust extraction from a skewed photo or a partial scan, and what do you do about the risk that lives in unreceived exhibits and flow-down clauses? Decide where you require the full document, where you warn that you are reading a fragment, and where human confirmation is mandatory.
- **Calibration of what to flag.** How do you tune the line between catching the genuinely dangerous clauses and crying wolf on every term? The product's trust depends on this -- decide how you measure it and how you keep it honest as the taxonomy grows.
- **Distribution and the channel.** Trade-guild and association distribution is the natural analog to how the incumbent reached the GC side -- but which associations, and how you earn that channel, is yours to source and validate. And the incumbent could ship a sub-side mode despite its channel conflict; decide what your durable edge is when it does.
- **Where you start.** One trade, one state, one common contract shape is the sane beachhead -- but which trade, which state, and which clauses are the most painful and the most jurisdiction-clear shapes the whole product. Pick the slice with the most pain and the cleanest law.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not let it jump straight to architecture, schemas, or model choices. First have it restate, in its own words, who the buyer is -- the small subcontractor signing a contract they did not write -- and what their pain actually is. Then work through the open questions in section 9 one at a time: make your assumptions explicit and decide each deliberately, especially the advisory / legal-advice boundary and the jurisdiction strategy, before any code. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
