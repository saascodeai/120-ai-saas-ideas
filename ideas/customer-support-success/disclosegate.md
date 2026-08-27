---
name: "Disclosegate"
slug: "disclosegate"
category: "Customer Support & Success"
tags:
  - "customer-support"
  - "customer-success"
buyer:
  name: "ops or compliance owner at a 100-1000 FTE EU company that runs a customer-facing AI support bot"
why_now: "The EU AI Act's customer-facing AI-disclosure obligations apply from August 2, 2026 with no grace period, and the Commission's draft Article 50 guidelines are already circulating - the rules are firming up in public, in real time"
market_signal:
  summary: "EU AI Act disclosure obligations apply Aug 2, 2026 with no grace period; draft Commission Article 50 guidelines circulating"
  source: "Bird & Bird (the cited source)"
  date: "2026-08-02"
price_band: "$299–$1,500/month"
canonical_url: "https://saascode.ai/genesis/disclosegate"
---

# Disclosegate

> A deployer-side compliance mode any mid-market company can flip on over its existing customer-facing AI support bot: it forces AI disclosure at first contact, captures human-oversight records, and writes immutable, hash-chained decision logs.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/disclosegate)

## 1. The opportunity

Thousands of mid-market EU companies bought a customer-facing AI support bot off the shelf and switched it on. On August 2, 2026 a set of EU AI Act obligations lands - and it lands on the company running the bot as the *deployer*, not on the vendor that sold it. The bot must disclose that it is an AI at first contact, the company must be able to demonstrate human oversight of it, and it must hold an auditable, retained log of the bot's decisions. The person who owns that liability - an ops or compliance lead at a 100-1000 FTE company - did not build the bot, cannot easily rebuild it, and now carries an obligation it was never designed to meet. The smallest of these companies feel it worst: they have the same legal exposure as a large enterprise but none of the in-house AI-governance function to absorb it. The opening is not another bot - it is a compliance layer that sits *over* the bot they already pay for, so the answer to "make this compliant" is one toggle instead of a rip-and-replace.

## 2. Why now

This becomes urgent on a hard, named date, and the reason it is buildable now is the same reason it is about to be needed.

**The deadline (the unlock).** The EU AI Act's customer-facing AI-disclosure obligations apply from August 2, 2026 with no grace period, and the Commission's draft Article 50 guidelines are already circulating - the rules are firming up in public, in real time. (Source: Bird & Bird, the cited source - confirmed.) A narrow grandfathering exists only for one slice - generative AI placed on the market before that date gets until December 2, 2026 - but the core disclosure duties switch on for everyone on August 2 with nothing phased in. (Source: the cited source - confirmed.) The exposure is not theoretical: the penalty tier is confirmed at the higher of EUR 15 million or 3% of global turnover. (Source: the cited source - confirmed.)

**Adoption has run ahead of governance.** Mid-market AI adoption has sprinted while the governance scaffolding has not: the cited gap is roughly 91% adoption against 12% with a real governance framework in place. That is a large population of companies that already depend on a bot and have no structured way to make it compliant - the precondition for a one-toggle retrofit to matter. (Qualitative market signal; treat the figures as directional, not audited.)

**The substrate is off-the-shelf.** Reliable, auditable interaction-logging is no longer a research project - mature, verified logging and observability tooling exists to build the immutable record on, which is what turns "capture an immutable decision log" from a multi-quarter platform problem into an integration problem. (Which specific substrate is a decision, not a given - see section 9.)

The window is the point. Enforcement has not started and the guidelines are still draft, so the obligation is not yet biting - which is precisely why it is open now and will not stay open. Companies will go looking the moment the date is real to them.

## 3. How it's solved today

