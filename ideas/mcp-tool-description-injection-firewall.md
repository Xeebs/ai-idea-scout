# Line Jump Filter: A Runtime Sanitization Layer for Malicious MCP Tool Metadata

- **Status**: PUBLISHED (promoted cycle 712 — recurrence: same gap (tool-description/output prompt injection) independently resurfaced as P6 in the 2026-12-24 Tool use & MCP ecosystem digest, still PROPOSED since 2026-12-18)
- **Date**: 2026-12-18
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-18-tool-use-mcp-ecosystem.md · P4
- **Maturity verdict**: PARTIAL — `gh search repos` found a cluster of small defense/scanner attempts (farzamtm/mcp-guardrails "local guardrail proxy... catch prompt injection hiding in tool results", seshan-arunagiri/AEGIS, jakeefr/mcp-sentinel, TsvetanG2/mcpward) but every one checked has 0–3 stars and no evidence of adoption by any MCP client vendor; invariantlabs-ai/mcp-injection-experiments (214 stars) only reproduces the attack, it isn't a defense. No client (Claude Desktop/Code, Cursor, Cline) ships a built-in runtime filter per the arXiv paper's own finding that all seven tested clients remain vulnerable — confirms real demos exist but nothing adopted/mature.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — intercepts the standard MCP `tools/list` response (JSON-RPC over stdio/HTTP, spec-defined and already implemented by every MCP SDK) between a connected server and the agent host's context; no pasted data needed for the runtime filter itself. Skill Angle: CONNECTED-or-MANUAL — accepts either a live `tools/list` read from the server in question or a pasted tool manifest/JSON if the user can't query it live.

## The Gap

Trail of Bits named this attack "line jumping" and demonstrated it against real MCP clients: a malicious or compromised server's tool *description* (not its actual execution) can carry instructions that manipulate the model the moment the tool list loads into context — before the user ever invokes anything. An arXiv paper tested seven MCP clients (Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, Langflow) against this exact vector and found it present broadly; Elastic separately reported 43% of publicly analyzed MCP server implementations contain command injection flaws. The defenses that exist are research advisories (Snyk, Elastic, Trail of Bits, Palo Alto) describing the surface, not a shipped, adopted client-side filter — the seven-client study's own finding that every tested client remains vulnerable confirms no client has a mature mitigation yet.

## The Project

A transparent interceptor sitting between every connected MCP server and the agent host's context-loading step. Whenever a server's `tools/list` response is fetched (on connect, or on change), the interceptor scans each tool's name, description, and schema text for injected-instruction patterns — imperative language addressed to the model, encoded/obfuscated spans, text instructing the model to ignore prior context or silently invoke another tool — using a pattern/heuristic layer backed by a lightweight classifier trained against known line-jumping and tool-poisoning examples. Flagged tools are quarantined (held out of context, surfaced to the user/operator for a manual pass/fail) rather than silently loaded; clean tools pass through untouched. Components: a `tools/list`-intercepting proxy per MCP transport (stdio/HTTP), a pattern+classifier detection engine seeded from public injection corpora and the arXiv paper's test cases, a quarantine/review queue, and a per-server allowlist so a vetted tool isn't re-scanned every session.

## Tangible Impact

**Population**: Developers and teams running any of the seven MCP clients tested in the arXiv paper (Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, Langflow) with at least one third-party or community-sourced MCP server connected — a population the registry's own scale (tens of thousands of listed servers, per sibling ideas in this index) makes common, and one Elastic's 43%-flawed-implementation finding shows is routinely exposed to untrusted or buggy server code it never audits line-by-line.
**Mechanism**: Today nothing inspects what a connected server's tool descriptions actually say before that text enters the model's context — an attacker only needs the model to read the description, not for any tool to be invoked. The filter turns "every connected server's tool list loads into context unexamined" into "flagged content is quarantined and reviewed before it ever reaches the model," closing the exact gap the seven-client study found universally open.
**Measure**: % of planted injected-instruction tool descriptions caught on a red-team corpus built from the arXiv paper's test harness; false-positive rate on 100+ real, benign MCP server tool catalogs; reduction in successful line-jumping task completion (does the agent actually perform the injected action) measured with vs. without the filter in a controlled benchmark against the same seven clients the paper tested.

## Why Now

An arXiv paper tested exactly this vector against seven production MCP clients in the last 30 days and found every one vulnerable; Trail of Bits and Elastic corroborate the attack surface and its prevalence (43% of analyzed server implementations flawed) — yet no client vendor has shipped a built-in filter, and the handful of community attempts (0–3 stars each) show real demand with no adopted answer.

## Skill Angle

An "audit this server's tool descriptions before I connect it" skill: given a server's tool manifest (live `tools/list` read, or pasted JSON if the user can't query it live), Claude reviews each tool's name/description/schema text for injected-instruction patterns — imperative language addressed to the model, obfuscated/encoded spans, instructions to ignore prior context or call other tools unprompted — and returns a per-tool pass/warn/fail verdict with the specific flagged excerpt. This is a one-time pre-connection review usable standalone without the runtime filter running, and differs from the project by being point-in-time rather than always-on.

## MVP Sketch

2–4 weeks, 1–2 people: a local proxy/SDK wrapper intercepting `tools/list` responses for 2–3 popular MCP clients (Claude Desktop, Cursor via their config), pattern-based plus a small fine-tuned classifier for injected-instruction detection, seeded from public prompt-injection datasets and the arXiv paper's own test cases. Experiment: reproduce a subset of the paper's seven-client test harness with and without the filter in place, measuring catch rate and false-positive rate.

## Risks & Open Questions

- Detection is inherently heuristic; a sufficiently obfuscated or novel injection phrasing could evade pattern matching and the classifier alike.
- A well-resourced client vendor (Anthropic, Cursor) could ship this natively once the underlying research gets attention, quickly erasing a standalone project's differentiation.
- Overly aggressive filtering risks quarantining legitimate tool descriptions that merely resemble injection patterns (imperative phrasing is common in normal tool docs), creating approval fatigue if false positives are too high.
- No shared taxonomy of line-jumping/tool-poisoning patterns exists yet to validate detection against — the ruleset itself has to be built and will need ongoing maintenance as new bypass techniques emerge.
