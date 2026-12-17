# Disclosure Ready: An Integrated EU AI Act Article 50 Compliance Layer for Synthetic Voice-Agent Output

- **Status**: PROPOSED
- **Date**: 2026-12-17
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-17-voice-multimodal-agents.md · P9
- **Maturity verdict**: PARTIAL (Resemble AI publishes a "best voice watermarking tools in 2026" comparison, implying several existing watermarking products, and a PyPI package, meok-watermark-attest-mcp, specifically generates Article 50 attestations — but the Commission's own July 2026 Article 50 guidance explicitly rejects treating a watermark as a substitute for the human-facing disclosure requirement, and sources disagree on deadlines and scope (provider vs. deployer duty); existing tools cover watermarking narrowly, not the full compliance problem)
- **Format**: BOTH

## The Gap
A CX Foundation trend piece (dated December 10, 2026) raises that providers of synthetic audio systems placed on the market before August 2, 2026 had until December 2, 2026 to comply with EU AI Act Article 50(2) — a deadline that had already passed by the time of the piece, discussed as a live, unresolved concern rather than a solved problem. No named labeling or watermarking product addresses the full compliance obligation specifically for voice-agent output: the one dedicated attestation tool found, meok-watermark-attest-mcp, is a brand-new single-maintainer package, and the Commission's own guidance explicitly says a watermark alone does not satisfy the human-facing disclosure requirement — meaning a team that buys a watermarking tool and assumes they're compliant is wrong.

## The Project
A compliance middleware that sits in a voice agent's TTS output path and does three things together, which no existing tool does: (1) applies or verifies a machine-readable watermark/attestation on every synthesized utterance, wrapping an existing watermarking approach rather than inventing new audio-watermarking technology; (2) independently enforces the human-facing disclosure requirement by injecting a spoken or in-channel disclosure at call start (and on request), regardless of whether the watermark is present, closing exactly the gap the Commission's guidance flags; and (3) runs a guided questionnaire that classifies whether the deploying team is acting as "provider" or "deployer" under Article 50, producing a compliance report mapped to the Commission's own guidance text, so a team never mistakes "we have a watermark" for "we are compliant."

Components: a TTS-output watermark/attestation wrapper calling an existing watermarking library, a disclosure-injection module with a legally-reviewed, jurisdiction-localized spoken disclosure template, a provider/deployer classification questionnaire built from the Commission's guidance, and an audit log proving disclosure occurred on every call.

## Tangible Impact
**Population**: small and mid-sized voice-AI vendors and in-house teams deploying voice agents in or targeting the EU market who lack an in-house legal/compliance team — the long tail of builders distinct from large vendors who can afford bespoke legal review — and, downstream, EU callers who are entitled under the Act to know they are speaking with a synthetic voice.
**Mechanism**: today a small team either skips compliance entirely (risking enforcement after the deadline has already passed), buys a narrow watermarking tool and wrongly assumes that satisfies the law per the Commission's own rejection of watermark-as-substitute, or pays for bespoke legal review it may not be able to afford; this layer collapses both the technical watermark half and the disclosure-requirement half into one drop-in component with an auditable log, closing the gap between "we have a watermark" and "we are actually compliant."
**Measure**: percentage of synthesized calls with a verified disclosure event logged; time from integration to a passing self-audit against the Commission's July 2026 guidance checklist (target: hours, not weeks of legal review); number of ambiguous provider/deployer cases the questionnaire correctly classifies against a labeled set of real deployment scenarios reviewed by counsel.

## Why Now
The Article 50(2) compliance deadline for providers has already passed (December 2, 2026) and deployer-side obligations are an active, unresolved gray area per the digest's own cited guidance disagreement — meaning demand is immediate, not speculative — while the Commission's July 2026 guidance provides enough concrete text to build a questionnaire and checklist against for the first time.

## Skill Angle
A review aid for a team asking "are we Article 50 compliant?" **Data source**: Manual — the user pastes a short description of their deployment (who built the TTS model, who operates the agent, what disclosure currently happens, if any, target markets). The skill walks the Commission's July 2026 guidance checklist, classifies the team as provider or deployer, and flags which specific disclosure/watermark obligations apply and are currently unmet, explicitly stating that a watermark alone is not sufficient per the Commission's own guidance. Output is a structured compliance gap report with cited guidance sections and concrete remediation steps. This is a one-time or periodic audit aid, separate from the always-running middleware project that actually enforces disclosure on every call.

## MVP Sketch
Build the disclosure-injection module and audit log first — the piece no existing tool provides — wrapping one existing watermarking library for the technical half. Validate the provider/deployer questionnaire against 10 real-shaped deployment scenarios checked against the Commission's guidance text. Target: 3–4 weeks for one person with access to a legal reviewer for the disclosure-template language and questionnaire validation.

## Risks & Open Questions
- Regulatory guidance is actively evolving and disputed — the digest itself notes sources disagree on deadlines and scope — so the compliance questionnaire could become wrong or stale within months and needs an ongoing maintenance commitment, not a one-time build.
- This is legal-adjacent territory; the project must be explicit it is a structured aid, not a substitute for legal counsel — framing this wrong creates real liability risk for teams that over-trust its output.
- The one existing dedicated attestation tool, meok-watermark-attest-mcp, could mature into exactly this integrated solution before this project ships.
- Disclosure requirements and acceptable phrasing likely vary by jurisdiction beyond the EU; this MVP is explicitly EU-only scope, and should not imply broader coverage it hasn't built.
