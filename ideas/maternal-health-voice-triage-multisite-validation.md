# Multi-Site Proof: An Externally-Validated Deployment Protocol for Maternal-Health Voice Triage

- **Status**: PUBLISHED
- **Date**: 2026-12-15
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-15-applied-ai-for-underserved-domains.md · P4
- **Maturity verdict**: PARTIAL — `gh search repos` for "maternal health voice triage", "frontline health worker AI triage", "pregnancy risk screening AI low resource" returned zero results. WebSearch confirmed Awaaz-e-Sehat is still single-hospital (Shalamar, target 500 patients) with Punjab-wide rollout only planned; NeMa smartbot's second pilot round sampled 60 respondents; WONDER's 25% maternal-mortality reduction figure carries no outcome date. Real pilots exist but none has published multi-site, externally validated outcomes.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the harness's call-routing and SMS fallback layer runs over mature telephony APIs (Twilio or a comparable regional provider such as Africa's Talking); no API exists for the underlying maternal-risk-triage *model* itself (Awaaz-e-Sehat, NeMa, WONDER are each a direct technical partnership, not an open API), so onboarding a given tool is a partnership integration, not a plug-and-play connector. MANUAL — a new site's onboarding details (language, cadre of health workers, connectivity profile) for the skill-shaped evaluation-plan drafting task.

## The Gap

Three independently cited maternal-health voice/chat triage tools (Awaaz-e-Sehat in Pakistan, backed by a Gates Foundation Grand Challenges grant; NeMa smartbot in India's Safe Delivery App; WONDER in Tamil Nadu and southern Africa) each report encouraging single-site numbers — Awaaz-e-Sehat flagged gestational diabetes/hypertension symptoms 40% of the time vs. 7% for doctors in the same setting — but every one is single-site or small-sample, with scale-up explicitly framed as future work by the organizations themselves (the Gates Foundation's own description names "expanding to more hospitals and clinics in Punjab" as the next, unexecuted phase). No multi-site, externally validated deployment exists for any of them.

## The Project

Not another triage model — the externally-run validation protocol and deployment harness that lets an *existing* tool generate the multi-site evidence its own backers say is the prerequisite for scaling. Core components: (1) a standardized evaluation protocol (shared sensitivity/specificity metrics for symptom-flagging vs. a clinician gold standard, applicable across different tools and languages) so results from a second or third site are directly comparable to the first instead of each site inventing its own metric; (2) a lightweight multi-site deployment harness — call routing, informed-consent collection, SMS fallback for low-connectivity settings, and a CHW escalation workflow — that a new hospital can adopt in weeks instead of rebuilding from scratch; (3) an independent, published results registry across participating sites, so funders and health ministries can compare tools on equal footing instead of relying on one foundation's own framing of its own pilot.

## Tangible Impact

**Population**: pregnant women in low-resource settings served by frontline (non-doctor) health workers doing AI-assisted risk triage — the digest's own cited tools each target this directly; globally, WHO/UNICEF estimate roughly 287,000 maternal deaths occur per year (2024 estimate), the large majority in exactly the low-resource settings these tools target.

**Mechanism**: Supplies the missing peer-review-adjacent, multi-site evidence base and reusable deployment plumbing that the Gates Foundation's own public framing names as the unexecuted next phase — turning "expanding to more hospitals" from a stated intention into an actually-measured, comparable outcome, instead of leaving each site's claims as an unverified single-hospital anecdote.

**Measure**: (1) number of additional sites independently validated against the shared protocol within 12 months of a tool's first pilot; (2) sensitivity/specificity of gestational-diabetes/hypertension flagging across those sites compared to the original single-site baseline (40% vs. 7%); (3) time and cost to bring a second site online using the shared harness vs. a from-scratch pilot build.

## Why Now

All three cited evidence points — Awaaz-e-Sehat's single-hospital pilot with a stated but unexecuted Punjab-wide rollout, NeMa's 60-respondent second pilot round, and WONDER's undated MIT Solve listing — are fresh 2026 developments that newly and explicitly document the pre-scale ceiling these tools are stuck at, giving this project a concrete, citable starting point rather than a speculative problem.

## Skill Angle

An "Evaluation Plan Drafter" skill: given a new site's context (language, cadre of health workers delivering triage, connectivity profile, target condition set), the skill drafts the site-specific informed-consent language and evaluation plan that conforms to the shared protocol — a one-shot judgment task a new site's coordinator can use before any harness deployment exists. This is distinct from the project's own registry and multi-site harness, which are persistent infrastructure that must stay running and be re-used across sites over time.

## MVP Sketch

Partner with one of the three cited tools — most plausibly Awaaz-e-Sehat, given its named Gates Foundation backing and explicitly stated next-phase expansion plans — to pilot the shared evaluation protocol at a second site, and publish the resulting sensitivity/specificity numbers alongside the original single-site figures. 1-2 people, several weeks to adapt the harness to a second site's telephony/connectivity setup, plus the clinical pilot window itself to gather real data.

## Risks & Open Questions

- A tool's existing backers (e.g., a foundation-funded team) might resist external benchmarking of their own reported figures, since the whole point is making those figures independently comparable rather than self-reported.
- Multi-site validation requires real clinical/IRB-equivalent partnerships, which move slowly regardless of how ready the technical harness is.
- The three cited tools may differ enough in design (chatbot vs. voice triage vs. a different risk model) that one shared protocol doesn't cleanly fit all three — worth a scoping pass before committing to a single metric set.
- It's possible one of the cited projects already has unpublished multi-site data that would undercut the "nobody has done this yet" framing — worth direct outreach to maintainers before building.
