# Chunk Fit: A Corpus-Aware Chunking-Strategy Benchmark for RAG

Every RAG tutorial tells you to pick a chunking strategy, and every tutorial quietly assumes the newer, fancier one wins. Fixed-size, recursive, semantic, late chunking, Anthropic-style contextual chunking — five techniques, all one library import away from production. What's missing is the thing that would actually tell you which one works on *your* documents. Right now, that answer gets re-derived from scratch, alone, by whoever happens to be standing up the pipeline this month.

## The Gap

Despite dozens of "chunking strategy" writeups, there's no agreed, reusable benchmark that tells a given team which chunking method will actually help on their corpus before they commit to building the pipeline around it. Splunk's own August-2026 evaluation found that the newer, more expensive chunking methods — semantic, contextual — don't consistently beat simpler ones, directly contradicting the "newer is better" assumption baked into most tutorials. A Towards AI piece on RAG pipeline mistakes puts it plainly: the research hasn't converged. And a solo practitioner's "Best RAG Chunking Strategy in 2026? I Benchmarked 5 Methods From New Research" post shows someone redoing the exact same comparison from first principles, because there was nothing to reach for instead.

The GitHub search behind this idea turned up a cluster of near-identical, single-digit-star repos — "Compare recursive, sliding window, and semantic text chunking strategies," almost word for word — created by different accounts within the same week. That's not a sign of a saturated space; it's a sign that a lot of people are quietly solving this problem alone, and none of the solutions are sticking around long enough to help the next team.

## The Project

Chunk Fit is a benchmark harness, not another chunking library. You hand it a sample of your actual corpus — ten to fifty documents, or a pointer to where they live — plus either real queries or ones the harness synthesizes when you don't have labeled ones on hand. It runs that sample through four to six chunking strategies (fixed-size, recursive/structure-aware, semantic, late chunking, and contextual) feeding one consistent downstream retrieval-and-scoring setup. The point of holding the retrieval architecture fixed is that chunking is the only variable being measured — no confounding a chunking win with a retrieval-architecture win.

What comes out the other end is a ranked recommendation with real numbers on *your* corpus: recall@k, chunk-count and index-size, generation-quality delta. If the expensive methods don't earn their added indexing cost on your particular document shape — long technical docs, heavy cross-referencing, dense tables, whatever it is — Chunk Fit says so, instead of letting you find out six weeks into a build. It's exactly the kind of result Splunk found internally, packaged so any team can reproduce it on their own documents without running Splunk's eval from scratch.

## Tangible Impact

**Population**: engineering teams (1-10 people) standing up a new RAG pipeline who must pick a chunking strategy before any retrieval-architecture decision can even be tested — the same profile as the practitioner who wrote the 2026 chunking-benchmark post and the dozen teams independently cloning near-identical one-off comparison repos within the same week, each re-paying the same setup cost alone.

**Mechanism**: Running the actual candidate chunking strategies against the team's own sampled documents instead of copying a tutorial's default surfaces which method genuinely helps their corpus shape (document length, structural markup density, cross-reference frequency) before they commit engineering weeks to a chunker, and catches cases — like Splunk's finding — where a cheaper method performs just as well as an expensive one they'd otherwise have defaulted into.

**Measure**: recall@k and generation-faithfulness delta between the harness's top-recommended chunker and the team's originally-planned default; index-build cost/time saved when the harness recommends a cheaper method that performs comparably; rate at which teams that ran the harness later re-chunk their corpus (expected to drop versus a baseline cohort that picked a chunker from a blog post).

## Try It

There's no companion Claude Code skill shipped for this one yet — Chunk Fit is tagged `Format: BOTH` in the idea file, meaning a lighter skill version ("Chunking Strategy First Pass": reason through which 1-2 strategies are the most promising starting point from a plain description of your corpus, no benchmark run required) is planned but not yet written. Check `skills/rag-chunking-strategy-fit-benchmark/` in this repo for whether it's landed since this was published.

In the meantime, the project itself is buildable in 2-4 weeks by 1-2 people per the idea's MVP sketch: implement fixed, recursive, semantic, and contextual chunking against one consistent retrieval+generation scoring setup, reuse an existing open eval metric set rather than inventing one, and validate against 2-3 public datasets with a documented best-chunker answer before trusting it on your own unlabeled corpus.

**Worth knowing before you build this**: a sufficiently motivated team could get most of the value by just running Splunk's published methodology themselves — Chunk Fit's real differentiation is making that repeatable and corpus-general rather than a one-off internal eval. It also sits right next to this repo's `rag-corpus-aware-strategy-selector.md` ("Fit Check") project, which benchmarks post-chunking retrieval architectures (dense/hybrid/rerank/graph) — the two are complementary pipeline stages, not the same tool, but they're meant to compose rather than drift into overlapping scope.

---

Surfaced from `research/2026-12-12-rag-techniques.md`, pattern `P2`.
