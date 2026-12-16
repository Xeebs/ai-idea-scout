# Resolved Cost: A Cost-Per-Successful-Call Measurement Tool for Voice Agents

- **Status**: PUBLISHED (promoted 2026-12-16 cycle 478: evidence density — ≥2 independent threads, smallest.ai's cost-analysis guidance, Inworld's and Vapi's own cost docs all independently recommending the same cost-per-resolved-call reframe with no tool found that computes it)
- **Date**: 2026-12-16
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-16-voice-multimodal-agents.md · P7
- **Maturity verdict**: OPEN — targeted search for the exact metric found no named product; Retell's KPI dashboard template and Voiceflow's analytics show call-success-rate and cost as separate figures a user would have to manually divide, with no vendor or open-source tool computing or surfacing the ratio directly.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — pulls call cost/usage data from the voice platform's own billing/usage API (Retell, Vapi, Twilio Voice Insights, and Telnyx all expose mature, documented usage-export APIs today) and outcome/disposition data from the same platform's call-disposition field where one exists. MANUAL (skill MVP path) — the user exports/pastes a CSV of calls with cost and outcome columns, with a clearly-scoped upgrade path to the CONNECTED version.

## The Gap
Practitioner guidance repeatedly recommends this reframing — "calculate the cost per successful call rather than just the cost per minute" (smallest.ai), with the synthesized consensus that "a low headline price can't make up for poor completion rates." Inworld's and Vapi's own cost docs flag context/token growth over a call as the main hidden cost driver. Every source found is prescriptive advice rather than a pointer to an existing dashboard that computes this; the gap-analyst's multi-source search confirmed no named product exists.

## The Project
A small tool that joins two data sources a voice-agent team already has — a per-call cost log (from the platform's billing/usage API) and a per-call outcome/resolution tag (from the platform's own outcome field, a CRM, or a manual tag) — and computes cost-per-resolved-call as a first-class, trended metric, broken down by call type/intent, agent version, and time period, alerting when the ratio moves even if raw per-minute cost looks flat (e.g., success rate quietly dropping while per-minute cost stays the same).

Core loop: pull call records with cost + duration from the usage/billing API → pull or accept resolution/outcome tags per call → compute cost ÷ resolved-calls per segment → surface trend and segment breakdown, flagging "price looks fine, true unit cost just got worse" cases.

Components: usage/billing connector adapters (Retell, Vapi, Twilio, Telnyx); outcome-tag ingestion (platform disposition field, or CSV/webhook for manual tagging); metric computation and segmentation engine; trend dashboard with threshold alerting.

## Tangible Impact
**Population**: operators running production voice-agent deployments at meaningful call volume on platforms like Retell, Vapi, Twilio, or Telnyx for support/sales/scheduling calls — a population in the thousands given the current voice-AI vendor landscape — who today make build/optimize/pricing decisions off a per-minute number that practitioner consensus says is the wrong unit.
**Mechanism**: replaces a misleading per-minute figure with actual unit economics, so a team stops being fooled by a "cheaper" per-minute rate that costs more per successful outcome because of a worse completion rate — directly changing which vendor/config/prompt version a team chooses.
**Measure**: whether a team's previously-assumed per-minute ranking of two configurations flips once ranked by cost-per-resolved-call; how many weeks earlier the tool's trend alert catches a resolution-rate regression versus a general cost dashboard; number of teams that switch a vendor/prompt decision after seeing the tool's number.

## Why Now
The missing piece is purely the join of data that already exists on every major voice platform (cost logs, outcome tags), not new capability — the digest shows this is pure prescriptive advice today with zero named tooling despite the components already being present, making it buildable immediately.

## Skill Angle
Trigger: a team wants to settle a build-vs-buy or vendor-A-vs-vendor-B cost debate right now, or just got a monthly bill and wants the real number before the next planning meeting. Inputs: a CSV/export of calls with at minimum cost (or duration + rate) and an outcome/resolution field (even a rough manual tag), pasted or uploaded. Output: cost-per-resolved-call overall and by segment, with the comparable raw cost-per-minute shown alongside so the gap is visible, plus one flagged insight (e.g., "segment X looks cheap per-minute but is your most expensive per resolved call"). The skill is a single pass over a static export; the project automates the same computation continuously against live platform data.

## MVP Sketch
Build adapters for one or two platforms' usage-export APIs (e.g., Vapi and Retell, both expose call logs with cost and a disposition field), a join-and-compute script, and a minimal report showing cost-per-resolved-call trended weekly and segmented by call type. Validate with one real team's call history: does the computed ranking of their own agent-config variants differ from what their current per-minute dashboard implies? Stack: Python, platform REST APIs, a lightweight BI layer or generated report.

## Risks & Open Questions
- "Resolved" is not consistently defined across platforms or even within one team's own tagging discipline — the metric's trustworthiness depends on outcome-tag quality, which may be the real unsolved problem this project relocates rather than fixes.
- If a platform's own dashboard team ships the ratio natively, this project's differentiation shrinks to multi-platform comparison only.
- Some teams may resist a vendor/config decision changing based on a new metric if it contradicts an existing relationship or sunk cost.
- Retroactive outcome tagging may be unavailable for historical calls, limiting trend analysis to data collected going forward only.
