# Loop Signals: A Named Failure-Mode Detector for Agentic RAG

Agentic RAG — plan a query, retrieve, critique, decide whether to answer or retry — has a cost problem that teams currently discover the same way: the invoice. Practitioners writing up the pattern in the last month have started giving its specific ways of failing actual names — "retrieval thrash," "tool storms," "context bloat" — but naming a failure mode isn't the same as catching it while it's happening. Right now almost nobody is.

## The Gap

A Towards Data Science practitioner piece explicitly defines three distinct agentic-RAG failure signatures: repeated re-retrieval that never surfaces new information (retrieval thrash), tool-call chains that keep growing without new information entering context (tool storms), and context that accumulates faster than the task is actually progressing (context bloat). A Zilliz FAQ page independently corroborates the same three-way framing, which is the kind of convergence that suggests the taxonomy is real, not one author's pet metaphor. A separate cost comparison puts agentic RAG at 2-4x the token cost of standard RAG — exactly the kind of multiplier a team would want visibility into before it shows up as a surprise.

And yet a GitHub search for "agentic rag observability" or "RAG failure detector" turns up only generic, mostly 0-star student and course repos repurposing the word "observability" for standard latency/cost tracing dashboards. None of them detect or even name these three specific signatures. The original blog posts that coined the taxonomy go only as far as sketching an incomplete `ContextMonitor` snippet — a sign of what's needed, not a shipped answer to it.

## The Project

Loop Signals is a middleware layer that wraps any agentic RAG loop's retrieval and tool-call events — regardless of which orchestration framework produced them, or whether there's a framework at all — and scores each in-flight run against three calibrated detectors. A thrash detector watches for re-retrieval with low marginal novelty in the top-k results across consecutive steps. A tool-storm detector flags tool-call chains growing past a task-type-calibrated threshold without new information entering context. A context-bloat detector compares the rate of context-token growth against actual task-progress signal.

The point of building all three as named, distinct detectors rather than one generic "something's off" alarm is that each failure mode has its own specific fix — cap retries, cap tool-chain depth, or prune context — and a team can't apply the right one without knowing which failure they're actually looking at. Each detector fires a structured, mid-run alert, not a line buried in a log a human might read hours later, so a run can be killed or redirected before it finishes compounding into cost. Episodes aggregate across runs into a dashboard that shows which of the three modes is actually driving a given deployment's spend, replacing a guess with an answer.

## Tangible Impact

**Population**: Engineering teams running agentic RAG loops in production for support, research-assistant, or internal-knowledge products — precisely the audience the Towards Data Science and Zilliz pieces are writing for, both of which explicitly warn against adopting agentic RAG unless query complexity and error cost are both high. That warning only makes sense addressed to teams who are already past that threshold and already absorbing the cost, which means real production traffic is running through this blind spot today.

**Mechanism**: Converts a failure pattern that's currently invisible until the bill arrives into a named, mid-run alert — turning "why is this so expensive" into "it's tool-storming on step 14 of this specific run" while there's still time to do something about it. Teams get to see, in aggregate, which of the three modes is actually responsible for their 2-4x cost multiplier instead of guessing and over-fixing the wrong thing.

**Measure**: time from failure-mode onset to detection within a single run (target: before the run completes, not after); average tokens/cost per resolved query before vs. after adopting the detector; false-positive rate on legitimately long multi-step research runs that look expensive but aren't actually thrashing, storming, or bloating.

## Why Now

Agentic RAG adoption has grown enough over the last month that practitioners are now naming and comparing its specific failure modes against standard RAG's cost baseline — the taxonomy is mature enough to build calibrated detectors against. But the tooling response is still stuck at the "here's an incomplete snippet" stage. The gap between a named problem and a shipped answer to it is exactly where this sits.

## Risks & Open Questions

Worth saying up front, because the idea file that spawned this piece already flags it: this project overlaps conceptually with a related idea already covered on this site, [Loop Guard](rag-agentic-loop-control-library.md), which replaces the agentic-RAG control loop itself with retry and stopping policies. Loop Signals has to stay a read-only observability layer that works *on top of* any loop implementation — including Loop Guard's own — rather than becoming a second, competing way to control the loop. If that line blurs, the two ideas collapse into one and the differentiation disappears.

Calibrating "thrash" against legitimate multi-step research will need per-task-type tuning; a single fixed threshold risks flagging genuinely hard multi-hop queries as failures. The 2-4x cost-multiplier figure traces to a single cost-comparison source in the research digest and deserves reconfirmation before anyone treats it as a headline number. And if LangSmith or Langfuse ship a named version of this detection logic themselves, the project's case for existing narrows fast — to "framework-agnostic" and "open," rather than "nothing else does this."

---

Surfaced from `research/2026-12-16-rag-techniques.md`, pattern `P1`.
