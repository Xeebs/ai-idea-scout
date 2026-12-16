# Hard Stop: A Per-Agent Token-Quota and Kill-Switch Enforcement Primitive for Multi-Agent Frameworks

A four-agent pipeline ran quietly at $127 a week. Four weeks later it was costing $47,000. Nobody missed an alert — the monitoring was there the whole time. What wasn't there was anything that could actually stop the call before it fired. That gap between "we got notified" and "it couldn't happen" is where this idea lives.

## The Gap

The $47k postmortem (dev.to/waxell, corroborated by a pub.towardsai.net write-up of the same incident) is the sharpest version of a pattern showing up across the multi-agent space right now: teams have cost dashboards, and cost dashboards are not enforcement. A separate Dev.to author independently hand-built a "per-agent MCP quota" for the same reason — nothing off-the-shelf stopped a single agent from quietly eating 80% of a shared daily budget. These aren't isolated complaints; they're two different people, in the same window, reaching for the same missing primitive and building it themselves because it didn't exist to reach for.

The scale of what's at stake isn't hypothetical either. CloudZero and Splunk now cite Anthropic- and UIUC-sourced figures showing multi-agent systems burn 5–30x the tokens of an equivalent single-agent run — one UIUC study found spikes up to 220x — almost entirely driven by context accumulating across handoffs. That's not a rounding error on a budget; it's the mechanism by which $127/week becomes $47,000/month while the "alerts" are technically firing the whole time.

Here's the honest caveat, straight from the research: the building blocks for inline enforcement already exist, just one layer down. Azure API Management ships a real request-path token-limit policy that enforces a hard cap before a call completes. AWS Budgets supports an account-level kill-switch action. Both are genuine, mature, pre-call enforcement — but they operate at the API-gateway or cloud-billing layer, not inside a multi-agent orchestration framework's own dispatch loop. Nothing checks "has this specific agent, in this specific graph, already spent its declared quota" before the next LangGraph node, AutoGen step, or CrewAI task fires. That's the orchestration-layer piece the postmortem author and the MCP-quota author were both left building from scratch — and it's the strongest reason this might look "basically solved" when it isn't: the adjacent infrastructure is mature, the specific primitive sitting on top of it is not.

## The Project

Hard Stop is a drop-in middleware layer that enforces a hard, per-agent budget inline — before the next call fires, not after a dashboard notices. Each agent in a graph, crew, or group-chat declares a quota: tokens, dollar-equivalent cost, or a retry/iteration ceiling. The middleware hooks the framework's own per-agent dispatch point, checks cumulative spend against that quota synchronously, and on breach does one of three things: blocks the call, degrades the agent to a cheaper model, or trips a configurable kill-switch — halting just that agent, or cascading the halt to whatever downstream agents depend on it. The effect is that "an agent ran away" stops being a multi-week discovery story and becomes a contained, logged, pre-declared event that resolves in under a second.

The pieces: framework adapters (a LangGraph node wrapper first, AutoGen and CrewAI to follow), a per-agent quota ledger tracking tokens, cost, and iteration count, a policy engine deciding what a breach triggers, and an audit log of every check and every trip — so a team gets an actual record of what was stopped and why, not just a bill that stopped growing for unclear reasons.

It's worth being direct about what this project doesn't claim to replace: it has to compose with, not duplicate, checkpoint and rollback mechanics already in play elsewhere, because a hard kill mid-task risks leaving shared state half-applied. And cost visibility genuinely differs across providers — a self-hosted model doesn't hand back a per-call dollar figure the way a metered API does, so the quota mechanism needs a token-count or compute-time fallback, not just a dollar gate, to work everywhere this gap actually shows up.

## Tangible Impact

**Population**: Engineering teams running production multi-agent pipelines on LangGraph, AutoGen, or CrewAI with real per-call API spend — the same cohort as the cited $47k-postmortem author and the per-agent-MCP-quota author, both of whom built this themselves in the last 30 days because no framework shipped it.
**Mechanism**: Today a single misbehaving or looping agent can silently consume an outsized share of a shared budget for days before a cost dashboard alert reaches a human; inline per-agent enforcement stops the call itself at the moment of breach, so the blast radius of a runaway agent is capped by the declared quota, not by how fast someone notices a graph on a dashboard.
**Measure**: (1) Maximum overspend past a declared per-agent quota before the system halts, measured on an injected runaway-loop test (target: near-zero overshoot vs. the $127→$47,000 unbounded-growth case). (2) Time from quota breach to call-blocked, target sub-second vs. the postmortem's multi-week detection lag. (3) Legitimate-task completion rate unaffected by quota enforcement on a pilot team's normal workload (confirming the gate doesn't false-positive on healthy agents).

## Try It

No companion skill has been written for this idea yet — it's tagged `Format: BOTH` in the idea file, with a sketched skill angle (feed in a planned or existing multi-agent architecture and get back a draft per-agent budget tier and kill-switch policy, plus a flag on any role prone to runaway cost) waiting for a future pipeline cycle to build out as a real, tested `skills/` package. Check back on `skills/multiagent-per-agent-hard-budget-enforcement/` in this repo, or follow the idea file directly: `ideas/multiagent-per-agent-hard-budget-enforcement.md`.

---

Surfaced from `research/2026-12-16-multi-agent-architectures.md`, pattern `P2`.
