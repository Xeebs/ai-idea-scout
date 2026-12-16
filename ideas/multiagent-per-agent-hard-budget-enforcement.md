# Hard Stop: A Per-Agent Token-Quota and Kill-Switch Enforcement Primitive for Multi-Agent Frameworks

- **Status**: EXPLORING
- **Date**: 2026-12-16
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-16-multi-agent-architectures.md · P2
- **Maturity verdict**: PARTIAL — Azure API Management ships a request-path "token-limit policy" that enforces a hard cap before an API call completes, and AWS Budgets supports an account-level kill-switch action, but both are generic API-gateway/cloud-billing controls, not a per-agent token-quota-plus-kill-switch primitive built into a multi-agent orchestration framework (LangGraph/AutoGen/CrewAI). Practitioners (the $127/week-to-$47,000/month postmortem author; a separate Dev.to author who hand-built a per-agent MCP quota) are still hand-rolling this orchestration-layer piece themselves.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — wraps the orchestration framework's own per-agent dispatch loop (LangGraph node execution, AutoGen agent step, CrewAI task step) to intercept each outbound LLM/tool call before it fires, and reads the per-call token/cost usage every major provider API (Anthropic, OpenAI) already returns in its response. Both the dispatch hook points and the usage-reporting fields already exist maturely; what's missing is a connector that treats cumulative per-agent usage as an enforced quota rather than a logged number. MANUAL (skill) — the user pastes a description of their multi-agent architecture (agent roles, expected task cost per role) for a budget-tier and kill-criteria policy draft.

## The Gap
A widely-cited postmortem (dev.to/waxell, corroborated by pub.towardsai.net) describes a 4-agent loop that silently escalated from $127/week to $47,000 over four weeks before anyone noticed — the monitoring existed, enforcement didn't. A separate Dev.to author built a bespoke "per-agent MCP quota" because nothing off-the-shelf stopped one agent from burning 80% of a shared daily budget. CloudZero/Splunk cite Anthropic/UIUC-sourced figures that multi-agent systems burn 5–30x (one study: up to 220x) the tokens of single-agent runs via context accumulation across handoffs — and across every source the explicit framing is "alerts are not enforcement."

## The Project
A drop-in middleware layer for multi-agent orchestration frameworks that enforces a hard, per-agent token/iteration budget inline — before the next call fires, not after a dashboard notices. Each agent in a graph/crew/group-chat gets a declared quota (tokens, dollar-equivalent cost, or retry/iteration count); the middleware intercepts the framework's own per-agent dispatch point, checks cumulative spend against the quota, and either blocks the call, degrades to a cheaper model, or trips a configurable kill-switch (halt just that agent, or cascade-halt its downstream dependents) the moment a quota is breached — turning "an agent ran away" from an incident into a contained, logged, pre-declared event.

Components: framework adapters (LangGraph node wrapper first, then AutoGen/CrewAI); a per-agent quota ledger (tokens, cost, iteration count) checked synchronously before each call; a policy engine for breach actions (block/downgrade/kill-cascade); an audit log of every quota check and breach.

## Tangible Impact
**Population**: Engineering teams running production multi-agent pipelines on LangGraph, AutoGen, or CrewAI with real per-call API spend — the same cohort as the cited $47k-postmortem author and the per-agent-MCP-quota author, both of whom built this themselves in the last 30 days because no framework shipped it.
**Mechanism**: Today a single misbehaving or looping agent can silently consume an outsized share of a shared budget for days before a cost dashboard alert reaches a human; inline per-agent enforcement stops the call itself at the moment of breach, so the blast radius of a runaway agent is capped by the declared quota, not by how fast someone notices a graph on a dashboard.
**Measure**: (1) Maximum overspend past a declared per-agent quota before the system halts, measured on an injected runaway-loop test (target: near-zero overshoot vs. the $127→$47,000 unbounded-growth case). (2) Time from quota breach to call-blocked, target sub-second vs. the postmortem's multi-week detection lag. (3) Legitimate-task completion rate unaffected by quota enforcement on a pilot team's normal workload (confirming the gate doesn't false-positive on healthy agents).

## Why Now
The $47k/month postmortem and the per-agent-MCP-quota post both surfaced in the last 30 days, and UIUC/Anthropic-sourced multi-token-multiplier figures are now being cited by cost-management vendors (CloudZero, Splunk) — cost runaway in multi-agent systems has become a named, urgent problem precisely as teams scale past toy demos, while the orchestration frameworks' own per-call hook points (LangGraph node execution, AutoGen's step loop) have matured enough in 2026 to intercept cleanly without forking the framework.

## Skill Angle
Given a description of a planned or existing multi-agent architecture (agent roles, what each is expected to cost per task, how failures currently cascade), draft a per-agent budget tier and a kill-switch policy (block vs. degrade vs. cascade-halt) for each role, plus flag any agent whose role (e.g., unbounded retry loops, recursive delegation) makes it a likely runaway-cost candidate. A one-shot design review useful before committing to the middleware build.

## MVP Sketch
2–3 weeks, 1–2 people: build a LangGraph node-wrapper that reads cumulative token/cost usage per agent from a SQLite ledger, checks it against a configured quota before each call, and trips a block-or-kill action on breach. Experiment: replay the postmortem's 4-agent escalation pattern against the wrapped graph with a $50 quota per agent; if the wrapped run halts near $50 instead of running to $47,000-scale, the enforcement model is validated.

## Risks & Open Questions
- The strongest reason this might already be solved: a framework vendor (LangGraph, CrewAI) could ship native per-agent budget enforcement directly on top of their existing checkpoint/dispatch primitives, since they already own the dispatch loop.
- A hard kill mid-task risks leaving shared state half-applied — this needs to compose with (not duplicate) this repo's existing checkpoint/rollback and dead-letter work rather than kill blindly.
- Cost visibility differs across providers and self-hosted models (no per-call dollar figure for a local model) — the quota mechanism needs a token-count or compute-time fallback for setups without metered dollar cost.
- Setting a sane default quota per agent role without per-team tuning may be the hardest part — too tight and legitimate tasks get blocked, too loose and the guarantee is cosmetic.
