# Understudy: A Lockfile-and-Automatic-Failover Layer for Orphaned MCP Server Dependencies

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-23-tool-use-mcp-ecosystem.md · P5
- **Maturity verdict**: PARTIAL — GitHub search for "mcp lockfile" found real working-code attempts (mcptrust/mcptrust, 6★, lockfile enforcement + drift detection + Sigstore signing) plus several near-identical 0-star repos (Zujii/mcp-lockfile, sumankrsh/mcp-lockfile, saiprasadveluru139/mcp-lockfile-auditor), all pinning tool/server hashes and failing CI on drift — but none addresses automatic failover to an alternate server when the pinned one goes dark, and none has meaningful adoption (all under 10 stars, several published within the last 3 weeks).
- **Format**: BOTH
- **Data Sources**: CONNECTED — a background health-check daemon queries the GitHub API and npm registry API (both mature, already-public) to check whether a pinned server's repo/package still exists, is archived, or has gone stale past a configurable threshold, and separately performs a live MCP-protocol liveness check (a standard `initialize` + `tools/list` call over the server's own transport) against the running server itself. The lockfile is a config file the team authors once, naming a primary server and one or more pre-vetted fallback servers providing equivalent capability — not data the user pastes per-use.

## The Gap
A blog post titled "The MCP Server Graveyard: When Your Agent's Dependencies Stop Shipping" (tianpan.co) frames community-maintained MCP servers explicitly as orphaned dependencies, citing the same maintenance-decay data this topic's other patterns surface: a 2026 audit found the median server had 6 commits and was last touched 142 days ago, out of a registry scaling past 20,000-30,000 listed servers. The post names the npm-lockfile analogy directly, but no lockfile-equivalent *or* automatic-failover tooling for MCP servers was found in this search — it is described as a real, felt gap, not a shipped feature, and the closest existing projects (mcptrust and its near-clones) stop at drift detection, never reaching the fallback half of the problem.

## The Project
A lockfile format and accompanying daemon that does for MCP servers what a package-manager lockfile plus a health-checked CDN failover does for a dependency: at setup time, a team declares a primary server (pinned to a specific version/commit hash) and one or more fallback servers they've already verified expose an equivalent capability. A background process periodically re-checks the primary's registry status (still published? archived? repo deleted?) and liveness (does it still respond to a basic protocol handshake with the same tool schema?). The moment the primary fails either check, the daemon rewrites the host's MCP client config to point at the next fallback in the lockfile and alerts the team — instead of the capability silently breaking the next time someone tries to use it.

Components: a lockfile schema (primary + ranked fallbacks, pinned refs, capability description); a scheduled health-check worker wrapping the GitHub/npm registry APIs plus a live protocol ping; a client-config rewriter for the major MCP hosts; an alert/notification hook; a changelog of every failover event for post-incident review.

## Tangible Impact
**Population**: solo developers and small teams (the profile this topic's evidence repeatedly names — individual builders wiring a few community-maintained MCP servers into daily agent workflows) who depend on at least one of the ~20,000-30,000 listed, mostly volunteer-maintained MCP servers for a capability they didn't build themselves and can't easily rewrite on short notice.
**Mechanism**: today, when a depended-on MCP server's maintainer stops shipping (the median case per the cited audit: 142 days since last touch, trending toward abandonment), the team has no signal until the capability actually breaks in use, and no path back except manually hunting for a replacement server, re-reading its docs, and re-wiring config under time pressure. A lockfile with a pre-vetted fallback turns that into an automatic, alerted switch-over at the next health-check interval.
**Measure**: median time from a pinned dependency going dark (deleted repo, unresponsive endpoint) to the workflow being restored, with failover versus the current baseline of "whenever a human notices and manually re-wires" (anecdotally days to weeks); percentage of a team's lockfile-declared dependencies that have a currently-verified-working fallback at any given time; false-positive failover rate (switching away from a server that was only transiently unreachable).

## Why Now
Five-plus independent solo attempts at MCP lockfiles appeared within the last few weeks (per GitHub search), all converging on the hash-pinning half of the problem and all stopping there — real, urgent, recently-arrived demand with no consolidated tool yet reaching the fallback half, and an early-mover window before the official registry or a funded vendor bundles equivalent coverage in.

## MVP Sketch
2-4 weeks, 1-2 people: a lockfile CLI (`init`, `add-fallback`, `check`) storing pinned refs plus fallback candidates in a simple JSON/YAML file; a scheduled job (cron or a lightweight daemon) that re-queries GitHub/npm for each pinned server and performs a live protocol ping, rewriting one major host's config file (start with Claude Desktop or Claude Code's MCP config) on failure. Experiment: stand up 5 real MCP servers with pre-configured fallbacks, deliberately "orphan" 3 of them (archive the repo, kill the process) over a week, and measure whether the daemon correctly detects and fails over within one check interval versus how long the same failures would go unnoticed without it.

## Risks & Open Questions
- Finding a genuinely equivalent fallback server for a given capability is itself hard — many servers are not interchangeable, so the lockfile's fallback step may require real human curation per dependency, limiting how automatic "automatic failover" can actually be.
- A false-positive failover (switching away from a server mid-outage that would have recovered on its own) could itself break a workflow if the fallback has subtly different behavior or permissions.
- If the official MCP registry or a funded gateway vendor ships drift-detection-plus-failover as a built-in feature, a standalone tool's differentiation narrows quickly.
- Rewriting a user's live client config automatically is a meaningful trust ask; the MVP needs a dry-run/approval mode before defaulting to silent auto-switch.
