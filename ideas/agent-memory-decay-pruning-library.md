# Fade Out: A Portable Decay & Expiration Policy Library for Agent Memory

- **Status**: EXPLORING
- **Date**: 2026-12-15
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-15-context-engineering-memory.md · P2
- **Maturity verdict**: PARTIAL — Mem0's managed platform ships "Memory Decay" (recency re-rank, 0.3x-1.5x) and "Memory Expiration" (`expiration_date`), but both are gated to the paid platform; a DEV Community comparison piece claims the open-source Mem0 package "has no built-in forgetting or decay." Zep/Graphiti handles staleness via temporal-graph fact invalidation, a different mechanism (fact superseded, not scored/pruned). No portable, backend-agnostic decay/pruning policy exists that works across open-source memory stores.
- **Format**: BOTH — the scoring/pruning engine is persistent infrastructure that runs on a schedule or at read time; auditing one team's existing memory dump and drafting a starter decay policy for it is a separable one-shot task.
- **Data Sources**: CONNECTED — reads an agent's existing memory entries directly via each store's own mature client SDK (Mem0's Python/JS SDK, Zep's API, Letta's REST API, or a raw pgvector/Chroma query) and writes back decay scores, expiration flags, or deletions through the same client. No new external API needs to be stood up — the gap is the decay/pruning *policy layer* sitting on top of these already-mature SDKs, not a missing connector.

## The Gap
A DEV Community post names the failure mode directly as a "context graveyard" — long-term memory that only ever accumulates, never decays, until stale and superseded notes actively mislead the agent. A separate Indie Hackers post independently argues against dumping everything into one giant memory file for the same reason. Elastic's and Splunk's engineering blogs list pruning/summarizing/retrieve-only-what's-relevant as "best practice," which is itself evidence it isn't the default: Mem0's decay feature is paid-platform-only, and a DEV Community comparison claims the OSS package ships with no forgetting at all, so even the most popular memory library is contested/inconsistent on this, not settled.

## The Project
A backend-agnostic library that sits alongside an existing memory store (Mem0 OSS, Zep/Graphiti, Letta, or raw vector DB) and applies a configurable decay/retention policy: recency-weighted scoring, access-frequency boosting, explicit expiration dates on time-bound facts, and periodic pruning passes that demote or delete entries that fall below a threshold instead of leaving them to accumulate forever. Policies are declarative (YAML: decay half-life per memory type, hard expiration rules, minimum-access-count floor) so a team can tune "how fast does a preference fade vs. a hard fact" without hand-rolling scoring code. The centerpiece is making decay a portable, inspectable policy — not a paid-platform black box or a bespoke per-team script.

Components: adapters for Mem0, Zep, and Letta's read/write APIs; a scoring engine (recency + frequency + explicit TTL); a declarative policy config format; a scheduled pruning job with a dry-run/preview mode; a before/after retrieval-quality harness.

## Tangible Impact
**Population**: Developers and small teams building agents on open-source memory libraries (Mem0 OSS, Letta, raw vector-DB memory) who today either accept Mem0's paid-platform lock-in to get decay, or manually curate their memory file as the Indie Hackers source describes — a population overlapping with the broader OSS Mem0 user base (70.5k GitHub stars) minus the subset already paying for the managed platform's decay feature.
**Mechanism**: Today, OSS memory stores accumulate stale facts indefinitely; retrieval increasingly surfaces superseded or wrong information as the store grows, and the only fix available without paying for a managed platform is manual pruning. A portable decay library removes stale entries automatically on a declared policy, so retrieval quality stays stable as the store ages instead of degrading linearly with accumulated history.
**Measure**: (1) Retrieval precision (fraction of top-k results that are current, not superseded) on a memory store aged to 500+ entries, with decay enabled vs. disabled. (2) Memory store size growth curve over simulated multi-month usage, bounded vs. unbounded. (3) Rate of an agent acting on a stale fact in a scripted eval, before vs. after.

## Why Now
Mem0's own Dec 11 2026 push adds decay/expiration to its paid tier, confirming vendor validation that this is a real, monetizable gap — but leaves the open-source majority of its own user base without it, and the contested DEV Community claim that the OSS package has none at all shows the community doesn't yet have a trusted, portable answer.

## Skill Angle
Given an exported dump of an agent's memory entries (pasted JSON/CSV, or a description of what's accumulated), flag candidate "graveyard" entries — stale, superseded, or never-accessed — and draft a starter decay policy (half-lives per memory type, hard expiration candidates) a team can hand-tune before wiring up the automated library. Useful immediately as a one-off audit independent of adopting the runtime engine.

## MVP Sketch
A Python library with a Mem0 OSS adapter, a simple recency+frequency scoring function, a YAML policy config, and a `--dry-run` CLI that reports what would be pruned without deleting anything. Experiment: age a test Mem0 store to several hundred synthetic entries with known-stale duplicates seeded in, run retrieval precision with decay on vs. off, and check whether precision holds steady instead of degrading as the store grows. 2–3 weeks for 1–2 people.

## Risks & Open Questions
- Mem0 could open-source its own decay feature or lower the paid-tier bar, absorbing the OSS-only niche this targets.
- Aggressive decay risks pruning a fact that's rare-but-correct (a once-stated hard preference), not just genuinely stale noise — the scoring policy needs careful defaults to avoid trading one failure mode for another.
- Zep's temporal-graph invalidation approach may already satisfy teams willing to migrate stores, shrinking the addressable audience to those committed to Mem0/Letta/raw vector DBs specifically.
- The DEV Community claim that Mem0 OSS "has no built-in forgetting" needs re-verification against current source before committing to this as the headline gap — it may have shipped since this digest's search.
