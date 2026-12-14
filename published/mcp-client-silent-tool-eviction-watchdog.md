# Tool Watch: A Silent-Eviction Watchdog for MCP Client Tool Catalogs

Your agent just failed a task that should have worked. You dig through logs for ten minutes before realizing the real problem isn't the task — it's that a tool your agent was relying on silently vanished from its catalog sometime earlier, and nothing told you.

That's not a hypothetical. It's a documented, recurring bug class across MCP clients, and right now the only fix anyone has shipped is a one-off patch for a single server.

## The Gap

A GitHub issue against Antigravity ACP (`pingdotgg/t3code#46244`) lays out the failure in concrete terms: under resource pressure, the client silently dropped the *entire* tool set from a user-configured MCP server — a driver losing all 19 of its core interactive tools — with no error, no warning, nothing. The issue even references a prior fix, `#38123`, that patched the identical failure mode, but only for one specific built-in server. The general problem — a client quietly deciding some tools no longer exist, with no visible signal to the user or the agent — was never actually solved, just worked around once.

It gets worse once you look across clients. Multiple independent reports on claudeissues.com describe the same shape of bug recurring in different forms: malformed `x-mcp-header` annotations, empty `[]` property names, unsupported `outputSchema`/`title` fields, partial tool lists cached under load — every one of them silently dropping tools with no user-visible error. This isn't one buggy client. It's a pattern that shows up wherever a client has to reconcile what a server advertises against what it actually accepts, and nobody has shipped a general guard against it. The proposed remedies — diffing advertised tool counts against accepted ones, snapshotting schemas to catch drift — exist only as forum suggestions.

## The Project

The fix doesn't need to be clever, just vigilant: snapshot each connected MCP server's advertised tool list — names plus a schema hash — as a baseline the moment it connects, then periodically diff the client's currently-accepted tool list against that baseline. The moment tools disappear without an explicit removal or error event, raise an alert immediately — a desktop notification, a log line, or (more interestingly) a system note injected straight into the agent's own context, warning it that a tool it's about to reach for is no longer there.

Not every client exposes a hook to poll its live tool state yet, so the fallback matters as much as the live mode: a manual "compare two snapshots" path, where a user pastes their declared server config next to whatever the client is currently reporting, and gets a diff back on the spot.

Under the hood it's four pieces working together: a baseline snapshotter, a periodic diff engine, an alerting layer that can target a notification, a log, or the agent's own context, and a fingerprint library that matches a given diff against the known failure patterns already documented — malformed annotations, unsupported schema fields, load-pressure caching — so the alert comes with a likely cause attached, not just "something's missing."

## Tangible Impact

**Population**: developers and power users running MCP-heavy agent setups with many servers mounted simultaneously — Antigravity ACP users hitting this directly, Claude Code/Desktop users per the claudeissues.com reports, and by extension anyone running enough concurrent MCP servers to trigger a client's resource-pressure or parsing-bug eviction path.

**Mechanism**: today the only signal a user gets when a client silently evicts a tool set is a downstream task failing in a confusing way — no indication the tool itself is gone, just a mysterious failure that sends you digging through logs to even confirm what happened, let alone why. A watchdog collapses that gap: the moment the client's own reported tool catalog shrinks unexpectedly, you get an attributable alert instead of a guessing game. "Read the diff" replaces "dig through logs and hope."

**Measure**: time from a silent eviction event to the user or agent being notified (target: the next poll cycle, not the next failed task that happens to expose it); the false-positive rate against intentional removal (a server the user disabled on purpose) versus genuine silent eviction; and, in a pilot, how many previously-invisible eviction incidents a real usage group surfaces over a two-week trial that they'd otherwise never have known about.

## Why Now

This exact failure class surfaced independently, in the same 30-day window, across multiple major clients — a fresh Antigravity ACP report sitting right next to a history of similar claudeissues.com reports for other clients. Every fix anyone has actually shipped is a narrow per-server patch. The general remedy — diff advertised state against accepted state, alert on drift — has only ever existed as a forum suggestion. Nobody has built it.

## Risks & Open Questions

- Clients vary wildly in whether they expose any programmatic way to inspect their *current* accepted tool list externally — coverage may stay manual-only for several popular clients for a long time.
- Reliably telling "silently evicted" apart from "intentionally disabled by the user" needs a trustworthy intent signal, and not every client surfaces one.
- A client vendor could just fix the underlying silent-eviction bug directly — the way the one prior fix did for one specific server — faster than a general watchdog gains adoption.
- The watchdog's own polling has to stay lightweight enough that it doesn't itself add to the resource pressure that causes evictions in the first place.

## Data Sources

MANUAL for the MVP: the user pastes the MCP client's own reported tool list or logs — the output of a client's debug/list-tools command, or the server config showing what *should* be loaded next to what just failed. A CONNECTED upgrade path exists client-by-client, where a given client already exposes a programmatic debug/introspection hook (Claude Code's `--mcp-debug` output, VS Code's MCP output channel) — the watchdog could poll that directly instead of requiring a manual paste. No MCP client exposes this uniformly today, so per-client adapters are explicitly future scope, not something available off the shelf right now.

---

Surfaced from `research/2026-12-14-tool-use-mcp-ecosystem.md`, pattern `P5`.
