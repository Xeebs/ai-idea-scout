# Three-In-One: A Combined Offline-Scoring, Production-Monitoring, and Plain-Language RAG Eval Package

- **Status**: EXPLORING
- **Date**: 2026-12-16
- **Topic**: RAG techniques
- **Source**: research/2026-12-16-rag-techniques.md · P3
- **Maturity verdict**: PARTIAL — Arize Phoenix (12,684 stars, actively maintained) and Ragas are real, widely-adopted open-source tools, but reviews explicitly note Ragas "has no built-in UI or production monitoring" and DeepEval "similarly lacks built-in observability." `raglint-dev/raglint` (1 star, last pushed Nov 2025) is a small, effectively abandoned early attempt at exactly this three-way unification. A UNH researcher's blog explicitly argues for open-source tooling aimed at exploratory examination of *where and how* a RAG system breaks, distinct from another scoring framework — the specific combination (offline + monitoring + NL explanation, together, in open source) remains unmet.
- **Format**: BOTH
- **Data Sources**: CONNECTED — pulls live production query/retrieval/answer traces directly from the team's existing LLM observability platform via its trace-export API (LangSmith or Langfuse, both mature) for the monitoring half. The offline-scoring half runs against a labeled eval set the team uploads once (a CSV/JSON of query-context-answer triples), since a curated golden set is something the team itself defines, not something an external connector can supply.

## The Gap

2026 roundups list Ragas, DeepEval, Arize Phoenix, Maxim AI, and FutureAGI as the current field, but practitioner reviews explicitly call out that the most-cited offline scorer (Ragas) has no built-in production monitoring, and a UNH researcher's blog separately argues for open-source tooling that explains *where and how* a RAG system breaks — distinct from yet another scoring framework. A research paper (RAGXplain, arXiv 2505.13538) pairs metrics with natural-language explanations but is research-stage, not a packaged tool. Multiple independent 2026 sources converge on the same gap: nobody has packaged offline scoring, live monitoring, and plain-language failure explanation together, in one open-source install.

## The Project

A single package that gives a team all three outputs from one install: an offline score against a labeled eval set (wrapping an existing open metric set rather than inventing a new one), a live dashboard tracking the same metrics on production traffic over time, and — for any query flagged by either the offline run or the live monitor — a plain-language explanation of *why* it failed (insufficient context retrieved, context retrieved but ignored, contradictory sources, etc.), templated off RAGXplain's explanation approach. The three pieces share one data model so a flagged production failure can be promoted directly into the offline eval set, closing the loop the three-separate-tools status quo leaves open.

## Tangible Impact

**Population**: RAG engineering teams (1-10 people) without a dedicated ML/observability engineer, who are currently stitching together 2-3 separate tools (or living without one of the three capabilities) — the same audience the UNH researcher's explicit ask and the Ragas/DeepEval "no built-in monitoring" reviews describe.
**Mechanism**: replaces the current state — Ragas for scoring, a separate monitoring platform, and a manual engineer dig for each flagged failure's root cause — with one coherent loop: offline score, live trend, and an explanation attached directly to each flagged case, so a team spends triage time acting on a cause instead of first discovering one.
**Measure**: time from a flagged production failure to a plain-language root-cause note (target: minutes via the tool vs. the hours a manual trace dig takes today); agreement rate between the tool's NL explanation and an independent human engineer's diagnosis on a held-out failure set; adoption/retention versus teams who assembled the Ragas+Phoenix+manual-triage stack themselves.

## Why Now

Individually mature pieces (Ragas's metric set, Phoenix's monitoring UI patterns, RAGXplain's explanation technique) now all exist as off-the-shelf components, making this an integration problem rather than a research problem — but the "reward guessing over abstaining"-style critiques and the UNH researcher's explicit framing only converged into a named, unaddressed gap within the last research window, meaning the market has validated demand before anyone has shipped the unified version.

## Skill Angle

A "Why Did This RAG Query Fail" skill: given a pasted query/retrieved-context/answer triple, it classifies the failure (insufficient context, context ignored, contradictory sources, generation hallucination) and drafts the plain-language explanation a flagged production case would get from the full package — useful standalone for a one-off diagnosis without the dashboard or offline-scoring infrastructure.

## MVP Sketch

2-4 weeks, 1-2 people: wrap one existing offline scorer (e.g., a RAGAS faithfulness/context-precision check) for the offline half, build a lightweight time-series dashboard pulling from a LangSmith/Langfuse export for the monitoring half, and implement the NL-explanation step as a templated LLM-judge call modeled on RAGXplain's published approach; validate the explanation step against a held-out set of human-labeled root causes to confirm agreement before trusting it on unlabeled production traffic.

## Risks & Open Questions

- Each of the three pieces alone is already well-served by a mature tool (Ragas, Phoenix) — the entire differentiation is the unification-plus-explanation glue, which is thin if a team is content combining tools itself; the MVP experiment must show the shared data model (promote a flagged case into the eval set) earns real time savings, not just convenience.
- RAGXplain's explanation technique is research-stage; its quality on messy, multi-cause real production traces (vs. the paper's benchmark) is unverified and is this project's single biggest open risk.
- Risk of becoming "yet another fragmented 6th tool" — the exact failure mode this pattern's own evidence complains about — if the unification doesn't actually reduce the number of dashboards/configs a team maintains.
- `raglint-dev/raglint`'s abandonment suggests either thin demand or a hard maintenance burden for exactly this scope; worth a quick practitioner-interview pass before committing to the full build.
