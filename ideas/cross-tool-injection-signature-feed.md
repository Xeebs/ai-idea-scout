# Signature Share: A Maintained Cross-Vendor Injection-Payload Feed for Coding Agents

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: AI safety & guardrails in production
- **Source**: research/2026-12-18-ai-safety-and-guardrails-in-production.md · P6
- **Maturity verdict**: PARTIAL (one real cross-tool attempt, `prodnull/cloneguard`, is a hook-based scanner for Claude Code and Gemini CLI only — 8 stars, last pushed 2026-04-09, stale >6 months, explicitly "not tested" on Cursor/Windsurf despite claiming the same hook protocol; vendor defenses are each siloed per-product with no shared cross-vendor signature/detection standard)
- **Format**: BOTH
- **Data Sources**: CONNECTED — the local scanner plugin reads live incoming content at each host tool's own injection-exposed point via that tool's native hook/extension API: Claude Code's `PreToolUse`/content-ingestion hooks (mature, documented) and Gemini CLI's extension mechanism first; Cursor and GitHub Copilot's more closed surfaces are a scoped later phase, not a launch requirement. The plugin also pulls from the project's own maintained signature-feed API (new, built as part of this idea).

## The Gap
A VentureBeat investigation describes a coordinated prompt-injection campaign compromising three separate AI coding assistants — Claude Code, Gemini CLI, and GitHub Copilot — via one shared injection payload, demonstrating that each tool's guardrail is evaluated and bypassed independently with no shared detection signal between them. The one real cross-tool attempt found, `prodnull/cloneguard`, is narrow (two tools), stale (last pushed over six months ago), and admits it hasn't even tested the hook protocol it claims to share with other clients. Each vendor's own defenses (Claude Desktop's input classifiers, Gemini CLI's layered indirect-injection defenses per a comparative MCP-client study) stay siloed per product, so one payload class can keep defeating multiple tools simultaneously with no cross-vendor learning loop.

## The Project
A maintained, open signature feed plus a lightweight local scanner plugin. When an injection payload is reported compromising any one agent — via honeypot reports, incident write-ups, or red-team findings — it gets normalized into a canonical signature capturing the semantic pattern (not just the literal string, since real payloads get paraphrased) and published to the shared feed. The local plugin, wired into each supported tool's native hook/extension point, pulls the feed and screens incoming tool-call arguments and browsed/retrieved content against known cross-tool payload signatures before that tool's own guardrail ever sees it — so a payload caught defeating Tool A immediately hardens Tools B and C instead of waiting on each vendor's independent discovery cycle. Core components: the signature normalizer/publisher, the feed API, and per-tool hook adapters (Claude Code and Gemini CLI first, mirroring and extending cloneguard's starting scope but keeping it actively maintained and feed-driven).

## Tangible Impact
**Population**: developers and small teams running more than one AI coding assistant day to day — an increasingly common pattern as multi-agent-CLI stacking grows, per trends documented elsewhere in this same research corpus — plus any team running even one of these tools in a mode (agentic browsing, doc ingestion) exposed to the same payload class the VentureBeat-reported campaign used against all three tools at once.
**Mechanism**: instead of each vendor discovering and patching the same payload family independently, weeks apart, a shared signature feed means the moment one tool's community (or a red-teamer) reports a payload, every subscribed tool's local scanner blocks it — collapsing a multi-week, per-vendor discovery lag into a shared, near-immediate cross-tool defense.
**Measure**: time-to-cross-tool-coverage — how long after a payload is confirmed compromising Tool A before Tool B/C's local scanner blocks the same or a paraphrased variant, targeting hours instead of the current "indefinite, vendor-dependent" state; catch-rate against a held-out red-team corpus of paraphrased variants of known payloads across tools; false-positive rate on legitimate content with superficially similar phrasing, tracked explicitly to avoid recreating the compounding-false-positive trap this same digest documents elsewhere.

## Why Now
The VentureBeat-reported campaign is the first documented case in this research window of one payload defeating three major, independently-built coding assistants at once — concrete proof the siloed-defense status quo has a real, already-exploited cost, not a hypothetical one.

## Skill Angle
A companion skill that takes a pasted injection-incident write-up or red-team finding (the raw payload text and a description of which tool(s) it defeated) and drafts a canonical signature entry — the semantic pattern plus 3-5 plausible paraphrase variants — formatted and ready for submission to the shared feed. This drafting task is genuinely separable from the runtime plugin: it's a one-shot analysis a human reviewer can accept or edit before it ever reaches the live feed.

## MVP Sketch
3-4 weeks, 1-2 people: build the feed API and signature schema first, seed it with the VentureBeat-reported payload and cloneguard's existing signature set, then ship Claude Code and Gemini CLI hook adapters only (matching cloneguard's original scope). Validate by reproducing a paraphrased variant of a known payload against both adapters and confirming both block it from one shared feed entry, with zero new false positives on a small held-out set of legitimate technical content.

## Risks & Open Questions
- A public, centralized signature feed is itself a map for attackers probing which payloads are already known — needs a disclosure-delay or private-feed-tier design, not naive full openness from day one.
- Cursor and GitHub Copilot's hook/extension surfaces may not expose the ingestion point needed at all, meaning full three-tool parity (matching the VentureBeat campaign's actual scope) may not be achievable without vendor cooperation.
- Semantic-signature normalization (catching paraphrases, not just literal strings) is the hard technical core and the exact thing cloneguard never attempted — risk of this collapsing into the same narrow literal-match limitation if under-resourced.
- Overlap risk with this digest's existing `memory-retrieval-injection-sanitizer` idea (boundary-layer scanning) and `agent-browsing-hidden-instruction-scanner` (single-tool hidden-instruction scanner) — this idea's differentiator is the shared, cross-vendor feed and immediate propagation, not another single-tool scanner; a reviewer should confirm that distinction holds as it's built.
