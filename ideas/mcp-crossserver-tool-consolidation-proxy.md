# Merge Point: An Automatic Cross-Server Tool Consolidation Proxy for MCP

- **Status**: EXPLORING (promoted cycle 712 — evidence density: ≥2 independent threads within the source digest, dev.to/dorikuio "76 tools into 12" + dev.to/klavisai design-patterns post + dev.to/deathsaber "here's how I fixed it")
- **Date**: 2026-12-24
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-24-tool-use-mcp-ecosystem.md · P2
- **Maturity verdict**: PARTIAL — real first-person attempts exist (dev.to/dorikuio collapsed 76 tools into 12 for a 60% context-cost cut; dev.to/klavisai independently recommends the same consolidation pattern) but each is a one-off internal hack, not a reusable tool. A crowded field of well-funded MCP aggregation gateways (maximhq/bifrost 10,640★, octelium/octelium 4,293★, supercorp-ai/supergateway 3,091★, samanhappy/mcphub 2,938★, AmoyLab/Unla 2,283★, microsoft/mcp-gateway 947★) solves routing/auth/manual-allowlisting across many connected servers, but none advertise automatic detection/merging of semantically-overlapping tools — the specific capability stays unshipped.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the live `tools/list` response from every MCP server already connected to the host at session start (standard MCP protocol call, mature and universal — no new integration needed); no manual paste of tool definitions required. An optional manual mode lets a developer paste a tool-definition JSON dump for offline analysis without a live connection.

## The Gap

Multiple independent builders hit the same wall and solved it by hand: dev.to/dorikuio explicitly describes hacking together a consolidation that cut 76 tools to 12 and context cost by 60%, and dev.to/klavisai's separate "4 design patterns for building better MCP servers" piece independently recommends consolidation as a core design rule. Neither produced reusable tooling. Meanwhile the MCP gateway ecosystem has matured fast and is genuinely crowded — but every major gateway (Bifrost, Octelium, Supergateway, MCPHub, Unla, Microsoft's own) routes, authenticates, or lets an admin hand-pick an allowlist across many servers; none automatically detects that "search_docs" on server A and "find_document" on server B are the same capability and merges them before the model ever sees both.

## The Project

A lightweight MCP-protocol proxy that sits between an agent host and however many MCP servers it's already connected to. At session start (and on reconnect/catalog change) it fetches each server's `tools/list`, computes similarity across tool name, description, and input schema (embedding similarity plus schema-shape matching), and clusters candidate duplicates above a confidence threshold. For each cluster it synthesizes a single merged dispatcher tool with an explicit backend-routing parameter, and passes every non-duplicate tool through unchanged. The model sees one smaller, cleaner catalog instead of the raw union of every connected server's tools — the exact gap the crowded gateway space leaves open.

Components: a protocol-compliant passthrough proxy; a similarity/clustering engine (embeddings over name+description+schema, with a schema-shape pre-filter to avoid merging tools that only sound alike); a dispatcher-synthesis step that writes a disambiguated description for the merged tool; and a confidence threshold with a manual-override list so a team can pin two deliberately-separate tools apart.

## Tangible Impact

**Population**: Solo developers and small teams running coding/ops agents (Claude Code, Cursor, custom agent hosts) with five or more simultaneously connected third-party MCP servers — an increasingly ordinary setup now that the official registry alone lists 20,000–30,000 servers (per this topic's other digests) and teams routinely wire up a code-search server, a ticketing server, a docs server, and a database server together rather than building one bespoke integration.
**Mechanism**: Connecting several independently-built MCP servers multiplies near-duplicate tools in context — two "search" tools, two "get_user" tools — which burns context tokens on redundant schemas and causes the model to misroute to the wrong near-identical tool. The proxy collapses that union automatically at connect time, the same manual win dorikuio's one-off hack produced, without requiring every developer to hand-write their own dispatcher.
**Measure**: (1) context tokens spent on tool definitions before vs. after, on a fixed set of 3–5 real connected servers with known-overlapping categories; (2) tool-selection accuracy (correct tool picked on first try) on a fixed natural-language task set, before vs. after consolidation; (3) time a developer would otherwise spend hand-building an equivalent dispatcher, benchmarked against the dorikuio 76-to-12 case.

## Why Now

The gateway/aggregation layer of the MCP ecosystem has matured into a crowded, well-funded space in the last few months (several gateways now carry thousands of stars), which proves the "sit in front of many connected servers" architecture is viable and adopted — but every one of them stopped at routing and auth, leaving the automatic-merge capability as the clear, differentiated gap the last 30 days of evidence keeps surfacing as a one-off hack rather than a shipped feature.

## Skill Angle

Given a dump of the tool definitions currently exposed by a developer's connected MCP servers (pasted JSON, or read live via the same `tools/list` mechanism), the skill proposes a consolidation plan: which tools cluster as duplicates, a suggested merged-tool name and routing schema, and flagged low-confidence clusters that need a human call before merging. This is a one-shot design review useful even to a team not ready to run the always-on proxy — distinct from the project, which is the persistent runtime middleware that actually performs the merge live.

## MVP Sketch

3–4 weeks, 1–2 people: build the passthrough proxy and the embedding-similarity clustering first, validated against 3 real public MCP servers chosen for known tool overlap (e.g., two different web-search MCP servers). Experiment: run a fixed set of 15–20 natural-language task prompts against the raw union of tools vs. the consolidated catalog, and measure first-try tool-selection accuracy and total tool-definition tokens for both.

## Risks & Open Questions

- The hardest part is the clustering heuristic itself: a false-positive merge (two tools that sound alike but behave differently) silently breaks a workflow, and this is the same judgment-heavy risk Dispatch Kit (`mcp-action-collapse-wrapper-toolkit.md`) already flags for its own single-server codegen case.
- A well-funded gateway (Bifrost, Octelium) could ship this as a feature release at any time given their scale, narrowing this project's window fast.
- Without consistent tool-schema quality across source servers, similarity scoring may be noisy — a poorly-described tool on either side of a real duplicate pair could be missed.
- Only 2 first-person evidence threads (dorikuio, klavisai) back the demand signal directly; this is real but thinner evidence than some other patterns in this digest.
