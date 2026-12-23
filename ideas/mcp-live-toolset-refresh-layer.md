# Live Tools: A Mid-Conversation Tool-Catalog Refresh Layer for Agent Hosts

- **Status**: PUBLISHED
- **Date**: 2026-12-22
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-22-tool-use-mcp-ecosystem.md · P1
- **Maturity verdict**: PARTIAL — basic lazy/on-demand tool loading already has narrow implementations (`KGT24k/mcp-tool-search`, framework-native features in Spring AI/TanStack/Claude Agent SDK/Vercel AI SDK), but the specific surviving complaint — tools attached mid-conversation aren't usable until the session restarts — maps to MCP's own `notifications/tools/list_changed` mechanism, which a Cursor forum report and a filed Claude Code issue both confirm clients ignore in practice, and the Vercel AI SDK explicitly "locks your tool set" once generation starts.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads MCP's own standard `tools/list` and `notifications/tools/list_changed` primitives (a spec mechanism that already exists on every compliant MCP server, just unsupported by client behavior today) and intercepts the host's own agent-loop/tool-calling API (e.g., Claude Agent SDK, OpenAI Assistants-style loops) at safe turn boundaries to apply catalog deltas. No manual paste required for the live path.

## The Gap
A Vercel Community thread ("Dynamically discover tools and optimize tool calling") asks for exactly this; the same thread separately notes the AI SDK "locks your tool set" once generation starts, so a tool attached mid-conversation — a newly connected MCP server, a newly installed skill, or a receiving agent in a handoff — isn't actually callable until generation restarts. Every framework (Spring AI, TanStack, Claude Agent SDK, Vercel AI SDK) independently bolted on its own lazy-loading feature for the *startup-time* context-bloat half of this problem, but none of them solved the *mid-conversation* half: an open Cursor forum bug report and a filed Claude Code GitHub issue both confirm `list_changed` notifications are received and then ignored, requiring a full session restart to pick up the change.

## The Project
A host-agnostic middleware that sits inside an agent's tool-calling loop and treats a tool-catalog change as a live event the running session can absorb, not an event that forces a restart. It subscribes to every connected MCP server's `list_changed` notifications, buffers the resulting delta, and applies it at the next safe boundary — before the model's next tool-selection decision, not mid-generation — injecting the updated catalog into context without discarding conversation history or interrupting an in-flight response. A pluggable "apply now vs. defer" policy lets a host choose how aggressively to interrupt an in-progress turn versus waiting for a natural pause.

Components: a `list_changed` listener per connected server, a delta buffer with a configurable apply-boundary policy, a catalog-injection adapter per supported host SDK, and an audit log of every applied/deferred change for debugging "why can't the agent see tool X yet."

## Tangible Impact
**Population**: Developers building multi-agent orchestration platforms, agentic IDE extensions (Claude Code/Cursor/Windsurf-class tools), and plugin/skill marketplaces where a user or a handoff attaches a new capability mid-session and expects it usable on the next relevant turn — not after losing their conversation by restarting.
**Mechanism**: Today, attaching a new MCP server or skill mid-conversation either silently does nothing (the agent never sees it) or requires a restart that drops session context — both outcomes break the exact "install something and use it right now" UX agent platforms are trying to ship. A live-refresh layer makes the newly attached tool usable within the current session, the first time this specific sub-problem has a host-agnostic fix rather than five separately bolted-on, startup-only lazy-loading features.
**Measure**: (1) Fraction of tool-set changes usable within one agent turn of being attached, with vs. without the layer, on a fixed multi-server test harness. (2) Session-continuity preserved (conversation history retained, no forced restart) in the same test. (3) Time-to-availability of a newly attached tool, measured end-to-end from `list_changed` firing to first successful call.

## Why Now
The MCP spec's `list_changed` mechanism already exists and every major MCP SDK already emits it — the gap is purely client-side behavior that's gone unaddressed even through the 2026-07-28 spec revision, and agent platforms are shipping mid-session plugin/skill attachment UX fast enough that the restart requirement is now a visible, reported bug rather than a theoretical gap.

## Skill Angle
Given a description of an agent host's current tool-attachment behavior (its docs, changelog, or a pasted log of what happens when a new MCP server is connected mid-session), diagnose whether it supports live catalog updates, name the specific failure mode (ignored notification, locked tool set post-generation-start, full restart required), and recommend the minimal integration point to wire in the refresh layer — a one-off diagnostic distinct from the project's always-on middleware.

## MVP Sketch
2–3 weeks, 1–2 people: implement the `list_changed` listener and delta buffer as a wrapper around one popular agent SDK (Claude Agent SDK or the Vercel AI SDK), with a hard "apply before next tool-selection decision" boundary policy as the only mode for v1 (skip the aggressive mid-generation-interrupt mode). Experiment: start a session connected to 2 MCP servers, attach a third mid-conversation, and measure whether the agent can call a tool from the third server on its very next turn, with vs. without the wrapper.

## Risks & Open Questions
- A host SDK vendor could ship this as a native feature before a standalone wrapper gains adoption, since it's squarely in their own roadmap's interest — differentiation would narrow to cross-host portability.
- "Apply at the next safe boundary" still has edge cases (a long-running single tool call, a streaming response) where even a deferred apply introduces a visible pause — needs real-world tuning, not just a design assumption.
- Distinct from ToolFetch (`mcp-tool-definition-selective-retrieval.md`), which solves context-bloat/accuracy via per-turn retrieval over a static known catalog — this project's gap is catalog *change propagation* mid-session, not selection within an unchanging catalog; the two are complementary, not overlapping.
- If client-side support for `list_changed` ships broadly across major hosts in the next spec cycle, this collapses to a thin compatibility shim for laggard hosts rather than a standalone product.
