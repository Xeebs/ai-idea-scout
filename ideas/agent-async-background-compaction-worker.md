# Hot Swap: An Async Background Compaction Worker for Agent Context Windows

- **Status**: PUBLISHED (promoted cycle 472: evidence density — ≥2 independent threads; published cycle 494, `published/agent-async-background-compaction-worker.md`; idea file's own Status: line corrected cycle 504 — was still EXPLORING, `infra_index_vs_idea_file_status_drift`)
- **Date**: 2026-12-16
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-16-context-engineering-memory.md · P1
- **Maturity verdict**: PARTIAL — real but narrow implementations exist (`chenzhuofu/slipstream`, 4 stars, research code backing arXiv 2605.08580; a background compaction worker buried inside `Dicklesworthstone/pi_agent_rust`'s larger Rust CLI plus a companion `pi-async-compaction` npm extension; Microsoft's CompactionBench analysis of Copilot sessions). No standalone, framework-agnostic, adopted product does this; Anthropic's and OpenAI's own native compaction remain synchronous per a secondhand DEV survey.
- **Format**: BOTH — the hot-swap worker is persistent runtime middleware; auditing an existing agent's compaction trigger/config and drafting an integration plan is a genuinely separable one-shot task.
- **Data Sources**: CONNECTED — hooks into the agent framework's own context-window/session lifecycle (the Claude Agent SDK's and LangGraph's context-assembly and compaction-trigger hooks are mature, documented extension points today). No new external data source is read; the gap is that nothing runs the summarization pass off the agent's critical path through those hooks yet.

## The Gap
DEV Community posts (`uamlmemory`, `oolongtea2026`) argue for an "external memory provider" that builds a compacted summary in the background and swaps it in, explicitly to avoid pausing the agent's turn while an LLM summarization call runs — one post claims native compaction retains only 23% of entities (vendor-authored, flagged as unverified). A Medium piece separately confirms Anthropic ships compaction as a server-side beta and OpenAI offers a standalone compaction endpoint, but both remain synchronous: the agent's turn stalls exactly when the context window fills, mid-task, when it has the least slack to absorb a summarization mistake. The gap-analyst's search found only narrow research code and one vendor's internal analysis tool — no adopted, swappable implementation of the "precompute and hot-swap" pattern.

## The Project
A middleware layer that watches an agent's context-fill trajectory and, well before the window is actually full, kicks off the LLM summarization pass on a background worker using a snapshot of the current history — while the agent keeps running turns against the live, uncompacted window. When the background summary finishes, it is hot-swapped in at the next safe turn boundary (never mid-tool-call), so the agent's perceived latency for a compaction event drops from "one blocking LLM call plus output" to near-zero. If the agent finishes the task before the background pass completes, the summary is simply discarded. The centerpiece is the prediction-and-precompute scheduling logic — deciding *when* to speculatively trigger the background pass so it's ready just before it's needed, without either wasting calls on summaries that never get used or still stalling because the trigger fired too late.

Components: a context-fill-rate predictor (extrapolates from recent turn sizes to estimate time-to-full); a background summarization worker pool; a safe-swap-point detector (only swaps between turns, never inside a tool call); a wasted-summary counter for tuning the trigger threshold.

## Tangible Impact
**Population**: Teams running long-horizon agentic coding/research sessions on frameworks that still use native synchronous compaction (Claude Agent SDK, Codex, LangGraph-based agents) for multi-hour unattended or semi-attended work, where a mid-task compaction stall is both a latency cost and (per the Codex team's own prior finding, cited in this repo's "Mask Don't Summarize" idea) a correctness risk.
**Mechanism**: Today, a compaction trigger blocks the agent's next turn on a full LLM summarization round-trip; with background precomputation, that round-trip happens in parallel with the agent's own ongoing work, so by the time compaction is actually needed, the new context view is already sitting ready to swap in — converting a visible multi-second-to-tens-of-seconds stall into an unnoticeable background cost.
**Measure**: (1) Added wall-clock latency attributable to compaction events, background-worker vs. native synchronous compaction, on a held-out suite of long multi-tool-call tasks. (2) Entity/fact retention rate of the resulting summary, independently measured (not self-reported), to check the swap doesn't trade latency for the "23% retention" quality problem it's also meant to help with. (3) Wasted-summary rate (background passes computed but discarded because the task finished first), to tune cost against latency savings.

## Why Now
Agentic sessions routinely run long enough today to hit multiple compaction events per task, and the last 30 days show two independent teams (the Pi agent's Rust CLI, Microsoft's CompactionBench) separately building pieces of the same background-worker pattern with no shared, adopted implementation — the raw technique is proven feasible, but nobody has packaged it as swappable middleware other teams can drop in.

## Skill Angle
Given a description of an agent's current compaction configuration (trigger threshold, framework, typical session length), draft an integration plan: where to hook the fill-rate predictor, what swap-point safety checks the specific framework needs, and a recommended initial trigger threshold — a one-off design aid distinct from running the worker itself.

## MVP Sketch
A background-worker wrapper for one framework (Claude Agent SDK), a simple linear fill-rate predictor, and a turn-boundary-only swap gate. Experiment: run the same long multi-tool-call task suite with native synchronous compaction versus the background worker, measuring added latency and (independently, via a held-out fact-retention check) summary quality. 2–3 weeks for 1–2 people.

## Risks & Open Questions
- If the fill-rate predictor is wrong often, the worker either stalls anyway (too late) or wastes calls constantly (too early) — the scheduling heuristic, not the background-execution mechanism, is the actual hard part.
- This repo's own "Mask Don't Summarize" idea solves the same stall problem by removing the LLM call entirely rather than moving it off the critical path; the two should eventually be benchmarked head-to-head, not just each against native synchronous compaction.
- A mainstream framework could ship native background compaction directly once the pattern is named, as has happened to several comparable ideas in this backlog.
- The "23% entity retention" figure motivating part of this gap is self-reported and unverified; if independently measured retention is actually fine, the latency-only case for this project is weaker than the digest evidence implies.
