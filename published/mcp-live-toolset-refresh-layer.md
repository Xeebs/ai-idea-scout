# Live Tools: A Mid-Conversation Tool-Catalog Refresh Layer for Agent Hosts

You connect a new MCP server mid-conversation. The agent hears about it — the spec literally has a notification for this — and then does nothing with it. You ask it to use the new tool anyway, and it either can't see it or has to blow away your entire conversation and start over just to pick it up. That's not a bug report about one app. It's the same complaint, filed independently against at least three different tools, describing the same hole in how every major agent host handles change.

## The Gap

The Model Context Protocol ships a standard mechanism for exactly this situation: `notifications/tools/list_changed`, a signal a server fires whenever its tool catalog shifts. Every major MCP SDK already emits it. The problem is nobody's listening. A Cursor forum bug report and a separately filed Claude Code GitHub issue both document the same failure: the client receives the notification and ignores it, leaving a full session restart as the only way to make a newly attached tool callable. Over on the Vercel Community, a thread titled "Dynamically discover tools and optimize tool calling" asks for live discovery directly — and in the same thread, someone notes that the Vercel AI SDK "locks your tool set" the moment generation starts, so a tool added after that point simply isn't in play until the next generation cycle.

What's telling is what every framework *did* build instead. Spring AI, TanStack, the Claude Agent SDK, and the Vercel AI SDK have each independently shipped their own lazy/on-demand tool-loading feature — useful for trimming the token cost of a bloated tool catalog at session start, which is a real and separate problem. But that's a *startup-time* fix. None of them touch the *mid-conversation* half of the problem: what happens when the catalog changes after the session is already running. Four frameworks solved the easier half of the same bug in four incompatible ways and left the harder half — the one people are actually filing issues about — untouched.

## The Project

Live Tools is a host-agnostic middleware that sits inside an agent's tool-calling loop and treats a tool-catalog change as something a running session can absorb, not something that forces a restart. It subscribes to every connected MCP server's `list_changed` notifications, buffers the resulting delta, and applies it at the next safe boundary — right before the model's next tool-selection decision, never mid-generation — so the agent's context gets the updated catalog without losing conversation history or interrupting a response already in flight. A configurable "apply now vs. defer" policy lets a host decide how aggressively to interrupt an in-progress turn versus waiting for a natural pause, since not every host wants the same tradeoff between immediacy and disruption.

Under the hood: a `list_changed` listener per connected server, a delta buffer with a pluggable apply-boundary policy, a catalog-injection adapter written per supported host SDK, and an audit log of every change applied or deferred — so when someone asks "why can't the agent see tool X yet," there's an actual answer instead of a shrug.

## Tangible Impact

**Population**: Developers building multi-agent orchestration platforms, agentic IDE extensions (Claude Code/Cursor/Windsurf-class tools), and plugin/skill marketplaces where a user or a handoff attaches a new capability mid-session and expects it usable on the next relevant turn — not after losing their conversation by restarting.
**Mechanism**: Today, attaching a new MCP server or skill mid-conversation either silently does nothing (the agent never sees it) or requires a restart that drops session context — both outcomes break the exact "install something and use it right now" UX agent platforms are trying to ship. A live-refresh layer makes the newly attached tool usable within the current session, the first time this specific sub-problem has a host-agnostic fix rather than five separately bolted-on, startup-only lazy-loading features.
**Measure**: (1) Fraction of tool-set changes usable within one agent turn of being attached, with vs. without the layer, on a fixed multi-server test harness. (2) Session-continuity preserved (conversation history retained, no forced restart) in the same test. (3) Time-to-availability of a newly attached tool, measured end-to-end from `list_changed` firing to first successful call.

## The Honest Caveat

This isn't an unclaimed gap so much as an unclaimed *fix*. The underlying mechanism — `list_changed` — already exists in the spec and is already emitted by every major SDK; what's missing is client-side follow-through, and that's squarely the kind of thing a host vendor (Anthropic, Cursor, Vercel) could ship natively at any point, which would collapse this from a standalone product to a thin compatibility shim for whichever hosts lag behind. There's also a real design wrinkle still unresolved even in the "safe boundary" approach: a long-running tool call or a streaming response can make even a deferred catalog update introduce a visible pause, and that needs real-world tuning rather than a clean design assumption. Worth noting too: this is a different gap from ToolFetch-style context-bloat solutions, which retrieve from a static, unchanging catalog — Live Tools is specifically about catalog *change propagation* mid-session, and the two problems are complementary rather than overlapping.

---

Surfaced from `research/2026-12-22-tool-use-mcp-ecosystem.md`, pattern `P1`.
