# On Purpose: A First-Class Intentional Forgetting Operation for Agent Memory Stores

- **Status**: PROPOSED
- **Date**: 2026-12-22
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-22-context-engineering-memory.md · P7
- **Maturity verdict**: OPEN — GitHub searches for "selective forgetting agent memory," "memory decay llm agent," and "forget memory agent" returned nothing relevant; web search found only academic preprints (FadeMem arXiv 2601.18642, FSFM arXiv 2604.20300, SCM arXiv 2604.20943, "Selective Forgetting" arXiv 2608.28978, Memory-R1) with reproduction-only repos (e.g. `pradyutnair-prosus/memory-r1`), no shipped product. One survey confirms the industry gap directly: deployed memory stacks equate "forgetting" with un-indexing/plain delete, not an intentional, scheduled, first-class operation. No credible implementation found after genuine multi-channel search.
- **Format**: BOTH — the scheduled runtime service that executes decay/down-weighting against a live memory store is infrastructure-shaped; reviewing a memory store snapshot and proposing what to forget is a separable one-shot drafting task.
- **Data Sources**: CONNECTED — reads from and writes (down-weights/deletes) a team's existing long-term memory backend directly via its own mature SDK/API (Mem0, Letta, Zep, Cognee all ship documented write/delete operations); no user-pasted data is required since the operation acts on the agent's own stored memory, not on anything the user hands over.

## The Gap
A Microsoft-authored arXiv paper proposes "sleep-phase consolidation and interference-based forgetting" as first-class cognitive mechanisms for LLM agents; a second paper, "Selective Forgetting: A Graph-Based Memory Framework for Long-Term LLM Agents," frames forgetting itself as the object of design rather than a failure mode; a DEV Community post titled "Teach your agent to forget on purpose" names the same gap from the practitioner side. All evidence found is academic or a single blog post — nothing in mainstream memory-framework coverage (mem0, Zep, Letta) describes selective, intentional forgetting as an implemented, user-facing control. Deployed systems only ever "forget" as a side effect of a write-time contradiction or a token-limit-driven compaction of the active context window — never as a deliberate, scheduled operation on the durable store itself.

## The Project
A scheduled service that connects to a team's existing long-term memory backend and runs a periodic (or signal-triggered) pass deciding which stored facts have become low-value — stale-but-uncontradicted, unused in retrieval for a long window, or superseded in spirit without a clean write-time contradiction to trigger the existing supersession logic — and down-weights or archives them, independent of any token-budget pressure. The judgment step (is this fact worth keeping, right now, on its own merits) is the centerpiece, logged with an inspectable before/after diff so a human can review and reverse any decision, and with a hard "never forget" escape hatch for entries a team flags as compliance- or audit-critical.

Components: a backend-SDK adapter layer (Mem0, Zep, Letta, Cognee); a forget-candidate scorer combining usage-recency, write-recency, and an LLM-adjudicated final call; a down-weight/archive-not-delete default with a configurable hard-delete threshold; an inspectable diff log of every forgetting decision; a never-forget tag honored unconditionally.

## Tangible Impact
**Population**: Teams running production agents on long-term memory backends — mem0 alone reports 68.9k GitHub stars, a direct signal of thousands of production deployments — whose memory store accumulates low-value or stale-but-uncontradicted facts that ordinary token-limit-triggered compaction never touches, because compaction only ever operates on the active context window, not the durable store behind it.
**Mechanism**: Today "forgetting" in deployed memory stacks means either an explicit write-time contradiction triggering a delete/supersession, or nothing at all — a fact that's simply gone stale without ever being contradicted sits in the store indefinitely, diluting retrieval quality and occasionally surfacing as a wrong or irrelevant answer months later. An intentional, scheduled forgetting operation catches that decay proactively, on its own cadence, instead of waiting for a bad answer to force a manual cleanup.
**Measure**: (1) retrieval precision/relevance on a long-running memory store's held-out query set, before vs. after adopting scheduled forgetting passes. (2) recall on a held-out set of facts a human marks "still needed," which must stay at or above baseline (the operation must not quietly drop things that matter). (3) time-to-notice for memory-store bloat, from "discovered after a bad answer reaches a user" to "flagged in a scheduled forgetting report."

## Why Now
Two independent arXiv papers and a practitioner blog post all raised this exact gap within the last 30 days, with zero shipped product found in a genuine multi-channel GitHub-plus-web search — the mainstream memory backends (mem0, Zep, Letta) now have the mature read/write/delete APIs an intentional forgetting layer needs to hook into, making this buildable today as an add-on rather than requiring a new memory backend from scratch.

## Skill Angle
Given an export or description of a memory store's current contents (or a representative sample of entries), Claude reviews them and proposes a forgetting/down-weighting policy — which entries are stale-but-uncontradicted forget candidates, which are genuinely dispensable noise, each flagged with a one-line rationale — as a one-shot review deliverable a team applies manually or feeds into the project's own API, distinct from the runtime service that executes scheduled forgetting automatically.

## MVP Sketch
A scheduled job connecting to a Mem0 or Zep-backed store via its SDK, scoring each entry on a "forget candidate" signal (no retrieval hits in N days, no recent corroborating write, low LLM-adjudicated ongoing relevance), down-weighting (never hard-deleting in the MVP) flagged entries, and logging an inspectable before/after diff. Validate against a real multi-month project memory export: run retrieval-quality queries before and after a forgetting pass and confirm precision improves without recall on the "still needed" held-out set dropping. 3 weeks, 1–2 people.

## Risks & Open Questions
- Risks being seen as redundant with this index's existing supersession/dedup tooling (e.g. the memory-supersession-quarantine-layer idea) — the clear differentiator is that those handle explicit contradiction, while this handles pure staleness/low-value decay with no contradiction present at all.
- A wrongly-forgotten fact can be worse than a noisy one in compliance- or audit-sensitive domains, making the never-forget escape hatch load-bearing, not optional.
- Mem0, Zep, or Letta could ship a native decay/relevance score as a built-in feature, pre-empting a third-party layer the moment the gap becomes visible to them.
- "Interference-based forgetting" is borrowed from cognitive-science framing in the source papers; whether it translates cleanly into a useful LLM-memory engineering mechanism, versus just being evocative language for ordinary relevance decay, is itself untested.
