# One Search, Scored: A Federated Discovery and Trust-Scoring Layer Across Fragmented MCP Registries

- **Status**: PUBLISHED (promoted cycle 401 — evidence density: ≥2 independent threads — the sourcing dev.to post plus 3 separately-named comparison posts in verdict notes, e.g. composio.dev and dev.to "the trust gap nobody's filling"; published cycle 409)
- **Date**: 2026-12-14
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-14-tool-use-mcp-ecosystem.md · P7
- **Maturity verdict**: PARTIAL — aggregation attempts already exist (TormentNexus claims to index 11,000+ servers across Glama/Smithery/MCP.run/npm/GitHub into one catalog with a "trust and quality profile"; socket.dev covers an "official MCP metaregistry"; archestra.ai bundles a registry with guardrails/gateway; Manifold scored 7,700 servers for security in May 2026), but multiple independent 2026 comparison posts still describe the space as fragmented with no governance/security consensus — these are narrow, vendor-specific, or unevaluated claims rather than a settled, trusted solution.
- **Format**: BOTH
- **Data Sources**: CONNECTED — queries the public APIs/listings of the registries that already exist (the official MCP Registry API, Smithery's API, Glama's listing, MCP.run, npm registry search, GitHub code/repo search). All are named, already-existing, publicly queryable sources today — some mature (npm/GitHub search APIs), some newer (the official MCP Registry, currently a preview release). This project is the missing aggregation and independently-computed trust-score layer over APIs that already exist, not a new registry itself.

## The Gap
A dev.to post literally titled "MCP has a discovery problem, here's a fix" names the pain directly, and the digest's own search found that the official MCP Registry's initial release explicitly "defers concerns like security scanning, server ranking, and UI/UX design" — the most canonical source itself ships without the vetting layer developers actually need. A separate DNS-TXT-record discovery proposal is, per the sources, "a proposal, not a shipped system." Curation, governance, and schema drift across the five-plus competing catalogs are named as unresolved by multiple independent 2026 comparison posts.

## The Project
A federated search service that queries the official MCP Registry, Smithery, Glama, MCP.run, npm, and GitHub in parallel for a given capability, de-duplicates the same underlying server appearing across multiple catalogs under different names/packages, and attaches an independently-computed trust score — maintenance recency, star/fork signal, known-vulnerability scan results from an existing open scanner (`mcp-scan`), and cross-registry corroboration — rather than trusting any single catalog's self-reported ranking or quality badge. Returns one ranked, explainable result list instead of forcing a developer to manually check five sites and form an ad hoc judgment each time.

Components: per-registry query adapters · an entity-resolution/de-duplication layer across catalogs · a trust-scoring pipeline wrapping an existing open scanner plus maintenance/activity signals · a ranked, explainable search API and CLI.

## Tangible Impact
**Population**: developers and platform teams choosing an MCP server for a specific capability from the fragmented, governance-inconsistent landscape the digest itself documents — TormentNexus indexing 11,000+ servers across five sources, Manifold separately scoring 7,700 servers for security, and multiple 2026 comparison posts explicitly naming "the trust gap nobody's filling." Concretely: anyone onboarding a new MCP capability who today has no single place to search and compare trust signals across catalogs.
**Mechanism**: today, finding "is there a good server for X" means checking the official registry (listing-only, unvetted), then Smithery, then Glama, then npm, then GitHub by hand, reconciling duplicate listings of the same underlying server, and forming an ad hoc trust judgment from scratch each time. A federated layer collapses that into one query with one explainable, independently-computed score, turning repeated manual cross-referencing into a single lookup.
**Measure**: time to find and select a vetted MCP server for a given task, before versus after; rate at which the tool's top-ranked result agrees with what a careful independent manual audit (checking maintenance, scans, and cross-registry presence by hand) would also recommend; 30-day adoption/retention of the search tool as a proxy for whether it actually displaces the manual multi-site habit.

## Why Now
The official MCP Registry's own initial release explicitly defers security scanning, ranking, and UI/UX design per the digest's evidence — the gap is acknowledged by the most-canonical source itself, not merely alleged by a blog post — while at least four independent aggregation attempts (TormentNexus, socket.dev's metaregistry coverage, archestra.ai's bundled registry, Manifold's security scoring) have appeared within the same window trying to patch pieces of this, none combining full cross-registry federation with an independently-computed (not self-reported) trust score.

## Skill Angle
"Find me a vetted MCP server for X" skill: given a plain-language description of the capability needed (e.g., "something that reads my Stripe invoices"), the skill queries the same public registry APIs the project would, surfaces two or three candidates with their independently-gathered trust signals (last commit, scan result if available, cross-registry presence), and explains the ranking. Useful as a one-shot lookup for a developer who doesn't want to run a standing service, differing from the project's always-current, continuously re-crawled index.

## MVP Sketch
2–4 weeks, 1–2 people: wire read access to three of the named registries (the official MCP Registry, npm, GitHub search) plus one existing open scanner (`mcp-scan`) for the trust signal, build de-duplication by package/repo identity, and ship a CLI search. Experiment: run 15 real "find me a server for X" queries pulled from recent community threads and compare the tool's top result against what a careful manual multi-site search would surface, measuring time saved and agreement rate.

## Risks & Open Questions
- The official MCP Registry or a well-funded aggregator (archestra.ai, Manifold) could absorb this exact federation-plus-scoring scope before an independent version gains traction.
- An independently-computed trust score is still a heuristic, not a guarantee — it could give false confidence if a server games the visible signals (fake stars/forks).
- Cross-registry de-duplication (the same server listed under slightly different names/packages across five catalogs) is a harder entity-resolution problem than the MVP sketch implies.
- If registries converge on interoperable metadata (a live possibility per the digest's own mention of an "official MCP metaregistry" effort), the aggregation half of this project could become redundant quickly, leaving only the trust-scoring layer as the lasting differentiator.
