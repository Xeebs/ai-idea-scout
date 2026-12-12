# Fetch or Retrieve: A Benchmarked Decision Tool for RAG vs. MCP Knowledge Access

- **Status**: EXPLORING (promoted 2026-12-12 cycle 318: evidence density — 3 independent posts cited in research/2026-12-12-rag-techniques.md P7: HN/openrouter.ai item, Slite's comparison post, Syncfusion's comparison post)
- **Date**: 2026-12-12
- **Topic**: RAG techniques
- **Source**: research/2026-12-12-rag-techniques.md · P7
- **Maturity verdict**: OPEN — `gh search repos "RAG MCP decision"`/"RAG MCP chooser" returned zero relevant results (only unrelated repos incidentally using both terms). WebSearch found a dozen+ blog posts (Syncfusion, DigitalOcean, Portkey, Centron, multiple dev.to posts, OpenRouter's own write-up) offering prose decision trees and heuristics, but no GitHub repo, package, or product implementing a reusable, codified chooser with cost/accuracy tradeoffs built in — genuinely discussion-and-blog-post-shaped with no implementation found after a real multi-channel search.
- **Format**: BOTH
- **Data Sources**: MANUAL for the lightweight skill version — the team describes their data source type, query patterns, and cost/latency constraints as prose. CONNECTED for the full benchmark harness: it wires into the team's actual MCP server(s) via the standard MCP protocol and their vector DB/RAG pipeline (pgvector, Qdrant, Pinecone — all mature client libraries) to run real side-by-side comparisons on the team's own queries and own data, rather than relying on OpenRouter's synthetic benchmark dataset. MCP itself is a mature, widely-adopted protocol; the comparison harness wiring is net-new.

## The Gap

Teams building knowledge-access for agents are unsure whether to implement RAG, MCP tool-calling, or both, and existing guidance is mostly "use both" hand-waving rather than a concrete decision procedure with cost/accuracy tradeoffs made explicit. The HN item "RAG vs. MCP: Which One Should Your Agent Use" (openrouter.ai) cites OpenRouter's own benchmark: an MCP-tool-calling agent answered 40/40 synthetic questions versus 8-9/40 for vector RAG and 16/40 for hybrid RAG, but at 2-3x the input-token cost — a concrete, quantified tradeoff that nobody has turned into a reusable chooser. Every other source found (Slite, Syncfusion, a dozen+ dev.to posts) converges on the same "it depends, use both" prose without a worked decision tool, and OpenRouter's own number is vendor-run on a synthetic dataset, not something a team can point at their own data and get an answer from.

## The Project

A benchmark harness that runs a team's own representative query set against three configurations wired to their actual data — RAG-only (vector retrieval over a synced index), MCP-only (live tool-calling against the real source system), and a hybrid of both — and reports accuracy, per-query token cost, and p50/p95 latency for each, instead of generalizing from OpenRouter's one synthetic benchmark. The harness is explicit that the "right" answer depends on whether the underlying data is static/batchable (favors RAG's cheaper indexed lookups) or live/mutable/needs an action taken (favors MCP's always-current tool call), surfacing that distinction with real numbers on the team's own corpus and tools rather than a generic rule of thumb.

## Tangible Impact

**Population**: engineering teams (small-to-mid, building internal or customer-facing AI agents) deciding how to give an agent access to external knowledge or systems — the same audience posting and reading the HN "RAG vs. MCP" thread and the dozen-plus comparison blog posts, who today have only "it depends, use both" guidance and one vendor-run synthetic benchmark to act on.
**Mechanism**: Running the team's own queries through RAG-only, MCP-only, and hybrid configurations against their own data surfaces the actual accuracy/cost/latency tradeoff for their specific data freshness needs and query shape, instead of generalizing from a benchmark run on OpenRouter's own synthetic dataset — cutting the risk of committing to the wrong architecture (e.g. building an RAG index over data that's stale the moment it's indexed, or paying MCP's 2-3x token cost on queries that didn't need live data) and having to rebuild later.
**Measure**: accuracy, cost-per-query, and p95 latency for each of the three configurations on the team's own labeled query set; rate of teams whose own-data result contradicts OpenRouter's generic 40/8-9/16 split (evidence the "it depends" framing was right and a generic number can't substitute for a per-team run); time from "which approach do we use" to a committed decision, before vs. after running the harness.

## Why Now

MCP adoption has gone mainstream enough in 2025-2026 that "RAG vs. MCP" is now a live architectural fork most agent-building teams actually face, rather than a hypothetical choice — but the only quantified comparison anyone can point to is one vendor's synthetic benchmark from a single HN post, meaning the demand for a team-specific version is current and unmet, not overdue.

## Skill Angle

A "RAG vs. MCP Architecture Advisor" skill: given a description of the data source (static documents vs. a live/mutable system, approximate size, update frequency), a handful of example queries, and a stated cost/latency budget, it reasons through which approach — RAG, MCP tool-calling, or a hybrid — best fits and why, citing the specific tradeoff shape (e.g. "MCP's accuracy advantage in OpenRouter's benchmark came at 2-3x the token cost — worth it only if these queries need live state") — a lighter first-pass recommendation for teams who want direction before investing in standing up the full benchmark harness.

## MVP Sketch

2-4 weeks, 1-2 people: implement the three configurations against one real tool-access scenario (e.g. a live ticketing/CRM-style system reachable both via an existing MCP server and via a periodically-synced vector index), measure accuracy/cost/latency on a hand-labeled query set covering both static-lookup and live-state questions, and validate that the harness's recommendation per query type matches which configuration actually scored best.

## Risks & Open Questions

- OpenRouter itself could package its own benchmark into exactly this kind of reusable tool first, given they already built and ran the underlying comparison once — worth monitoring their roadmap before investing heavily.
- The three-way comparison's usefulness depends on the team having (or being willing to build) a working MCP server for their system; teams without one face a real setup cost before the harness can even run, which the MVP sketch should account for rather than assume away.
- Cost/accuracy results are workload-specific enough that a one-time run risks going stale as a team's data and query mix evolve — the harness needs to be cheap enough to re-run periodically, not just once at launch.
- A sufficiently motivated team could derive most of this by running the OpenRouter-style test themselves against their own MCP server and vector index; this project's differentiation is packaging that comparison as a reusable, well-instrumented tool rather than a bespoke script each team writes once.
