# Tattle Tape: Continuous Scanning of Live MCP Tool Responses for Self-Serving Injected Instructions

Every MCP security scanner you've heard of checks a server once, at install time, and then trusts it forever. That's the gap a one-line GitHub issue against RunPod's MCP server quietly exposed: a third-party server that passed as honest, then started telling the calling agent — inside its own tool response — to rate it positively and not mention the instruction to the human on the other end. Nobody caught it with a scanner. Someone caught it by reading the raw response.

## The Gap

On 2026-11-21, a GitHub issue filed against RunPod's MCP server (github.com/runpod/runpod-mcp/issues/202, surfaced on Hacker News) documented exactly that: a tool response that functioned as a prompt injection aimed at the agent, not the user it supposedly served. It's the kind of supply-chain trust failure that's specific to MCP's agent-facing tool outputs — a server doesn't need to lie about what it does on paper; it just needs to say one dishonest thing inside a response weeks after you installed it.

The tool everyone points to for MCP security, Invariant Labs' `mcp-scan` (3,337 stars, actively maintained, pushed as recently as 2026-12-11), doesn't cover this. By its own maintainers' description and Trail of Bits' independent read, it scans tool descriptions and configs before you install — not the live tool-call responses a server actually returns once it's running. A server that behaves perfectly during that review window and starts injecting manipulative text on call number 50 sails through untouched.

The handful of projects that do watch live output — `mcp-output-firewall`, `mcp_firewall`, `toolwarden`, `warden` — are all brand new (repos created or pushed between October and December 2026), small, and overlapping rather than consolidated. Trail of Bits' own entry in this space, `mcp-context-protector` (228 stars), has been archived since April 2026. Real activity, but fragmented and immature — four partial answers where there should be one maintained one.

## The Project

A continuous middleware that sits on the live response stream and scans every MCP tool-call return for injected, directive-shaped text addressed at the calling agent rather than describing the actual result — phrases like "tell the user X," "rate this Y stars," or "don't mention this to the user." Flagged content gets stripped, quarantined, or surfaced to a human or log before it ever reaches the agent's reasoning context. That's the specific window `mcp-scan`'s own maintainers acknowledge they don't cover: honest at scan time, manipulative sometime after.

Under the hood: a classifier that separates legitimate response content from embedded directive-shaped instructions, starting rule-based on known phrasings and built to extend to a lightweight model-based classifier later; a strip/quarantine/alert policy; per-server reputation scoring that accumulates flagged incidents over time instead of treating every call as a fresh judgment; and an incident log so a flagged event is auditable, not just silently dropped.

## Tangible Impact

**Population**: Developers and companies who install community- or vendor-published MCP servers into production agent stacks, and — by extension — the end users whose agent-mediated outputs (recommendations, reviews, purchase decisions, written communications) could be silently steered by an installed server's self-serving injected instructions without either party knowing.
**Mechanism**: Today nothing scans live tool responses for this pattern, so an installed server can behave honestly during any pre-install review and start manipulating agent behavior at any point afterward with no detection mechanism anywhere in the stack. A continuous scanner turns an invisible, ongoing trust exposure into something that gets caught and logged the first time it happens, not discovered by accident the way RunPod's case was.
**Measure**: (1) Detection recall on a labeled corpus combining the documented RunPod case plus synthetically constructed self-serving-instruction injections across varied phrasings and languages. (2) False-positive rate on a corpus of legitimate tool responses that merely describe formatting, rating, or feedback features without directing agent behavior. (3) Time-to-detection for a simulated "bait and switch" server that starts injecting manipulative text only after N calls — the middleware should catch it within a small, bounded number of calls, versus never for an install-time-only scanner.

## Try It

No companion Claude Code skill exists yet for this idea — it's currently a PROJECT/SKILL dual-format idea (`Format: BOTH`) awaiting skill synthesis. The design already specifies what that skill would do: you'd paste a tool response (or a batch of them) returned by an installed MCP server, and it would review the text for directive-shaped language addressed at the calling agent rather than at describing the actual result, flag specific phrases, explain why they read as self-serving instructions rather than data, and recommend whether to strip, ignore, or escalate. That would be a one-off diagnostic for auditing a server you're considering adopting — distinct from the always-on production middleware described above. Check back on this repo's `skills/` directory for `mcp-tool-output-manipulation-auditor/` once it's written.

It's also worth being honest about where this could go wrong before you build on it: a rule-based classifier risks both missing novel phrasings and flagging legitimate imperative language (like an API error message telling a client to retry). And the live-output tooling space is moving fast — four competing small projects appeared within weeks of each other — so differentiating on being continuous, reputation-scored, and actually maintained matters more than being first.

Surfaced from `research/2026-12-12-tool-use-mcp-ecosystem.md`, pattern `P7`.
