# Auto Alpha: A Corpus-Profiling Calibrator for Hybrid-Search Fusion Weight and Reranker Inclusion

- **Status**: PUBLISHED (published cycle 514, `published/rag-hybrid-fusion-autotuning-calibrator.md`; idea file's own Status: line corrected same cycle by the orchestrator — publisher left it at EXPLORING, `infra_index_vs_idea_file_status_drift`)
- **Date**: 2026-12-16
- **Topic**: RAG techniques
- **Source**: research/2026-12-16-rag-techniques.md · P8
- **Maturity verdict**: OPEN — GitHub search for "hybrid search alpha tuning," "RRF weight calibration," and "auto tune hybrid search RAG" returned zero relevant repos. The DAT paper's (arXiv 2503.23013) per-query LLM-judged alpha approach has only a small, inactive unofficial reproduction repo with no meaningful stars or activity. LlamaIndex's and Salesforce's own documentation both describe manual alpha sweeps/increments, not automated corpus profiling. No tool surfaced anywhere that measures a corpus's actual query-document similarity distribution and sets alpha/reranker-inclusion automatically.
- **Format**: BOTH
- **Data Sources**: CONNECTED — profiles the team's own vector and BM25 indexes directly via their existing hybrid-search backend's client API (Weaviate, Elasticsearch, OpenSearch, or Qdrant's hybrid-search APIs — all mature, widely-deployed) by running a sample of real or synthesized queries against both retrieval legs and measuring the actual score-distribution overlap. No new external platform is required beyond the search backend the team has already deployed.

## The Gap

A 2026 hybrid-search guide reports a manually-tuned hybrid setup reaching 0.7497 NDCG — a 7.4% lift over BM25-only (0.6983) or vector-only (0.6953) — on the WANDS benchmark, but describes arriving at that tuning by hand. Multiple sources describe reranker latency tradeoffs (50-150ms added) and recommend adding a cross-encoder/LLM reranker "only after search-failure logs build up" — reactively, not via measurement. Every source frames the hybrid-weight and reranker-inclusion decision as manual, reactive tuning by the engineering team; no tool surfaced that profiles a corpus and recommends or sets these parameters automatically.

## The Project

A calibration tool that runs a sample of a team's own queries (real or synthesized) against their existing vector and BM25 retrieval legs, measures the actual score-distribution separation between the two (how much signal each leg genuinely carries on this specific corpus and query mix), and computes a calibrated fusion weight (alpha, or an RRF-k equivalent) plus a data-backed recommendation on whether a reranker's added latency is justified given the measured ambiguity in the top-k candidates — replacing the "start at 0.5 and adjust after complaints" default every cited source describes.

## Tangible Impact

**Population**: engineering teams operating a hybrid BM25+vector search stack — a default configuration across Weaviate, Elasticsearch, and OpenSearch deployments — who currently pick the fusion weight and reranker inclusion by copying a tutorial default or waiting for search-failure logs to accumulate before reacting, the same profile described in the cited hybrid-search guide and reranker-latency sources.
**Mechanism**: measures, rather than guesses, how much retrieval signal each leg actually carries on a team's own data and query shape, turning a borrowed rule-of-thumb ("start at 0.5") into a corpus-specific number backed by measured score-distribution evidence, and turns the reactive "add a reranker once failures pile up" practice into a proactive, measured decision made before those failures ever reach a user.
**Measure**: NDCG@10 (or the team's own primary ranking metric) delta between the calibrated alpha and the team's prior default/guessed value; agreement rate between the tool's reranker-inclusion recommendation and the outcome of actually A/B testing a reranker; time from "stand up hybrid search" to "confident in the fusion weight" (target: one calibration run vs. the weeks of production trial-and-error the sources describe).

## Why Now

Hybrid search (BM25 + vector) is now the default configuration across every major vector-search backend, and the WANDS-benchmark evidence showing a real, measurable NDCG lift from correct tuning landed recently enough that the comparison data to build a calibrator now exists — but every cited 2026 source still describes the tuning step itself as manual, meaning the gap between "the data to calibrate exists" and "a tool that does it" is open right now.

## Skill Angle

A "First-Pass Fusion Weight" skill: given a short description of a corpus (document type, typical query style, whether queries skew keyword-heavy or semantic) and no calibration run required, it reasons through a starting alpha/RRF value and whether a reranker is likely worth the latency cost — a lighter, judgment-only first opinion for teams deciding whether the full profiling run is worth setting up.

## MVP Sketch

2-4 weeks, 1-2 people: build the profiling pass (run a labeled-or-synthesized query sample through both retrieval legs, compute score-distribution separation statistics), a simple alpha-search routine (grid search as the default, with the DAT paper's per-query approach as an optional advanced mode), and validate by reproducing the WANDS benchmark's own published numbers — confirming the tool's recommended alpha lands near the benchmark's documented 0.7497-NDCG optimum — before trusting it on an unlabeled, real corpus.

## Risks & Open Questions

- The DAT paper's unofficial reproduction repo is unmaintained but may still be a useful starting point rather than rebuilding the per-query LLM-judged approach from scratch.
- A corpus with low query volume won't carry enough signal to calibrate confidently, limiting applicability mostly to teams already past initial launch with real traffic to sample.
- Major backend vendors (Weaviate, Elasticsearch) could ship an equivalent auto-tune feature natively, which would commoditize this quickly — the project's lasting differentiation should be staying vendor-neutral across backends rather than competing on tuning quality alone.
- This idea sits adjacent to this index's `rag-corpus-aware-strategy-selector.md` ("Fit Check"), which recommends a discrete retrieval *architecture* (dense/hybrid/rerank/graph) for a corpus — this project is scoped one level deeper, tuning the continuous fusion parameters *within* an already-chosen hybrid architecture, and should compose with Fit Check rather than duplicate its discrete-architecture-selection scope.
