# Tool Watch: A Silent-Eviction Watchdog for MCP Client Tool Catalogs

- **Status**: PUBLISHED (promoted cycle 401 — evidence density: ≥2 independent threads — GitHub issue `pingdotgg/t3code#46244` plus 4 distinct claudeissues.com report types in verdict notes)
- **Date**: 2026-12-14
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-14-tool-use-mcp-ecosystem.md · P5
- **Maturity verdict**: PARTIAL — a well-documented *class* of bug (multiple distinct claudeissues.com reports: malformed `x-mcp-header` annotations, `[]` property names, unsupported `outputSchema`/`title` fields, partial lists cached under load — all silently dropping tools with no user-visible error), but every fix found is a one-off patch to one client/server pairing. Proposed general remedies (diffing advertised vs. accepted tool counts, schema-snapshot drift detection) appear only as forum suggestions, not shipped tooling.
- **Format**: BOTH
- **Data Sources**: MANUAL (MVP) — the user pastes the MCP client's own reported tool list/logs (e.g., the output of a client's debug/list-tools command, or the server config showing what *should* be loaded next to what just failed). CONNECTED upgrade path, client-by-client: where a given client exposes a programmatic debug/introspection hook today (e.g., Claude Code's `--mcp-debug` output, VS Code's MCP output channel), the watchdog polls that directly instead of requiring a manual paste — but no MCP client exposes this uniformly yet, so building per-client adapters is explicitly future scope, not something already available off the shelf.

## The Gap
GitHub issue `pingdotgg/t3code#46244` ("[Bug]: Antigravity ACP silently drops largest tools from user-configured MCP servers (e.g. `cua-driver` loses all 19 core interactive tools)") describes a client silently dropping an entire tool set under pressure, with no user-visible error — the issue references a prior fix (`#38123`) that addressed the identical silent-eviction failure mode for only one specific built-in server, via a one-off "deferred-proxy" workaround. Multiple separate claudeissues.com reports document the same general shape in other clients (malformed header annotations, empty property names, unsupported schema fields, partial lists cached under load) — a recurring class of bug, never a shipped general guard.

## The Project
A lightweight watchdog that snapshots each connected MCP server's advertised tool list (names plus a schema hash) as a baseline at startup, then periodically diffs the client's currently-accepted tool list against that baseline. When tools vanish without an explicit removal or error event, it raises an immediate, visible alert — a desktop notification, a log line, or an injected system note warning the agent itself that a tool it expects is missing — instead of leaving the user to discover the gap only when a specific task mysteriously fails. For clients with no live polling hook available yet, it ships a manual "compare two snapshots" mode: paste the declared config and the client's current reported state, get a diff.

Components: baseline snapshotter · periodic diff engine · alerting layer (notification/log/agent-injected notice) · per-client adapters where a debug hook exists · a manual compare mode for everything else · a fingerprint library matching diffs against known failure patterns (malformed annotations, unsupported schema fields, load-pressure caching).

## Tangible Impact
**Population**: developers and power users running MCP-heavy agent setups — many servers mounted at once — on clients already documented to have this failure class: Antigravity ACP users, Claude Code/Desktop users per the claudeissues.com reports, and by extension anyone running enough MCP servers to hit a client's own resource-pressure or parsing-bug tool-eviction path.
**Mechanism**: today the only signal a user gets when a client silently evicts a tool set is a downstream task failing in a confusing way, with no indication the tool itself disappeared — debugging means digging through logs to even confirm the tool is gone, let alone why. A watchdog turns that into an immediate, attributable alert the moment the client's own reported tool catalog shrinks unexpectedly, replacing "guess and dig through logs" with "read the diff."
**Measure**: time from a silent tool-eviction event to the user/agent being notified (target: next poll cycle, not next failed task); false-positive rate against intentional tool removal (a server the user disabled on purpose) versus true silent eviction; count of previously-silent eviction incidents a pilot group's real usage surfaces over a 2-week trial.

## Why Now
This exact failure class surfaced independently across multiple major clients within the last 30 days (Antigravity ACP's new report, plus the prior claudeissues.com history), and every fix found so far is a narrow per-server patch — the general remedy (diffing advertised vs. accepted tool state) exists only as a forum suggestion, nobody has shipped it.

## Skill Angle
"Diagnose my missing MCP tools" skill: the user pastes two states — what their server config declares should be available, and what the client is actually reporting or what just failed — and the skill matches the diff against known fingerprints (malformed annotations, empty property names, unsupported schema fields, load-pressure caching) and suggests concrete remediation (restart, disable a competing server to free capacity, a link to a matching known upstream issue). This differs from the project by being a one-shot triage against a snapshot the user already has in hand, rather than an always-running watchdog that catches the eviction the moment it happens.

## MVP Sketch
2–4 weeks, 1–2 people: build the manual "compare two snapshots" mode, plus a live watchdog for one client that already exposes some programmatic access to its current tool list (pick whichever of Claude Code, VS Code, or a custom test harness has the easiest hook). Experiment: deliberately reproduce a known silent-eviction bug from the claudeissues.com reports and confirm the watchdog surfaces it within one poll cycle, instead of only on the next failed tool call.

## Risks & Open Questions
- Clients vary wildly in whether they expose any programmatic way to inspect their *current* accepted tool list externally; coverage may stay MANUAL-only for several popular clients for a long time.
- Reliably distinguishing "silently evicted" from "intentionally disabled by the user" requires a trustworthy intent signal, which not every client surfaces either.
- A client vendor could fix the underlying silent-eviction bug directly, the way one prior fix did for one specific server, faster than a general watchdog gains adoption.
- The watchdog's own polling needs to stay lightweight enough that it doesn't itself add to the resource pressure that causes evictions in the first place.
