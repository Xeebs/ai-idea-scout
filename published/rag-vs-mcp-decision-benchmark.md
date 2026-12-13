# Fetch or Retrieve: A Benchmarked Decision Tool for RAG vs. MCP Knowledge Access

Every team wiring an agent up to outside knowledge eventually hits the same fork in the road: index it with RAG, or let the agent reach out live via MCP tool-calling? Ask around and you'll get the same non-answer from a dozen different blogs — "it depends, probably use both." That's not a decision procedure, it's a shrug with extra steps.

## The Gap

The HN item "RAG vs. MCP: Which One Should Your Agent Use" (via openrouter.ai) actually put a number on it: OpenRouter's own benchmark had an MCP-tool-calling agent correctly answer 40 out of 40 synthetic questions, against 8-9/40 for vector RAG and 16/40 for a hybrid setup — but the MCP approach burned 2-3x the input tokens to get there. That's a real, quantified tradeoff. And yet every other piece of guidance that turned up — Slite's "MCP vs. RAG: why your AI context layer needs both," Syncfusion's comparison post, a dozen-plus dev.to writeups — converges on the same hand-wavy "use both" advice without ever turning OpenRouter's number into something reusable. Worse, that one number everyone cites is run on OpenRouter's own synthetic dataset, not on anything resembling your actual data or your actual queries. A team trying to make this call today has exactly one borrowed, vendor-run benchmark to lean on — not an answer.

## The Project

The fix isn't another explainer, it's a harness: point it at your own representative query set and it runs all three configurations — RAG-only against a synced vector index, MCP-only against your live tool-calling setup, and a hybrid of both — against your actual data, then reports back accuracy, per-query token cost, and p50/p95 latency for each. The whole point is to stop generalizing from someone else's synthetic benchmark and instead get a number that's actually about your system.

The harness is built around one underlying distinction the blog posts gesture at but never operationalize: is the data you're reaching for static and batchable (RAG's cheap indexed lookups win) or live, mutable, or does answering require taking an action (MCP's always-fresh tool call wins, token cost and all)? Surfacing that split with real measured numbers on your own corpus and your own tools — rather than a generic rule of thumb repeated across a dozen blogs — is the entire differentiator.

## Tangible Impact

**Population**: engineering teams (small-to-mid, building internal or customer-facing AI agents) deciding how to give an agent access to external knowledge or systems — the same audience posting and reading the HN "RAG vs. MCP" thread and the dozen-plus comparison blog posts, who today have only "it depends, use both" guidance and one vendor-run synthetic benchmark to act on.
**Mechanism**: Running the team's own queries through RAG-only, MCP-only, and hybrid configurations against their own data surfaces the actual accuracy/cost/latency tradeoff for their specific data freshness needs and query shape, instead of generalizing from a benchmark run on OpenRouter's own synthetic dataset — cutting the risk of committing to the wrong architecture (e.g. building an RAG index over data that's stale the moment it's indexed, or paying MCP's 2-3x token cost on queries that didn't need live data) and having to rebuild later.
**Measure**: accuracy, cost-per-query, and p95 latency for each of the three configurations on the team's own labeled query set; rate of teams whose own-data result contradicts OpenRouter's generic 40/8-9/16 split (evidence the "it depends" framing was right and a generic number can't substitute for a per-team run); time from "which approach do we use" to a committed decision, before vs. after running the harness.

## Try It

No companion Claude Code skill exists yet for this idea — the lightweight "RAG vs. MCP Architecture Advisor" skill described in the idea file (reasoning through static-vs-live data, example queries, and a cost/latency budget to recommend an approach) hasn't been synthesized. Check back in `skills/rag-vs-mcp-decision-benchmark/` once it lands.

In the meantime, the full benchmark harness is the thing worth building first: wire up one real tool-access scenario your team already has both a vector index and an MCP server for, run your own labeled query set through all three configurations, and see which one actually wins on your data — not OpenRouter's.

Two honest caveats worth weighing before investing: OpenRouter itself could package its own benchmark into exactly this kind of reusable tool, since they already built and ran the underlying comparison once — worth checking their roadmap first. And a sufficiently motivated team could derive most of this by writing the OpenRouter-style test themselves against their own MCP server and vector index; the case for this project is packaging that comparison as a well-instrumented, reusable tool instead of a bespoke script every team writes once and throws away.

---

Surfaced from `research/2026-12-12-rag-techniques.md`, pattern `P7`.
