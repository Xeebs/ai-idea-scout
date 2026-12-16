# Context Router: A Per-Item Eager/JIT/Compact/Isolate Decision Engine for Agent Context

Two of the biggest names in the space — one frontier lab, one major cloud vendor — published the same engineering framework within days of each other, and both treated it as a thing you design once by hand, not something your runtime should just handle for you. That gap between "everyone agrees this is the taxonomy" and "nobody has shipped the thing that applies it per item, automatically" is exactly where this idea sits.

## The Gap

Oracle's engineering blog names four operations as "the operations that decide whether your agent survives production": load a piece of context eagerly, fetch it just-in-time, compact/summarize it, or hand it off to an isolated sub-agent. Anthropic's own engineering post independently names the failure mode these operations are meant to fight — "context rot," where recall quietly degrades as input grows. Two sources, same framework, same underlying problem, within the same 30-day window.

But read closely, and both treat the four-way choice as something a developer reasons through once, by hand, for the whole context window — not a decision a runtime makes adaptively, item by item, as an agent actually runs. One vendor, TrueFoundry, claims in a June 2026 blog post to already do this adaptively as default runtime behavior — on-demand skill mounting, large-result offloading, preload-vs-on-demand tool choices, subagent isolation, compaction. It's a single, unverified assertion: no corroborating benchmark, no GitHub repo, no independent user report. A direct `gh search` for this pattern came back empty. Today, in practice, a team picks one blanket strategy — summarize everything past a token threshold, say — and applies it uniformly, which means it's wrong for some fraction of what's in the window on every single run.

## The Project

The centerpiece is a middleware layer that intercepts each candidate context item — a tool result, a retrieved document, a prior turn — as an agent assembles its prompt for a step, and decides, per item, which of the four operations to apply. It uses cheap signals that are already sitting there for the taking: item size, recency, how many times it's been referenced, a declared relevance score from retrieval, whether it looks exploratory and noisy versus a finished answer. A tool-call error, for instance, doesn't have to get summarized away into uselessness at the same threshold that evicts bulk noise — a declared rule can send it to an isolated sub-agent for debugging instead, while a small, high-relevance fact gets kept rather than swept out with everything else past a token cutoff.

The decision policy is pluggable and inspectable by design, not a black box: a rule-based default ships out of the box, with hooks for a learned or LLM-scored policy later, and a per-step decision log shows a team exactly which operation was chosen for which item and why — so defaults can be overridden for specific item types ("tool-call errors always isolate," "prior-turn summaries always compact after 3 turns old"). The adaptivity itself is the novel part; every individual operation already has point implementations elsewhere. Nobody has wired a decision engine across all four that actually runs per item, at runtime.

Four components make this real: a context-item classifier extracting the size/recency/reference-count/relevance signals per candidate item; the pluggable decision-policy engine itself; operation executors for JIT-fetch, compaction, and sub-agent-isolation handoff (eager-load is simply the no-op default); and the decision log that makes the whole thing auditable rather than a second black box replacing the first.

## Tangible Impact

**Population**: Teams building custom production agent harnesses (not just using an out-of-the-box Claude Code/Cursor default) who are hitting context-rot symptoms at scale — the same audience Oracle's and Anthropic's engineering posts are written for, overlapping with the ~51% of surveyed companies LangChain reports running agents in production, specifically the subset whose agents run long enough or pull in enough tool/retrieval volume that a single static context strategy is already failing them.
**Mechanism**: Today a team picks one strategy for the whole context window (e.g., summarize everything past a token threshold) and that strategy is wrong for some fraction of items — a tool error gets summarized away when it should be isolated for debugging, or a small high-relevance fact gets evicted at the same threshold as bulky noise. A per-item policy applies the right operation to the right item, so the agent keeps what matters cheaply and isolates or compacts what doesn't, instead of one-size-fits-all strategy loss.
**Measure**: (1) Task success rate on long-horizon benchmark runs (where context rot is the documented failure mode) with the per-item router enabled vs. a single static strategy baseline. (2) Context token cost per successful task completion, router vs. baseline. (3) Rate of "a needed detail was evicted/summarized away" failures in a scripted eval with seeded high-value items buried among noise.

## Try It

A companion Claude Code skill hasn't been written for this one yet — the idea file's **Skill Angle** describes a design-review version (draft a starter per-item operation policy from a description of an agent's typical context items, useful before ever wiring up the runtime middleware), but it isn't built. Check back, or follow the idea file directly: [`ideas/agent-context-operation-policy-router.md`](../ideas/agent-context-operation-policy-router.md).

## The Honest Risks

The strongest reason this might not be worth building: both sourced blog posts read like previews of a roadmap item, not just commentary — Anthropic, Oracle, or a framework vendor could ship this exact adaptive policy natively before an independent version gains any traction. TrueFoundry's unverified claim is also worth a direct follow-up check before committing real resources; it could turn out to already be shipping in a form that makes this redundant. A rule-based classifier may not generalize across very different workloads — coding, research, customer support — without per-deployment tuning, which undercuts the "one policy engine" pitch. And there's a real tax to worry about on the other side of the ledger: classifying every candidate item on every step could itself add enough latency and cost to erode the very savings the router exists to produce, especially on high-volume tool-call workloads.

---

Surfaced from `research/2026-12-15-context-engineering-memory.md`, pattern `P8`.
