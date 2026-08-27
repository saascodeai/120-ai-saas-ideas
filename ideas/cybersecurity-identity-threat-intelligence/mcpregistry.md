---
name: "Mcpregistry"
slug: "mcpregistry"
category: "Cybersecurity, Identity & Threat Intelligence"
tags:
  - "cybersecurity"
  - "identity"
  - "threat-intelligence"
buyer:
  name: "platform that runs MCP-based agent orchestration -- the security or platform-engineering owner inside a tool like an"
why_now: "A March 2026 Cloud Security Alliance report documented the trust gap between delegating agents -- zero verification of what one agent hands to another"
market_signal:
  summary: "Cloud Security Alliance report on the agent-delegation trust gap (March 2026)"
  source: "Cloud Security Alliance"
  date: "2026-03"
price_band: "$99–$4,999/month"
canonical_url: "https://saascode.ai/genesis/mcpregistry"
---

# Mcpregistry

> A signed trust registry for the MCP-server ecosystem: each server is detonated in a sandbox, its real capability usage is traced, an attestation is signed and anchored, and the whole thing is exposed as a queryable risk API for the platforms running AI agents.

[View the live Genesis record on saascode.ai](https://saascode.ai/genesis/mcpregistry)

## 1. The opportunity

AI-agent platforms are racing to let their users install third-party MCP servers, and each of those servers is somebody else's code wired into an agent that can read files, reach networks, and act on a user's behalf. The platform that hosts them carries the blame when one turns out to be hostile, yet today it has no way to answer the only question that matters before an install -- is this server safe to run in production? -- except by reading the source by hand, every release, for every server. There is no agreed-on trust source the way there is for signed packages or container images, so the risk sits unmanaged at the layer that is growing fastest. The opening is to be that trust source: a registry that verifies behavior, signs a verdict, and hands platforms a single API call instead of an open-ended code review.

The buyer here is a platform, not a developer. They are not being sold a scanner to add to a pile of scanners -- they are being sold the ability to tell their own users "this is safe to install" and stand behind it. That is a reputational guarantee, and platforms pay for the infrastructure that lets them make one.

## 2. Why now

This became buildable only in the last year, and several things converged at once.

**MCP became a platform primitive.** The protocol crossed from a curiosity into infrastructure that agent platforms build on -- and the moment a thing becomes infrastructure is the moment its supply chain needs a trust layer. The need did not exist at toy scale; it exists now because real platforms are exposing real install surfaces.

**The gap got named out loud.** A March 2026 Cloud Security Alliance report documented the trust gap between delegating agents -- zero verification of what one agent hands to another. (Source: Cloud Security Alliance -- strong.) In the same window, three independent Show HN projects appeared within weeks of each other attacking MCP server trust from different directions -- the kind of simultaneous, uncoordinated effort that signals a real hole rather than one team's hunch.

**The substrate is now off-the-shelf.** A public keyless-signing transparency log runs as a free service with a published reliability target and a REST API, so an immutable, publicly verifiable attestation record does not have to be invented. (Source: Sigstore Rekor public instance -- confirmed.) Sandbox-detonation compute is available at published per-second pricing with a free starting tier, so running untrusted code in isolation is a metered utility rather than a research project. (Source: E2B pricing -- confirmed.) And critically, no live MCP-specific trust registry or attestation product exists today -- the closest open-source effort lists MCP attestation as a feature but is alpha and not productized as a registry. (Source: Market research -- confirmed; AIM, Apache-2.0 -- moderate.) The gap is real, named, and currently unoccupied.

The window matters because primitives get their canonical trust source early, and usually only once. Whoever becomes the place platforms query first accumulates the behavioral data and the contracts before the category settles.

## 3. How it's solved today

Right now a platform that wants to vet an MCP server has bad options. It reads the source by hand -- which does not scale past a handful of servers and goes stale on every release. Or it leans on a listing site or directory, which tells you a server exists and is popular but not whether it is safe. Or it runs a generic open-source code scanner, which catches known static patterns but says nothing about what the server actually does when it runs -- the capability it reaches for, the network it calls, the file it touches. None of these produce a signed, queryable verdict the platform can wire into an install flow and stand behind. So in practice the trust decision is either skipped, pushed onto the end user, or done manually and incompletely -- which is exactly the unmanaged risk this replaces.

## 4. The differential angle

The non-obvious insight is that the durable value is not the scan -- it is being the *registry*. A first mover that anchors its attestations in a public, immutable transparency log can become the canonical trust source for the ecosystem the way keyless signing became canonical for package provenance: not because it is the only one technically possible, but because everyone ends up pointing at the same place. That position is a public-good moat -- it compounds with adoption and is awkward to displace once platforms have wired it into their install path.

Underneath that sits a second, harder-to-copy edge: behavioral capability tracing rather than static code scanning. Knowing what a server *does* at runtime -- the permissions it actually exercises, the calls it actually makes -- is a different and deeper signal than reading what its code says, and it accrues as a dataset over every server and every release. A competitor can copy a scanner overnight; reproducing an accumulated behavioral record of the whole ecosystem is much slower. Layer sticky B2B platform contracts on top and the position gets defensible from three directions at once. The wedge is that no one occupies it yet.

## 5. Who pays, and why

The buyer is the platform that runs MCP-based agent orchestration -- the security or platform-engineering owner inside a tool whose users install third-party MCP servers and who is on the hook when one is hostile. This is a B2B platform contract, not a per-developer purchase, and it lands against an existing security and supply-chain budget rather than a new line nobody owns. The willingness-to-pay logic is the same one that funds image scanning and signed-artifact tooling: a platform pays for the infrastructure that lets it make a safety guarantee to its own users.

The source quotes a price band as a market reference; treat it as exactly that -- a reference point, not a model. Your pricing is yours to set against the size of the platform you land, the criticality of the install flow you sit in, and the value of the guarantee you let them make. Anchor on the value of "we can tell our users this is safe," not on a tier table.

**Buyer psychology:** this is a buyer who fears a headline. They do not want a dashboard -- they want to never be the platform that shipped the malicious MCP server that exfiltrated a customer's repo. Sell to that fear and to the guarantee that quiets it: a verdict they can stand behind, an audit trail they can point to, and a trust source that is not their own under-resourced security team reading code by hand.

## 6. Domain constraints & messy reality

This is security infrastructure, and the realities are unforgiving:

- **You are running untrusted, possibly hostile code.** Detonation has to assume the server under test is adversarial -- the isolation, resource limits, and blast-radius containment are the product, not an implementation detail. A weak sandbox is not a bug, it is a breach.
- **Behavioral coverage is earned, not assumed.** Tracing what a server does means exercising it, and a server can behave differently under test than in the wild -- dormant paths, environment-gated behavior, time-bomb logic. A naive build that equates "clean in the sandbox" with "safe" will eventually sign something it should not have.
- **A signed verdict carries weight you have to honor.** Once a platform installs on the strength of your attestation, a wrong verdict has real consequences for their users and your standing as the trust source. Reliability and conservatism matter more here than in a low-stakes tool.
- **The platform-owner shadow is real.** The single largest risk is that the MCP steward or a major registry ships official signing and attestation and absorbs this category from above. (Source: hunter red flags.) That is not a reason not to build -- it is a reason to move early, get embedded, and accumulate the behavioral data and contracts that an official-but-late entrant would not have. Build assuming you have a head start, not a monopoly.
- **Some of the substrate is unverified at the edges.** The signing log and the detonation compute are confirmed; some adjacent service assumptions are not yet validated in context. (Source: hunter red flags.) Treat every external dependency as something to confirm against its own SLA before you depend on it.

## 7. What "working" looks like

The product is succeeding when a platform stops reading MCP server source by hand and instead makes one API call before an install -- and trusts the answer enough to gate on it. Concretely: a publisher self-registers a server, the registry detonates it, traces its real capability usage, signs an attestation, anchors it in a public log, and exposes a verdict the platform can query in its install flow. It is working when platforms wire that query into the path that decides what their users can install, when the behavioral record is deep enough that the verdicts are trusted, and when a platform would feel exposed turning it off. If platforms still feel they have to read the code themselves, it is not working -- however clean the registry looks.

## 8. Adjacent variants

The same core -- detonate untrusted code, trace what it really does, sign a verdict, expose it as a queryable trust API -- points at neighboring markets. Adjacent directions include:
- **Detonator** is the parent primitive: the sandbox-detonation engine itself, useful beyond MCP wherever untrusted code has to be run and characterized safely.
- **Bastion** is a sibling in the same trust-and-isolation family, applying related verification to a different surface.
- **Promptbastion** guards a different agent-attack surface -- the prompt and instruction layer rather than the server supply chain.
- **Nhipost** works the non-human-identity governance angle, the question of what an agent or machine identity is allowed to be and do.

The core stays -- behavioral verification as the compounding asset; the surface being verified and the buyer's exact shape change. Each is a different beachhead off the same engine.

## 9. Open questions to resolve before you build

These are the decisions that turn this direction into a product, and answering them is most of the real work. They are yours.

- **Detonation depth versus speed.** How thoroughly do you exercise a server to trust the trace -- and how do you handle behavior that only appears under conditions your sandbox does not reproduce? Where you draw the line between "clean enough to sign" and "needs deeper analysis" is a core design call with reputational consequences. The compute and sandbox technology to use is itself an open decision, not a given.
- **What an attestation actually asserts.** A signed verdict is only as good as what it claims. Decide precisely what you are attesting -- behavior observed, capabilities exercised, a risk score, a point-in-time snapshot -- and how you express uncertainty, so platforms know exactly what your signature does and does not promise.
- **The transparency-log dependency.** Anchoring in a public immutable log is the obvious path to canonical-trust-source status, but whether you depend on the public instance, run your own, or design for both is a decision with availability and trust implications. Validate it against its real SLA before you build on it.
- **How the behavioral dataset accumulates and stays fresh.** The compounding edge is real but it has to be engineered: how you re-detonate on new releases, how you keep verdicts current as servers change, and how you turn the trace history into a signal platforms actually rely on. This is the moat -- design how it grows.
- **Surviving the platform owner.** Assume an official attestation effort could appear. What is your defensible position if it does -- depth of behavioral data, breadth of coverage, embeddedness in platform install flows -- and how do you get there fast enough to matter? Decide your wedge against absorption before you write code, not after.
- **Where you start.** One platform, one class of MCP servers, one verdict that one buyer will gate on is the sane beachhead. Which platform, which server class, and which verdict shapes the whole product. Pick the slice where the fear is sharpest and the trust decision is most clearly missing today.

## 10. How to use this with your AI

This is a direction brief, not a build spec. When you take it to your AI assistant, do not let it jump straight to architecture, a tool list, or a schema. First have it restate, in its own words, the buyer -- the platform on the hook for a hostile install -- and the pain you are removing. Then work through the open questions in section 9 deliberately, making each assumption explicit and deciding it on purpose, before any code. The value here is the opportunity and the angle; the technology choices, the detonation design, and the trust model are yours to own, and the decisions you make against these open questions are what make the result yours and not a clone.
