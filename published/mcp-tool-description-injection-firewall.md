# Line Jump Filter: A Runtime Sanitization Layer for Malicious MCP Tool Metadata

Every MCP client in a recent seven-client study — Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, Langflow — turned out vulnerable to an attack that never needs you to run anything. The malicious payload isn't in a tool's code; it's in the tool's *description*, and it fires the moment your agent reads the tool list. Trail of Bits calls this "line jumping," and more than a dozen security write-ups have named the surface. What nobody has shipped yet is a filter that actually catches it before it reaches the model.

## The Gap

Trail of Bits demonstrated "line jumping" against real MCP clients: a compromised or malicious server's tool description — not its execution — can carry instructions that manipulate the model the instant the tool list loads into context, before a user ever invokes anything. The arXiv paper that tested seven production MCP clients against this exact vector found the vulnerability present across all of them. Elastic's separate analysis of publicly available MCP server implementations found that 43% contained command injection flaws — a reminder that the servers people connect to aren't audited line-by-line, and often can't be.

What's striking is how mature the *warnings* are relative to the *defenses*. Snyk, Elastic, Trail of Bits, and Palo Alto have all published advisories describing this attack surface in detail. But describing a surface isn't the same as closing it, and the seven-client study's own finding — every tested client remains vulnerable — is the clearest evidence that no vendor has shipped a built-in runtime filter yet. A handful of small community projects have tried: farzamtm/mcp-guardrails pitches itself as a "local guardrail proxy... catch prompt injection hiding in tool results," and similar attempts exist (seshan-arunagiri/AEGIS, jakeefr/mcp-sentinel, TsvetanG2/mcpward). Every one of them sits at 0–3 stars with no sign of adoption by any client vendor. The closest thing to a popular repo on this topic, invariantlabs-ai/mcp-injection-experiments (214 stars), only reproduces the attack — it's a proof-of-concept for red-teamers, not a defense anyone runs in production. Real demand, confirmed by real (if tiny) attempts to meet it, and still no adopted answer.

## The Project

The idea is a transparent interceptor that sits between every connected MCP server and the step where the agent host loads that server's tools into context. Whenever a `tools/list` response comes in — on connect, or whenever it changes — the interceptor scans each tool's name, description, and schema text for the signatures of an injected instruction: imperative language addressed directly to the model, obfuscated or encoded spans, text instructing the model to ignore prior context or silently invoke another tool. Flagged tools don't load silently; they get quarantined and surfaced to a human for a pass/fail call, while everything that scans clean passes through untouched.

Under the hood that's a pattern-and-heuristic layer backed by a lightweight classifier trained on known line-jumping and tool-poisoning examples, seeded in part from the arXiv paper's own test cases. The full component list: a `tools/list`-intercepting proxy for each MCP transport (stdio and HTTP), the detection engine itself, a quarantine/review queue for anything flagged, and a per-server allowlist so a server a human has already vetted doesn't get re-scanned every session. It reaches into the standard MCP protocol response directly — no pasted data required for the runtime version to work.

## Tangible Impact

**Population**: Developers and teams running any of the seven MCP clients tested in the arXiv paper (Claude Desktop, Claude Code, Cursor, Cline, Continue, Gemini CLI, Langflow) with at least one third-party or community-sourced MCP server connected — a population the registry's own scale (tens of thousands of listed servers, per sibling ideas in this index) makes common, and one Elastic's 43%-flawed-implementation finding shows is routinely exposed to untrusted or buggy server code it never audits line-by-line.
**Mechanism**: Today nothing inspects what a connected server's tool descriptions actually say before that text enters the model's context — an attacker only needs the model to read the description, not for any tool to be invoked. The filter turns "every connected server's tool list loads into context unexamined" into "flagged content is quarantined and reviewed before it ever reaches the model," closing the exact gap the seven-client study found universally open.
**Measure**: % of planted injected-instruction tool descriptions caught on a red-team corpus built from the arXiv paper's test harness; false-positive rate on 100+ real, benign MCP server tool catalogs; reduction in successful line-jumping task completion (does the agent actually perform the injected action) measured with vs. without the filter in a controlled benchmark against the same seven clients the paper tested.

## Try It

There's no companion Claude Code skill for this one yet — the idea is tagged for both a standalone project and a skill, but only the project side has been written up so far. The skill angle, once built, would be a one-time "audit this server's tool descriptions before I connect it" review: hand it a server's `tools/list` output (live, or pasted if you can't query it directly) and get back a per-tool pass/warn/fail verdict with the specific flagged text. Worth checking `skills/` in this repo again later if this gap is still open.

One honest caveat worth carrying forward from the idea file: detection here is inherently heuristic, a well-resourced client vendor could ship this natively and erase a standalone project's differentiation overnight, and there's no shared taxonomy of line-jumping patterns yet to validate any detector against — the ruleset has to be built from scratch and kept current as new bypasses surface.

---

Surfaced from `research/2026-12-18-tool-use-mcp-ecosystem.md`, pattern `P4`.
