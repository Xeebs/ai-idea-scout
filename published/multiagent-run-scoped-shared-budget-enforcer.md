# Shared Purse: A Run-Scoped, Pre-Call-Enforced Token Budget Shared Across a Multi-Agent Run

A team ships a multi-agent pipeline, sets a sane-looking per-agent token quota on each of its five agents, and still ends up with a five-figure overnight bill. Nobody's agent individually breached its limit. The run did. That's the gap a per-agent-only budget scheme structurally can't close, and it's the one this project closes instead.

## The Gap

The practitioner evidence for this is unusually dense and unusually specific. A Microsoft-affiliated post states the problem in one line: "a budget each agent counts on its own is not a true run budget." Three independent dev.to write-ups — "the-47000-agent-loop-why-token-budget-alerts-arent-budget-enforcement," "the-47k-agent-loop-why-logging-monitoring-and-maxtokens-all-failed-to-stop-it," and "the-cost-circuit-breaker-how-we-prevent-runaway-spending-across-9-ai-agents" — all describe teams hand-rolling ad hoc circuit breakers because nothing standard does this for them. An OpenAI community thread asking, plainly, "has anyone actually solved runaway agent costs? Looking for patterns beyond logging," sits unanswered. A March-2026 Gartner survey (cited secondhand — treat as directional, not verified) puts AI FinOps guardrail adoption at only 44% of organizations.

A GitHub search for existing implementations — "multi-agent token budget enforcement," "run scoped cost control agents," "agent cost circuit breaker," "llm budget enforcer pre-call" — turned up exactly two solo-scale projects: `devsoniclk/tripwire` (1 star, pushed the same day as this digest) and `rejisterjack/fuse` (0 stars, last pushed almost a month prior). Neither shows evidence of real adoption. No FinOps or observability vendor was found claiming true pre-call, run-scoped (as opposed to per-agent) enforcement. The gap isn't that nobody's thought about agent cost control — it's that every existing answer counts the wrong unit.

## The Project

The fix is a middleware layer that checks one shared, pooled budget before every outbound call from any agent in a run — not a quota each agent counts on its own, but a single ledger keyed by run ID that every agent's next call has to clear first. An agent whose share of the work balloons can still draw from the pool without anyone having pre-tuned a per-agent silo for it; a runaway loop in any one agent still trips the shared ceiling before the aggregate run blows past what was actually approved. That's the exact failure a per-agent-only scheme misses: five agents each individually "within quota," the run as a whole nowhere close to it.

Four pieces make this work. A shared budget ledger keyed by run ID, checked synchronously before every call, is the core. A framework adapter layer hooks into each orchestration framework's existing per-call dispatch point — LangGraph's node execution first, then AutoGen's step loop and CrewAI's task step — so nothing has to fork the framework to get a clean interception point. A configurable breach policy decides what happens at the ceiling: hard-stop the run, degrade every agent to a cheaper model, or freeze new agent spawns while letting in-flight calls finish. And an audit log attributes spend per agent within the shared pool, so post-run accounting still tells you where the money went even though the enforcement itself never looked at any single agent's slice.

## Tangible Impact

**Population**: Engineering teams running production multi-agent pipelines on LangGraph, AutoGen, or CrewAI, where the unit that actually matters for cost approval is the whole run or project — not any single agent's slice of it. This is the same cohort behind the $47k-loop postmortems and the unanswered OpenAI thread, specifically teams whose task allocation across agents shifts dynamically enough that a fixed per-agent quota either blocks legitimate work outright or sets so loose that the aggregate run still runs away unchecked.

**Mechanism**: Today a team picks between two bad defaults. Set per-agent quotas tight, and legitimate work gets blocked the moment one agent's share of a task balloons past its slice. Set them loose enough to avoid that, and the aggregate run can still blow the real budget — because no single agent individually crossed its own line, so nothing ever fires. A shared, pre-call-checked ledger sidesteps the trade-off entirely: it checks the number that was always the one that mattered — the run's pooled spend — at the moment of each call, regardless of how spend happens to land across agents.

**Measure**: (1) Maximum overspend past a declared run-level budget on an injected runaway test where every individual agent stays comfortably under a generous per-agent cap but the aggregate should still breach the shared ceiling — target near-zero overshoot, on a case a per-agent-only scheme is shown not to catch at all. (2) Time from shared-budget breach to the next call actually being blocked, sub-second target. (3) Legitimate-task completion rate on a pilot team's normal, unevenly-distributed workload, unaffected by the shared-pool check — confirming the pooled model doesn't trade false positives for the false negatives it fixed.

## Why Now

The same $47k-loop postmortem and the same unanswered OpenAI thread keep resurfacing across multiple independent 2026 write-ups — this is a live, recurring complaint, not a one-off. More concretely, the plumbing this idea needs has only recently matured: LangGraph's node-execution hook and AutoGen's step loop are now clean enough to intercept every outbound call without forking the framework. The interception point exists; only the shared-ledger logic sitting behind it doesn't.

## Try It

No companion skill has been written for this idea yet — the project itself is the runtime middleware, and the skill angle (drafting a run-level budget allocation policy before the middleware exists) is still open for a future cycle. Check `skills/` in the repo for an update.

## A note on the companion idea

This repo already published a close relative one cycle earlier: [Hard Stop: A Per-Agent Token-Quota and Kill-Switch Enforcement Primitive for Multi-Agent Frameworks](multiagent-per-agent-hard-budget-enforcement.md), drawn from the same underlying evidence base. That one enforces a quota per individual agent. This one is the deliberately different, pooled/run-scoped mechanism the evidence explicitly argues per-agent enforcement doesn't cover — the two are complementary, not substitutes, and in practice would likely ship as the same middleware's two configuration modes rather than as competing tools.

Worth naming plainly: a framework vendor could ship this natively, since they already own the same dispatch hook this project needs. And a hard run-wide stop risks leaving multiple agents' shared state half-applied at once — a sharper version of a problem the per-agent case has too — so this needs to compose with checkpoint/rollback work rather than kill blindly. Setting a sane default pool size without knowing in advance how work will distribute across agents may be the hardest open question: too generous and the check is cosmetic, too tight and ordinary uneven task allocation gets wrongly blocked.

Surfaced from `research/2026-12-17-agentic-ai-autonomous-agents.md`, pattern `P4`.
