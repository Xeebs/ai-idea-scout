# Scope Up: A Client-Side Step-Up Re-Authorization Layer for MCP OAuth Connections

- **Status**: PROPOSED
- **Date**: 2026-12-16
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-16-tool-use-mcp-ecosystem.md · P6
- **Maturity verdict**: PARTIAL — a "step-up" 403 `insufficient_scope` challenge/re-authorize flow is documented at modelcontextprotocol.io and WunderGraph has shipped a server-side implementation (Cosmo router) plus a formal spec contribution, and Supabase documents scoped-access re-auth, but WunderGraph's own write-up states most MCP clients — including Claude Code and the official TypeScript SDK, as of April 2026 — don't yet support step-up re-authorization on the client side. A real but narrow, not-yet-widely-adopted implementation exists.
- **Format**: BOTH
- **Data Sources**: CONNECTED — intercepts and acts on the MCP server's own OAuth 403 `insufficient_scope` challenge response and token endpoint, per the step-up flow already specified at modelcontextprotocol.io. The protocol-level mechanism exists and is proven server-side (WunderGraph's Cosmo router); what's missing, and what this project builds, is a mature general-purpose client-side implementation — there is nothing for a user to paste, this reads live OAuth challenge/token traffic directly.

## The Gap
A Hacker News commenter reported that after completing an OAuth browser-launch flow with an MCP server, they were "only limited to the 9-10 tools that they've shipped it with so far" — stuck with a stale scope as the server's tool surface grew, with no way to expand access short of starting over. Deeper search found this isn't a spec gap: modelcontextprotocol.io documents a step-up challenge flow, and WunderGraph both implemented it server-side in Cosmo and contributed the pattern back to the spec ("MCP Scope Step-Up Authorization: From Implementation to Spec Contribution"). But WunderGraph's own write-up admits most MCP clients — Claude Code and the official TypeScript SDK included — don't support the client side of that flow as of April 2026. The standard exists; almost nobody can use it yet.

## The Project
A client-side interceptor/middleware library that any MCP host can drop in (or, for hosts that can't be patched, a standalone local proxy sitting between host and server) to handle a 403 `insufficient_scope` challenge automatically: detect the challenge, prompt the user through an incremental-consent re-auth requesting only the delta scope (not a full re-authorization from zero), merge the new grant into the existing token, and transparently retry the original tool call. This is OAuth2's well-established incremental-authorization pattern (the same UX mainstream apps like Google's Drive picker already use) applied to the one place in the MCP ecosystem where the server side is proven but the client side isn't built.

Components: a 403/`insufficient_scope` response detector, an incremental-consent prompt (CLI or browser), a token-cache layer that merges new scope grants with existing tokens, and per-host adapter shims for the handful of major clients WunderGraph names as unsupported.

## Tangible Impact
**Population**: Developers and teams who've already completed an OAuth connection to an MCP server whose tool surface later grows — the exact situation the HN commenter described — across the specific set of major clients (Claude Code, the official TypeScript SDK) WunderGraph's own April 2026 write-up names as lacking step-up support on the client side.
**Mechanism**: Today, a user whose MCP server gained new tools after the original OAuth grant either stays permanently capped at the stale tool subset or must revoke and redo the entire authorization flow — re-entering credentials, re-approving every scope — just to reach new capability. A step-up interceptor turns that into an automatic, scoped, one-click incremental consent instead of a full re-auth.
**Measure**: (1) % of scope-expansion events completed via incremental step-up vs. requiring full re-auth, before/after adoption; (2) median time from "server added a new tool" to "user can successfully call it," before/after; (3) forum/issue-tracker complaint rate for "my tools are stuck at an old list" across adopting hosts.

## Why Now
The spec already documents the step-up flow and WunderGraph has proven it server-side and contributed it back formally, but as of April 2026 the client side remains unbuilt in the clients that matter most (Claude Code, the official TS SDK) — this is a much smaller lift than inventing the pattern, since the hard design work (the challenge/re-auth contract) is already settled and published.

## Skill Angle
A "diagnose my capped MCP scope" skill: hand it an MCP server's auth manifest plus the user's current stored token scope, and it determines whether the server's advertised tool set has grown since the original grant, explains in plain language which new tools are unreachable because of the stale scope, and drafts the exact incremental-consent request (or, where the server doesn't implement step-up at all, the minimal full re-auth steps needed). Useful as a one-shot diagnostic without running the standing interceptor middleware — differs from the project by being a one-time triage rather than an always-on proxy.

## MVP Sketch
2–4 weeks, 1–2 people: implement the interceptor as a thin local proxy for 2 actively-developed OAuth-gated MCP servers, wire it into 1–2 hosts (Claude Desktop, a custom client) via a proxy-adapter pattern. Experiment: simulate a server adding 3 new tools after an initial grant, and measure whether the interceptor completes incremental consent without a full re-auth, timed against the baseline full-reauth flow.

## Risks & Open Questions
- Only one concrete first-person complaint anchors the user-pain side of this, even though the spec/implementation-gap evidence is solid — the felt pain may be narrower than framed until MCP tool surfaces grow more commonly post-launch.
- If major hosts adopt the spec's step-up flow natively in the near term (plausible, since the mechanism is already spec'd and one router has shipped it), a standalone interceptor's shelf life shrinks to legacy/unpatched hosts only.
- Brokering/caching OAuth tokens for third-party servers is a security-sensitive position, closely adjacent to (but distinct from) this repo's existing cross-host OAuth sign-in broker idea — needs least-privilege scope handling and no token persistence beyond secure storage.
- Server-side step-up support itself is still rare (Cosmo is the only concrete implementation found) — the client fix is only as useful as the population of servers that implement the matching server-side challenge.
