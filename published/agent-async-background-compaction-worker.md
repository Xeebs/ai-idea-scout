# Hot Swap: An Async Background Compaction Worker for Agent Context Windows

Every long-running coding agent eventually hits the same wall: the context window fills up, and the agent has to stop what it's doing so an LLM can summarize the conversation before work can continue. That pause lands at the worst possible moment — mid-task, with the least slack available to absorb a bad summary — and it happens on every single long session. Nobody seems to have shipped a fix that just moves the work off the critical path.

## The Gap

Two DEV Community posts (`uamlmemory`, `oolongtea2026`) independently argue for an "external memory provider" that builds a compacted summary in the background and swaps it in once ready, specifically to avoid pausing the agent's turn while an LLM summarization call runs. One of those posts claims native compaction retains only 23% of entities on compaction — a vendor-authored number that should be read with real skepticism, but it points at a problem practitioners are clearly feeling even if the exact figure is soft. A separate Medium writeup confirms that both Anthropic (compaction as a server-side beta on the Claude Developer Platform) and OpenAI (a standalone compaction endpoint) still run compaction synchronously: the agent's turn stalls exactly when the window fills.

The gap-analyst went looking for anyone who'd actually built the obvious fix — precompute the summary ahead of time, hot-swap it in — and found real work, just none of it packaged as something you could drop into your own stack. `chenzhuofu/slipstream` is research code behind an arXiv paper (2605.08580), sitting at 4 stars. A background compaction worker exists buried inside `Dicklesworthstone/pi_agent_rust`'s much larger Rust CLI, with a companion `pi-async-compaction` npm extension. Microsoft has an internal analysis tool, CompactionBench, built from studying Copilot sessions. Three different teams converging on pieces of the same pattern, independently, is a strong signal the idea is sound — and equally strong evidence nobody's claimed it as a standalone product yet.

## The Project

The core idea is simple to state and hard to get right: watch an agent's context-fill trajectory, and well before the window actually fills, kick off the LLM summarization pass on a background worker using a snapshot of the current history — while the agent keeps running turns against the live, uncompacted window. When the background summary finishes, hot-swap it in at the next safe turn boundary, never mid-tool-call. If the task finishes before the background pass completes, just throw the unused summary away. Compaction stops being "one blocking LLM call the user has to wait through" and becomes a background cost nobody notices.

The hard part isn't the plumbing — it's the scheduling. Trigger the background pass too early and you waste calls on summaries that never get used because the task wrapped up first. Trigger it too late and you're back to stalling, just with extra background-worker overhead on top. The actual centerpiece of this project is a context-fill-rate predictor that extrapolates from recent turn sizes to estimate time-to-full, paired with a safe-swap-point detector that only ever swaps between turns, and a wasted-summary counter to keep the trigger threshold honest over time.

## Tangible Impact

**Population**: Teams running long-horizon agentic coding/research sessions on frameworks that still use native synchronous compaction (Claude Agent SDK, Codex, LangGraph-based agents) for multi-hour unattended or semi-attended work, where a mid-task compaction stall is both a latency cost and — per the Codex team's own prior finding, cited elsewhere in this project's backlog — a correctness risk.

**Mechanism**: Today, a compaction trigger blocks the agent's next turn on a full LLM summarization round-trip. With background precomputation, that round-trip happens in parallel with the agent's own ongoing work, so by the time compaction is actually needed, the new context view is already sitting ready to swap in — converting a visible multi-second-to-tens-of-seconds stall into something the agent never feels.

**Measure**: Three numbers would tell you whether this actually works: (1) added wall-clock latency attributable to compaction events, background-worker vs. native synchronous compaction, on a held-out suite of long multi-tool-call tasks; (2) entity/fact retention rate of the resulting summary, independently measured rather than self-reported, to check the swap doesn't quietly trade latency for the same quality problem the "23%" figure gestures at; and (3) the wasted-summary rate — background passes computed but discarded because the task finished first — to tune cost against latency savings.

## Why Now

Agentic sessions routinely run long enough today to hit multiple compaction events per task, and in the last 30 days two independent teams — the Pi agent's Rust CLI and Microsoft's CompactionBench — have separately built pieces of the same background-worker pattern with no shared, adopted implementation between them. The technique is proven feasible twice over; nobody has packaged it as swappable middleware other teams can actually drop in.

## Skill Angle

Format: **BOTH**. The hot-swap worker itself is persistent runtime middleware — that's the project. But auditing an existing agent's compaction setup is a genuinely separable, one-shot task: given a description of an agent's current compaction configuration (trigger threshold, framework, typical session length), a Claude Code skill version would draft an integration plan — where to hook the fill-rate predictor, what swap-point safety checks the specific framework needs, and a recommended initial trigger threshold. That's a design aid, distinct from running the worker. No skill has been written for this yet; it's on the backlog.

**Data source**: Connected — this hooks into the agent framework's own context-window and session-lifecycle hooks. The Claude Agent SDK's and LangGraph's context-assembly and compaction-trigger extension points are mature and documented today; no new external data source is being read. The gap is that nothing runs the summarization pass off the critical path through those existing hooks yet.

## Risks & Open Questions

- The fill-rate predictor is the actual hard part. Get it wrong often enough and the worker either stalls anyway (triggered too late) or burns calls constantly (triggered too early) — the scheduling heuristic matters more than the background-execution mechanism it wraps.
- This backlog's own "Mask Don't Summarize" idea attacks the same stall problem from the opposite direction — removing the LLM call entirely rather than moving it off the critical path. The two should eventually get benchmarked head-to-head, not just each against native synchronous compaction.
- A mainstream framework could ship native background compaction the moment the pattern gets named publicly, which has already happened to comparable ideas in this pipeline.
- The "23% entity retention" number motivating part of this gap is self-reported and unverified. If independently measured retention on native compaction turns out fine, the latency-only case for this project is weaker than the digest evidence implies.

Surfaced from `research/2026-12-16-context-engineering-memory.md`, pattern `P1`.