Right now, for most mid-market deployers, it is not solved at all - it is a worry on a slide. Where a company has tried, the compliance owner is stitching it together by hand: someone manually adds a line of bot copy that says "you are chatting with an AI" (if anyone remembered), oversight is an unwritten assumption that a human is watching the queue, and the "log" is whatever the bot platform happens to retain by default - rarely immutable, rarely framed to a specific obligation, rarely retained for the required period. The AI-inventory and oversight-procedure documentation the deployer is supposed to hold either does not exist or lives in a half-finished spreadsheet. None of this is wired to the actual articles, so when the question becomes "show me", there is nothing coherent to show. This is the manual reality any product here replaces - and it is why the pain is concrete and dated, not hypothetical.

## 4. The differential angle

The non-obvious insight: **the durable value is not the toggle - it is the mapping of live interaction events to the specific EU AI Act articles they satisfy, kept current as the guidance evolves, plus the immutable log that becomes the company's defense file.** Anyone can put a disclosure banner on a bot. The hard, compounding part is the article mapping and the hash-chained record underneath it: knowing which real interaction event proves which obligation, and producing a tamper-evident trail a regulator would accept. Re-implementing that mapping and that hash-chain is the work; the toggle UX is not. As the Commission's draft guidelines firm up, a product that keeps the mapping current turns a moving regulatory target into a maintained service - and a deployer who has a clean, accepted defense file does not go shopping for a replacement.

The structural wedge is the deployer-versus-provider split. The obligations fall on the *customer* running the bot, not on the bot vendor - and vendors have weak incentive to take on their customers' deployer liability. The enterprise has an in-house governance function; the bot vendor has every reason to stay on its own provider-side obligations. The 100-1000 FTE deployer in the middle is exposed and unserved, and per the signal no mid-market deployer-mode product was found. That gap is the wedge.

## 5. Who pays, and why

