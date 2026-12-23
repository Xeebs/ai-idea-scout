# USSD Bridge: A Reusable Feature-Phone Access Layer for AI Clinical-Triage Backends

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-22-applied-ai-for-underserved-domains.md · P1
- **Maturity verdict**: PARTIAL — gap-analyst found only one demo-stage GitHub PR (`MoXaDe23/healthmate-ai-demo#1`, 1 comment) bundling a USSD simulator as one feature of a larger clinical-triage prototype, one established non-AI USSD telemedicine platform (Babyl, Rwanda — rule/human-staffed triage logic), and one unproven pre-launch effort (Palava Innovations, Liberia); `gh search repos` for "USSD clinical triage AI" / "USSD AI triage" / "feature phone AI health" returned zero results. No maintained, reusable USSD-to-AI-triage-backend component exists.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the telecom side uses Africa's Talking's USSD API (mature, production-grade, widely used across Kenya/Uganda/Tanzania/Nigeria for exactly this kind of session-based menu service) to receive and respond to USSD sessions; on the AI side the bridge calls whatever clinical-triage model/API the deploying org already runs (e.g. a backend like the one described in the HealthMate PR, or a project like TrustedTriage elsewhere in this index) — no manual data entry beyond initial menu-flow configuration.

## The Gap
HealthMate AI's v2.0 PR explicitly bundles a "USSD Simulator" alongside its clinical triage logic as a stop-gap for reaching users on basic feature phones in low-bandwidth East African settings — but it's one feature in a one-comment demo PR, not something another builder can drop into their own triage backend. The two real-world USSD health precedents found (Babyl's established telemedicine menu system, and Liberia's pre-launch Palava Innovations effort) each hand-build the telecom-to-logic bridge from scratch, and neither is a reusable, AI-model-agnostic layer other teams can adopt.

## The Project
A standalone USSD gateway middleware that any AI clinical-triage backend can sit behind without its own team ever touching telecom signaling. It receives a USSD session via a carrier aggregator (Africa's Talking or equivalent), walks the caller through a configurable, clinically-reviewed menu tree (symptom category → follow-up questions → referral guidance), and at each step forwards the caller's selections as structured input to the triage backend's existing API, rendering the backend's response back into the next USSD menu screen (USSD screens are tiny — roughly 182 characters per page — so the bridge also handles pagination/chunking of longer model output). The centerpiece is treating USSD as a first-class, reusable input/output adapter for AI triage systems, the same way a chat widget is for web apps, instead of a one-off feature bolted onto a single prototype.

## Tangible Impact
**Population**: People served by community-health-worker and self-triage programs in regions with GSM coverage but no reliable mobile data — the ITU estimates roughly 2.6 billion people remain offline globally, and a large share of those who do have a phone have only a basic feature phone with SIM/voice/USSD but no internet-capable smartphone, concentrated in exactly the rural East African settings HealthMate's own PR targets.
**Mechanism**: Today an AI triage tool that assumes a smartphone app or web chat simply excludes anyone without one — the only alternative is a phone call to a scarce human. A USSD bridge lets the same triage logic reach anyone with a basic phone and a SIM, at zero data cost, through an interface (dial a short code, pick a number) people in these regions already use for mobile money and airtime.
**Measure**: (1) completion rate of USSD triage sessions (started vs. reached-a-recommendation) compared against the drop-off rates reported for existing menu-based telehealth lines; (2) time-to-referral-recommendation via USSD vs. the existing phone-call-to-supervisor baseline; (3) number of independent triage backends successfully integrated against the bridge's API within a year, as proof the layer is genuinely reusable rather than single-purpose.

## Why Now
Carrier aggregator USSD APIs (Africa's Talking and regional equivalents) are mature, metered, and already running production services at scale across the exact countries this gap concerns — the only missing piece is someone building the generic, triage-backend-agnostic adapter, which the one demo PR found this cycle treats as a single-project feature rather than a reusable layer.

## Skill Angle
A Claude Code skill version: given a description of a clinical-triage decision flow (e.g. a WHO/IMCI-style decision tree or a draft from a project like TrustedTriage) and USSD's hard constraints (short per-screen character limits, numeric-only input, session timeouts, no back-button memory unless built in), the skill drafts or reviews a USSD menu-tree design — flagging dead ends, missing escape/repeat options, and screens that will truncate or confuse a caller — and outputs a corrected flow plus a session-script test file. This is the one-time design-review task a team runs before building the gateway; the project is the always-running middleware that executes the validated flow against live calls.

## MVP Sketch
Scope to one triage domain with an existing decision tree (e.g. fever/respiratory symptom triage) and one carrier API (Africa's Talking's free developer sandbox). Stack: a small Node/Python webhook service implementing Africa's Talking's USSD callback contract, a config-driven menu-tree engine, and a thin adapter calling a stand-in triage API (even a rule-based stub for the MVP). The validating experiment: run 20-30 scripted test sessions simulating real caller paths (including wrong-key presses and timeouts) and measure completion rate and screen-count-to-recommendation before wiring in a real triage backend.

## Risks & Open Questions
- USSD's strict per-screen character budget may force triage logic to be oversimplified relative to what a chat interface could convey — the MVP needs to prove clinically adequate guidance still fits.
- Session timeouts (often 60-180 seconds per screen) could cut off a slower, less tech-familiar caller mid-triage; the design needs a tested resume mechanism, not just a documented limitation.
- Risk that Babyl or a similar established telemedicine operator already has an unpublished AI-backed version of this bridge — worth direct outreach before assuming greenfield.
- Carrier USSD pricing and short-code availability vary by country and often require local regulatory registration, which could dominate deployment timelines more than the engineering.
