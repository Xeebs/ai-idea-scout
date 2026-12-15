# Hold the Line: A Regression Gate for Agent Memory Consolidation Passes

- **Status**: EXPLORING
- **Date**: 2026-12-15
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-15-context-engineering-memory.md · P3
- **Maturity verdict**: PARTIAL — an arXiv-reported study found GPT-5.4 regressed on 54% of ARC-AGI problems it had previously solved correctly once put under a continuous memory-consolidation loop, framed explicitly as "the failure is in the rewrite step, not the data." Proposed fixes (Auto-Dreamer-style decoupling of fast capture from slow consolidation) are research prototypes; `gh search` found 7+ hobby "agent memory consolidation" repos, all 0-1 stars and abandoned within a day. No consolidation pipeline anywhere — commercial or open-source — ships a regression check that verifies a rewrite didn't corrupt previously-correct memory before promoting it.
- **Format**: BOTH — the automated gate is persistent infrastructure wired into a consolidation pipeline's promotion step; reviewing one specific proposed consolidation diff for corruption risk is a separable one-shot judgment task.
- **Data Sources**: CONNECTED — reads the agent's pre- and post-consolidation memory snapshots plus a held-out set of previously-verified task outcomes directly from the host framework's own session/log store (e.g. Claude Code session transcripts, a custom agent's task-outcome log, or Dream Pass-style consolidation output). No third-party API is involved; a per-framework snapshot/log adapter is the build, mirroring the same adapter pattern used by this repo's other memory-layer ideas.

## The Gap
The digest's sourced arXiv study is the strongest evidence in this cycle: a named model regressed on over half of previously-solved problems purely from being put under a continuous consolidation ("dreaming") loop — not from new bad data, but from the rewrite/merge step itself degrading facts that were already correct. Every proposed fix found (Auto-Dreamer, this repo's own Dream Pass idea, and the scattered hobby repos) decouples consolidation timing or adds a salience judgment, but none of them verifies, before promoting a consolidated rewrite into the live memory store, that it didn't quietly break something that used to work. That verification step is what's missing everywhere.

## The Project
A gate that sits between any consolidation/dreaming pass and the live memory store it writes to — compatible with this repo's own Dream Pass service, Mem0, Letta, or a bespoke pipeline. Before a proposed consolidated rewrite is promoted, the gate replays a held-out regression suite: a fixed set of previously-verified task outcomes (questions the agent got right before, facts it previously used correctly) re-run against the *proposed* post-consolidation memory state. If the pass rate on this suite drops below a declared threshold versus the pre-consolidation baseline, the rewrite is held and flagged for review instead of auto-promoted — the same shape as a CI regression gate, applied to memory rewrites instead of code changes. This is deliberately a thin, pipeline-agnostic layer, not another consolidation implementation: it assumes something else does the dreaming/rewriting and only answers "did this rewrite make things worse."

Components: a regression-suite builder (samples a configurable N previously-correct task outcomes from session history to hold out); a replay harness (re-runs the suite against pre- and post-consolidation memory snapshots); a promotion gate (blocks/flags on regression-rate threshold breach); adapters for Mem0/Letta snapshot formats and a generic JSONL memory-dump format.

## Tangible Impact
**Population**: Developers and teams running any automated or scheduled agent-memory consolidation pass — directly including adopters of this repo's own Dream Pass idea, Auto-Dreamer-style research implementations, and the handful of hobby "dreaming" repos found in gap analysis — who today have no way to know a consolidation run made memory worse until a downstream task silently fails.
**Mechanism**: Today, a consolidation pass either ships unverified (self-reported gains only, per the gap-analyst's own note on every source in this space) or is trusted on faith after a few spot checks; a regression gate converts that blind trust into a measured before/after comparison on real previously-correct outcomes, catching a corrupting rewrite before it ever reaches the live memory store the agent relies on for its next session.
**Measure**: (1) Regression-suite pass-rate delta (pre- vs. post-consolidation) across multiple consolidation runs, surfaced per run instead of discovered downstream. (2) Rate of corrupting rewrites caught and held before promotion, on a seeded adversarial test set of consolidation passes deliberately designed to introduce a regression. (3) False-hold rate — legitimate, non-regressive consolidation runs incorrectly blocked — kept low enough that teams don't just disable the gate.

## Why Now
The 54%-regression finding is fresh (surfaced via WebSearch this cycle) and lands at the exact moment consolidation/dreaming passes are moving from a single lab's research blog post into early community re-implementation — before any of those re-implementations have shipped a way to catch the failure mode the study just demonstrated.

## Skill Angle
Given a description of a proposed consolidation/rewrite (what changed between the before and after memory snapshot, pasted or summarized) and a short list of previously-verified facts or task outcomes, flag which ones the rewrite plausibly degraded or contradicted, and recommend whether to promote, hold, or partially roll back. Useful standalone as a manual review aid before a team wires up the automated replay harness.

## MVP Sketch
A CLI that takes two memory snapshots (pre/post-consolidation, Mem0 JSON export format) plus a small hand-curated regression suite (10-20 previously-correct Q&A pairs grounded in the memory store), replays the suite against both snapshots via the target LLM, and reports the pass-rate delta with a block/pass recommendation. Experiment: seed a deliberately corrupting consolidation pass (mimicking the arXiv study's rewrite-step failure) alongside a genuinely benign one, and confirm the gate's regression-rate threshold distinguishes between them. 2–3 weeks for 1–2 people.

## Risks & Open Questions
- Any mainstream memory product (Mem0, Letta) shipping a built-in promotion-time regression check would absorb this as a feature, not a separate tool.
- Building a representative regression suite is itself hard — too small a sample and real regressions slip through; too large and the replay cost per consolidation run becomes prohibitive.
- The 54% figure comes from one arXiv-reported study on one model (GPT-5.4) on one benchmark (ARC-AGI); it's unclear how much this generalizes to other models or more typical coding/support-agent memory, which the MVP experiment partly tests.
- Overlaps conceptually with this repo's existing Dream Pass idea (a consolidation *service*) and Write Gate (a write-time validation *firewall*) — this idea must stay a promotion-time regression check on the aggregate effect of a rewrite, not duplicate either's per-fact validation or consolidation-judgment logic.
