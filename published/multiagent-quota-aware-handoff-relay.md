# Hop Toll: A Quota-Aware Context-Diffing Relay for Multi-Agent Sub-Agent Handoffs

Delegating work to a sub-agent is supposed to be free decomposition — break the task up, let a specialist handle the piece, move on. Instead, a lot of teams are discovering that every hop through an Agent Communication Protocol quietly re-bills the full context and tool catalog from scratch, so going two layers deep in a delegation chain can cost multiples of what a single agent doing the same work would — not because more real work happened, but because the protocol re-sends what the previous hop already paid for.

## The Gap

The clearest signal here is a single Hacker News thread — "Google Antigravity ACP using 'custom-agent' consumes 4x quota per token" — that pulled 667 points and 323 comments on 2026-11-29, linking to an open issue on `google-antigravity/antigravity-cli` (#1890). That's not a niche gripe; that level of engagement on a cost complaint means a lot of people building on sub-agent delegation hit the same wall independently. The thread's framing is specific: the sub-agent isn't doing 4x the work, the protocol path is just re-sending context and tool definitions fresh on every hop instead of reusing what the last hop already established.

What's notably absent from the same evidence set is a fix. A search across GitHub for "quota aware agent routing," "agent handoff protocol quota," and "ACP agent communication protocol" turned up only generic ACP demo and skill repos — nothing addressing the multiplication itself. The closest thing to a real attempt is an unmerged, unshipped GitHub issue on a different SDK (`strands-agents/sdk-python` #911) proposing a sub-agent handoff mechanism — a proposal, not a product. No library, paper, or shipped feature closes this gap today.

Worth naming up front, because it's the honest caveat: if the 4x multiplier on Antigravity turns out to be a deliberate billing policy rather than an architecture inefficiency, no amount of client-side diffing fixes it. This only helps where the multiplication is a genuine resend problem — which needs confirming per framework/provider before anyone builds against it as a general assumption.

## The Project

Hop Toll is a framework-agnostic relay that sits between a primary agent and any sub-agent it invokes. On each hop, it diffs the outbound payload — system prompt, tool catalog, prior context — against what the sub-agent already received and cached from the previous hop in the same session, and sends only the delta plus a cache reference instead of resending everything. Where the underlying provider already supports prompt caching (both Anthropic and OpenAI shipped this as a mature, documented primitive in 2026), the relay structures requests to actually hit that cache. Where it doesn't, the relay keeps its own session-scoped reference store and substitutes short references for the large repeated blocks — tool schemas, system prompts — on the second hop and beyond.

Four pieces make it work: a hop interceptor that wraps the host framework's sub-agent dispatch call, a payload differ that compares each hop's context against the last snapshot sent to that sub-agent, a provider-adapter layer (caching-aware where supported, reference-substitution as the fallback), and a per-session cost ledger that shows tokens and dollars actually billed against what a naive full-resend would have cost — so a team can see the savings directly instead of taking a vendor's word for it.

The centerpiece isn't a dashboard or a wrapper feature — it's the cross-hop diffing layer itself. Nothing found in the research closes that specific gap; existing connectors and provider caching are the substrate this builds on top of, not a substitute for it.

## Tangible Impact

**Population**: Developers and small teams building multi-agent systems on frameworks with protocol-level sub-agent delegation (Google Antigravity's ACP "custom-agent" feature, the Strands Agents SDK, and similar Task-tool-style sub-agent dispatch patterns) — the same cohort the 667-point/323-comment HN thread represents, who today either eat the multiplied quota cost silently or avoid sub-agent delegation altogether to control spend.

**Mechanism**: Instead of every sub-agent hop re-billing the full context and tool catalog from scratch, the relay reuses what the sub-agent already has, so quota/dollar cost per hop scales with what's actually new, not with how deep the delegation chain goes — removing the structural disincentive against using sub-agents for legitimately useful decomposition.

**Measure**: (1) Tokens actually billed per hop versus a measured naive-resend baseline on the same task, targeting a reduction proportional to the reported ~4x multiplication. (2) Dollar cost per multi-hop task, before vs. after adoption, on a fixed benchmark task set. (3) Adoption signal — number of teams that re-enable or increase sub-agent delegation depth after switching, as a proxy for whether the disincentive was actually removed.

## Try It

No companion Claude Code skill exists for this idea yet — it's currently a project-only build. The idea file tags it `Format: BOTH` and sketches a skill angle worth watching for: given a description of an agent architecture's sub-agent/handoff pattern, audit it for quota-multiplying anti-patterns (full-context resends on every hop, uncached repeated tool catalogs, redundant system-prompt duplication) and draft a redesigned handoff sequence that would actually hit provider prompt-caching. That would be a useful one-shot design review before anyone commits to building or adopting the full relay — check back for a `skills/` entry if this idea advances.

## The Honest Risks

Beyond the billing-policy-versus-architecture-artifact question above: a major framework or provider could ship native quota-aware hop routing on its own now that the complaint is this visible, which would absorb the problem before a third-party relay gets traction. Prompt-caching cache-hit windows are also time-limited — minutes, not hours, on most providers — so long-running or bursty multi-agent sessions may see less benefit than a tight benchmark suggests. And with only one unmerged SDK issue as direct precedent, real-world hop patterns across different frameworks may vary enough that a single differ/adapter doesn't generalize as cleanly as the pitch implies.

The smallest way to find out: wrap one framework's sub-agent dispatch (a Claude Code Task-tool wrapper is the obvious starting point) and one provider's documented prompt-caching API, instrument the cost ledger, and run a fixed multi-hop task with and without the relay. If billed tokens on hop two and beyond don't meaningfully beat the naive baseline, that's a real finding about whether provider-side caching alone already solves most of this — worth knowing either way.

---
Surfaced from `research/2026-12-12-multi-agent-architectures.md`, pattern `P1`.
