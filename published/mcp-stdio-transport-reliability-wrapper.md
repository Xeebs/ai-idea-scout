# Clean Exit: A Hardened Stdio Transport Wrapper for MCP Servers and Clients

Every MCP server you run over stdio is a subprocess, and subprocesses are supposed to die cleanly when their parent does. They don't always. Months after the bug reports started, the official SDKs still haven't landed a fix — and if your agent automation restarts stdio MCP connections hundreds of times a day, that's not a shrug-and-move-on annoyance, it's a slow leak that eventually takes down a pipeline.

## The Gap

Multiple independent, currently-open reports converge on the same failure class: stdio-transport MCP subprocesses don't reliably exit when their parent shuts down, especially when the server itself spawns grandchild processes that the parent never tracked. The OpenAI Codex CLI issue (#7155) documents exactly that — grandchild-process hangs — and its own author labels the proposed fix "untested." The `modelcontextprotocol/python-sdk` repo has two open issues on it (#1452, #1564) and a still-unmerged pull request (#2773), meaning the maintainers themselves haven't closed it out months into the issue being filed. A Cursor forum report independently describes the identical symptom from the client side, with no shared codebase between it and the Codex or python-sdk reports.

That's three unrelated vantage points — a client-side forum complaint, a CLI tool's own GitHub issue, and the reference SDK's own open bug tracker — all pointing at the same thing. And every search for a fix (GitHub, the open web, the spec's own roadmap) turned up single-SDK, in-progress patches, not a maintained, SDK-agnostic solution. Worth noting: this pattern's original framing was broader — it started life paired with a complaint about MCP's OAuth spec conflating authorization-server and resource-server roles. That half turned out to be already fixed; the 2025-06-18 spec revision reclassified MCP servers as resource-server-only, and the follow-on 2026-07-28 revision kept that fix. So the honest scope here is narrower than the first pass suggested — it's specifically the stdio shutdown/buffering problem, not a spec-level gap.

## The Project

The fix proposed isn't a new SDK — it's a process-supervision wrapper that sits around any stdio-based MCP server or client, regardless of which SDK either side runs, and regardless of whether the underlying maintainers ever land their own patch. It enforces an explicit shutdown handshake: on parent termination, send SIGTERM to the entire process group, not just the direct child (this is the actual fix for the grandchild-hang problem — killing one process while its children live on is how you get orphans); wait a configurable grace period; drain any buffered stdin/stdout so a message mid-write isn't truncated; and escalate to SIGKILL across the whole process group if the grace period runs out.

Four pieces make it up: a process-group-aware spawn wrapper so every descendant is trackable from the start (not just whatever the parent happened to fork directly), a configurable grace-period shutdown handshake, a stream-draining layer that protects in-flight protocol messages from truncation, and a leak detector that periodically sweeps for orphaned MCP subprocesses left behind by prior runs that didn't clean up.

## Tangible Impact

**Population**: Teams running MCP-based agent automation in environments that start and stop stdio MCP processes repeatedly and unattended — CI pipelines, scheduled/cron agent jobs, and headless CLI coding-agent tools (Claude Code, Codex CLI-class tools) running on shared build servers — where each hung or orphaned subprocess accumulates until a host runs low on file descriptors or memory, or an engineer has to manually `pkill` stragglers.
**Mechanism**: Without this, every stdio MCP server/client pairing inherits the SDK's own unresolved shutdown bugs, so a CI job or scheduled automation that spins up and tears down an MCP-connected agent hundreds of times a day slowly leaks processes until something breaks (an out-of-memory kill, a stuck pipeline step waiting on a hung subprocess). A hardened wrapper fixes this at the supervision layer, available today, without waiting on upstream SDK fixes that have already sat open for months.
**Measure**: (1) Orphaned-process count after N repeated start/stop cycles of a test harness, with vs. without the wrapper. (2) Mean time-to-clean-exit per cycle. (3) CI job hang/failure rate attributable to stdio MCP subprocess cleanup in a pilot pipeline, before and after adoption.

## Try It

No skill has been written for this idea yet — it's tagged `Format: BOTH` in the idea file, meaning a Claude Code skill (for diagnosing a hung/zombie MCP subprocess from a bug report or log excerpt, without requiring the wrapper itself) is planned but not yet built. Check back, or watch `skills/mcp-stdio-transport-reliability-wrapper/` in the repo for when it lands.

## The Honest Caveats

This is squarely upstream-SDK-maintainer territory, and the biggest risk to the project's premise is the most obvious one: if `python-sdk` PR #2773 or the Codex CLI's own proposed fix merges first, the wrapper's value shrinks to cross-SDK coverage and older/unpatched versions rather than being the only available fix. Process-group signal handling also behaves differently on Windows than POSIX, so a wrapper that only hardens the POSIX path misses a real slice of MCP deployments. And the grace period itself is a genuine tuning problem, not a solved detail — too short and you reintroduce the truncated-message bug you're trying to fix; too long and you add latency back into exactly the CI pipelines where speed matters.

Surfaced from `research/2026-12-22-tool-use-mcp-ecosystem.md`, pattern `P5`.
