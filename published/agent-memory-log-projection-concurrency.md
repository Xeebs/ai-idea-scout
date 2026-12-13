# Projection Lock: A Concurrency-Safe Event-Log-to-Memory Architecture for Agent Systems

Every agent-memory system has to answer the same question eventually: when does a raw interaction log stop being "just a log" and become a fact the agent trusts? Right now, at least five different engineering groups are answering that question in public at the same time, disagreeing with each other, and nobody has noticed that the real bug hiding underneath all of it isn't extraction quality — it's concurrency.

## The Gap

The tell came from an active GitHub RFC: OpenSearch's ml-commons project opened "[RFC] OpenSearch Memory API: events and memories for AI agents" (#5185) on 2026-11-04, and a reviewer called the proposed event/memory split "the right model" — then immediately flagged unresolved concurrent extraction/retrieval concerns, with the author replying that the design is still pending. That's a maintainer-level team, mid-design, admitting the hard part isn't solved.

It's not an isolated gap. In the same window, at least four other independently published architectures tried to answer the same underlying question — when does a raw log become "memory," and what happens when a reader sees a projection a concurrent writer has already invalidated — and landed on four different, non-converging answers: a "raw ledger + derived views + policy layer" write-up, a SQLite retrieval-first design claiming 93% on LoCoMo by deferring filtering to query time, a Cloudflare-style read-time summary overlay, and a cluster of formal proposals (arXiv 2604.20158's Deterministic Projection Memory, arXiv 2605.21997's "The Log is the Agent"/ActiveGraph, arXiv 2606.12329's ProjectMem, and IETF draft-infantado-agent-memory-architecture-00/PAMSPEC). ProjectMem is real, open-source, append-only, local-first code that addresses part of this — but even it doesn't resolve the concurrent-write/invalidation questions the OpenSearch RFC still has open. Five-plus serious attempts, zero convergence, and the standards-adjacent one is stuck on exactly the piece everyone else also skipped.

## The Project

The fix isn't a better summarizer — it's a contract. A reference agent-memory substrate that keeps the append-only interaction log as the single source of truth, and treats every "memory" — a summary, an extracted fact, an embedding — as a versioned, invalidatable projection derived from that log, never a second source of truth in its own right. Writers append events. A projection builder derives views either eagerly (write-time) or lazily (query-time), per a pluggable policy. Every projection carries the log offset it was built from, so a reader can always detect staleness — the log has moved past the projection's offset — and the system can block, re-derive, or serve-stale-and-flag under an explicit, chosen policy instead of silently handing back an outdated fact.

The components stay deliberately narrow: an append-only log store (file- or Postgres-backed), a projection-builder interface with both write-time and query-time implementations, an offset-based staleness check exposed to callers, and — the part that actually makes this useful to anyone outside the project — a conformance test suite that reproduces the concurrent-write/invalidation scenarios the OpenSearch RFC and the competing arXiv papers each describe. Any memory backend, existing or new, can be run against the same scenarios and get a straight pass/fail instead of a hand-wave.

## Tangible Impact

**Population**: Engineering teams building or integrating a custom agent-memory layer rather than using an off-the-shelf vendor as-is — specifically contributors to open agent-memory projects (the OpenSearch ml-commons RFC alone drew 5 reactions/5 comments from engineers actively designing this) and teams running multi-session or multi-agent systems where the same entity's memory is read and written concurrently (e.g., a coding agent fleet updating a shared "what we know about this repo" memory while another session reads it).

**Mechanism**: Today, each team re-derives its own answer to "when do I extract, and what do I do when a reader's view is stale" from scratch, and the OpenSearch RFC shows even a standards-adjacent effort hasn't settled it; a reference substrate with an explicit, testable staleness contract turns a silent "reader acted on an outdated projection" bug into a detectable, policy-governed event, and gives downstream teams a conformance suite to check their own backend against instead of discovering gaps via production incidents.

**Measure**: (1) Number of the conformance suite's concurrent-write/invalidation scenarios a given backend (OpenSearch's RFC implementation, ProjectMem, a custom mem0 wrapper) passes out of the box. (2) Rate of "agent acted on a since-invalidated projection" incidents in a pilot system, before vs. after adopting the staleness contract. (3) Added read/write latency from offset-tracking and staleness checks versus an ungoverned projection cache.

## Try It

A companion Claude Code skill already exists: [`skills/agent-memory-log-projection-concurrency/`](../skills/agent-memory-log-projection-concurrency/).

> "Audits a described agent-memory architecture (event log plus derived summaries/facts/embeddings) against six concrete concurrent-write and staleness scenarios, and names the minimal fix for each one it would fail. Use before building or adopting an agent-memory system, or when debugging a report of an agent acting on outdated memory."

This is the design-review version of the idea, not the full substrate — you describe your memory architecture in prose (what gets logged, when derivation happens, how readers fetch the derived view) and it scores you against the same six concurrency scenarios the OpenSearch RFC and the arXiv papers independently surface, then names the minimal fix for anything that fails. Two ways to use it: paste the contents of `README.md` into any AI chat tool and follow it as a prompt template, or drop the whole `skills/agent-memory-log-projection-concurrency/` folder into `~/.claude/skills/` if you're running Claude Code.

Worth being honest about the risk here too: the OpenSearch RFC or one of the four competing papers could converge into a de facto standard before any independent reference implementation gets real adoption — that's the strongest reason this might already be getting solved out from under it. And the harder engineering this project is built around — blocking or eager re-derivation instead of just serve-stale-and-flag — may turn out to buy little in practice for most real workloads; that's an open question the conformance suite alone can't answer.

---

Surfaced from `research/2026-11-12-context-engineering-memory.md`, pattern `P3`.
