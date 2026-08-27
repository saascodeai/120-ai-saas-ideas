# 120 SaaS ideas from Genesis

[![ideas invented](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsaascode.ai%2Fapi%2Fgenesis%2Fcount&query=%24.data.bank&suffix=%2B&label=ideas%20invented&color=brightgreen&style=for-the-badge)](https://saascode.ai/genesis)
[![categories](https://img.shields.io/badge/categories-27-6366f1?style=for-the-badge)](https://saascode.ai/genesis)

## 120 AI SaaS Ideas — Free Markdown Briefs for Founders, Developers, and Coding Agents

120 SaaS startup ideas across 27 categories, each one a `.md` brief you can read, clone, or feed straight to your coding agent. Every brief names the buyer, explains why the window is open now, cites a dated and sourced market signal, proposes a price range, and outlines the product to build.

This is a public release from **Genesis**, the invention engine inside [saascode](https://saascode.ai) — the AI SaaS factory that invents, builds, and ships complete software.

Browse the briefs below, or take the whole set at once from `ideas.json`. Each brief links to its live Genesis record, where the sources, connections, and related opportunities keep moving after this snapshot.

## Machine-readable schema

Every idea Markdown file uses the same YAML frontmatter fields and types:

- `name`, `slug`, `category`, `why_now`, `price_band`, and `canonical_url` are strings.
- `tags` is an array of strings.
- `buyer` is an object with a string `name`.
- `market_signal` is an object with string `summary`, `source`, and `date` fields.
- `market_signal.date` uses ISO 8601 at the precision present in the source: `YYYY`, `YYYY-MM`, or `YYYY-MM-DD`.

The same 120 records, including their Markdown bodies and local paths, are available in [`ideas.json`](ideas.json).

## Ideas

### Healthcare & Clinical (5)

- [Fhirhinge](ideas/healthcare-clinical/fhirhinge.md) — A managed, SOC 2 + BAA-grade gateway that gives a clinical AI startup one connected endpoint into the EHRs its customers run, replacing six-to-twelve months of integration plumbing with a monthly subscription.
- [Hipaakit](ideas/healthcare-clinical/hipaakit.md) — An artifact-generating HIPAA Security Rule 2026 compliance kit for solo and small-group US medical practices that auto-produces every mandated document, including the new AI-tool asset inventory.
- [PanelHall](ideas/healthcare-clinical/panelhall.md) — A paid, accredited peer-community and monthly case-conference platform for one clinical specialty cohort at a time, launching with psychiatric nurse practitioners and delivering AI-synthesized case prep, a live faculty case conference, async peer discussion, and ANCC/AAPA CE credits.
- [Shadowmd](ideas/healthcare-clinical/shadowmd.md) — A shadow-AI discovery and governance platform for HIPAA-covered entities that auto-finds the AI tools clinicians actually use and turns that into the asset-inventory artifact the 2026 Security Rule requires.
- [Tracewell](ideas/healthcare-clinical/tracewell.md) — An inference-level audit trail that binds each clinical AI interaction to human identity, model context, policy action, and downstream system effect in a tamper-evident record.

### Real Estate & Property Management (6)

- [DelistGuard](ideas/real-estate-property-management/delistguard.md) — A multi-country EU short-term-rental compliance control plane that verifies each listing against its national registry, injects the registration number into Airbnb, Booking and Vrbo, runs the monthly platform transmissions, and scores every listing's delisting risk.
- [Fairhouse](ideas/real-estate-property-management/fairhouse.md) — A fair-housing compliance monitor that continuously runs a HUD-aligned protected-class test suite against a property manager's deployed AI leasing chatbot, logs every discriminatory response in HUD format, and produces a court-ready remediation packet.
- [FairPriceLedger](ideas/real-estate-property-management/fairpriceledger.md) — A tamper-evident evidence ledger that documents independent rent decisions and turns their inputs, overrides, and rationale into litigation-ready exhibits.
- [Hudvouch](ideas/real-estate-property-management/hudvouch.md) — A HUD Section 8 and LIHTC compliance agent built for the 1-50 unit landlord -- the operator who carries the same audit exposure as an institution with none of the back office to absorb it.
- [Pricetrail](ideas/real-estate-property-management/pricetrail.md) — Rent-optimization software that prices off public comparable data only, leaving a documented audit trail and a defensible market-rate-justification PDF behind every recommendation.
- [TourScreen](ideas/real-estate-property-management/tourscreen.md) — An AI voice line for small property managers that answers their existing number, qualifies inbound renters, books showings, and preserves disclosure and human-review evidence.

### Logistics, Supply Chain & Manufacturing (4)

- [CallConsent](ideas/logistics-supply-chain-manufacturing/callconsent.md) — A runtime-agnostic compliance layer for logistics voice AI that delivers required disclosure, gates non-consented calls, and produces a signed evidence receipt for every conversation.
- [Hailstacks](ideas/logistics-supply-chain-manufacturing/hailstacks.md) — An AI-run freight back-office for solo and small brokerages -- voice handling inbound carrier calls, email handling shipper RFQs, and agentic dispatch tendering and tracking loads -- packaged for the long tail the funded enterprise players have walked away from.
- [Lanecourier](ideas/logistics-supply-chain-manufacturing/lanecourier.md) — A hosted gateway that lets a logistics operator connect their TMS, WMS, and ERP once and expose a single normalized read-and-write endpoint any AI agent can call — with per-action authorization and a signed, replayable audit trail.
- [Recoupfreight](ideas/logistics-supply-chain-manufacturing/recoupfreight.md) — AI-native freight invoice reconciliation that triangulates contracted rate cards, tendered loads and carrier invoices, then files the disputes for you.

### E-commerce, Retail & DTC (4)

- [AgentShelf](ideas/ecommerce-retail-dtc/agentshelf.md) — Catalog-enrichment and agent-readiness SaaS for non-Shopify merchants that generates Schema.org structured data, GS1 attributes, and hosted agent-discovery endpoints, filling the gap an enterprise-floor incumbent leaves open.
- [AISearchProof](ideas/ecommerce-retail-dtc/aisearchproof.md) — Continuous AI-search visibility scoring across ChatGPT, Perplexity, Gemini, Claude, and Google AI Overviews, paired with content fixes tuned to a regulated DTC brand's FDA/FTC constraints.
- [ComplyShelf](ideas/ecommerce-retail-dtc/complyshelf.md) — A Shopify-native compliance hub that unifies COA management, FSMA 204 lot traceability, MoCRA registration, EPR packaging reporting, and retailer label compliance into one embedded app.
- [Midplus](ideas/ecommerce-retail-dtc/midplus.md) — A single Shopify-layered app that gives mid-market merchants B2B tiered pricing, custom order-logic, a multi-brand dashboard, and approval-routed checkout for $249-449/mo instead of jumping to $2,300/mo Plus.

### HR, Payroll & Talent (4)

- [ActorTrail](ideas/hr-payroll-talent/actortrail.md) — A drop-in attribution and audit-trail layer that sits between any AI agent and a mid-market HRIS's write surface, logging who, what, when, why, and on whose authority every change was made.
- [BannerTime](ideas/hr-payroll-talent/bannertime.md) — A certified Ellucian Ethos integration that connects modern time-tracking to Banner payroll for higher-ed institutions, with FERPA-safe student-worker handling and multi-bargaining-unit support.
- [Cohortgap](ideas/hr-payroll-talent/cohortgap.md) — An EU Pay Transparency Directive compliance API and workbench for large EU enterprises on mid-market HRIS (Personio, HiBob, Factorial) that turns any HRIS export into the statutory gap report in each member state's specific format, plus a cohort-anonymized, auditor-ready verification packet.
- [ReclassRush](ideas/hr-payroll-talent/reclassrush.md) — Upload a 1099 contractor roster, score every worker against the DOL two-core-factor test, and walk out with a defensible documentation package and a retroactive-tax-exposure number per worker.

### Legal, Compliance & RegTech (4)

- [Agentmsa](ideas/legal-compliance-regtech/agentmsa.md) — A bilateral AI-agent agreement workspace that compares seller and buyer positions, routes counsel review, and maps selected obligations to runtime evidence.
- [Cohesa](ideas/legal-compliance-regtech/cohesa.md) — A compliance-as-a-dependency library that makes EU AI Act, GDPR, and DORA obligations the default path for enterprise AI agent development, with a hosted dashboard for the compliance officer who has to sign off.
- [Stewardpath](ideas/legal-compliance-regtech/stewardpath.md) — A neutral middleware layer that bolts AI agents onto the audit platforms a Fortune 500 team already runs, instead of asking them to replace a five-year GRC contract.
- [Validora](ideas/legal-compliance-regtech/validora.md) — An OSCAL-first continuous controls monitoring platform for mid-market enterprises stuck in the gap between Vanta's startup tier and RegScale's Fortune-500 tier.

### Customer Support & Success (4)

- [Aegisanswer](ideas/customer-support-success/aegisanswer.md) — AI customer support for solo and small-group medical, dental, and mental-health practices, with a self-serve BAA signup, a fail-closed escalation path, and a HIPAA grievance log built in.
- [ChapterGuard](ideas/customer-support-success/chapterguard.md) — A compliance command center that lets a federated nonprofit's national office collect, review, and retain the annual documentation IRS Rev. Proc. 2026-8 now requires it to keep for every local chapter.
- [Concierto](ideas/customer-support-success/concierto.md) — A confidence-gated AI support concierge for FINRA/SEC/FCA-regulated wealth firms that pre-flights every outbound message against advertising rules and writes the whole reasoning chain to a tamper-evident log.
- [Disclosegate](ideas/customer-support-success/disclosegate.md) — A deployer-side compliance mode any mid-market company can flip on over its existing customer-facing AI support bot: it forces AI disclosure at first contact, captures human-oversight records, and writes immutable, hash-chained decision logs.

### Marketing & Growth (4)

- [Adveritas](ideas/marketing-growth/adveritas.md) — A pre-publish compliance gate that runs an agency's AI ad creative through detection and per-jurisdiction disclosure, then seals a court-admissible audit bundle before the asset goes live.
- [BrandCadence](ideas/marketing-growth/brandcadence.md) — White-labeled agency client reporting delivered as the product itself: a per-client weekly plain-English email plus a private MCP endpoint the client's own AI can query, with the agency owning the brand, the domain, and the conversation.
- [Gravitymark](ideas/marketing-growth/gravitymark.md) — A GEO agent for marketplace listings that crawls AI shopping answers daily, rewrites Amazon, Etsy, and Shopify listings to surface in ChatGPT, Perplexity, Gemini, and Claude, writes the changes back through the marketplace APIs, and reports mention-rate week over week.
- [SpendSteward](ideas/marketing-growth/spendsteward.md) — A multi-client governance gate that sits between client AI agents and ad-platform write-APIs: every campaign edit is approval-gated, every approved write carries a per-client signed receipt, and a spend-anomaly circuit breaker stops the runaway.

### Fintech & Payments (5)

- [Dealquill](ideas/fintech-payments/dealquill.md) — A deal-flow workspace for angels and micro-funds that deduplicates authorized inbound, extracts deck claims with citations, assembles source-linked preparation and memo drafts, and monitors reviewed portfolio signals.
- [Klothon](ideas/fintech-payments/klothon.md) — A multi-party reconciliation workspace for agent-payment marketplaces that links protocol proofs and chain events to facilitator, processor, fee, seller-payout, refund, tax, and accounting records.
- [Polymark](ideas/fintech-payments/polymark.md) — A read-only research workspace that maps prediction-market contracts to portfolio exposures, normalizes prices and resolution terms, and produces attributable divergence alerts without recommending or executing trades.
- [Ppsiforge](ideas/fintech-payments/ppsiforge.md) — An AML/CFT compliance program builder for the new class of GENIUS Act stablecoin issuers that generates the written program, runs the mandatory testing, and outputs FinCEN-ready attestation bundles.
- [Tarn](ideas/fintech-payments/tarn.md) — A multi-tenant payout, escrow, fee-collection, and tax-withholding SDK that marketplace operators drop in to move USDC between buyer-agents and seller-agents, with 1099/1042-S export built in.

### Cybersecurity, Identity & Threat Intelligence (5)

- [CallSeal](ideas/cybersecurity-identity-threat-intelligence/callseal.md) — Call-center deepfake detection and caller-trust scoring that taps inbound audio, returns a sub-500ms trust score, triggers step-up verification, and writes a tamper-evident evidence record aligned to EU AI Act Article 50 for every call.
- [Cmmckit](ideas/cybersecurity-identity-threat-intelligence/cmmckit.md) — A white-label CMMC 2.0 Level 2 evidence kit that lets a solo security consultant run compliance for up to eight DoD-contractor clients from a single seat — auto-collected MFA evidence, OSCAL artifacts, and a one-click assessor packet.
- [Hipaaspan](ideas/cybersecurity-identity-threat-intelligence/hipaaspan.md) — A HIPAA Security Rule 2026 readiness platform built for the 30-300-FTE HealthTech ISV — auto-MFA audit, immutable access logs, and a vendor-certification workflow in one self-serve package.
- [Mcpregistry](ideas/cybersecurity-identity-threat-intelligence/mcpregistry.md) — A signed trust registry for the MCP-server ecosystem: each server is detonated in a sandbox, its real capability usage is traced, an attestation is signed and anchored, and the whole thing is exposed as a queryable risk API for the platforms running AI agents.
- [RevokeGate](ideas/cybersecurity-identity-threat-intelligence/revokegate.md) — An instant kill-switch for enterprise AI agents and non-human identities that propagates revocation across connected control points and returns a signed receipt.

### Sales & RevOps (5)

- [ClosegateRevOps](ideas/sales-revops/closegaterevops.md) — A CRM-native compliance gate that fires automatically when a deal hits Closed-Won, runs sanctions, ECCN, CMMC and FedRAMP checks in under two seconds, and logs an immutable audit row.
- [Registron](ideas/sales-revops/registron.md) — An internal app registry that auto-wraps a vibe-coded deploy with SSO, secret scanning, data-classification tagging, and a CMDB entry in under a minute, so the team ships and IT still sees it.
- [SelfCMMC](ideas/sales-revops/selfcmmc.md) — A self-run CMMC Level 2 pre-assessment that scans a defense contractor's live software stack, maps every tool against its FedRAMP authorization status, and hands back an SSP gap doc and a CUI-flow graph before the C3PAO assessment.
- [TDRGate](ideas/sales-revops/tdrgate.md) — A purpose-built MAS Transactional Data Reporting dashboard that auto-generates the monthly TDR feed, validates it against GSA's schema, and flags pricing and MFC violations before the submission deadline.
- [Tollwarden](ideas/sales-revops/tollwarden.md) — A cross-platform FinOps and governance control plane that attributes enterprise-platform action costs to individual AI agents and enforces authority, budgets, and kill-switches.

### Insurance & Insurtech (4)

- [Agencybridge](ideas/insurance-insurtech/agencybridge.md) — An AI co-pilot that plugs into an independent insurance agency's existing system and automates the repetitive paperwork - certificate generation, proposal comparison, form fill, and follow-up drafts - without the agent giving up their book.
- [Carrierloom](ideas/insurance-insurtech/carrierloom.md) — A normalized multi-carrier MCP gateway that federates the insurance carriers' new MCP servers behind a single authenticated endpoint -- the Plaid for insurance MCP.
- [Cliffwatch](ideas/insurance-insurtech/cliffwatch.md) — A continuous ACA-subsidy-cliff monitor for self-employed and small-business owners: it watches projected annual income against the 400% federal-poverty-level threshold and surfaces the moves that keep a household under it before the year closes.
- [GovernAttest](ideas/insurance-insurtech/governattest.md) — A board-level AI-governance assessment and evidence platform for EU insurers, built to the EIOPA Opinion on AI governance and risk management, with a cryptographically signed board-signature evidentiary chain.

### Finance, Accounting & Spend (4)

- [Mandategate](ideas/finance-accounting-spend/mandategate.md) — A hosted control plane that enforces pre-authorized spend policies for AI agents across payment rails and returns a signed receipt for every approved or denied intent.
- [ReckonForm](ideas/finance-accounting-spend/reckonform.md) — A multi-platform 1099 reconciliation tool for US creators earning across four or more platforms: it aggregates expected versus received 1099s, flags the amount and form mismatches that trigger an IRS notice, and hands the creator a Schedule C-ready, audit-defensible package for their accountant.
- [Vaultattest](ideas/finance-accounting-spend/vaultattest.md) — An AI-documentation layer that watches whatever AI tools an audit firm already uses and auto-generates per-procedure evidence binders mapped to the workpaper documentation standard inspectors now demand.
- [Verityfunds](ideas/finance-accounting-spend/verityfunds.md) — A cash-runway forecast, cost-reduction scenarios, and city/county/state funder discovery for the nonprofits that lost 50%+ of their revenue when the federal grants were cut.

### Analytics, BI & Data (4)

- [Brandcue](ideas/analytics-bi-data/brandcue.md) — A self-serve ISO 42001 + EU AI Act readiness tool for marketplace operators and mid-market e-commerce brands that maps each AI system they run to its high-risk obligations and generates the documentation set the August 2, 2026 deadline demands.
- [GridLExport](ideas/analytics-bi-data/gridlexport.md) — A governed-semantic-layer Excel and Sheets add-in that lets finance users build live, refreshable, parameterized exports straight from the warehouse, with the warehouse's own row-level access carried through — no SQL, no new dashboard login.
- [PHIQuery](ideas/analytics-bi-data/phiquery.md) — A healthcare data gateway that governs agent-originated queries at column and purpose level while building an inventory and audit record from observed traffic.
- [Spendwitness](ideas/analytics-bi-data/spendwitness.md) — A multi-provider AI spend and budget-control layer for solo founders that attributes cost to real tasks and preserves a signed call history.

### Devtools & Engineering Infrastructure (5)

- [Driftmirror](ideas/devtools-engineering-infrastructure/driftmirror.md) — A pre-apply validator that compares AI-generated infrastructure plans with live cloud state and explains missed resources, destructive operations, policy breaches, and cost deltas.
- [MeshIDLayer](ideas/devtools-engineering-infrastructure/meshidlayer.md) — An identity-aware gateway that propagates each user's SSO identity through the agent-to-tool boundary as short-lived on-behalf-of tokens, so every action an agent takes is attributable to a real person and checked against policy.
- [Reverseaudit](ideas/devtools-engineering-infrastructure/reverseaudit.md) — A pre-layoff audit that ranks each role by how replaceable it actually is by AI agents, flags the work most likely to force a rehire, and produces a defensible report the CEO can stand behind.
- [Sbomdrift](ideas/devtools-engineering-infrastructure/sbomdrift.md) — A provenance-capture layer that links AI coding sessions to dependency changes, vulnerability context, and signed Cyber Resilience Act evidence.
- [TrailpostKit](ideas/devtools-engineering-infrastructure/trailpostkit.md) — A single-line SDK captures every prompt, tool call, and decision an AI agent makes into a tamper-evident ledger you can replay deterministically and export as a signed attestation when a regulator or an incident review asks what the agent actually did.

### Education & Learning (4)

- [AdminDrone](ideas/education-learning/admindrone.md) — An autonomous agent that operates enterprise LMS admin consoles the way a human administrator does — provisioning assignments, chasing overdue learners, and reporting daily — by driving the UI directly, for systems whose admin APIs are gated or incomplete.
- [CourseArk](ideas/education-learning/courseark.md) — A vendor-neutral continuity layer that keeps a live, exportable mirror of a university's course architecture and redeploys it to any other LMS in under an hour when the primary goes down.
- [ScormWright](ideas/education-learning/scormwright.md) — An autonomous instructional-designer agent that reads an enterprise's own document repositories and publishes role-specific training to any enterprise LMS, because LMS-agnostic dispatch is the one thing the platform vendors will not build.
- [Sumner](ideas/education-learning/sumner.md) — An autonomous agent-manager certification program — the Excel certification for the AI era — that trains and credentials employees in agent governance, output auditing, and escalation protocols through a simulated agent-fleet assessment, issuing a portable, verifiable credential.

### Construction & Field Service Operations (4)

- [ChangeVox](ideas/construction-field-service-operations/changevox.md) — A voice-to-priced-change-order tool for SMB specialty subcontractors: the foreman records a 60-second voice note on-site, and it prices the work against the sub's own rate library and drafts a signed-ready change order before they pack up.
- [Dialpatch](ideas/construction-field-service-operations/dialpatch.md) — An SMS-only AI dispatcher for 1-5-truck solo trade shops: the owner texts a number and jobs get routed, confirmed, invoiced, and sent a payment link -- no app, no portal, no login.
- [ScopeShield](ideas/construction-field-service-operations/scopeshield.md) — An AI contract-and-scope review tool for SMB subcontractors: photograph or upload a GC's subcontract and get a one-page plain-language risk score with flagged clauses and scripted redline-request questions before you sign.
- [Sitescribe](ideas/construction-field-service-operations/sitescribe.md) — An SMS-first, voice-to-field-management writer for small trade shops: a worker texts a number, speaks an update, and it lands in the shop's field-service system with a geo-tagged photo attached — no app to install.

### Hospitality, Restaurants & Travel (4)

- [Callwarden](ideas/hospitality-restaurants-travel/callwarden.md) — A vendor-neutral compliance boundary for hospitality voice agents that governs consent, disclosure, biometric handling, and per-call evidence.
- [Feeclear](ideas/hospitality-restaurants-travel/feeclear.md) — An automated daily crawler that checks a venue's live booking, menu, and ordering surfaces for mandatory fees hidden from the displayed price, and produces a signed PDF certificate the operator can hand to a DCWP or FTC auditor.
- [Lobbyphone](ideas/hospitality-restaurants-travel/lobbyphone.md) — A multi-property voice overflow service for boutique hotel chains that answers approved routine questions, identifies high-risk intents, hands calls to the staffed property path, and records what the human received and acknowledged.
- [OperaHinge](ideas/hospitality-restaurants-travel/operahinge.md) — A managed migration workspace for small hospitality technology vendors that inventories legacy OPERA interfaces, maps them to supported OHIP operations and events, runs parallel validation, and assembles certification evidence.

### Creator Economy, Media & Entertainment (4)

- [Caparison](ideas/creator-economy-media-entertainment/caparison.md) — A pre-publish scanner and multi-jurisdiction disclosure auditor for the AI-generated creative an ad agency or DTC brand is about to launch.
- [Cuesheet](ideas/creator-economy-media-entertainment/cuesheet.md) — A dual-track evidence ledger for brands that preserves both AI-nature and material-connection disclosure records for every creator post.
- [Optopilot](ideas/creator-economy-media-entertainment/optopilot.md) — A bulk IP-rights manager that lets a creator detect which AI-training datasets contain their work, register opt-out and licensing preferences across the major engines at once, and file copyright registrations in batch — from a single dashboard.
- [Stamprail](ideas/creator-economy-media-entertainment/stamprail.md) — A render-time SDK and hosted API that bakes a legally-compliant, continuous AI-disclosure label into video at the encoding step, outputting a labeled file with a per-render compliance receipt.

### Geospatial & Location Intelligence (4)

- [Foglayer](ideas/geospatial-location-intelligence/foglayer.md) — A consumer-game-grade location SDK for indie and solo developers building real-world games — fog-of-war rendering, geofence triggers, battery-aware GPS, and offline tile caching — on flat, predictable pricing instead of a per-user bill that explodes as the game grows.
- [Geocompass Vault](ideas/geospatial-location-intelligence/geocompass-vault.md) — A compliance workbench that inventories a location-data company's data flows, maps each one to the state laws now in force, and generates the consumer-disclosure exports and signed audit packets those laws demand.
- [Stacbridge](ideas/geospatial-location-intelligence/stacbridge.md) — A self-serve bridge that turns STAC catalogs into stable ArcGIS-consumable imagery endpoints and caches repeat tile requests against unreliable upstreams.
- [Truepoint Compass](ideas/geospatial-location-intelligence/truepoint-compass.md) — A real-time place-freshness service that subscribes to any CRM or warehouse address column and continuously signals whether each location is open, closed, moved, or rebranded, with a confidence score and write-back through standard connectors.

### Web3 & On-chain Infrastructure (4)

- [Casperkit](ideas/web3-on-chain-infrastructure/casperkit.md) — A MiCA data-compliance kit for EU-licensed crypto-asset service providers — pre-built ESMA transparency schemas, transaction-data export pipelines, and submission routing, priced for the firms the enterprise vendors price out.
- [Compspect](ideas/web3-on-chain-infrastructure/compspect.md) — Continuous monitoring for regulated firms running autonomous on-chain agents, joining agent decisions to transactions and mapping the evidence across MiCA, the EU AI Act, and FINRA supervision.
- [Reconcilent](ideas/web3-on-chain-infrastructure/reconcilent.md) — A multi-source on-chain intelligence API that runs the same query across Nansen, Dune, DeFiLlama, Glassnode and Token Metrics, resolves where they disagree, and returns a single signal with an LP-explainable methodology-delta report.
- [Treasuryforge](ideas/web3-on-chain-infrastructure/treasuryforge.md) — A USDC and stablecoin treasury manager for professional-services firms with on-chain clients: automated reconciliation against QuickBooks and Xero, a multi-sig partner approval queue, FX cost-basis tracking, and an accountant-ready export.

### Project & Workflow Operations (6)

- [Delegate Desk](ideas/project-workflow-operations/delegate-desk.md) — A governance and audit layer for AI-to-human delegation that records signed events, gates sensitive assignments, and preserves tamper-evident proof of acceptance and completion.
- [DSARdesk](ideas/project-workflow-operations/dsardesk.md) — A purpose-built deletion-request workflow for California-registered data brokers: it ingests CPPA DROP platform requests, verifies the requester, fans the deletion out across internal systems and named sub-processors, and produces the tamper-evident 45-day completion record SB 362 demands.
- [NPCMigrate](ideas/project-workflow-operations/npcmigrate.md) — A self-serve assistant that takes a small nonprofit's Salesforce org off the retiring NPSP and onto Nonprofit Cloud — reading the source org, mapping it to the new schema, generating the migration package, running it in staged steps with rollback checkpoints, and handing staff a re-training kit on what changed.
- [Provara](ideas/project-workflow-operations/provara.md) — A continuously updated compliance evidence room for B2B SaaS vendors that answers buyer questionnaires from live proof and prepares structured DORA exports without requiring an enterprise trust-center budget.
- [Scopewatch](ideas/project-workflow-operations/scopewatch.md) — A retainer-compliance agent that watches the work channels against the signed statement of work, flags scope drift as it happens, and turns it into a redlined, signed change order before the margin is already gone.
- [Sentinelplane](ideas/project-workflow-operations/sentinelplane.md) — A policy, four-eyes approval, and signed audit control plane between enterprise agents and systems of record, with long-term evidence retention.

### Biotech, Life Sciences & Pharma (4)

- [Annexedlite](ideas/biotech-life-sciences-pharma/annexedlite.md) — Self-serve EU GMP Annex 11 and 21 CFR Part 11 gap-assessment software that auto-discovers a mid-market biotech's GxP system inventory, runs a conformance check against the revised Annex 11, and produces an EMA-inspector-ready remediation dossier.
- [Insiloop](ideas/biotech-life-sciences-pharma/insiloop.md) — A manufacturing-quality review workspace for mid-market pharma and CDMOs that assembles source-linked deviation timelines, retrieves comparable history, drafts investigation and CAPA options, and leaves every conclusion to authorized quality reviewers.
- [Provendoc](ideas/biotech-life-sciences-pharma/provendoc.md) — A GxP-compliant provenance layer that intercepts AI-generated regulatory documents from any tool, logs the prompt, model, reviewer and timestamp, stores an immutable Part 11 receipt, and turns it all into FDA audit-ready reports.
- [Submitsage](ideas/biotech-life-sciences-pharma/submitsage.md) — A self-serve FDA submission quality agent that pre-screens your eCTD modules for AI-reviewer readability and hands back a remediation report ranked by reviewer-friction risk plus a redlined draft -- priced per document, no enterprise contract required.

### Mental Health & Wellbeing (5)

- [Blindvault](ideas/mental-health-wellbeing/blindvault.md) — A self-hosted employee assistance program where the employer is structurally blind to any individual's wellbeing data -- by architecture, not by policy promise.
- [Parityproof](ideas/mental-health-wellbeing/parityproof.md) — A SaaS that runs the six required mental-health-parity (MHPAEA NQTL) comparative tests on a self-funded health plan, flags the gaps, and produces a DOL-audit-ready report with a signed evidence chain.
- [Safehaven](ideas/mental-health-wellbeing/safehaven.md) — A bounded cohort platform for wellness educators with private participation modes, capped groups, low-pressure defaults, facilitator protocols, crisis-resource routing, and employee-controlled access.
- [Sessionspan](ideas/mental-health-wellbeing/sessionspan.md) — A between-session continuity layer that rides on top of any employer EAP — supervised AI check-ins keep care going between the plan's handful of annual sessions, track symptom trajectory, and bill the employer per verified engagement.
- [Therapassign](ideas/mental-health-wellbeing/therapassign.md) — A behavioral-health agency procurement, assignment, access, and quality workspace for multiple documentation tools that preserves each vendor, agreement, integration, data flow, clinician choice, note review, and incident path.

### Climate, Energy & Agtech (4)

- [Cabledger](ideas/climate-energy-agtech/cabledger.md) — A CBAM certificate portfolio manager that runs the new ITMO 10%-cap as an optimization problem and generates the EU Registry XML for your annual declaration.
- [EUDRRail](ideas/climate-energy-agtech/eudrrail.md) — A pay-per-shipment due-diligence filing service that lets a small commodity importer upload supplier docs over WhatsApp or email, get satellite-verified and risk-classified, and walk away with a signed deforestation-regulation receipt.
- [NZIATender](ideas/climate-energy-agtech/nziatender.md) — A procurement evidence workflow for EU wind tenders that maps Regulation 2026/718 criteria into reviewed tender supplements and award documentation.
- [ScopeTwo](ideas/climate-energy-agtech/scopetwo.md) — An emergency-deadline Scope 2 filing wizard for California SB 253-obligated companies: ingest utility bills, compute grid emission factors, and export a CARB-submittable filing with an auditor-ready log before the August 10, 2026 deadline.

### Defense, Security & Intelligence (5)

- [Cohortvault](ideas/defense-security-intelligence/cohortvault.md) — A deployable agent-security control and evidence layer for defense contractors that mediates tool use, credentials, data boundaries, approvals, telemetry, incidents, and control mappings within an authorized environment.
- [Sbomrelay](ideas/defense-security-intelligence/sbomrelay.md) — An SBOM operations service for defense subcontractors that generates standard inventories in CI, routes jurisdiction-specific evidence, and preserves a verifiable submission history.
- [Secretops](ideas/defense-security-intelligence/secretops.md) — A deployment, boundary, and evidence kit for eligible defense contractors operating collaboration inside an already authorized environment, with program-room separation and reviewer-owned control exports.
- [Sentryview](ideas/defense-security-intelligence/sentryview.md) — Automated foreign-AI supply-chain screening for federal contracting officers: it watches the daily flood of AI/ML product launches and flags CFIUS ownership, Section 889, and Executive Order 14034 exposure before a procurement officer signs.
- [Trustcrest](ideas/defense-security-intelligence/trustcrest.md) — A meta-search and submission router that lets a defense supplier maintain one capability profile and match against every fragmented 2026 defense marketplace simultaneously, instead of re-listing in each.

### Government & Public Sector (5)

- [Certline](ideas/government-public-sector/certline.md) — A federal-contractor inventory and remediation workspace that traces designated-vendor touchpoints, routes uncertain dependencies and assembles counsel-approved certification workpapers.
- [Clerkloop](ideas/government-public-sector/clerkloop.md) — A government AI records layer linking interaction capture, source provenance, schedule versions, classification proposals, legal holds, review, redaction and response-package exports.
- [Munirfp](ideas/government-public-sector/munirfp.md) — A municipal procurement alerting ledger that monitors authorized sources, classifies postings against an SMB vendor profile and preserves official links, amendments, deadlines and uncertainty.
- [Naicspulse](ideas/government-public-sector/naicspulse.md) — A regulatory monitoring workspace for small businesses that tracks authoritative federal publications, proposes NAICS and business-context matches, distinguishes proposal, final rule, effective date, guidance, and correction, and sends source-cited review alerts without giving legal advice.
- [Sbirwatch](ideas/government-public-sector/sbirwatch.md) — A public-data diligence workspace and API that resolves companies, people, awards, spending, and patents across official sources, calculates reproducible program-history indicators, and exposes uncertainty, corrections, and primary records for qualified review.

### The repository stops at 120. Genesis doesn't.

This is a fixed export. The live bank holds 2,000+ opportunities and keeps growing — every regulation with a deadline, every funding round that confirms a gap, every new pain people start voicing becomes another entry.

The complete, current bank is navigable by agent over MCP, included in the [**Plus subscription**](https://saascode.ai/plus). Plus pays for freshness and completeness, not for access to this repository.

And Genesis doesn't stop at ideas either. Selected opportunities go through the saascode factory and come out as complete SaaS products — working software, full source code, shipped.

[**Explore the live Genesis bank →**](https://saascode.ai/genesis)

If this repository is useful, give it a star.

---

## License

The contents of this repository are licensed under [Creative Commons Attribution 4.0 International](LICENSE). Attribution should name SaaSCode and link to https://saascode.ai.
