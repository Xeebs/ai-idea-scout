# Field Flag: An Open-Source, Explainability-Flagged Benefits Form Auto-Fill Engine for Small Agencies

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-12-applied-ai-for-underserved-domains.md · P2
- **Maturity verdict**: PARTIAL — Nava Labs' Form-Filling Assistant (Google.org Gen AI Accelerator, $1.5M, piloted with Riverside County, CA) and Code for America/Anthropic's SNAP Policy Navigator are both real, funded, caseworker-facing form-fill tools with reported early positive feedback — but neither has a publicly findable GitHub repo, both are single-pilot/early-feedback stage, and the Route Fifty-cited 73% completion-time reduction remains vendor-reported and unverified. No reusable, self-hostable, openly-licensed version of this capability exists for agencies outside the flagship pilots.
- **Format**: BOTH
- **Data Sources**: MANUAL — the caseworker uploads or pastes the client's existing intake documents (ID, pay stubs, household-composition notes, prior case file excerpts) for each application; a CONNECTED version would need a live per-state eligibility/case-management-system API, and no open, cross-state API for this exists today (states run incompatible, mostly closed CBMS platforms) — this is the same genuine MANUAL-only gap this index's `applicant-facing-benefits-navigator.md` already documented for the applicant-facing side.

## The Gap

Nava's and Code for America/Anthropic's 2026 pilots prove AI-assisted benefits form auto-fill works well enough that a large county government will deploy it — but both tools are proprietary-track pilots with no public repository, meaning the roughly 3,000+ county-level benefits agencies nationally (National Association of Counties) that are not Riverside County, and the thousands of legal-aid clinics and community-based organizations (CBOs) that help clients apply without ever touching a caseworker's agency system, have no access to this capability at all. The explainability half of the pattern — flagging which fields the AI filled and from what source, so a human can verify before submitting — is the specific feature that makes this safe to deploy in a high-stakes benefits context, and it's exactly the part that stays locked inside each flagship pilot instead of becoming a shared, inspectable standard.

## The Project

A self-hostable, config-driven form auto-fill engine: an agency or CBO defines its state's benefits application as a structured field schema once (a one-time setup per form, not per client), then a caseworker uploads a client's intake documents and the engine pre-fills every matching field, attaching to each filled field the exact source excerpt it drew from and a confidence note ("high — directly stated on page 2 of pay stub" vs. "low — inferred from household size, verify directly with client"). Nothing submits without a human review pass; the engine's entire value is making that review pass fast and auditable instead of a blind trust-or-redo-everything choice. A shared library of state-specific SNAP/Medicaid/TANF field schemas, contributed and maintained by adopting agencies, means the second agency onboarding a given state's form starts from a working schema instead of zero.

## Tangible Impact

**Population**: Caseworkers at the long tail of under-resourced county welfare offices, legal-aid clinics, and CBOs who help low-income clients apply for SNAP, Medicaid, and TANF but who will never be selected for a Google.org Accelerator grant or an Anthropic partnership pilot — concretely, the agencies outside the handful (Riverside County, CfA's pilot sites) that have gotten access to this capability so far, serving a share of the ~42 million SNAP recipients and ~79 million Medicaid enrollees (USDA/CMS) whose applications are processed by exactly these under-resourced offices.

**Mechanism**: Today, a caseworker at a small agency manually re-types the same client-provided facts across a dense state form with no AI assistance, or the agency simply can't afford/access an enterprise vendor contract. A free, self-hostable, explainability-flagged engine gives these caseworkers the same completion-time reduction Nava reports at Riverside County, with the field-level source citation making verification fast enough that the caseworker still catches the engine's mistakes — closing both the access gap (no vendor contract or lottery grant needed) and the trust gap (nothing submits unverified).

**Measure**: (1) median time to complete an application with the tool vs. the agency's own prior baseline; (2) caseworker-reported time spent verifying AI-filled fields per application (does explainability flagging actually make review fast, not just possible); (3) field-level correction rate over time, tracking whether caseworkers' trust calibration improves as they see more flagged fields.

## Why Now

Nava's and Code for America/Anthropic's 2026 pilots already proved the underlying document-understanding and guided-form-fill task works well enough for real government deployment — the open question left behind, per the digest's own research, is purely "why isn't this public," not "can this be built." Current frontier and mid-size models are already accurate enough at structured document extraction to make the explainability-flagging layer the harder, more valuable engineering problem, not the extraction itself.

## Skill Angle

A standalone "Explain This Field" skill: a caseworker pastes one flagged field (the AI's filled value, the source document excerpt it came from, and the confidence note) and asks for a plain-language justification suitable to attach to the case file or explain to a supervisor during an audit. This is the single-field judgment task; the full project additionally runs the complete multi-field auto-fill pass and maintains the shared state-schema library, which needs persistent configuration and a stored client case session the skill doesn't carry.

## MVP Sketch

Scope to one state's SNAP application and one form type (initial application, not recertification). Stack: a document-upload interface, an LLM prompted against a manually-curated field schema for that state's SNAP form, and a field-by-field confidence/citation output layer. Single validating experiment: partner with one small county agency or legal-aid clinic, run their next 15-20 real intake cases through the tool, and compare caseworker time-per-application and self-reported verification confidence against their normal unassisted process.

## Risks & Open Questions

- An incorrect auto-filled field that a caseworker doesn't catch carries real consequences (fraud flags, wrongful denial) — the explainability layer is the mitigation, but it needs real caseworker-in-the-loop testing before any claim that it's "safe enough," not a design assumption.
- Field-schema curation scales per-state-per-form; an MVP on one state's SNAP form won't generalize to Medicaid or TANF, or to a second state, without ongoing shared-maintenance investment from adopting agencies.
- Nava Labs or Code for America could open-source their own tool at any point, which would likely out-execute an independent rebuild — worth a direct check on their public roadmap before committing significant build time.
- Small agencies may lack the IT capacity to self-host even a lightweight tool; a hosted free tier for CBOs without their own infrastructure may be a prerequisite for real adoption, not an optional extra.
