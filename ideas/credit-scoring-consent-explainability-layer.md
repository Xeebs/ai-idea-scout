# Plain Terms: A Standalone Consent-and-Explainability Layer for AI Alternative-Data Credit Scoring

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-15-applied-ai-for-underserved-domains.md · P7
- **Maturity verdict**: PARTIAL — `gh search repos` for "credit scoring consent explainability unbanked", "alternative credit scoring explainability", "AI credit score explainability layer" returned zero results. WebSearch found only policy-level proposals (UK FCA Feb 2025 research note; SAFE Frankfurt's Dec 2025 white paper proposing a "governed intermediary layer," explicitly a proposal, not an implementation) and one production deployment (Halan, Egypt) where opt-in/opt-out consent is a built-in feature of that single product, not a reusable component others could adopt.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads a lender's own scoring model's feature-importance output (SHAP/LIME, which most production ML credit-scoring stacks already generate internally) through a defined input schema; the translation layer itself must be built, since no existing consent/explainability product reads this format generically today. MANUAL — for a lender without exposed feature-importance data, a compliance-team member pastes in the model's documented scoring factors instead.

## The Gap

Multiple deployed AI credit-scoring systems for unbanked populations are already mature and shipped at scale — Nubank and Konfío in Brazil/Mexico using utility-payment and cash-flow data, Halan's Egyptian credit model. Reporting on this space states experts "warn that AI-driven digital credit can [risk] predatory lending" and that "consent is also a concern," specifically noting only Halan "lets users opt in to data sharing — and can opt out at any time" as a distinguishing, not-yet-standard feature. The UK FCA and Germany's SAFE Frankfurt have each separately proposed a standardized disclosure/consent layer, but neither has built one, and no reusable component exists for any lender to adopt.

## The Project

A standalone, deployment-agnostic consent-and-explainability middleware that any alternative-data credit-scoring lender can wrap around an existing scoring model, regardless of which proprietary model underlies it — operationalizing SAFE Frankfurt's "governed intermediary layer" proposal as an actual shippable component instead of a white-paper concept. Core loop: the lender's scoring model outputs a decision plus feature-importance data; the middleware translates that into (1) a borrower-facing consent dashboard showing which alternative-data sources (utility payments, mobile airtime, cash-flow data) feed the score, with per-source opt-out controls, and (2) a plain-language, literacy- and language-adapted explanation of why a loan was priced or denied a certain way — then logs the consent state for an auditable record. Key components: (1) a model-agnostic adapter reading standard SHAP/LIME-style feature-importance output; (2) a plain-language explanation generator calibrated for low-financial-literacy readers; (3) a consent-state ledger.

## Tangible Impact

**Population**: unbanked and underbanked borrowers in markets where AI alternative-data credit scoring is already deployed at scale — the World Bank's Global Findex estimates roughly 1.4 billion adults worldwide remain unbanked, with alternative-data credit scoring specifically targeted at this population in the digest's own cited markets (Brazil, Mexico, Egypt).

**Mechanism**: Gives borrowers visibility into and control over what's being used to score them, plus a plain-language reason for a decision, instead of a black-box score — directly answering the "consent is also a concern" critique reporting on this space raises, and extending the one known differentiator (Halan's opt-in/opt-out) into a reusable component any lender could adopt rather than a single company's internal feature.

**Measure**: (1) borrower comprehension rate of the generated explanation, tested against a baseline raw adverse-action-style notice via a literacy-appropriate comprehension quiz; (2) opt-out utilization rate and its resulting impact on score/approval rate; (3) lender adoption — number of distinct alt-data scoring deployments integrating the middleware.

## Why Now

The SAFE Frankfurt white paper (Dec 2025) and UK FCA research note (Feb 2025) are both freshly citable 2025/2026 proposals naming the exact missing component, giving this project a concrete spec to build toward rather than inventing the concept from scratch; growing regulatory attention from both bodies also makes near-term lender adoption plausible as a compliance hedge rather than a hard sell.

## Skill Angle

A "Plain-Language Credit Decision Drafter" skill: given a credit model's feature-importance output and the borrower's stated literacy level and language, the skill drafts a plain-language explanation of that specific credit decision — a one-shot drafting task a smaller fintech could use to test the value before integrating the full middleware. This is distinct from the project's own live middleware and consent ledger, which must sit persistently inside a lender's decision pipeline and accumulate consent state over time.

## MVP Sketch

Partner with one smaller alternative-data lender or microfinance fintech (a smaller regional lender is more tractable than Nubank/Konfío scale) willing to pilot; build the SHAP-to-plain-language adapter and a simple consent dashboard, and test comprehension with 20-30 real borrowers via a partner microfinance NGO. 3-4 weeks for the adapter-plus-dashboard MVP.

## Risks & Open Questions

- Established players (Nubank, Konfío) may have no commercial incentive to adopt a layer that lets borrowers opt out of data sources that improve their own model's accuracy — adoption may need a regulatory mandate (plausible given FCA/SAFE Frankfurt momentum) rather than voluntary uptake.
- Translating a SHAP feature-importance output into a genuinely low-literacy-appropriate explanation is itself a hard, under-tested problem — risk of producing something technically accurate but still not comprehensible to the target user.
- A middleware approach assumes lenders will expose their model's internals to a third-party layer, which raises their own IP and competitive concerns — may need to ship as an on-prem/self-hosted library rather than a hosted service to get adoption.
- It's possible some smaller fintechs already satisfy local consumer-protection law through a manual compliance process that functionally achieves this without any dedicated AI tooling — worth confirming before assuming a purely technical gap.
