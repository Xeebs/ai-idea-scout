# One Search, Scored: Ending the Five-Tab MCP Server Hunt

You need an MCP server that reads Stripe invoices, or hits a vector DB, or talks to your ticketing system. So you open the official MCP Registry — and find it's explicitly a listing, nothing more. Then Smithery. Then Glama. Then npm. Then, because none of those quite settle it, a GitHub search to check if the thing is actually maintained. By the time you've cross-referenced five sites to figure out if "mcp-server-stripe-v2" and "stripe-mcp-connector" are the same project wearing two names, you've spent twenty minutes doing manual due diligence that should have been a single query.

## The Gap

This isn't a hunch — it's named directly. A dev.to post titled, bluntly, "MCP has a discovery problem, here's a fix" says what most developers onboarding a new capability already feel. And the gap isn't just a blogger's complaint: the official MCP Registry's own initial release documentation explicitly "defers concerns like security scanning, server ranking, and UI/UX design." The most canonical catalog in the ecosystem ships without the vetting layer people actually need, by its own admission.

People have noticed and tried to patch pieces of it. TormentNexus claims to index over 11,000 servers across Glama, Smithery, MCP.run, npm, and GitHub into one catalog with a "trust and quality profile." Manifold separately ran security scores against 7,700 servers back in May 2026. socket.dev covers an "official MCP metaregistry" angle, and archestra.ai bundles a registry together with guardrails and a gateway. Four independent attempts, each chipping at a corner of the same problem — and yet multiple separate 2026 comparison posts, written well after all of that, still describe the space as fragmented with no governance or security consensus. A DNS-TXT-record discovery proposal floated as an alternative is, in the sources' own words, "a proposal, not a shipped system." The honest read: real effort exists here, but it's narrow, vendor-specific, or unevaluated — not a settled answer to "which server should I actually trust and use."

## The Project

The idea is a federated search layer that queries the official MCP Registry, Smithery, Glama, MCP.run, npm, and GitHub in parallel for a given capability — then does the two things none of the existing attempts fully combine. First, it de-duplicates: the same underlying server often shows up across multiple catalogs under slightly different names or package identifiers, and today that's on you to notice. Second, it attaches a trust score that it computes itself rather than borrowing from any single catalog's self-reported badge — pulling in maintenance recency, star/fork signal, known-vulnerability results from an existing open scanner (`mcp-scan`), and how many independent registries corroborate the server even exists. The output is one ranked, explainable list, instead of five browser tabs and a judgment call you have to make from scratch every time.

The pieces are concrete: per-registry query adapters for each of the five-plus sources, an entity-resolution layer to collapse duplicate listings, a trust-scoring pipeline that wraps `mcp-scan` plus activity signals, and a ranked search API with a CLI on top. Notably, this isn't a new registry competing with the others — it's a layer that reads from the public APIs those registries already expose, some mature (npm, GitHub search) and one newer (the official MCP Registry, still a preview release).

## Tangible Impact

**Population**: developers and platform teams choosing an MCP server for a specific capability from the fragmented, governance-inconsistent landscape the digest itself documents — TormentNexus indexing 11,000+ servers across five sources, Manifold separately scoring 7,700 servers for security, and multiple 2026 comparison posts explicitly naming "the trust gap nobody's filling." Concretely: anyone onboarding a new MCP capability who today has no single place to search and compare trust signals across catalogs.
**Mechanism**: today, finding "is there a good server for X" means checking the official registry (listing-only, unvetted), then Smithery, then Glama, then npm, then GitHub by hand, reconciling duplicate listings of the same underlying server, and forming an ad hoc trust judgment from scratch each time. A federated layer collapses that into one query with one explainable, independently-computed score, turning repeated manual cross-referencing into a single lookup.
**Measure**: time to find and select a vetted MCP server for a given task, before versus after; rate at which the tool's top-ranked result agrees with what a careful independent manual audit (checking maintenance, scans, and cross-registry presence by hand) would also recommend; 30-day adoption/retention of the search tool as a proxy for whether it actually displaces the manual multi-site habit.

## The Honest Risks

The biggest threat to this project is timing, not technical difficulty: the official MCP Registry itself, or a well-funded aggregator already in this space like archestra.ai or Manifold, could absorb this exact federation-plus-scoring scope before an independent version gets any traction. This space is visibly being raced right now, not sitting empty.

There's also a ceiling on what a computed trust score can actually guarantee. It's a heuristic built from visible signals — maintenance recency, stars, forks, scan results — and a server that games those signals (fake stars, cosmetic forks) could still slip through with false confidence attached. And the entity-resolution problem — recognizing that "mcp-server-stripe-v2" and "stripe-mcp-connector" are the same thing — is a genuinely harder matching problem than a clean MVP write-up makes it sound.

Finally, there's a real possibility that half of this problem solves itself. If the registries converge on interoperable metadata — and the digest's own evidence of an "official MCP metaregistry" effort suggests they might — the aggregation half of this project could become redundant fairly quickly, leaving only the independently-computed trust-scoring layer as the lasting differentiator rather than the whole idea.

## Try It

No companion skill has been written for this idea yet — it's tagged for both a standalone skill and the full project, but only the project side exists so far. When the skill lands, it'll cover the "find me a vetted MCP server for X" lookup: hand it a plain-language description of the capability you need, and it queries the same public registry APIs the full project would, surfaces two or three candidates with their independently-gathered trust signals, and explains the ranking — a one-shot version for someone who doesn't want to stand up a whole service.

Surfaced from `research/2026-12-14-tool-use-mcp-ecosystem.md`, pattern `P7`.
