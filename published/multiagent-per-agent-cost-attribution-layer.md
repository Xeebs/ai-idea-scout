# Which One: A Per-Agent Cost and Latency Attribution Layer for Multi-Agent Runs

Your five-agent pipeline just cost three times what it did last week. Every tracing tool you've already wired up — Langfuse, AgentOps, Arize/Phoenix — can tell you the run cost $14.82 and took 9.3 seconds. None of them can tell you that agent 3 of 5 accounted for 70% of it. So you open the trace viewer and read spans by hand, agent by agent, until you find the one that's gone rogue. That's the workaround teams have quietly standardized on, and it's the gap this idea targets.

## The Gap

Multi-agent pipelines of three or more specialized agents are common enough now that teams running them have mostly already adopted mature tracing platforms — Langfuse, Helicone, AgentOps, Arize/Phoenix all attach token and cost data to spans, and that building-block layer is genuinely saturated. But per multiple independent 2026 comparison write-ups (Bigeye, nOps, and several dev.to pieces), what these platforms give you is trace- and request-level cost, not native per-agent attribution within a chained run. When a pipeline gets slow or expensive, the honest answer to "which agent did this" is still: hand-tag an `agent.id` onto your spans yourself, because the tool you're paying for won't do it out of the box.

There's a second, noisier piece of evidence worth naming carefully: a secondhand-cited GitHub Blog figure claims three-agent demo workflows costing $5-50 have ballooned into $18,000-90,000/month bills in production, blamed on uncontrolled inter-agent call loops. That number is unverified and this digest flags it as such — it shouldn't be the thing this idea leans on. What should: multiple independent sources, not one blog post, describing the same manual-tagging workaround as the status quo. That's the real, demonstrable pain, and it doesn't need a scary number to be worth fixing.

## The Project

The idea isn't another observability platform — it's a thin attribution and rollup layer that sits on top of the tracing a team already has running. It ingests spans already being emitted (OpenTelemetry GenAI conventions, or native exports from Langfuse, AgentOps, Arize/Phoenix), applies a standard `agent.id`/`agent.role` tag — auto-detected from common framework instrumentation where possible, declared where not — and turns the aggregate number teams currently stare at into a per-agent rollup: "agent 3 of 5 accounts for 70% of this run's cost and 90% of its failures," rather than one blended figure for the whole pipeline.

On top of the rollup sits a budget/anomaly watcher that compares each agent's live spend and call count against its own historical baseline. That's the piece aimed specifically at the runaway-inter-agent-loop failure mode behind the cost-explosion anecdotes — catching it mid-run instead of on next month's invoice.

Components: a span-ingestion adapter for OTel GenAI conventions plus the three major tracing exports; the `agent.id`/`agent.role` tagging convention and its auto-detection heuristics; a per-agent cost/latency/failure-rate rollup dashboard and query API; and the per-agent anomaly watcher.

## Tangible Impact

**Population**: Engineering teams running chained multi-agent pipelines of three-plus agents in production — the same cohort the MAST study measured at a 41%-86.7% failure rate across 1,642 execution traces in 7 open-source frameworks, and who are already paying for per-request tracing precisely because their multi-agent systems carry real cost and latency stakes.

**Mechanism**: Today, a cost or latency spike means manually reading spans one agent at a time until someone finds the culprit, or finding out only when the bill arrives. A per-agent rollup converts the first case into a direct lookup. The anomaly watcher converts the second into a near-real-time alert pointed at the specific agent whose behavior changed, instead of the pipeline as a whole.

**Measure**: time to identify the agent responsible for a cost or latency spike, from hours of manual trace-reading to minutes, measured on a pilot team's real incidents; attribution accuracy under injected faults — deliberately make one agent in a 4-5 agent pipeline expensive or slow and check how reliably the tool names the right one; and the share of cost overruns caught by the anomaly watcher within the same billing period versus caught only at the monthly invoice, on pilot teams' production traffic.

## Why Now

OpenTelemetry's GenAI semantic conventions and the major tracing platforms matured enough through 2026 that most of the raw per-span data this needs already exists. That's what makes this a thin, fast layer rather than a from-scratch observability platform to build and sell against three entrenched incumbents — the hard part (getting the telemetry in the first place) is already done industry-wide.

## Try It

A skill version of this doesn't exist yet — the project's Format is tagged BOTH, but no `skills/` directory has been written for it. If a skill does get synthesized, the angle would be: given a description of a team's pipeline (which agents exist, what tracing platform is already in use, whether spans carry an agent identifier yet), review the setup and draft the specific tagging scheme and rollup queries to get per-agent attribution working on existing trace data — a one-shot design pass before committing to the always-on watcher.

## The Honest Risks

The most direct competitive threat is the obvious one: Langfuse or Arize could ship native per-agent attribution themselves and absorb this as a feature, since they already own the span data and the customer relationship. The cost-explosion figure motivating part of this gap is explicitly unverified — the case for building this rests on the manual-tagging workaround independently reported across multiple comparison pieces, not the disputed five-figure-bill anecdote. Auto-detecting `agent.id` may not generalize across frameworks that don't already emit a consistent identifier, which would push more pipelines toward manual tagging than hoped. And in pipelines with shared or batched calls — one LLM call serving two agents' sub-tasks at once — splitting cost cleanly between them may be a genuinely ambiguous problem, not just an unbuilt one.

---

Surfaced from `research/2026-12-15-multi-agent-architectures.md`, pattern `P4`.
