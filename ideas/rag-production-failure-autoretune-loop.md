# Retune Loop: An Automated Production-Failure-to-Retrieval/Chunking-Adjustment Pipeline for RAG

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: RAG techniques
- **Source**: research/2026-12-18-rag-techniques.md · P4
- **Maturity verdict**: PARTIAL — gap-analyst correction to the digest's own sourcing: `explodinggradients/ragas` is actively maintained (16,631 stars, last pushed 2026-11-14), not stale as one secondary source claimed. A mature eval/observability ecosystem exists (Ragas, MLflow, a freeCodeCamp trace-to-eval handbook, Manning/Splunk/Dataiku/AWS guidance) for monitoring and sampling production RAG failures, but none of it closes the loop into *automatic* retrieval/chunking retuning — every source describes that remediation step as still manual. The specific automatic-feedback-loop pattern remains unshipped even though the adjacent monitoring tooling is saturated.
- **Format**: BOTH
- **Data Sources**: CONNECTED for the monitoring half — reads production query/retrieval/generation traces directly from the team's existing tracing platform (Langfuse or LangSmith trace-export APIs, both mature and already shipping today, same connectors already used elsewhere in this index). MANUAL/custom-build for the retuning-application half — there is no standard API across vector DBs and retrieval services for "apply this chunk-size/top-k/reranker-threshold change," so the MVP targets one self-hosted pipeline shape directly (a documented wrapper around a specific vector DB + chunker combination) rather than claiming a universal connector exists; this integration work is explicitly part of what the project builds, not something it can plug into off the shelf.

## The Gap

Multiple 2026 sources independently flag the same unsolved half of the RAG-eval story: "most evaluation tools evaluate your pipeline in a test environment and then leave you on your own in production" (vendor-comparison synthesis cited in the digest), and the one paper explicitly aiming at the "actionable guidance" half (RAGXplain, March 2026 arXiv) is an academic preprint, not a maintained tool. The gap-analyst's direct check confirmed the monitoring/sampling ecosystem around this (Ragas, MLflow) is real and mature, but every source describing remediation — Manning, MLflow's own docs, the freeCodeCamp trace-to-eval-case handbook — treats "someone notices the dashboard, manually tweaks chunk size or top-k, re-indexes, and watches the next nightly score" as the expected workflow, not something the pipeline does for you.

## The Project

A closed-loop tuning service that sits downstream of a team's existing eval/monitoring stack. When monitoring (reusing Ragas/MLflow's own drift detection, not rebuilding it) flags a degraded query cluster, the loop automatically generates a small set of candidate parameter adjustments scoped to that cluster's failure signature — chunk size/overlap change, retrieval top-k increase, reranker inclusion/threshold toggle, similarity-cutoff adjustment — and replays each candidate against a held-out historical-query replay set (built from the team's own past traffic with known-good answers) to score before/after impact, including a regression check against *other* query clusters that were previously passing. The best-scoring candidate is surfaced with its full before/after numbers for a human approval gate; nothing auto-applies to production without that sign-off. Components: a trace-ingestion connector, a failure-cluster-to-candidate-change mapper, a replay-and-score harness, and an approval queue wired to the team's existing deploy pipeline.

## Tangible Impact

**Population**: Engineering teams operating production RAG systems who have already adopted an eval/monitoring stack (Ragas, DeepEval, or a Langfuse/LangSmith-based pipeline — tools with tens of thousands of combined GitHub stars and documented production adoption per this index's own prior RAG ideas) but still hand-roll the remediation step every one of this digest's cited sources describes as manual — the specific subset of RAG-operating teams who have outgrown "someone noticed a complaint" tuning but have no tool to replace it.
**Mechanism**: Today, closing the loop from "the dashboard flagged a regression" to "the pipeline is actually retuned" requires an engineer to manually hypothesize a fix, change a config value, trigger a re-index, and wait for the next nightly score — a cycle this digest's sources imply runs on the order of days to weeks per change. Auto-generating and replay-scoring candidate changes against historical traffic compresses that to an hours-long review of pre-tested options, and the mandatory regression check against other clusters catches the specific failure mode of fixing one complaint while quietly breaking another query type.
**Measure**: median time from a detected failure cluster to a tested, human-reviewable retune candidate (target: under a day, versus the multi-week manual cycle implied by the cited sources); measured recall@k/faithfulness improvement on the targeted cluster's replay set with zero measured regression on previously-passing clusters; recurrence rate of the same complaint category after a retune is approved and applied, compared to a baseline of manually-tuned fixes.

## Why Now

Trace-export APIs (Langfuse, LangSmith) and eval-scoring libraries (Ragas) are mature and already wired into a large share of production RAG stacks per this digest's own corroborating evidence, which means the raw signal and the baseline-replay data this loop needs already exist inside most teams' existing tooling — what's missing is the layer that turns a flagged drift into a tested candidate fix instead of leaving that step for an engineer to do by hand, exactly the gap RAGXplain's academic framing identified without shipping a tool for it.

## Skill Angle

A "Diagnose and Propose a Retune" skill: given a pasted batch of flagged production failure examples (query, retrieved chunks, generated answer, and the automated eval score that flagged each) plus a description of the current pipeline's chunking/retrieval config, it reasons through which parameter change is the most likely fix and estimates the expected before/after impact — a one-shot judgment pass usable before a team commits to wiring up the full replay-and-apply infrastructure. This differs from the project in the same way this index's other eval-adjacent BOTH ideas split: the skill is a single diagnostic opinion on a hand-provided sample; the project is the continuously-running, replay-validated, approval-gated service.

## MVP Sketch

2–4 weeks, 1–2 people: wrap Ragas's existing failure-clustering output to detect one degraded query cluster, implement a small grid-search retuning module over two parameters (chunk size/overlap and retrieval top-k) scored against a replay set built from the team's own historical queries with known-good answers, and present the best candidate with before/after numbers for manual approval — no auto-apply in the MVP, purely auto-diagnose-and-propose. Validate by deliberately degrading one component of a reference pipeline (e.g., shrinking chunk size below what a corpus needs) and confirming the loop correctly identifies and proposes the right-direction fix.

## Risks & Open Questions

- Could be absorbed as a native feature by an existing eval vendor (Ragas, MLflow) faster than it can be built independently, since both already own the monitoring half this project builds on top of — worth checking vendor roadmaps before committing past the MVP.
- Chunking changes typically require a full re-index, not a config flip; "automatic" retuning must account for that compute/time cost explicitly rather than implying chunking fixes are as cheap as a top-k change.
- A replay set built only from historical traffic risks missing genuinely novel failure modes that haven't occurred yet; the loop should flag when a proposed fix is extrapolating beyond its validation data, not present every candidate with equal confidence.
- Teams may resist any tooling that proposes changes to a production retrieval config, even gated on human approval — the design needs to keep the human-approval step genuinely load-bearing (full before/after transparency) rather than a rubber-stamp, or it will get disabled after the first bad surprise.
