# Trust Repair Loop: Recovering Community Trust After a Field-Advisory Agent's Visible Error

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-14-applied-ai-for-underserved-domains-2nd.md · P2
- **Maturity verdict**: OPEN — WebSearch for chatbot trust-repair mechanisms found only lab research on individual-level trust repair (a PNNL trust-violation-recovery-curve study, an arXiv self-correction-vs-credibility study, a JAIS follow-up-accuracy trust-repair paper) — none tested or implemented community-level propagation/recovery. A second search specifically for farmer-advisory trust-collapse recovery (Farmer.Chat, Ask Nia, Digital Green FarmerChat, AICCRA/Kenya) found only discussion of keeping extension-officer intermediaries as a baseline safeguard and warnings that "if it fails even once, many farmers may never try it again" — no tool or technique for recovering trust after a propagated error was found anywhere.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — the advisory agent's own existing WhatsApp Business API or Twilio message/engagement logs (both mature, already the deployment channel for this category of tool, per Darli AI/UlangiziAI-scale precedent elsewhere in this index) to detect anomalous engagement drops or doubt-expressing language spikes. MANUAL (skill) — the org pastes a description of a specific error incident (what was wrong, who found it, how it spread) plus representative farmer feedback quotes.

## The Gap
A GSMA field report on AI for smallholder farmers in Indonesia states plainly: "a farmer identified an inaccuracy in market pricing information provided by an AI chatbot, leading other farmers to lose trust in the tool as well" — a single error propagating as social, cohort-wide distrust, not an isolated incident. The same report and a World Bank blog both flag "trust issues" as a persistent adoption barrier distinct from raw accuracy. Every mitigation effort found in the field reports (GSMA, World Bank, the AIEP Initiative's "golden Q&A" accuracy eval sets, Farmerline's agronomist-review loop) addresses *reducing error rate upfront* — none describe a mechanism for *recovering* trust after an error has already propagated through a community. This is distinct from this same digest's "Second Opinion" idea (already in this index), which prevents a bad diagnosis from ever reaching a farmer; this gap is specifically about what happens after a bad answer has already landed and spread.

## The Project
A usage-signal monitor that consumes an advisory agent's own message/engagement logs (WhatsApp Business API, Twilio) to flag anomalous drops in daily active users or spikes in doubt-expressing language following a suspected error, paired with a reviewed template library of recovery communications ("we caught this error, here's the correction, here's who to ask") in the local language/register, drafted with an in-region agronomist. When a trust-collapse signal fires, the org gets a recommended recovery playbook instead of discovering the damage only in a later usage report. The centerpiece is the detection-plus-recovery loop itself, not a generic analytics dashboard.

## Tangible Impact
**Population**: smallholder farmers using WhatsApp-based agricultural advisory chatbots in low/middle-income countries — concretely the farmers served by deployments like the GSMA-documented Indonesia case and comparable WhatsApp advisory bots (Digital Green's FarmerChat, Ask Nia), where GSMA/World Bank name "trust issues" as a top adoption barrier; FAO estimates roughly 500 million smallholder farms globally as the long-run addressable population for this category of tool.
**Mechanism**: today a single visibly wrong answer propagates as word-of-mouth distrust across an entire farming community served by the same chatbot, per the GSMA field report's direct account, and existing mitigation only reduces how often errors happen, not what happens once one has occurred. A trust-repair mechanism gives the operating org a playbook to contain and reverse a propagating-distrust event instead of absorbing a permanent adoption hit.
**Measure**: (1) usage/engagement recovery rate (days to return to pre-incident DAU/message volume) with vs. without the recovery mechanism, via a controlled rollout across comparable farmer cohorts; (2) farmer-reported trust score (a simple post-incident survey) before/after a recovery intervention; (3) re-engagement rate among farmers who receive an explicit recovery message vs. a silent-fix control group.

## Why Now
WhatsApp-based advisory deployments have scaled enough in 2025-2026 (FarmerChat, Ask Nia, the GSMA-documented Indonesia case) that trust-collapse is now a reported, recurring operational problem rather than a hypothetical — organizations are actively naming it in field reports within the last 30 days.

## Skill Angle
Trigger: an org running a farmer/community advisory bot has just had (or fears) a visible wrong-answer incident. Inputs: a description of the error, how it was discovered, and representative user feedback. Output: a drafted recovery communication in the local language/register, a recommended provenance/confidence-disclosure change for future answers, and an escalation-path design — a one-time incident-response consult, distinct from the project's always-on usage-signal monitoring and automated recovery-trigger pipeline.

## MVP Sketch
Build a lightweight usage-signal monitor consuming WhatsApp Business API message/engagement logs, flagging anomalous engagement drops or doubt-language spikes, paired with an agronomist-reviewed recovery-message template library. Validate retrospectively against the GSMA-documented Indonesia incident's own data if accessible, or a partner org's logs. 3-4 weeks, 1-2 people plus one in-region partner.

## Risks & Open Questions
- Real incident data to validate against is scarce; this may need to start from synthetic/retrospective cases before a live pilot is possible.
- Existing extension-officer intermediaries may already informally absorb some of this role — worth confirming with a partner org before assuming a software gap.
- "Trust repair" may be fundamentally a relationship/community-engagement problem no software substitutes for; the recovery messages' actual effectiveness needs field validation, not just plausibility.
- The usage-drop detection signal is noisy (seasonality, connectivity issues, unrelated churn all look similar) and needs careful tuning to avoid false alarms that waste org attention.
