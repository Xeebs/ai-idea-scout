# Stage Score: Component-Level Trajectory Evaluation for Agentic RAG

Your agentic RAG pipeline just gave a wrong answer. Was the problem the plan it built, the evidence it pulled across three retrieval hops, the reasoning it layered on top of that evidence, or the noisy passage it never should have trusted in the first place? Today the honest answer is "we don't know, an engineer is going to have to read the whole trace." That's the gap this idea targets — and it's a gap the research community is pointing at directly, not one this project is inferring from silence.

## The Gap

An arXiv survey on agentic RAG puts it bluntly: "output-level metrics (answer correctness, retrieval accuracy) are insufficient for Agentic RAG, where intermediate decisions shape performance." That's not a hypothetical complaint — it's a direct response to how agentic RAG actually runs now: a multi-step loop of query planning, multi-hop retrieval, tool calls, and synthesis, where an error in any stage compounds into the next. A single pass/fail score on the final answer can't tell you which link in that chain snapped. The survey calls for benchmarks that score reasoning trajectories, noise robustness, and cost separately, and cites RAGCap-Bench as a first attempt at scoring planning, evidence extraction, and grounded reasoning as distinct components.

But RAGCap-Bench is a single academic benchmark — there's no evidence it's been integrated into a production eval pipeline anywhere. A GitHub search for RAG-trajectory-specific evaluation tooling comes up empty; what does exist (awslabs' "Universal Agent Evaluation Framework," AgentEvalHQ/AgentEval) scores general agent behavior — tool-calling, reasoning, quality — but none of it is scoped to the specific stages of an agentic *RAG* loop. This repo already has an idea for classic, single-shot RAG (a tool called Fault Line that triages a wrong answer into retrieval, chunking, or generation) — but agentic RAG has more failure surface than that three-way split covers. Did the planner decompose the query correctly? Did evidence extraction pull the right spans across multiple hops? Did the final synthesis stay grounded in what was actually retrieved, or drift? Did the pipeline get derailed by irrelevant or contradictory context it should have discounted? These questions matter even when the final answer happens to be right — a correct answer sitting on a bad plan or weak evidence extraction is a coin flip that won't land the same way on the next similar query.

## The Project

Stage Score is a scoring layer that takes one agentic RAG trajectory and returns a verdict-with-evidence for each stage, instead of a single pass/fail number. Four checks, each independently callable:

- **Planning quality** — did the query decomposition actually match what the query needed?
- **Evidence extraction** — did each retrieval hop pull the passages that genuinely support the next step?
- **Grounded reasoning** — does the final synthesis stick to claims traceable to retrieved evidence, or does it drift?
- **Noise robustness** — did the pipeline correctly discount irrelevant or contradictory retrieved content instead of being derailed by it?

Each check is its own scoped LLM-judge call against that stage's specific inputs and outputs — not one end-to-end judge trying to reason about the whole trace at once. That design choice is the point: it's what makes the output a per-stage score a team can trend over time, instead of one more aggregate number. The question shifts from "was this answer wrong?" to "which stage is actually degrading, and when did it start?"

## Tangible Impact

**Population**: Engineering teams building and operating agentic RAG pipelines in production — multi-step query planning, iterative/multi-hop retrieval, and tool-augmented synthesis have become a common 2025–2026 production pattern (frameworks like LangGraph and Bedrock's agentic workflows have made this composable), putting this in front of a population similar in scale to the "low tens of thousands of teams" estimate used elsewhere in this index for RAG-adjacent tooling, specifically the subset that has already moved past single-shot retrieval into an agentic loop.
**Mechanism**: Today, when an agentic RAG run gives a wrong or incomplete answer, an engineer has to manually read the full multi-step trace to guess whether the failure was bad decomposition, a hop that retrieved the wrong evidence, reasoning that drifted from what was retrieved, or brittleness to noisy context — each implying a different, expensive fix (rewrite the planner prompt vs. fix a retriever vs. add a grounding check vs. add noise filtering). A per-stage verdict with evidence turns that guess into a routed diagnosis, so engineering time goes to the actually-broken stage.
**Measure**: per-stage score agreement with human-labeled ground truth on a held-out trajectory set (precision/recall per stage category); reduction in median engineer time to localize which stage broke, before vs. after adoption; percentage of fixes that target the correctly-identified stage on the first attempt.

## Try It

No companion skill has been written for this idea yet — it's tagged `Format: BOTH` in the idea file, so a "Diagnose This Agentic RAG Trajectory" skill is planned (a one-shot diagnostic: paste a single trajectory trace and get back a per-stage verdict with a recommended fix, without the continuous-monitoring dashboard the full project needs). Check back at `skills/rag-agentic-trajectory-component-eval/` once it's written, or follow the idea file at `ideas/rag-agentic-trajectory-component-eval.md` for status.

## The honest caveats

This isn't a clean-slate opportunity. Real agentic-RAG failures are often multi-cause — a bad plan compounds into bad extraction — so any honest version of this tool needs a defensible primary-vs-contributing-cause breakdown rather than forcing one label onto a tangled failure. Each per-stage check is itself an imperfect LLM-judge call, which means the tool inherits judge error and needs its own accuracy ceiling established against human-labeled trajectories before any team should trust it unsupervised. And there's a real possibility someone else packages RAGCap-Bench (or something like it) into a production tool first — this is exactly the kind of academic-to-product gap that can close fast once a survey paper names it this plainly.

Surfaced from `research/2026-12-17-rag-techniques.md`, pattern `P2`.
