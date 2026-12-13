# Split Second: A Per-Query RAG-vs-MCP Dynamic Routing Layer for Agents

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: RAG techniques
- **Source**: research/2026-12-13-rag-techniques.md · P3
- **Maturity verdict**: OPEN — `gh search repos` for "RAG MCP routing agent," "RAG tool calling router dynamic," and "MCP router agent" returned nothing relevant (only an IDA Pro tool and an unrelated capstone thesis). WebSearch surfaced only discussion/framing posts (OpenRouter, DigitalOcean, StackOne, Portkey) debating RAG-vs-MCP as a static design choice, with no named router library or product that decides dynamically at query time.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the Project wires into the team's already-running MCP server(s) via the standard MCP protocol (mature, widely adopted) and their existing vector index (pgvector/Qdrant/Pinecone/Weaviate — all mature client libraries) to make a live per-query routing decision against real backends. No new external data source is introduced; the router sits as middleware between an agent and infrastructure it already has. The Skill companion is MANUAL: the user pastes one example query plus a short description of what's in their RAG index vs. what their MCP server exposes, for a one-off routing recommendation.

## The Gap

An OpenRouter blog post, "RAG vs. MCP: Which One Should Your Agent Use," surfaced on Hacker News (5 points, 2026-12-06), frames RAG and MCP tool-calling as a binary architectural choice developers are actively debating — the post itself is a widely-read vendor piece arguing for one over the other rather than pointing to tooling that picks dynamically. A genuine multi-channel search (GitHub repos, web search across OpenRouter, DigitalOcean, StackOne, and Portkey) found only framing/discussion content and a manually-assembled hybrid "RAG→MCP→RAG" *pattern* described in prose, never a shipped router that decides per-query which backend to hit.

## The Project

A lightweight routing layer that sits in front of an agent's retrieval step and classifies each incoming query — based on whether the information it needs is static/batchable (served well by the cheaper, already-indexed RAG lookup) or live/mutable/action-requiring (served correctly only by a live MCP tool call) — then dispatches to the matching backend instead of the system hard-wiring one approach for every query. A fast classifier (rule-based keyword/entity cues plus a small model call for ambiguous cases) makes the call in milliseconds; a fallback policy handles cases where the classifier is unsure by querying both and preferring the MCP result if it disagrees with the cached RAG answer.

Components: a query classifier (rules + small-model fallback) trained against labeled static-vs-live example queries; adapters for standard MCP client calls and common vector-DB clients; a disagreement-resolution policy for ambiguous queries; and a logging layer that records every routing decision with its classifier confidence, so misroutes are auditable and the classifier can be retrained.

## Tangible Impact

**Population**: Engineering teams that have already stood up both a synced RAG vector index and a live MCP tool server over the same underlying domain — e.g., a customer-support agent with a policy-document index plus a live MCP server over the ticketing/order system, or an internal-tools agent with a synced docs index plus a live MCP server over a CRM. This is the overlap segment the OpenRouter post and its HN discussion were written for, not every RAG team. No formal census exists, but public MCP registries (smithery.ai, mcp.so, the official MCP registry) already list well over 10,000 community and enterprise servers, and the digest's evidence shows multiple vendors (OpenRouter, StackOne, Portkey, DigitalOcean) independently publishing "RAG vs. MCP" guidance in the same 30-day window — a proxy that the dual-backend-with-no-router segment is already sizable and growing alongside MCP adoption.
**Mechanism**: Today these teams pick one architecture globally and eat the downside on every query that doesn't fit it — paying MCP's 2-3x token cost (per OpenRouter's own cited benchmark) on questions a cached index already answers correctly, or serving a stale RAG answer on a question about live state (an order status, an account balance) that changed since the last sync. A per-query router lets each query get the backend that actually fits it, cutting both wasted cost and staleness risk without forcing a single global bet.
**Measure**: (1) blended cost-per-query vs. an all-MCP baseline, on a query mix containing both static and live-state questions; (2) answer-freshness error rate on live-state questions vs. an all-RAG baseline; (3) router misclassification rate against a held-out labeled query set (queries sent to the backend that scored worse than the other one would have).

## Why Now

MCP adoption went mainstream enough in 2025-2026 that "RAG vs. MCP" became a live architectural fork most agent-building teams now actually face (not hypothetical), evidenced by multiple independent vendor write-ups appearing in the same 30-day window — but every one of them frames it as a build-time either/or decision, not a runtime one, leaving the per-query case genuinely unaddressed.

## Skill Angle

A "RAG-or-MCP, This Query" skill: given one example query plus a short description of what's in the team's RAG index (document types, update cadence) and what their MCP server exposes (what it reads/writes, how current it is), the skill reasons through which backend that specific query should hit and why — a lightweight, one-off sanity check for teams sketching routing logic before they commit to building the classifier and dispatch layer described in the Project.

## MVP Sketch

2-3 weeks, 1-2 people: build the rule-based classifier (keyword/entity heuristics for "live-state" cues like account numbers, status words, dates near "now") plus a single fallback LLM call for ambiguous cases; wire it to one real RAG index and one real MCP server over the same domain (e.g., a synced FAQ index plus a live ticketing MCP server); validate on a hand-labeled query set by confirming the router's backend choice matches which backend actually scored better on accuracy/freshness for each query.

## Risks & Open Questions

- This is deliberately distinct from this cycle's other RAG-vs-MCP idea (`rag-vs-mcp-decision-benchmark.md`, "Fetch or Retrieve"), which is an offline benchmark helping a team pick one architecture at build time — this project is a runtime layer that routes every individual query, assuming the team has already decided to run both backends. The two are complementary, not competing.
- The classifier's accuracy is the whole product; a router that misroutes often enough could be worse than either fixed architecture, so the MVP's validation step against a held-out labeled set is load-bearing, not optional.
- Query-level static-vs-live classification may be harder in domains where the same phrasing can mean either (e.g., "what's the return policy for order #4471" mixes a static policy lookup with a live order reference) — the disagreement-resolution fallback needs to handle this gracefully, not just the clean cases.
- A sufficiently motivated team could hand-roll a simple heuristic router themselves in a day; the project's differentiation has to be the labeled-training-data, confidence-logging, and retraining loop, not the basic dispatch logic alone.
