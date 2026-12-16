# Resolved Cost: A Cost-Per-Successful-Call Measurement Tool for Voice Agents

Every voice-AI vendor's pitch deck leads with a per-minute rate, and every team comparing vendors ends up staring at the same spreadsheet column, trying to decide who's cheaper. But per-minute cost is the wrong number to optimize — and the industry's own cost-analysis guidance already says so. The tool that actually computes the right number doesn't exist yet.

## The Gap

Practitioner guidance keeps converging on the same reframe: "calculate the cost per successful call rather than just the cost per minute," as smallest.ai puts it, with the broader consensus being that "a low headline price can't make up for poor completion rates." Inworld's and Vapi's own cost documentation separately flag context and token growth over the course of a call as the real hidden cost driver — not the advertised per-minute rate. Three independent sources, all pointing at the same blind spot.

What's missing is the tool. Every one of these is prescriptive advice — "you should measure this" — not a pointer to a dashboard that does it. The closest things that exist are Retell's KPI dashboard template and Voiceflow's analytics, and both show call-success-rate and cost as two separate numbers a human still has to pull up a calculator and divide by hand. A targeted search for an existing product that computes cost-per-resolved-call directly came up empty. The data a team needs is already sitting in their own platform — it's just never been joined into the one number that would change their decision.

## The Project

The idea is deliberately unglamorous: join two data sources a voice-agent team already has, and compute the ratio that practitioner consensus says actually matters. One side is a per-call cost log, pulled from the platform's own billing/usage API — Retell, Vapi, Twilio Voice Insights, and Telnyx all expose mature, documented usage-export endpoints for this today. The other side is a per-call outcome or resolution tag, which can come from the platform's own disposition field, a connected CRM, or a manual tag where nothing more automated exists.

The core loop: pull call records with cost and duration from the usage/billing API, pull or accept resolution tags per call, compute cost divided by resolved-calls per segment, then surface that as a trended, segmented metric — by call type or intent, by agent version, by time period — with alerting when the ratio moves even while the raw per-minute number looks perfectly flat. That last part is the actual value: a team can watch its per-minute cost stay identical for months while its true cost per successful outcome quietly climbs because completion rates are slipping, and a per-minute-only dashboard will never tell them.

The components are: usage/billing connector adapters for Retell, Vapi, Twilio, and Telnyx; an outcome-tag ingestion layer that reads the platform's disposition field or accepts a CSV/webhook for manual tagging; a metric computation and segmentation engine; and a trend dashboard with threshold alerting.

## Tangible Impact

**Population**: operators running production voice-agent deployments at meaningful call volume on platforms like Retell, Vapi, Twilio, or Telnyx for support/sales/scheduling calls — a population in the thousands given the current voice-AI vendor landscape — who today make build/optimize/pricing decisions off a per-minute number that practitioner consensus says is the wrong unit.
**Mechanism**: replaces a misleading per-minute figure with actual unit economics, so a team stops being fooled by a "cheaper" per-minute rate that costs more per successful outcome because of a worse completion rate — directly changing which vendor/config/prompt version a team chooses.
**Measure**: whether a team's previously-assumed per-minute ranking of two configurations flips once ranked by cost-per-resolved-call; how many weeks earlier the tool's trend alert catches a resolution-rate regression versus a general cost dashboard; number of teams that switch a vendor/prompt decision after seeing the tool's number.

## Try It

A standalone skill isn't written yet — this idea is tagged Format: BOTH, but only the project side currently has a build plan. The skill version, once it exists, would be a single-pass tool: hand it a CSV export of calls (cost or duration-plus-rate, plus an outcome/resolution column, even a rough manual tag) and it returns cost-per-resolved-call overall and by segment, shown alongside the plain cost-per-minute number so the gap between the two is visible, plus one flagged insight like "this segment looks cheap per-minute but is your most expensive per resolved call." Check back at `skills/voice-agent-cost-per-resolved-call-metric/` for when that lands — once it does, the README is written to be pasted straight into any AI chat tool, or the whole folder can be dropped into `~/.claude/skills/` for Claude Code.

Worth being direct about the risk this project runs into on day one: "resolved" isn't consistently defined across platforms, or even within one team's own tagging habits. This metric is only as trustworthy as the outcome tags feeding it — which means this project may be relocating the real unsolved problem (consistent outcome tagging) rather than fixing it outright. And if a platform ships this ratio natively in its own dashboard, the project's differentiation shrinks down to cross-platform comparison only.

Surfaced from `research/2026-12-16-voice-multimodal-agents.md`, pattern `P7`.
