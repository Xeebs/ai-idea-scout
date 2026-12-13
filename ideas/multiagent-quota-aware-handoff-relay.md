# Hop Toll: A Quota-Aware Context-Diffing Relay for Multi-Agent Sub-Agent Handoffs

- **Status**: PUBLISHED
- **Date**: 2026-12-12
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-12-multi-agent-architectures.md · P1
- **Maturity verdict**: OPEN — `gh search repos` for "quota aware agent routing", "agent handoff protocol quota", and "ACP agent communication protocol" found only generic ACP demo/skill repos and zero quota-specific hits. WebSearch found one obscure doc and an open, unmerged GitHub issue (`strands-agents/sdk-python` #911) proposing — not shipping — a sub-agent handoff mechanism. No product, library, or paper addresses the quota-multiplication problem itself.
- **Format**: BOTH — the relay that intercepts and diffs hop payloads must run inline and persist a per-session cache, which is infrastructure; a standalone skill that audits a described agent architecture for quota-multiplying handoff patterns is a separable one-shot judgment task.
- **Data Sources**: CONNECTED — reads the live tool-call/sub-agent-invocation stream from the host agent framework (the same interception point frameworks like LangGraph, the OpenAI Agents SDK, or Claude Code's own Task-tool sub-agent dispatch already expose for middleware), and uses the underlying model provider's own prompt-caching API (Anthropic's and OpenAI's prompt caching are both mature, shipped features today) to avoid re-billing identical context on repeat hops. No existing connector does the cross-hop diffing itself — that interception/diffing layer is what this project builds, on top of connectors that already exist.

## The Gap
An HN thread, "Google Antigravity ACP using 'custom-agent' consumes 4x quota per token" (667 points, 323 comments, 2026-11-29, linking `google-antigravity/antigravity-cli` issue #1890), shows broad, high-engagement frustration that invoking a sub-agent through an Agent Communication Protocol multiplies token/quota cost per hop — not because the sub-agent does more real work, but because the protocol path re-sends context and tool definitions fresh on every hop instead of reusing what the previous hop already paid for. No cited fix or standard quota-aware routing layer exists in the same evidence set; the closest thing found was an unmerged proposal issue on a different SDK, not a shipped mechanism.

## The Project
A framework-agnostic relay that sits between a primary agent and any sub-agent it invokes, diffing each hop's outbound payload (system prompt, tool catalog, prior context) against what the sub-agent already has cached from the last hop in the same session, and sending only the delta plus a cache-reference instead of the full payload every time. Where the provider supports prompt caching, the relay structures the request to hit the cache; where it doesn't, the relay maintains its own session-scoped reference store and substitutes short references for repeated large blocks (tool schemas, system prompts) on hops 2+.

Components: a hop interceptor that wraps the host framework's sub-agent dispatch call; a payload differ that compares the current hop's context against the last-sent snapshot for that sub-agent; a provider-adapter layer (Anthropic/OpenAI prompt-caching-aware, generic reference-substitution fallback otherwise); a per-session cost ledger showing tokens/dollars actually billed versus what a naive full-resend would have cost, so a team can see the savings directly instead of taking it on faith.

## Tangible Impact
**Population**: Developers and small teams building multi-agent systems on frameworks with protocol-level sub-agent delegation (Google Antigravity's ACP "custom-agent" feature, the Strands Agents SDK, and similar Task-tool-style sub-agent dispatch patterns) — the same cohort the 667-point/323-comment HN thread represents, who today either eat the multiplied quota cost silently or avoid sub-agent delegation altogether to control spend.
**Mechanism**: Instead of every sub-agent hop re-billing the full context and tool catalog from scratch, the relay reuses what the sub-agent already has, so quota/dollar cost per hop scales with what's actually new, not with how deep the delegation chain goes — removing the structural disincentive against using sub-agents for legitimately useful decomposition.
**Measure**: (1) Tokens actually billed per hop versus a measured naive-resend baseline on the same task, targeting a reduction proportional to the reported ~4x multiplication. (2) Dollar cost per multi-hop task, before vs. after adoption, on a fixed benchmark task set. (3) Adoption signal — number of teams that re-enable or increase sub-agent delegation depth after switching, as a proxy for whether the disincentive was actually removed.

## Why Now
Agent Communication Protocols and sub-agent delegation patterns went from novelty to default practice across major agent IDEs and SDKs in 2026, and provider-side prompt caching (Anthropic, OpenAI) matured into a reliable, documented primitive in the same window — the building blocks to fix this at the relay layer, rather than waiting on each vendor's own protocol team, already exist and are stable enough to build on.

## Skill Angle
Given a description of an agent architecture's sub-agent/handoff pattern (which agent calls which sub-agent, what context gets passed, how often), audit it for quota-multiplying anti-patterns — full-context resends on every hop, uncached repeated tool catalogs, redundant system-prompt duplication — and draft a redesigned handoff sequence that would hit provider prompt-caching correctly. A one-shot design review useful before anyone commits to building or adopting the full relay.

## MVP Sketch
2–3 weeks, 1–2 people: build the hop interceptor and differ for one framework (e.g. a Claude Code Task-tool wrapper) and one provider (Anthropic, using its documented prompt-caching API), instrument a session-level cost ledger, and run a fixed multi-hop delegation task with and without the relay. Experiment: measure the actual billed-token reduction on the second-and-later hops; if it doesn't meaningfully beat the naive baseline, that's a real finding about whether provider caching alone already solves most of this.

## Risks & Open Questions
- If the Antigravity 4x multiplier is a deliberate billing policy rather than an architecture artifact, no amount of client-side context-diffing fixes it — the relay would only help on frameworks where the multiplication is a genuine resend inefficiency, which needs confirming per-provider before building.
- A major framework or provider could ship native quota-aware hop routing and absorb this as a built-in feature, since the underlying complaint is now highly visible (667 points).
- Prompt-caching cache-hit windows are time-limited (minutes, not hours) on most providers, so long-running or bursty multi-agent sessions may not benefit as much as a tight benchmark task suggests.
- Low direct precedent (one unmerged SDK issue) means real-world hop patterns across different frameworks may vary enough that a single differ/adapter doesn't generalize cleanly.
