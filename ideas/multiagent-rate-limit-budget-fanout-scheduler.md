# Throttle Plan: A Rate-Limit, Budget, and Fallback-Aware Fan-Out Scheduler for Multi-Agent Systems

- **Status**: PROPOSED
- **Date**: 2026-12-22
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-22-multi-agent-architectures.md · P4
- **Maturity verdict**: PARTIAL — WebSearch found only a scattered handful of matches: `specsmith` (a real CLI that paces provider requests against rolling RPM/TPM windows) is the one credible fit; several promising-sounding names (`oxios-kernel`, `punch-kernel`) turned out to be unrelated projects on inspection. An academic preprint (arXiv 2611.40366, rolling-horizon CP-SAT scheduling for LLM agent fleets under rate limits) exists with no confirmed released code. No maintained, adopted, general-purpose scheduling layer found; LangGraph/CrewAI/AutoGen confirmed not to solve this out of the box.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads live rate-limit/usage telemetry directly from each LLM provider's own API responses (e.g. OpenAI's `x-ratelimit-remaining-requests`/`x-ratelimit-remaining-tokens` headers, Anthropic's equivalent rate-limit headers). These headers already exist maturely on the provider side; no third-party MCP connector currently aggregates them across providers, so the project's own header-parsing/usage-tracking layer is the piece that has to be built from scratch.

## The Gap

A practitioner write-up on orchestrating ten concurrent agents ("Orchestrating 10 AI Agents: Patterns That Actually Work," Dev.to, cited in the digest) states plainly that "you should not assume your providers, tools, or budgets can handle your ideal fan-out," and that handling rate limits and model fallback mattered more in practice than which orchestration pattern (fan-out/fan-in, supervisor-hierarchy, swarm) was chosen. The author frames this as something they had to hand-build and warn others about — existing orchestration frameworks document coordination topology (DEV.to's "6 production patterns," Azure's AI agent design-patterns guide) but not budget-aware scheduling. The multi-channel search behind this came up thin enough that two plausible-sounding GitHub hits (`oxios-kernel`, `punch-kernel`) turned out to be unrelated projects — `punch-kernel` is literally a Rust crate for a fighting-game combat system, a keyword false positive, not evidence of a crowded space.

## The Project

A framework-agnostic scheduling sidecar that sits between a multi-agent orchestrator and the LLM provider calls it fans out. It ingests a declared topology (how many concurrent agents, which providers/models each calls, a target throughput, and a token/dollar budget), continuously tracks each provider's live rate-limit state from real response headers, and plans — rather than just retries — the next batch of calls: queuing when near a limit, reordering by priority, and routing to a declared cheaper/faster fallback model when the primary provider is saturated, instead of discovering a 429 storm or a blown budget only after it happens.

Core loop: observe live per-provider rate-limit and spend state → plan the next dispatch batch (a rolling-horizon scheduler, not a one-shot bin-pack) → dispatch with backpressure → update the shared budget ledger → replan. Components: a rate-limit telemetry collector (per-provider header parser), a budget ledger (token/dollar caps per run and per agent), the scheduler/planner itself (start with a simple token-bucket + backpressure policy, graduate to a rolling-horizon planner), a declarative fallback-model router per task type, and thin adapters for LangGraph, CrewAI, and AutoGen so it drops into an existing pipeline rather than replacing it.

## Tangible Impact

**Population**: Engineering teams running production multi-agent fan-out pipelines — concurrent calls from 5 or more agents against commercial LLM APIs in a single task — the exact shape of workload the "Orchestrating 10 AI Agents" write-up was describing. The digest's evidence doesn't support a reliable population-size estimate beyond this practitioner account plus the framework vendors' own fan-out primitives (LangGraph's `Send` API, CrewAI's parallel tasks, AutoGen's `GroupChat`) existing at all — which confirms real demand for the fan-out pattern itself, even though no size figure can be honestly cited here.

**Mechanism**: Today, teams hand-roll ad hoc retry/backoff and fallback logic per project, the way the source write-up describes doing. A shared scheduling layer means a multi-agent run stops failing mid-batch when one provider hits its rate limit, stops burning unplanned spend because nothing was watching the budget ledger proactively, and lets a team declare "fall back to a cheaper model under load" once instead of re-deriving it per pipeline.

**Measure**: (1) rate-limit-caused run failure rate — the fraction of fan-out batches abandoned or erroring on 429/5xx — before vs. after adoption; (2) wall-clock completion time for a fixed fan-out workload under a constrained rate-limit budget, scheduler vs. naive retry-with-backoff; (3) the fraction of runs that exceed a declared token/dollar budget before vs. after the ledger is wired in.

## Why Now

The pattern is freshly evidenced this cycle by a practitioner explicitly naming budget/rate-limit handling as the dominant practical failure point ahead of orchestration-pattern choice, and by a same-window academic preprint (arXiv 2611.40366) proposing rolling-horizon scheduling for exactly this problem with no released code yet — there's a current research basis to build from without having to invent the scheduling theory from scratch, and no shipped artifact has claimed it yet.

## Skill Angle

A pre-flight design skill, separate from the runtime scheduler project. **Trigger**: a developer about to wire up a multi-agent fan-out pipeline across one or more LLM providers, before the pipeline is built. **Inputs**: MANUAL — the user describes or pastes their intended topology (number of concurrent agents, which providers/models each will call, expected calls-per-minute, and a target token/dollar budget); there is nothing to connect to yet since the pipeline doesn't exist. **Output**: a drafted scheduling/fallback-chain policy (e.g. a YAML config matching the project's own schema) plus a plain-language risk note flagging where the declared topology will likely hit each named provider's typical published rate limits, so a team can review and adjust the design before committing engineering time to the runtime scheduler itself.

## MVP Sketch

A Python sidecar library wrapping the OpenAI and Anthropic SDKs, parsing their rate-limit response headers into a shared in-memory ledger, plus a simple token-bucket scheduler (skip the CP-SAT planner for v1) that holds/queues calls approaching the limit and falls back to a declared cheaper model after a configurable queue-wait threshold. Validating experiment: run a fixed 20-agent fan-out workload against a deliberately rate-limited mock provider, with and without the scheduler, and measure failed-batch rate and total completion time. Buildable by 1-2 people in 2-4 weeks as a library plus a benchmark harness.

## Risks & Open Questions

- `specsmith` may already cover more of this than the digest's search surfaced — worth a direct feature comparison before building, not just trusting the one-line verdict note.
- Any framework vendor (LangGraph, CrewAI, AutoGen) could ship native budget-aware scheduling at any point, which is exactly the gap this idea bets is currently open — framework-agnostic adapters reduce but don't eliminate that risk.
- A simple token-bucket-plus-backpressure policy might capture most of the real-world value with far less engineering than a rolling-horizon planner; the MVP should prove or disprove that before investing in the fancier scheduler.
- Fallback-model routing changes output quality, not just cost and latency — adoption needs an explicit quality-regression check alongside the throughput win, or teams will reasonably refuse to turn it on.
