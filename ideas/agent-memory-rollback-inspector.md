# Time Machine: An Inspectable, Diffable, Rollback-Capable Store for Production Agent Memory

- **Status**: PUBLISHED — [writeup](../published/agent-memory-rollback-inspector.md)
- **Date**: 2026-12-17
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-17-agentic-ai-autonomous-agents.md · P1
- **Maturity verdict**: PARTIAL — GitHub search (`gh search repos`, queries "agent memory rollback edit", "agent memory editable", "agent memory versioning", "agent memory diff rollback") found three narrow, stale repos squarely targeting this gap: `revisium/mcp-memory` (versioning/branching/rollback/admin UI, 1 star, last pushed 2026-02-16), `vivek-tiwari-vt/agmem` ("Git for AI agent memories", 2 stars, last pushed 2026-02-02), `Substr8-Labs/gam` ("Git-Native Agent Memory", 0 stars, last pushed 2026-02-20) — all ~10 months stale, solo/demo-scale, no evidence of adoption. WebSearch for products/papers surfaced nothing beyond these. Real attempts exist but none is maintained or evaluated.
- **Format**: BOTH — the versioned store with diff/rollback is PROJECT-shaped persistent infrastructure; reviewing one flagged memory diff and recommending whether to roll it back is a one-shot judgment task.
- **Data Sources**: CONNECTED (project) — wraps a team's existing agent memory backend (Mem0, Zep, Letta, or a raw vector/KV store) via each one's own write API, intercepting writes to attach a version/author/timestamp and building the diff/rollback layer on top; these backends' write APIs already exist maturely, what's missing is the versioning/inspection layer itself. MANUAL (skill) — the user pastes the flagged memory entry's version history (a timestamped list of what the agent wrote and when) for a rollback recommendation.

## The Gap
Two independent r/AI_Agents threads (via aiweekly.co's summaries) report that "most production agent memory systems have no built-in way to inspect, edit, or roll back stored memory," and separately that outdated facts persist alongside updated ones, with contradictions surfacing only months later. Three different solo builders independently tried to solve exactly this in the last year (`mcp-memory`, `agmem`, `gam`) — real, validated demand — but all three stalled at demo scale with zero adoption and no maintenance in ~10 months.

## The Project
A thin versioning/audit layer that sits in front of a team's existing agent memory backend: every write gets a version, author (agent/session), and timestamp instead of silently overwriting or append-only-stacking; an operator-facing UI/CLI lets a human search stored facts, see a fact's full edit history as a diff, and roll a specific entry back to a prior version without touching anything else in the store. The centerpiece is that this is retrofittable — it doesn't require replacing a team's memory backend, only wrapping its write path, which is why the three prior stale attempts (each building a whole new backend from scratch) never got adopted.

Components: a write-interceptor adapter per backend (Mem0 first, Zep/Letta next); a version/diff data model (lightweight — timestamp, author, before/after value, not a full git object model); a rollback operation that reverts one entry without touching others; a searchable admin UI/CLI for browsing history and triggering rollback.

## Tangible Impact
**Population**: Engineering/ops teams running production agents with persistent memory across multiple sessions (customer-support agents, personal-assistant products, internal ops bots) — the same cohort generating the two r/AI_Agents complaint threads and the three independent solo-builder attempts; concretely, teams already running Mem0/Zep/Letta in production (both vendors cite thousands of integrations) who today have no recourse when a wrong fact gets stuck.
**Mechanism**: Today, when an agent memorizes a wrong fact (a customer's outdated address, a stale business rule, a contradicted preference), the only fix is deleting or manually editing the raw store with no audit trail and no way to undo a bad edit — so teams either tolerate the wrong fact for months or risk corrupting good data while fixing it. A diff-and-rollback layer turns "we think the memory is wrong somewhere" into a five-minute, reversible fix.
**Measure**: (1) Median time from "operator notices a wrong stored fact" to "fact corrected" — target under 10 minutes vs. no mechanism today. (2) Rate of rollback operations that themselves require a second corrective action (should trend toward zero, proving rollbacks are clean). (3) On a pilot team's real memory store, the number of stale/contradictory facts found and fixed via the inspection UI that the team didn't already know about.

## Why Now
Three independent solo attempts converging on the same "git for agent memory" framing within roughly a year, plus two separate fresh complaint threads this cycle, show the pain is recognized and recurring — but every attempt so far tried to build a whole new memory backend instead of wrapping the backends teams already run in production (Mem0, Zep, Letta), which is the gap a retrofit layer closes.

## Skill Angle
Trigger: an operator has flagged a specific stored memory entry as possibly wrong and has its version history (what it said at each point in time). Input: the entry's timestamped edit history, pasted or exported from the memory store. Procedure: diff consecutive versions, identify which version introduced the suspected error, and check whether later versions depend on or reference the flagged fact. Output: a recommendation (roll back to version N / edit in place / leave as-is) with the specific diff that justifies it and a note on anything downstream that referenced the bad fact. This is useful today, by hand, before any team adopts the full middleware.

## MVP Sketch
A Python package that wraps Mem0's write API: every `add`/`update` call gets logged to a local SQLite version table (entry id, version, author, before/after, timestamp) before passing through to Mem0 unchanged; a small CLI (`memtime history <id>`, `memtime rollback <id> <version>`) browses and reverts. Experiment: run it against a pilot team's existing Mem0-backed agent for two weeks, inject three known-wrong facts, and measure whether an operator can find and roll each back using only the CLI in under 10 minutes, without the underlying agent's other memory being affected. 2–3 weeks, 1 person.

## Risks & Open Questions
- The strongest reason this might already be solved: Mem0 or Zep could ship native versioning directly, since they already own the write path — this would be a feature announcement away from obsoleting the wrapper.
- Intercepting writes without the backend's cooperation (if no hook point exists) may require a fork or a proxy layer that's fragile to upstream API changes.
- Rollback on an entry that other memories or agent reasoning already derived conclusions from may need a "flag downstream" step, not just a clean revert — this needs validation against real contradiction cases, not assumed away.
- The three prior solo attempts' complete lack of adoption, even with the right framing, could mean teams don't actually act on this pain once it's offered — worth testing with a real pilot before investing further.
