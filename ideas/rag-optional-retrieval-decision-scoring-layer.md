# Skip Signal: A No-Retrieval-Aware Scoring Layer for Agentic RAG Evaluation

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: RAG techniques
- **Source**: research/2026-12-23-rag-techniques.md · P2
- **Maturity verdict**: PARTIAL — GitHub + web search for a dedicated "no-retrieval-is-valid" metric came up empty — only the cited HackerNoon manual-grouping workaround and NVIDIA NeMo's agentic eval docs (Tool Call Accuracy etc.), which score whether the *right* tool was called, not whether skipping retrieval should be scored as a legitimate outcome. Adjacent/narrow implementations exist but nothing purpose-built for this exact gap.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads agentic RAG execution traces (per-turn query, whether a retrieval tool was invoked, what was retrieved if so, and the final answer) from the team's existing LLM observability platform via its trace-export API — LangSmith and Langfuse both already ship mature, documented export APIs covering multi-step agent runs today. MANUAL fallback for the skill version: the user pastes a single trace (one turn's query, whether retrieval was called, what came back if so, and the final answer) as structured text/JSON.

## The Gap
HackerNoon's "how to evaluate agentic rag with ragas" write-up names the exact gap: in agentic/tool-calling RAG, when the model correctly decides a query doesn't need a search, RAGAS's retrieval-context metrics (built for always-retrieve pipelines) have nothing to score, producing empty or nonsensical values for that turn. The author's own fix is a manual workaround — grouping rows by whether the tool was called and excluding the no-retrieval rows from the aggregate — not a maintained metric. NVIDIA NeMo's agentic eval docs ship Tool Call Accuracy, which checks whether the *right* tool was invoked, but doesn't treat "no retrieval needed" as a first-class, separately-scored outcome the way this gap calls for.

## The Project
A metric layer, pluggable into RAGAS or usable standalone, that for every turn in an agentic trace classifies ground-truth retrieval-necessity (via a calibrated judge or a labeled holdout) and compares it to what the agent actually did, producing a decision-confusion-matrix: correctly-retrieved, correctly-skipped, over-retrieved (an unneeded call burning latency/cost), and under-retrieved (should have searched, didn't — the quiet hallucination/staleness risk). Turns where retrieval happened pass through unchanged to RAGAS's existing context-precision/recall metrics — this doesn't reinvent that part. Turns where retrieval was skipped get a faithfulness-to-stated-knowledge check instead of the current null/NaN, so skip-turns stop vanishing from the aggregate. The centerpiece is one trending "retrieval-decision quality" score that treats appropriate skipping as correct, not as a hole in the dashboard.

Components: necessity-classifier (judge), decision-confusion-matrix calculator, RAGAS pass-through adapter for retrieved turns, skip-turn faithfulness checker, trend dashboard.

## Tangible Impact
**Population**: engineering teams running agentic/tool-calling RAG systems in production where the model decides per-turn whether to invoke a retrieval tool (rather than an always-retrieve pipeline) — the same profile NeMo's own agentic eval docs already target, a subset of the "low tens of thousands of teams" estimate this index uses elsewhere for RAG-adjacent tooling, narrowed to those on the now-common optional-retrieval pattern.
**Mechanism**: today these teams' existing RAGAS-based eval suite produces an empty score on every turn the agent correctly chose not to search, which teams currently paper over with a manual grouping hack that silently drops those turns from the aggregate — meaning nobody can tell from the dashboard whether the agent's retrieve/skip judgment is degrading over time, only whether the turns that did retrieve look fine. A first-class decision score surfaces over-retrieval (wasted spend) and under-retrieval (unflagged hallucination risk) as separate, trending, actionable numbers instead of a silent gap in the data.
**Measure**: agreement rate between the tool's necessity classification and a human-labeled holdout set; reduction in the share of eval turns silently excluded from the aggregate (today's workaround's blind spot — target 0%); correlation between a rising under-retrieval rate and a team's independently-tracked hallucination rate, proving the new signal predicts real failures before they surface downstream.

## Why Now
Agentic/tool-calling RAG where the model decides whether to search became common enough through 2025-2026 production stacks that a dedicated HackerNoon write-up and NeMo's own agentic eval docs both exist for it, but RAGAS — the dominant eval library, still actively maintained per this cycle's own P1 verdict — has no native support for scoring the skip decision itself. The gap sits precisely between a mature always-retrieve eval ecosystem and a newly-common optional-retrieval agent pattern it was never built for.

## Skill Angle
A "Score This Agentic RAG Trace" skill: given one pasted trace, judge per-turn whether retrieval was the right call and flag any skip-turn claim that isn't verifiable from stated general knowledge — a one-shot diagnostic or spot-check, no continuous monitoring. The project differs by running this continuously across a live trace stream, trending the decision-confusion-matrix over time, and dropping into a team's existing RAGAS-based CI eval gate rather than a one-off read.

## MVP Sketch
2-3 weeks, 1 person: build the necessity-classifier as an LLM-judge prompt validated against a hand-labeled set of 30-50 real or synthesized agentic RAG turns (a mix of clearly-needs-retrieval and clearly-doesn't), wrap it as a RAGAS-compatible custom metric so it drops into an existing EvaluationDataset pipeline, and validate by confirming the classifier's skip/retrieve calls match the hand labels at ≥85% agreement before trusting it unsupervised.

## Risks & Open Questions
- The necessity-classifier is itself an LLM judge and inherits judge unreliability — needs its own accuracy ceiling established before teams trust it unsupervised.
- NVIDIA could extend Tool Call Accuracy to cover this exact case first, commoditizing the retrieve-vs-skip half (though not the skip-turn faithfulness check, which stays novel either way).
- A team on an always-retrieve pipeline with no optional-skip behavior gets zero value — this is scoped to agentic/tool-calling retrieval specifically, not classic RAG.
- "Correctly skipped" ground truth is inherently fuzzier than "correctly retrieved" since reasonable people can disagree whether a given query needed a search — the necessity-classifier's calibration is the single riskiest technical piece.
