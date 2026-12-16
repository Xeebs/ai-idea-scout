# Signoff Criteria: A Community-Defined, Release-Gating Success-Metric Framework for Sign-Language Translation AI

- **Status**: PUBLISHED
- **Date**: 2026-12-16
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-16-applied-ai-for-underserved-domains.md · P1
- **Maturity verdict**: OPEN — GitHub search for "sign language translation community validation" / "deaf led AI governance" returned nothing. WebSearch found only recommendation documents (BDA/WFD's Oct 2025 BSL procurement report, a 2503.01553 review of 111 sign-language-MT papers finding community members "rarely involved in decision-making"), no cited tool, pipeline, or org that has actually built a community-gated release-criteria workflow.
- **Format**: BOTH
- **Data Sources**: MANUAL — a model team submits sample translation outputs (video clips plus the source text/speech they were generated from) and the model's self-reported accuracy metrics for a Deaf review panel to score against the community rubric; no API exists for "whether a translation is culturally faithful," this is inherently a human-judgment artifact, not data another system already holds.

## The Gap
Northeastern University's March 2026 survey of Deaf and hard-of-hearing people found deep skepticism of sign-language tech — one respondent called such tools "vanity projects" — with co-author Malihe Alikhani arguing the community itself should define "success," not a benchmark number. A CHI 2026 paper on Chinese Deaf content creators reports translation systems "met with strong skepticism... due to risks of misrepresentation." Every cited mitigation so far is a *recommendation* (the BDA/WFD procurement report's deaf-led algorithmic impact assessments) rather than a workflow a model team could actually run before shipping a release.

## The Project
A replacement for WER/accuracy-only release gates: a structured rubric — co-authored with Deaf linguists and community reviewers, covering cultural fidelity, risk of misrepresentation, and explicit interpreter-replacement boundaries (does this tool claim to replace a human interpreter in a context where that's unsafe?) — plus a scheduling/routing service that queues a model's sample outputs to a paid Deaf reviewer panel before each release, logs the panel's verdict (ship/hold/revise-and-resubmit) against a model-card-style record, and publishes that record alongside the release. The centerpiece is the rubric-plus-gating *process* a model team adopts pre-launch, not a new translation model or (unlike this repo's existing `asl-interpreting-deaf-cogovernance-registry`) an after-the-fact audit of a shipped vendor's governance claims, and not (unlike `assistive-ai-codesign-governance-protocol`) a certification of whether co-design happened at all — this is specifically the technical criteria a team uses to decide "is this release good enough to ship," replacing a WER number with a community verdict.

## Tangible Impact
**Population**: the roughly 70 million Deaf sign-language users worldwide (World Federation of the Deaf estimate) who are offered sign-language translation AI as an accessibility tool, and specifically the subset in rural/low-interpreter-access regions these tools are explicitly marketed toward — the exact population the Northeastern survey found distrustful of tools built "without collaboration or insight from the Deaf community."
**Mechanism**: today a team ships a translation model once it clears a WER/accuracy threshold nobody in the Deaf community set or agreed meant "safe to use"; this project forces a community verdict into the release decision itself, so a model that's numerically accurate but culturally misleading or dangerously interpreter-replacing gets held or revised before reaching users, instead of after a backlash.
**Measure**: (1) number of model releases that pass a documented Deaf-panel gate vs. ship on accuracy metrics alone, tracked publicly; (2) Deaf-reviewer-rated trust delta between gated and ungated tools on a shared comparison set; (3) rate of panel-flagged misrepresentation risks that correlate with later real-world complaints (validating the rubric actually predicts harm, not just friction).

## Why Now
Two independent 2026 sources (the Northeastern survey, the CHI 2026 paper) converged within the same research window on the identical framing — community-defined success, not a leaderboard score — and the BDA/WFD procurement report gives a concrete starting rubric to adapt rather than invent from scratch; the missing piece is operationalizing it as a gate teams actually run, not another position paper.

## Skill Angle
Trigger: a model team has a release candidate and wants to know what a Deaf-panel review would likely flag before paying for the full paid-panel review. Inputs: sample translation outputs (video or text) and the source material they translate. Output: a structured pre-check against the rubric's categories (cultural fidelity, misrepresentation risk, interpreter-replacement framing), flagging likely failure points with the specific clip/claim cited — a cheap self-screen before the project's paid human-panel gate, not a replacement for it.

## MVP Sketch
Adapt the BDA/WFD rubric into a scored checklist with 2-3 Deaf linguist/reviewer partners (via an existing Deaf advocacy org), build a simple submission queue (a form plus a reviewer dashboard), and run it against one real open-source sign-translation project's latest release as the pilot case. 3-4 weeks, 1-2 people plus the compensated reviewer panel.

## Risks & Open Questions
- Reviewer capacity and fair compensation is the binding constraint, same as the related governance-registry idea already in this index — this project needs a sustainable reviewer-payment model from day one, not volunteer labor.
- A vendor could treat a "hold" verdict as a PR problem to route around rather than revise for — the gate only works if adoption is externally incentivized (funder requirement, platform policy), which this MVP doesn't yet solve.
- Risk of rubric capture: if reviewers are hand-picked by the same vendor seeking approval, the gate becomes theater — reviewer independence and rotation need to be structural, not a trust-us claim.
- Strongest reason this might already be solved: a sign-translation lab could already be running something like this informally — worth direct outreach to DeepMind's AISLAC or Signapse before assuming greenfield.
