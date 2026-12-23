# Stage Score: Component-Level Trajectory Evaluation for Agentic RAG

- **Status**: EXPLORING
- **Date**: 2026-12-17
- **Topic**: RAG techniques
- **Source**: research/2026-12-17-rag-techniques.md · P2
- **Maturity verdict**: PARTIAL — GitHub search found nothing RAG-trajectory-specific; general multi-metric agent evaluation frameworks created/updated in the last 30 days (awslabs/uaef "Universal Agent Evaluation Framework", AgentEvalHQ/AgentEval) score tool-calling, reasoning, and quality separately, but none are RAG-stage-specific. RAGCap-Bench (arXiv 2510.13910) remains a single academic benchmark with no evidence of production integration. Narrow/academic-only for the agentic-RAG-specific case — real gap for a differentiated build.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads agentic RAG execution traces (the query-planning step, each retrieval call with its retrieved passages, any tool calls, and the final synthesis step) from the team's existing LLM observability platform via its trace-export API — LangSmith and Langfuse both already ship mature, documented export APIs covering multi-step agent runs today. MANUAL fallback for the skill version: the user pastes a single trajectory trace (planning output, each retrieval call's query and retrieved passages, tool-call records, final answer) as structured text/JSON when no observability platform is wired up.

## The Gap

An arXiv survey on agentic RAG states plainly that "output-level metrics (answer correctness, retrieval accuracy) are insufficient for Agentic RAG, where intermediate decisions shape performance," and calls for benchmarks that score reasoning trajectories, noise robustness, and cost separately — because errors compound across a multi-step query-planning → multi-hop-retrieval → tool-call → synthesis loop, and a final pass/fail score can't say which step broke. RAGCap-Bench is cited as a first attempt scoring planning, evidence extraction, and grounded reasoning as separate components, but it's a single academic benchmark, not a tool any production eval pipeline runs. This repo already has an idea (Fault Line) that classifies a *wrong single-shot RAG answer* into retrieval/chunking/generation — but that's a 3-way failure triage for classic, one-pass RAG. Agentic RAG's multi-step loop has more failure surface (did the planner decompose the query correctly? did evidence extraction pull the right spans across hops? did reasoning stay grounded in what was actually retrieved? did the pipeline degrade gracefully under noisy/distracting retrieved content?) and these questions matter even when the final answer happens to be right, since a lucky correct answer built on a bad plan or poor evidence extraction will fail on the next similar query.

## The Project

A scoring layer that takes one agentic RAG trajectory and produces a verdict-with-evidence for each stage instead of one pass/fail number: **planning quality** (did the query decomposition/plan match what the query actually needed?), **evidence extraction** (did each retrieval hop pull the passages that actually support the next step?), **grounded reasoning** (does the final synthesis only use claims traceable to retrieved evidence, not drift from it?), and **noise robustness** (did the pipeline correctly discount irrelevant/contradictory retrieved content rather than being derailed by it?). Each stage check is a composable, independently-callable function (an LLM-judge call scoped to that stage's inputs/outputs, not a single end-to-end judge prompt), so a team gets a per-stage score it can trend over time and a dashboard answering "which stage is actually degrading" instead of only "the answer was wrong again."

## Tangible Impact

**Population**: Engineering teams building and operating agentic RAG pipelines in production — multi-step query planning, iterative/multi-hop retrieval, and tool-augmented synthesis have become a common 2025–2026 production pattern (frameworks like LangGraph and Bedrock's agentic workflows have made this composable), putting this in front of a population similar in scale to the "low tens of thousands of teams" estimate used elsewhere in this index for RAG-adjacent tooling, specifically the subset that has already moved past single-shot retrieval into an agentic loop.
**Mechanism**: Today, when an agentic RAG run gives a wrong or incomplete answer, an engineer has to manually read the full multi-step trace to guess whether the failure was bad decomposition, a hop that retrieved the wrong evidence, reasoning that drifted from what was retrieved, or brittleness to noisy context — each implying a different, expensive fix (rewrite the planner prompt vs. fix a retriever vs. add a grounding check vs. add noise filtering). A per-stage verdict with evidence turns that guess into a routed diagnosis, so engineering time goes to the actually-broken stage.
**Measure**: per-stage score agreement with human-labeled ground truth on a held-out trajectory set (precision/recall per stage category); reduction in median engineer time to localize which stage broke, before vs. after adoption; percentage of fixes that target the correctly-identified stage on the first attempt.

## Why Now

Agentic RAG moved from research pattern to common production architecture through 2025–2026 as tool-calling and iterative retrieval frameworks matured, which is exactly why the arXiv survey and RAGCap-Bench appeared in this window calling for component-level evaluation — the architectural complexity this scoring layer needs to understand (multi-hop retrieval, tool calls, iterative synthesis) is now standard enough to build against, and LLM-judge calls cheap enough to run per-stage without materially increasing eval cost.

## Skill Angle

A "Diagnose This Agentic RAG Trajectory" skill: given a single pasted/exported trajectory trace (planning output, each retrieval call with its retrieved passages, tool-call records, and the final answer), it returns a per-stage verdict (planning / evidence extraction / grounded reasoning / noise robustness) with supporting evidence and a one-line recommended fix — a one-shot diagnostic for a single incident, without the continuous-monitoring infrastructure the full project's dashboard needs.

## MVP Sketch

2–4 weeks, 1–2 people: implement the four per-stage checks as independent LLM-judge functions (planning-vs-query match, evidence-extraction support check per hop, claim-to-evidence grounding check on the final answer, a noise-robustness check using deliberately-injected irrelevant passages), combine them into one verdict report, and validate against a constructed set of trajectories with deliberately-induced single-stage failures (bad decomposition only, bad extraction only, etc.) to confirm each check correctly localizes its own failure type without false-flagging the others.

## Risks & Open Questions

- Real agentic-RAG failures are often multi-cause (a bad plan compounds into bad extraction); the tool needs a defensible way to report a primary-vs-contributing-cause breakdown rather than forcing one label.
- Each per-stage check is itself an imperfect LLM-judge call; the tool inherits judge error and needs its own accuracy ceiling established against human-labeled trajectories before teams trust it unsupervised.
- RAGCap-Bench or a similar academic benchmark could get packaged into a production tool by someone else first — this repo should re-check GitHub/papers-with-code before committing past the MVP.
- Depends on trace-export APIs exposing per-hop retrieval and tool-call detail consistently; teams on bespoke logging without that granularity are stuck on the manual-paste skill path only.
