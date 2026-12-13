# Lean Handoff: Automatic Task-Relevant Context Compression for Multi-Agent Handoffs

Every hop in a multi-agent delegation chain today pays for the whole conversation so far — not because the next agent needs all of it, but because the frameworks everyone builds on default to forwarding the full raw history at each handoff. The deeper the chain, the worse it gets, and nobody shipped a fix for the default itself.

## The Gap

The signal here is structural rather than one viral thread: an article describing multi-agent orchestration as dependent on "passing a lot of raw, unsummarized conversation histories between different agents," paired with a separate, caveated estimate putting multi-agent token cost at 1.6–6.2x a comparable single-agent workflow. Both frame the problem the same way — as a default built into current orchestration frameworks (LangGraph, Microsoft Agent Framework), not a one-off misconfiguration.

A search across GitHub for "agent handoff context summarization" and "multi-agent context compression" turned up zero repos. The one academic attempt — a 2026 arXiv paper on two-agent state compression (2607.18265) — is research-only, not something a team can install. LangChain does ship summarization middleware, used internally by DeepAgent, and there's a 204-star/48-fork teaching repo (`langchain-ai/context_engineering`) walking through the idea. But the actual LangGraph handoff tool still forwards the full raw message history by default unless a developer hand-writes a shorter-query override, per a cited dev.to walkthrough. The honest read: the pieces exist in fragments, but nothing ships automatic, framework-integrated compression as the default behavior at a handoff.

## The Project

Lean Handoff is a middleware library that attaches to a multi-agent framework's existing handoff hook and intercepts the outgoing payload before it reaches the next agent. Instead of forwarding the full raw message/state history, it runs a distillation pass: a cheap extractive pass first — strip tool-call noise, dedupe repeated system/tool boilerplate, keep the last N raw turns verbatim — followed by an optional LLM abstractive pass that compresses everything older into a task-relevant summary keyed to a declared output schema: decisions made, open questions, constraints, artifacts produced. A per-handoff-point policy config lets a team mark specific fields "never summarize" — exact numbers, file paths, IDs — so compression never silently drops a load-bearing fact.

Three pieces do the work: framework adapters for LangGraph, CrewAI, and the OpenAI Agents SDK that expose a single `on_handoff(payload) -> compressed_payload` extension point; a policy DSL for declaring what must survive verbatim versus what can be summarized; and a benchmark harness that replays a team's own traces through both the raw-passing default and the compressed path, reporting token delta and task-success delta side by side so the tradeoff isn't a guess.

## Tangible Impact

**Population**: Engineering teams running production multi-agent pipelines on LangGraph, CrewAI, or the OpenAI Agents SDK where agent-to-agent delegation is a core architecture choice, not a toy — specifically teams for whom the cited 1.6–6.2x multi-agent token multiplier is a direct, recurring cloud-spend line item. Precise counts aren't public, but a 204-star/48-fork teaching repo built specifically around this topic, plus a hand-rolled dev.to workaround, point to real demand beyond one team.

**Mechanism**: Today, every additional handoff in a delegation chain re-pays the full cost of the accumulated conversation, so cost grows with chain depth and turn count rather than with the information the next agent actually needs. Task-relevant compression at the handoff boundary means the next agent receives roughly what a competent human would hand off in a status update — not the whole transcript — cutting billed tokens per handoff without starving the receiving agent of what it needs to act correctly.

**Measure**: (1) percent token reduction per handoff at matched task-success rate on a team's own replayed traces, targeting ≥50% reduction with less than a 2-point drop in success rate; (2) dollar cost per multi-agent run, before versus after, on the same workload; (3) time to integrate into an existing LangGraph or CrewAI pipeline, targeting under a day since it attaches to an existing hook rather than requiring a rewrite.

## Why Now

LangGraph, CrewAI, and the OpenAI Agents SDK have all converged on a documented, callback-shaped extension point for handoffs in just the last few framework releases — which is what makes a cross-framework adapter feasible without forking any of them. At the same time, delegation chains are getting deeper as teams adopt hierarchical orchestration, compounding the raw-history cost problem the community is now naming out loud instead of silently eating.

## Try It

No companion Claude Code skill exists for this idea yet — it's currently a project-only build, though the idea file tags it `Format: BOTH`. The sketched skill angle: given the code defining an existing handoff point (a LangGraph edge, a CrewAI task boundary) plus one or two real example payloads actually sent through it, classify each field as load-bearing (numbers, IDs, decisions, constraints) versus narrative (reasoning trace, tool chatter, boilerplate), and draft a compression policy plus a flag of anything unsure to summarize. That's a design/review aid, not a runtime — the Project above is what would actually enforce the schema on live traffic. Check back for a `skills/` entry if this idea advances.

## The Honest Risks

The real risk isn't token savings, it's silent information loss — an LLM summarization pass can drop a fact that looked unimportant but mattered three hops later, which is why the verbatim-field allowlist has to be conservative by default, not opt-in. It's also worth checking whether LangChain's existing summarization middleware (already used in DeepAgent) is extensible enough to cover this through configuration alone, before building a parallel system. Supporting three frameworks whose hook APIs each change independently is a real maintenance tax, not a one-time cost. And if a team's actual bottleneck turns out to be prompt-template bloat rather than history length, compression at the handoff won't help — that should be checked against a team's own token breakdown before anyone builds against the assumption.

---
Surfaced from `research/2026-12-13-multi-agent-architectures.md`, pattern `P5`.
