# ToolFetch: A Generalized Selective-Retrieval Gateway for MCP Tool Definitions

Every MCP server your agent connects to hands over its entire tool catalog, every turn, whether you need it or not. Connect five servers — GitHub, Slack, a filesystem, a search tool, a database — and a typical power-user setup is quietly pasting hundreds of tool definitions into context before the agent has even looked at your request. Someone already solved this exact problem for database schemas. Nobody has generalized it to the thing choking every multi-server MCP session.

## The Gap

The tell came from r/LangChain, where a builder shipped a text-to-SQL retriever that cuts roughly 91% of schema tokens by picking only the tables a question actually needs — on a 1,201-table test schema, one question dropped from 146,695 tokens to 1,348. That's not a marginal optimization; it's the difference between a query that fits in context and one that doesn't. But the fix was scoped narrowly to database schemas. The identical complaint — flooding context with irrelevant definitions instead of retrieving the relevant slice — applies just as directly to agents connected to multiple MCP servers at once, a setup that's now the default for power users rather than the exception, with the MCP Registry listing 20,000–30,000 servers and users commonly wiring up 5–15 of them (10–50 tools each) to a single session.

Nobody has shipped the general version. There's real academic validation that selective retrieval works here specifically — RAG-MCP's benchmark (arXiv 2505.03275) found flat tool-list baselines pick the correct tool only 13–18% of the time, versus 43% with retrieval — and there's a published npm package (mcp-tool-search) claiming 85–96% token savings via lazy loading across 100+ servers. But the GitHub-native attempts at a production gateway are all under two months old with zero stars: narrow, unproven, not adopted by anyone. The one precedent that's actually production-shaped and validated at scale, schemagate, is locked to text-to-SQL. The gap sits exactly where the schema-retrieval pattern stops and the general MCP tool catalog starts.

## The Project

ToolFetch is a proxy that sits between an agent host and every MCP server it's connected to, intercepting the combined tool catalog and replacing "paste every tool from every server into every turn" with per-turn selective retrieval. It speaks the MCP protocol on both sides — client-facing to the host, server-facing to every connected MCP server — so it's a drop-in man-in-the-middle, not a rewrite of anyone's existing setup.

On startup, and whenever a connected server's `tools/list` changes, ToolFetch builds a lightweight index over every tool's name, description, and schema — an embedding model with keyword/exact-name fallback. On each agent turn, it retrieves only the top-K tools relevant to the current request and injects just those definitions, with a hard fallback to the full catalog when nothing scores confidently enough — so a low-confidence match never silently costs the agent a tool it actually needed. An instrumentation layer reports tokens saved and selection accuracy per session, so the gain is measured, not assumed.

It reads straight off `tools/list`, the MCP protocol's own standard discovery endpoint that every compliant server already implements — so the data source isn't a new integration to build, it's a retrieval and indexing layer bolted onto something that already exists everywhere.

## Tangible Impact

**Population**: Developers and teams running agents connected to many MCP servers simultaneously — the exact setup the MCP ecosystem is converging toward as the registry scales past 20,000 servers and power users commonly connect 5–15 servers (each exposing 10–50 tools) to a single agent session, pasting hundreds of tool definitions into every turn regardless of relevance.

**Mechanism**: Today, every connected MCP server's full tool list goes into context on every turn, which both wastes tokens (cost, and context-window headroom that could hold task content instead) and actively degrades tool-selection accuracy — RAG-MCP's benchmark shows flat-list baselines choosing the right tool only 13–18% of the time versus 43% with retrieval. Selective retrieval fixes both the cost and the accuracy problem with the same mechanism.

**Measure**: (1) Median tool-definition tokens injected per agent turn, before vs. after, across a fixed multi-server test fleet (target: order-of-magnitude reduction, consistent with schemagate's ~91% and mcp-tool-search's 85–96% precedents). (2) Tool-selection accuracy (did the agent call the correct tool on first attempt) benchmarked against RAG-MCP's published baselines on a held-out task set. (3) Dollar cost per session attributable to tool-definition tokens, before vs. after.

## The Honest Caveats

This isn't a clean greenfield gap, and it's worth saying so plainly. MCP hosts like Claude Code and Cursor could ship equivalent selective-loading natively as a built-in client feature — which would collapse a standalone gateway's differentiation down to niche or legacy hosts only. A false-negative retrieval miss (the right tool exists but doesn't get retrieved) is strictly worse than the token bloat it's trying to fix, so the full-catalog fallback has to trigger reliably or this silently breaks tasks instead of speeding them up. And the only numeric precedents that exist — schemagate's 91% and RAG-MCP's benchmark — come from database schemas and an academic test harness respectively; real-world MCP tool descriptions are often vaguer and less structured than SQL schemas, so there's no guarantee retrieval accuracy transfers cleanly without testing against messy, real tool catalogs. The embedding index also needs periodic re-indexing as servers add or remove tools, and a stale index is a correctness bug, not a minor inconvenience.

The MVP that tests all of this: a Python or TypeScript proxy implementing MCP on both sides, backed by a small local embedding index over tool name/description/schema, connected to five real public MCP servers (GitHub, Slack, filesystem, a web-search server, a database server — roughly 50–100 tools combined), running the same task set through both a raw flat-catalog baseline and the retrieval gateway. Three to four weeks for one or two people — enough to know whether the schema-retrieval win actually generalizes.

## Try It

No companion skill exists for this one. A skill version was evaluated and shelved: the natural one-shot angle — auditing a team's existing tool manifest and recommending a retrieval configuration — failed novelty review because it's already well covered by rohitg00/pro-workflow's mcp-audit skill (2,954 stars, actively maintained, distributed across four-plus skill marketplaces), Claude Code's own native Tool Search Tool and deferred loading (built-in since v2.1.7+, ~85% token reduction out of the box), and `/skill-doctor` (built-in since v2.1.261+). If you're hitting this problem today, those are the honest starting points — ToolFetch's contribution would be the persistent retrieval-gateway layer, not a one-time audit, and that part remains unbuilt.

---

Surfaced from `research/2026-11-12-tool-use-mcp-ecosystem-2.md`, pattern `P4`.