The buyer is the ops or compliance owner at a 100-1000 FTE EU company that runs a customer-facing AI support bot - the person who personally carries the deployer liability and will be the one asked to "show me" if a regulator comes. They did not build the bot and cannot easily rebuild it, so a layer they can flip on over the existing bot is exactly the shape of help they need. The willingness-to-pay anchor is unusually legible for a brand-new category: the downside they are buying down is a penalty of up to EUR 15 million or 3% of global turnover (Source: the cited source - confirmed), against which a compliance tool is cheap. Because no mid-market deployer-mode product exists yet, there is no observed market price to point at - which means there is no fixed model to copy and pricing is genuinely yours to set against the exposure you remove and the value you deliver. (Note the trap: verified logging/observability tools in this space publish their own subscription prices - that is *your* tooling cost, not the buyer's price, and the two should never be conflated.)

**Buyer psychology:** this is a "sell to the person holding the liability" buyer. They are not shopping for AI features - they are trying to make a dated, named legal obligation stop being their personal problem, without tearing out a bot the business already depends on. Speak to the deadline, to the penalty, and to "keep your bot, become compliant" - not to the technology.

## 6. Domain constraints & messy reality

This lives on top of a live regulation, and the realities are non-negotiable:

- **The articles are the spec, and the spec is still moving.** The obligations are defined by the EU AI Act and clarified by Commission guidelines that are still in draft. A naive build maps to today's wording and rots; the real product treats the article mapping as something it must keep current as the guidance firms up. Getting the mapping wrong is not a cosmetic bug - it is the difference between a valid defense file and a worthless one.
- **Immutability has to be real.** A log that can be edited after the fact is not evidence. The record has to be genuinely tamper-evident (the idea names hash-chaining) and retained for the required period - and it has to stay that way under operational pressure, not just on the demo.
- **You sit over someone else's bot.** The whole proposition is retrofitting an existing, third-party customer-facing bot you do not control. Disclosure has to fire at genuine first contact across whatever channels the bot runs on; oversight capture has to reflect how a human actually intervenes in that specific deployment. The happy path assumes one tidy bot; the real world is a bot wired into a help desk, a website widget, and a messaging channel, each slightly different.
- **The messy edges:** the conversation that starts mid-thread with no clean "first contact", the channel where injecting a disclosure is awkward, the human-oversight step that exists in theory but not in the actual workflow, the bot vendor that changes its integration surface underneath you. A product that only handles the clean case does not survive contact with a real support operation.
- **Trust and proof are load-bearing.** The buyer is buying a defense file. If it would not stand up when a regulator asks, it is worse than nothing - it is false confidence on a EUR 15M downside. Reliability and defensibility matter more here than interface polish.

## 7. What "working" looks like

The product is succeeding when a deployer can flip it on over an existing bot and, in minutes, have that bot disclosing itself at first contact, have human-oversight records being captured as interventions happen, and have an immutable, hash-chained decision log accumulating - plus the AI-inventory and oversight-procedure documentation generated and on hand. Concretely: a bot that was non-compliant on Monday is a documented, disclosed, auditable one by Friday, and if a regulator asks "show me", the answer is a coherent, tamper-evident file rather than a scramble. If the disclosure does not reliably fire, or the log would not hold up as evidence, it is not working - however clean the toggle looks.

## 8. Adjacent variants

The same core - map live interaction events to specific obligations and write the immutable record underneath - points at neighboring opportunities. Adjacent directions include:
- **Compliance-answer tooling** in the same regulated-AI space (the neighbor idea ComplyAnswer sits here) - serving the buyer's broader "answer the regulator" need rather than only the disclosure toggle.
- **Disclosure scanning** (the neighbor idea Article50Scan) - the detection side of the same obligation: finding where a company's AI surfaces are missing disclosure, as a front door to the enforcement layer.
- **Article-mapping as a primitive** (the ancestor idea Gatekeeper) - the EU AI Act event-to-article mapping treated as a reusable foundation other compliance workflows build on.
- **The audit-trail side** (the same-run sibling Ledgerclause) - the immutable, defensible record as its own product surface for adjacent compliance evidence needs.

The core stays - article-mapping plus the immutable record as the compounding asset; the obligation, the channel, or the buyer sub-segment changes.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product. How you answer them is most of the actual work - and they are yours.

- **Where the immutable log lives.** The brief calls for a tamper-evident, hash-chained, retained record - but which logging or observability substrate you build it on, whether you self-host it, and how you guarantee immutability under load are all open technical decisions with real cost and lock-in consequences. Several verified options exist; choosing among them (and what you own versus integrate) is yours to validate, not a given.
- **How the article mapping is built and kept current.** This is the moat, and it has to be constructed: how you map each real interaction event to the specific obligation it satisfies, and - harder - how you keep that mapping correct as the Commission's draft guidelines firm up and change. Design how it stays fresh, because a stale mapping is a worthless defense file.
- **How you sit over a bot you do not control.** Disclosure has to fire at genuine first contact and oversight has to be captured across whatever channels and platforms the existing bot runs on. Which bot platforms and channels you support first, how you inject disclosure where it is awkward, and how you stay resilient when a vendor changes its surface underneath you - all yours to scope.
- **What "human oversight" actually means in capture.** Article-level oversight is a legal concept; turning it into a record means deciding what counts as a human-oversight event in a real support workflow, how you capture it without forcing the buyer to re-engineer their queue, and where automated capture ends and an explicit human step begins.
- **Where you start.** One bot platform, one channel, one jurisdiction's reading of the obligation is the sane beachhead - but which one, and how you expand (by platform? by channel? by obligation?), shapes the whole product. Pick the slice with the most exposed buyers and the cleanest path to a defensible record.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not let it jump straight to architecture or to picking a logging vendor. First have it restate the buyer - the deployer holding the liability - and their pain in its own words. Then work through the open questions in section 9: make your assumptions explicit and decide each one deliberately - especially what the immutable log is built on and how the article mapping stays current - before any code or schema. The value here is the opportunity and the angle; the build is yours to own, and the decisions you make against these open questions are what make it yours and not a clone.
