# Bus Trace: A Swarm-Wide Message-Bus Attribution Layer for Multi-Agent Root-Causing

Fifty agents exchange two hundred messages, something fails downstream, and the person on call has no better tool than scrolling a raw log by hand. That's not a hypothetical — it's the exact complaint a developer posted on dev.to this year, and it's representative of where multi-agent observability actually stands in late 2026: plenty of tracing that tells you Agent A called Agent B, and almost nothing that tells you why B got picked over C, or what happened to the context that didn't survive the handoff.

## The Gap

Redis put a name to this in their August 2026 engineering blog, "Multi-agent observability: why one trace isn't enough": once more than one agent is in the loop, the hard part stops being *that* a call happened and becomes *why* this agent was chosen over its alternatives, and what got dropped or compressed when control passed between them. Two independent dev.to write-ups converge on the same complaint from different angles — one is the "50 agents, 200 messages, can't find the root cause" post, the other is a broader survey of the 2026 agent-observability landscape that cites an MLflow analysis ranking message-bus visibility as the single most-missing capability across multi-agent tracing tools. Three sources, a few months apart, all landing on the same unsolved problem rather than a quirk of one product.

And the state of the art isn't close. Redis's own proposed correlation method — arguably the most concrete attempt anyone has published — only identifies the actually-responsible agent 53.5% of the time across 127 failure logs. That's an experimental result from a vendor's own blog post, not a shipped tool. A multi-channel search (GitHub repos, the web, papers) for anything further along turned up nothing: the two dev.to posts cited above don't even agree on the basic shape of a fix, one assuming shared telemetry and the other a message-bus-plus-envelope pattern. Nothing has converged into an implementation yet.

## The Project

Bus Trace is a correlation layer that sits across a swarm's entire message exchange, not one edge of it. It builds a queryable graph of every agent-to-agent message, routing decision, and handoff in a run — annotated not just with who got the work, but with who the orchestrator considered and rejected along the way. When a run fails, instead of reconstructing what agent 37 of 50 actually saw and decided by hand, you query the graph and get back a ranked, confidence-scored shortlist of likely culprits.

Four pieces make that work: a swarm-wide message-bus capture layer built on the OpenTelemetry GenAI spans that major frameworks already emit; a routing-decision annotator that records the alternatives an orchestrator passed over, not just the path it chose; a graph-walking attribution engine that turns the captured graph into a ranked, scored candidate list; and a query/report view for pulling that list up against a specific named failed run. None of this requires new instrumentation standards — it's built on the `invoke_agent`/handoff spans that LangGraph, CrewAI, and AutoGen/AG2 already produce, the same substrate underneath this project's own existing "Boundary Diff" tool (which diffs content loss at one known suspect handoff). Bus Trace is deliberately the whole-swarm complement to that, not a rebrand of it — the two tools could eventually share a capture layer, but they're answering different questions.

## Tangible Impact

**Population**: Engineering teams running production multi-agent swarms of meaningful size (roughly 10+ agents or long message chains, per the "50 agents, 200 messages" framing) — a step beyond this repo's existing single-handoff tooling (which targets pipelines with a handful of sequential agents), specifically teams whose debugging problem is "which of many agents is responsible," not "what was lost at this one known boundary."
**Mechanism**: Today, root-causing a failure in a large multi-agent swarm means manually reconstructing the message trail hop by hop — MLflow's own 2026 analysis ranks this the #1 missing capability, and the best experimental attempt found (Redis's correlation method) only identifies the right agent 53.5% of the time. A swarm-wide attribution layer turns that manual archaeology into a ranked, queryable shortlist, including visibility into routing decisions that were never surfaced at all before (why B was chosen over C).
**Measure**: (1) attribution accuracy on a labeled multi-agent failure benchmark, targeting meaningfully above the 53.5% experimental baseline; (2) median time to root-cause a multi-agent swarm failure, from a multi-hour manual trace read to a single query; (3) share of swarm failures resolved without an engineer manually reading the raw message log at all, on a pilot team's incident set.

## Why it won't be easy — and why it might already be getting solved

This is squarely a race against well-resourced incumbents. Redis, LangSmith, and Arize already capture adjacent multi-agent telemetry, and Redis is the one that named this gap publicly in the first place — the moment a problem is named that clearly by a vendor with the relevant data pipeline already built, the clock on someone else closing it starts running. Capturing *why* an orchestrator picked B over C is also the single hardest, least-precedented part of this project: it either needs the framework's cooperation to log rejected alternatives explicitly, or it has to infer rationale from partial signals when frameworks don't bother — and right now, the two independent write-ups describing the gap don't even agree on whether the fix should be shared telemetry or a message-bus-and-envelope pattern, which means the MVP's architectural bet is a real one, not a safe default.

## Try It

No companion Claude Code skill exists for this project yet — it's tagged `Format: BOTH` in the idea file (a live swarm-wide correlation layer is PROJECT-shaped infrastructure, but a one-off "here's a captured message log from a failed run, find the responsible agent" analysis is a separable, skill-shaped task), so a standalone skill package may follow in a future cycle once it clears this pipeline's skill-synthesis quota and novelty check.

---

Surfaced from `research/2026-12-13-llm-evaluation-observability.md`, pattern `P3`.
