# Two Tiers: An Automated Production-Readiness Checker Distinguishing Local-Trusted From Remote-Hosted MCP Servers

A local MCP server you wrote yourself, running as a subprocess on your own machine, is trusted by default — it's your code, your process, your risk. A remote MCP server run by someone else's team, that you've never audited, gets adopted on exactly the same casual basis: it answered `initialize`, the tool list looked right, ship it. Three different authors noticed this gap independently within weeks of each other in 2026, and none of them found a standard answer to point to.

## The Gap

A dev.to post titled "remote MCP uptime is not production readiness" makes the distinction directly: a server merely responding to a health check is not the same thing as a server a team should trust with production traffic, and it calls out unconstrained string parameters as a recurring, unaddressed pain point in the servers it's reviewed. A second post, "why most production-ready MCP servers actually aren't," and a Stack Overflow Blog piece, "MCP standardized tools — now we need the infrastructure around them," independently land on the same two failure modes once a team actually runs MCP at scale: authentication that works against the vendor's own reference client but breaks against a second real client, and silent version drift with no deprecation window.

What's missing isn't effort — it's convergence. Vendors have written their own checklists (Stacklok's "Enterprise Readiness Guide for the July 2026 MCP Spec," WorkOS's "2026 MCP Roadmap," CData's deployment best-practices posts), and there's a community-authored normative document (`r-ms/mcp-server-standard` on GitHub) plus a handful of ad hoc "5 gates" testing frameworks floating around. One of those sources says the quiet part out loud: "there is no universal standard for this yet." Real attempts exist, which is why this lands as PARTIAL rather than OPEN — but every one of them is fragmented, non-authoritative, and solving it from scratch for their own team. No one has built the thing that actually probes a server and hands back a sourced verdict.

## The Project

The idea is a checker that treats "locally-run, developer-controlled" and "remotely-hosted, vendor-controlled" MCP servers as genuinely different trust classes, each with its own production-readiness bar — and then actually verifies the remote bar instead of taking anyone's word for it. It runs four checks against a target server's own protocol:

- **Cross-client auth** — does the OAuth/dynamic-client-registration flow actually complete against two or three independent real MCP client implementations, not just the vendor's own reference client?
- **Versioning discipline** — does the server keep a real deprecation window, verified by diffing tool-manifest snapshots taken over time, rather than trusting whatever the changelog page claims?
- **Uptime evidence** — does repeated external probing over a window match the uptime the vendor's status page or health endpoint actually claims?
- **Hardening basics** — unconstrained string parameters, missing input validation, pulled from existing open scanners rather than re-derived from scratch.

Every check produces evidence, not a gut call, and the output is one of three tiers — Experimental, Team-Internal, or Production-Ready — with the specific failing checks named. That turns an internal Slack argument about whether to trust a vendor's remote server into something closer to an audit with a paper trail.

## Tangible Impact

**Population**: platform and security engineering teams at organizations adopting a specific remote-hosted (not self-run) MCP server for a production agent deployment — a distinct and growing subset of the broader MCP-adopting population as the ecosystem shifts from local stdio servers (which a developer already implicitly trusts because it's their own machine and process) toward shared, vendor- or third-party-hosted servers that a team doesn't control.
**Mechanism**: today, deciding whether a remote MCP server is safe to depend on in production means reading the vendor's own marketing claims, a scattered checklist blog post, or nothing at all — the sources agree there is no sourced, independently-verified answer. A checker that actually runs the auth flow, diffs the manifest over time, and probes the claimed uptime converts "we think this is fine" into a specific tier with specific evidence, moving the decision from a guess to an audit.
**Measure**: percentage of a team's adopted remote MCP servers that pass each tier criterion before versus after using the checker; rate of production incidents traceable to an untested failure mode (auth breaking for a second client, an unannounced breaking tool-schema change) before versus after adoption; time for a team to reach an adopt/reject decision on a new remote server compared to their prior ad hoc manual review.

## Try It

There's no shipped skill yet — this idea is tagged Format: BOTH, but no `skills/mcp-local-remote-trust-tier-checker/` directory exists in this repo at this stage. The idea file sketches what that skill would do once built: hand it a server's URL and documentation (or direct probing access), and get back a one-shot review running the same four checks as the always-on version — tier plus the specific evidence behind each failing check — in a single pass, useful for a quick go/no-go call before standing up the full continuous-monitoring service.

Worth weighing before anyone builds either version, straight from the idea file's own risk list: a passing score is a point-in-time signal, not a guarantee — a server can pass today and regress tomorrow, which is exactly what the continuous-monitoring half of the project is for and the one-shot skill can't replace. If the official MCP registry or a major vendor like Stacklok or WorkOS formalizes its own checklist into a real protocol-level certification, a standalone checker's value narrows fast, from "the verdict" to just "independent verification of someone else's self-reported compliance." Uptime claims specifically need a real sustained probing window, not a single check — a one-week sample is a floor, not evidence. And blending auth, versioning, uptime, and hardening into one tier label risks burying the one dimension a given team actually cares about, so the report needs to show its work per-check, not just hand over a final grade.

Surfaced from `research/2026-12-23-tool-use-mcp-ecosystem.md`, pattern `P6`.
