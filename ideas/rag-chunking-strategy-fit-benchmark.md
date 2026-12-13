# Chunk Fit: A Corpus-Aware Chunking-Strategy Benchmark for RAG

- **Status**: PUBLISHED (promoted 2026-12-12 cycle 318: evidence density — 3 independent posts cited in research/2026-12-12-rag-techniques.md P2 (Splunk eval, Towards AI piece, levelup.gitconnected benchmark); also recurrence — same converged-benchmark gap found in research/2026-11-17-rag-techniques.md P7; published 2026-12-12 cycle 331)
- **Date**: 2026-12-12
- **Topic**: RAG techniques
- **Source**: research/2026-12-12-rag-techniques.md · P2
- **Maturity verdict**: PARTIAL — `gh search repos "RAG chunking benchmark"` returned ~10 repos, all 0-1 stars, several with near-identical descriptions ("Compare recursive, sliding window, and semantic text chunking strategies") created by different accounts within the same week — almost certainly tutorial/course clones, not independently validated tools. WebSearch corroborates: a Splunk Aug-2026 evaluation found semantic/contextual/late chunking don't consistently beat simpler methods, a Towards AI piece says the research hasn't converged, and a levelup.gitconnected.com post shows a practitioner re-running the comparison solo because no settled tool exists.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the team uploads a representative sample of their actual corpus (10-50 documents, or a pointer to a folder/bucket) once for the benchmark run; a mature-connector upgrade reads directly from the team's existing document store (Google Drive API, Confluence REST API, Microsoft Graph for SharePoint) to pull a live sample instead of a one-time upload, so re-running the benchmark as a corpus grows doesn't require re-uploading by hand. If the team has no labeled queries, the harness synthesizes candidate queries from the corpus itself rather than requiring the user to hand-write them. The document-store APIs are mature today; the chunking-comparison logic itself is net-new.

## The Gap

Despite dozens of "chunking strategy" writeups, there is no agreed, reusable benchmark that tells a given team which chunking method (fixed, recursive, semantic, late, contextual) will actually help on their corpus before they build the pipeline. Splunk's own August-2026 evaluation found the newer, more expensive chunking methods don't consistently beat simpler ones — contradicting the implicit "newer is better" assumption most tutorials carry. A Towards AI "10 RAG pipeline mistakes" piece states the research hasn't converged, and a solo practitioner's "Best RAG Chunking Strategy in 2026? I Benchmarked 5 Methods From New Research" post shows someone re-doing the exact same comparison from scratch rather than reaching for a shared tool. The gap-analyst's GitHub search found a cluster of near-identical, unmaintained, single-digit-star repos created in the same week — a textbook sign that many people are independently solving this and nobody's solution has stuck.

## The Project

A benchmark harness that takes a sample of a team's actual corpus plus either real or synthesized representative queries and runs it through 4-6 chunking strategies (fixed-size, recursive/structure-aware, semantic, late chunking, and Anthropic-style contextual chunking) feeding one consistent downstream retrieval+scoring setup, so the chunking choice — not a confounded mix of chunking and retrieval-architecture changes — is the only variable being measured. It outputs a ranked recommendation with actual recall@k, chunk-count/index-size, and generation-quality numbers on *their* corpus, flagging when the "expensive" methods (semantic, contextual) don't earn their added indexing cost on this particular document shape, exactly the kind of result Splunk's internal eval found but nobody has made easy to reproduce on a new corpus.

## Tangible Impact

**Population**: engineering teams (1-10 people) standing up a new RAG pipeline who must pick a chunking strategy before any retrieval-architecture decision can even be tested — the same profile as the practitioner who wrote the 2026 chunking-benchmark post and the dozen teams independently cloning near-identical one-off comparison repos within the same week, each re-paying the same setup cost alone.
**Mechanism**: Running the actual candidate chunking strategies against the team's own sampled documents instead of copying a tutorial's default surfaces which method genuinely helps their corpus shape (document length, structural markup density, cross-reference frequency) before they commit engineering weeks to a chunker, and catches cases — like Splunk's finding — where a cheaper method performs just as well as an expensive one they'd otherwise have defaulted into.
**Measure**: recall@k and generation-faithfulness delta between the harness's top-recommended chunker and the team's originally-planned default; index-build cost/time saved when the harness recommends a cheaper method that performs comparably; rate at which teams that ran the harness later re-chunk their corpus (expected to drop versus a baseline cohort that picked a chunker from a blog post).

## Why Now

Five distinct chunking techniques (fixed, recursive, semantic, late, contextual) are now all production-available as off-the-shelf library calls, but the Splunk/Towards AI evidence shows the field has enough real-world results now to know the "obvious" choice is often wrong on a given corpus — meaning the comparison data to make a selector useful now exists, even though no one has packaged it as a reusable tool.

## Skill Angle

A "Chunking Strategy First Pass" skill: given a short description of a corpus (document type, typical length, structural markup, how cross-references/tables appear) and no benchmark run required, it reasons through which 1-2 chunking strategies are the most promising starting point and why, flagging specifically when a team's instinct to reach for a fancier method (semantic/contextual) is likely to be a waste of indexing cost on their particular document shape — a lighter, judgment-only first opinion for teams deciding whether the full benchmark run is worth setting up.

## MVP Sketch

2-4 weeks, 1-2 people: implement fixed, recursive, semantic, and contextual chunking against one consistent retrieval+generation scoring setup (reuse an existing open eval metric set rather than inventing one), build the query-synthesis step for corpora without labeled queries, and validate by running it against 2-3 public datasets with a documented best-chunker answer (including a case matching Splunk's finding that a simple method wins) to confirm the harness's recommendation matches the known answer before trusting it on an unlabeled corpus.

## Risks & Open Questions

- This idea sits adjacent to the existing `rag-corpus-aware-strategy-selector.md` ("Fit Check") project, which benchmarks post-chunking retrieval *architectures* (dense/hybrid/rerank/graph). The two are complementary pipeline stages, not the same tool — chunking has to happen before any of those architectures can be tested — but they should be built to compose (this harness's winning chunker feeding into Fit Check's architecture comparison) rather than drift into overlapping scope.
- Query synthesis for corpora with no labeled queries risks biasing results toward whatever question style the generator favors; needs validation against at least one dataset with real human-written queries.
- Splunk's finding that newer methods don't consistently win could itself shift again as semantic/contextual chunking implementations mature — the harness must stay re-runnable, not calcify around today's snapshot of which method wins.
- A sufficiently motivated team could get most of the value by just running Splunk's own published methodology themselves; this project's differentiation is making that repeatable and corpus-general rather than a one-off internal eval.
