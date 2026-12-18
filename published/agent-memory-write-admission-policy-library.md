# Admit or Discard: A Drop-In Write-Admission Policy Library for Agent Memory

Every team running agents with long-term memory eventually hits the same wall: the memory store fills with junk, and retrieval quality quietly collapses. The usual fix is to write everything and hope, or to hand-roll a brittle "looks important" heuristic from scratch — unaware that two separate research teams already solved this problem in 2026 and nobody has packaged either solution into something installable.

## The Gap

A DEV Community commenter on agent memory put the symptom plainly: "writing everything fills the semantic store with junk and retrieval quality collapses." That's the write-policy problem — deciding, at the moment a turn or tool-call result is about to be committed to long-term memory, whether it's actually worth keeping. For a long time this was discussed as an open design tradeoff with no agreed answer.

It isn't open anymore, at least not on the research side. A-MAC ("Adaptive Memory Admission Control for LLM Agents," arXiv 2603.04549) proposes a cross-validated five-factor admission score — future utility, factual confidence, semantic novelty, recency, and content-type prior. A separate 2026 paper, GovMem ("When Not to Write Memory"), proposes a promote/reject/needs-review diagnostic policy with dependency-aware support checks. Both are evaluated contributions, not blog-post opinions. But a targeted search for a maintained open-source library implementing either policy came up empty. The research outran the tooling — every team facing this problem today is still reinventing it, often without knowing a validated answer already exists.

## The Project

The idea is a backend-agnostic middleware library that sits in front of an existing memory store and scores every candidate write before it's ever committed — implementing A-MAC's five-factor score with a configurable threshold, and optionally layering GovMem's promote/reject/needs-review classification for the borderline cases a hard cutoff shouldn't decide alone.

It's worth being precise about what this is not. It is not a security or poisoning gate catching contradictory or malicious facts — a write can be entirely true and unpoisoned and still be junk not worth keeping. And it is not decay or pruning of memory that's already been written — that cleans up after the fact; this decides before the fact. The admission decision itself, logged and inspectable per write, is the centerpiece.

Concretely: a candidate-write scorer implementing A-MAC's five factors, an optional GovMem-style promote/reject/needs-review classifier for the gray area, adapters for Mem0, Zep, and Letta's write APIs, a per-decision log for inspection and threshold tuning, and a dry-run mode that reports what would have been admitted or rejected without touching live behavior.

## Tangible Impact

**Population**: Teams running agents with long-term memory across many sessions who have hit (or will hit) the "semantic store fills with junk, retrieval quality collapses" symptom named directly in the digest — overlapping with the same large open-source memory-library user base this index's other memory ideas cite (Mem0 OSS alone: 70.5k GitHub stars), specifically the subset that writes every turn indiscriminately because no validated alternative exists today.
**Mechanism**: Today a team either accepts degrading retrieval quality as their memory store accumulates noise, or invents and tunes their own filtering heuristic per project with no shared, validated algorithm behind it. A drop-in admission-policy library applies research-validated scoring (A-MAC/GovMem) consistently from day one, keeping retrieval quality stable as the store grows — and the inspectable per-decision log turns "why is my memory full of garbage" into an auditable, tunable artifact instead of a mystery a team debugs reactively.
**Measure**: (1) Retrieval precision@k on a long-session benchmark with the admission policy enabled vs. a write-everything baseline, at matched memory-store size. (2) Memory-store growth rate (entries per session) with the policy on vs. off, holding the task constant. (3) Downstream task success rate on agent decisions that depend on retrieved memory, policy vs. baseline — replicating A-MAC's and GovMem's own evaluation designs but on a team's real workload instead of the papers' benchmark tasks.

## The honest risks

This isn't a sure thing, and the idea file doesn't pretend otherwise. The most direct competitive threat is that Mem0, Zep, or Letta ship a native write-admission feature themselves — not a hypothetical, since Mem0 has already shipped a paid-platform decay feature covering an adjacent part of the memory lifecycle. A-MAC and GovMem also propose genuinely different policy shapes (a five-factor score versus a promote/reject/needs-review classifier), which is scope an MVP should defer rather than try to reconcile on day one. Admission scoring is also an inherently imperfect judgment call: reject too aggressively and you discard something that looked low-utility now but mattered later. And it's entirely possible the real fix for "my memory is full of junk" belongs downstream — pruning what's already written — rather than upstream at the admission gate; the two approaches solve different lifecycle stages and deserve to be benchmarked against each other, not assumed complementary by default.

Surfaced from `research/2026-12-17-context-engineering-memory.md`, pattern `P4`.
