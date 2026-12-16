# Loop Signals: A Named Failure-Mode Detector for Agentic RAG

- **Status**: PUBLISHED
- **Date**: 2026-12-16
- **Topic**: RAG techniques
- **Source**: research/2026-12-16-rag-techniques.md · P1
- **Maturity verdict**: OPEN — a Towards Data Science piece and a Zilliz FAQ page name and define "retrieval thrash," "tool storms," and "context bloat" as distinct agentic-RAG failure signatures, but GitHub search (`gh search repos "agentic rag observability"`, `"RAG failure detector"`) found only generic 0-star student/course repos reusing the word "observability" for standard tracing/cost/latency dashboards — none naming or detecting these three specific signatures. The originating blog posts themselves only sketch an incomplete `ContextMonitor` snippet, not a shipped tool.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the sequence of retrieval calls, tool calls, and per-turn context size directly from the team's existing trace-export API (LangSmith or Langfuse, both mature, widely-adopted observability platforms already instrumenting most production agent loops). MANUAL fallback for teams on a bespoke stack: paste the per-turn sequence (query reformulation, retrieved-doc IDs, tool calls made, context token count) for one run.

## The Gap

A Towards Data Science practitioner piece explicitly names and defines three agentic-RAG failure signatures — repeated re-retrieval without new information ("retrieval thrash"), runaway tool-call chains ("tool storms"), and unbounded context accumulation ("context bloat") — with early-warning signals, and a Zilliz FAQ page corroborates the same framing. A separate cost comparison found agentic RAG running 2-4x the token cost of standard RAG. Despite this, no dedicated detector or dashboard surfaced anywhere that catches these three specific signatures as named, distinct states during a live run; every "observability" repo found is generic LLM/agent tracing repurposed, not aimed at this failure taxonomy.

## The Project

A middleware layer that wraps any agentic RAG loop's retrieval and tool-call events (regardless of which orchestration framework or hand-rolled loop produced them) and scores each in-flight run against three calibrated detectors: a thrash detector (re-retrieval with low marginal top-k novelty across consecutive steps), a tool-storm detector (tool-call chain length growing past a task-type-calibrated threshold without new information entering context), and a context-bloat detector (context token growth rate outpacing task-progress signal). Each detector fires a structured, named alert mid-run — not just a post-hoc log line — so a team can kill or redirect a run before it compounds into a cost spike, and aggregates episodes across runs into a dashboard showing which failure mode dominates a given deployment's cost.

## Tangible Impact

**Population**: engineering teams running agentic RAG loops in production for support, research-assistant, or internal-knowledge products — the same audience the Towards Data Science and Zilliz pieces are writing for, explicitly warning not to adopt agentic RAG unless both query complexity and error cost are high, implying real teams are already past that threshold and absorbing the cost without visibility into which failure mode is driving it.
**Mechanism**: converts an invisible, only-discovered-via-the-bill failure pattern into a named, mid-run alert, so a team can cap or redirect a thrashing/storming/bloating run before it finishes burning tokens, and can see in aggregate which of the three modes is actually responsible for their 2-4x cost multiplier instead of guessing.
**Measure**: time from failure-mode onset to detection within a single run (target: before the run completes, not post-hoc); average tokens/cost per resolved query before vs. after adopting the detector; false-positive rate on legitimately long multi-step research runs that aren't actually thrashing/storming/bloating.

## Why Now

Agentic RAG adoption has grown enough in the last 30 days that practitioners are now naming and comparing its specific failure modes against standard RAG's cost baseline (the cited 2-4x multiplier), but the tooling response is still at the "here's a snippet" stage — the failure taxonomy is mature enough to build calibrated detectors against, while no one has actually shipped them.

## Skill Angle

A "Diagnose This Agentic Run" skill: given a pasted sequence of one run's retrieval calls, tool calls, and context sizes, it classifies whether thrash, tool-storm, or context-bloat is present, names the specific step where it started, and recommends the narrowest fix (cap retries, cap tool-chain depth, or prune context) — useful for a one-off diagnosis without wiring up the full continuous middleware.

## MVP Sketch

2-4 weeks, 1-2 people: implement the three detectors as pure functions over a structured event stream (retrieval call + result count, tool call + result, context size per turn), wrap them as middleware around one framework's event hooks (e.g., LangGraph) plus a generic function-call adapter for hand-rolled loops, and validate by replaying traces with deliberately injected thrash/storm/bloat patterns to confirm each detector fires at the right step without false-positiving on a healthy long-running trace.

## Risks & Open Questions

- Overlaps conceptually with this index's existing `rag-agentic-loop-control-library.md` ("Loop Guard"), which replaces the control loop itself with retry/stopping policies — this project must stay a read-only observability layer that works atop *any* loop implementation (including Loop Guard's), not a competing orchestration library, or the two ideas collapse into one.
- Calibrating "thrash" vs. legitimate multi-step research will need per-task-type tuning; a fixed threshold risks false-positiving on genuinely hard multi-hop queries.
- The 2-4x cost-multiplier figure traces to a single cost-comparison source in the digest and should be reconfirmed before using it as a headline claim.
- If LangSmith/Langfuse themselves ship a named version of this detection logic, the project's differentiation narrows to "framework-agnostic" and "open" rather than a missing capability.
