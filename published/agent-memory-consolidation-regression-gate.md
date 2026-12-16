Every "dreaming" or consolidation pass you bolt onto an agent's memory is a rewrite you've never regression-tested. The pitch is always the same — let the agent periodically compress, merge, and clean up what it's learned, the way a good night's sleep consolidates memory in a brain. The part nobody mentions is what happens when the rewrite itself is the bug: one recent study found a model regressed on over half the problems it had previously solved correctly, not because new bad data came in, but because the consolidation step quietly rewrote facts that used to be right into facts that are now wrong.

## The Gap

The strongest evidence behind this idea is a single, striking number: an arXiv-reported study found GPT-5.4 regressed on 54% of ARC-AGI problems it had previously solved correctly, once it was put under a continuous memory-consolidation loop. The researchers were explicit about where the failure lived — "the failure is in the rewrite step, not the data." It wasn't that the agent was fed bad information; the act of merging and rewriting its own memory corrupted things that had already been verified correct.

What's missing is any check for that failure mode before it ships. The proposed fixes that exist — an Auto-Dreamer-style approach that decouples fast capture from slow consolidation, this repo's own "Dream Pass" consolidation-service idea, and a handful of hobbyist "agent memory consolidation" repos (seven-plus found in a `gh search`, every one sitting at 0-1 stars and abandoned within a day) — all focus on how consolidation happens, not on verifying what it did. None of them, commercial or open-source, runs a regression check that confirms a proposed rewrite didn't quietly break something that used to work before that rewrite gets promoted into the live memory store the agent actually relies on.

## The Project

The idea is a gate, not another consolidation engine: a thin layer that sits between whatever does the dreaming or rewriting — a bespoke pipeline, Mem0, Letta, or this repo's own Dream Pass — and the live memory store that pipeline writes to. Before a proposed consolidated rewrite is promoted, the gate replays a held-out regression suite: a fixed set of previously-verified task outcomes, questions the agent got right before, facts it previously used correctly, re-run against the *proposed* post-consolidation memory state rather than the live one. If the pass rate on that suite drops below a declared threshold compared to the pre-consolidation baseline, the rewrite gets held and flagged for human review instead of auto-promoted — the same shape as a CI regression gate for code, applied to memory rewrites instead.

It's built from four pieces: a regression-suite builder that samples a configurable number of previously-correct task outcomes from session history to hold out; a replay harness that re-runs that suite against both the pre- and post-consolidation memory snapshots; a promotion gate that blocks or flags on a regression-rate threshold breach; and adapters for Mem0's and Letta's snapshot formats plus a generic JSONL memory-dump format, so it isn't locked to one framework's internals.

## Tangible Impact

**Population**: Developers and teams running any automated or scheduled agent-memory consolidation pass — directly including adopters of this repo's own Dream Pass idea, Auto-Dreamer-style research implementations, and the handful of hobby "dreaming" repos found in gap analysis — who today have no way to know a consolidation run made memory worse until a downstream task silently fails.

**Mechanism**: Today, a consolidation pass either ships unverified (self-reported gains only, per the gap-analyst's own note on every source in this space) or is trusted on faith after a few spot checks; a regression gate converts that blind trust into a measured before/after comparison on real previously-correct outcomes, catching a corrupting rewrite before it ever reaches the live memory store the agent relies on for its next session.

**Measure**: (1) Regression-suite pass-rate delta (pre- vs. post-consolidation) across multiple consolidation runs, surfaced per run instead of discovered downstream. (2) Rate of corrupting rewrites caught and held before promotion, on a seeded adversarial test set of consolidation passes deliberately designed to introduce a regression. (3) False-hold rate — legitimate, non-regressive consolidation runs incorrectly blocked — kept low enough that teams don't just disable the gate.

## Try It

No companion Claude Code skill exists for this idea yet — the manual-review variant described in the idea file's Skill Angle (hand an AI a before/after memory-snapshot description plus a short list of previously-verified facts, and ask it to flag likely regressions and recommend promote/hold/rollback) hasn't been written up as a packaged `skills/` directory. Until it is, the fastest way to act on this is the MVP sketch itself: a CLI that diffs two Mem0-format memory snapshots against a small hand-curated regression suite and reports the pass-rate delta.

Worth naming the two honest risks here too. A mainstream memory product like Mem0 or Letta could simply absorb this as a built-in feature rather than leaving room for a standalone tool. And the headline 54% number comes from one study, one model, one benchmark — it's a strong signal that the failure mode is real, not proof of how often it bites every memory architecture.

Surfaced from `research/2026-12-15-context-engineering-memory.md`, pattern `P3`.
