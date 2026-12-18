# Early Out: A Drop-In Early-Exit Predictor for Expensive Multi-Step Agent Evals

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: LLM evaluation & observability
- **Source**: research/2026-12-18-llm-evaluation-observability.md · P3
- **Maturity verdict**: PARTIAL — the source paper (arXiv 2609.02783, "EarlyEval: Cheaper Agent Evaluation via Early Outcome Prediction," Sept 2026) has a code release (`github.com/inphotoo/earlyeval`, 12 stars, no pushes since 2026-09-04) reproducing only its own SWE-bench/TerminalBench/Toolathlon benchmarks, with no sign of integration into any production eval/observability tool (Langfuse, Braintrust, Arize Phoenix, LangSmith checked). A follow-up critique paper (DynSTEER) flags the method's tabular black-box limitation. Real working code exists but is demo-grade, not adopted tooling.
- **Format**: BOTH — the harness-integrated predictor that actually aborts a running eval task mid-flight is infrastructure (needs to hook a live execution loop); a one-shot "given this partial trajectory, should we keep going" judgment is a separable, standalone task.
- **Data Sources**: CONNECTED — reads the in-progress trajectory live via a step/callback hook into a team's own agent-eval harness (e.g., Inspect AI's solver/scorer callbacks, or a custom harness's per-step hook) rather than a log pasted after the fact. No single mature cross-harness connector exists yet — this starts with adapters for 1–2 popular harnesses, the same shape as this repo's other harness-adapter ideas. The Skill Angle version is MANUAL: the user pastes the partial trajectory so far (steps taken, tool calls, intermediate state) for a one-shot continue/abort recommendation when no live hook is wired up.

## The Gap
EarlyEval (arXiv 2609.02783) demonstrates that an agent run's eventual pass/fail outcome can often be predicted from a partial trajectory, before the run finishes every step — material because, as the paper notes, a single agent task can run dozens of steps, so its token bill far exceeds a typical QA eval item. The technique has a code release but it's a narrow research artifact reproducing the paper's own benchmarks, with zero evidence of being wired into any eval harness teams actually run in CI. Every major eval platform still runs every task to full completion regardless of how early the outcome became predictable.

## The Project
A predictor-plus-harness-hook pair. The predictor is trained on a team's own historical eval runs (trajectory-so-far → eventual pass/fail, calibrated per task family rather than assumed universal) and exposed as a lightweight scoring function. The harness hook calls this function after each step of a running eval task; once confidence crosses a declared threshold (configurable per task family, since a coding task and a tool-use task have different "point of no return" shapes), the hook aborts the run and records the predicted verdict with its confidence score instead of letting the task run to completion.

Components: a per-task-family predictor trainer that calibrates on a team's historical full trajectories; a harness adapter exposing a per-step callback (starting with Inspect AI, given its callback-friendly solver/scorer API); a confidence-threshold policy per task family; an audit log recording every early-exit decision and its confidence, so false-early-exits are discoverable after the fact, not silent.

## Tangible Impact
**Population**: Engineering teams running agentic benchmark suites with hundreds-to-thousands of multi-step tasks per CI run — the SWE-bench/TerminalBench/Toolathlon class of evals EarlyEval itself benchmarks against — for whom eval-suite compute has become a stated budget line item as agent benchmarks have grown from single-turn QA items to dozens-of-steps-per-task runs.
**Mechanism**: Today a harness burns full-completion tokens on every task even once the outcome is statistically settled; teams either run smaller suites to control cost or eat the full bill. A validated early-exit hook lets a team run the same suite for a fraction of the compute, or run a larger suite / tighter CI cadence for the same budget — the constraint shifts from "how many tasks can we afford to finish" to "how many tasks can we afford to start."
**Measure**: (1) percentage reduction in total eval-suite compute/token cost at matched final pass/fail agreement with full-run ground truth, benchmarked against EarlyEval's own reported savings; (2) false-early-exit rate — early verdicts that disagree with what the full run would have concluded, held near zero per task family; (3) number of additional eval runs or CI passes a team can afford at the same budget after adoption.

## Why Now
The underlying technique (partial-trajectory outcome prediction) is proven in a peer-reviewed arXiv paper with working reference code; what's missing isn't a capability breakthrough, it's someone wiring per-task-family calibration and a harness callback on top of code that currently only reproduces one paper's own benchmark numbers.

## Skill Angle
Trigger: a reviewer watching a long-running agent eval task (or debugging a stuck CI run) wants a fast read on whether it's worth letting it keep going. Inputs: the partial trajectory so far — steps taken, tool calls made, current state/output — pasted directly. Output: a continue/abort recommendation with a confidence score and the specific trajectory signals driving it (e.g., "3 consecutive identical failed tool calls, strongly correlated with eventual failure in similar past runs"). This is the one-shot judgment version; the project is the harness-integrated predictor that makes this decision automatically, continuously, calibrated on a team's own history.

## MVP Sketch
2–3 weeks, 1–2 people: pick one task family from a team's own historical eval runs (e.g., their SWE-bench-style suite); train a simple classifier (gradient-boosted trees over trajectory-length, repeated-failure-signature, and intermediate-state features) on labeled historical trajectory-prefix → eventual-outcome pairs; wire it as an Inspect AI solver callback with a configurable confidence threshold. Experiment: re-run the team's own historical eval set with early-exit enabled and measure compute saved versus false-early-exit rate against the known full-run ground truth.

## Risks & Open Questions
- DynSTEER's critique of the underlying method's tabular black-box limitation means per-task-family calibration, not a universal off-the-shelf model, is load-bearing — a predictor trained on one task family may not transfer.
- Early-exit policies that are too aggressive risk silently corrupting a benchmark's meaning (a suite that "passes" partly by never finishing hard cases) — the audit log and a conservative default threshold are not optional.
- Harness vendors (Langfuse, Braintrust) could ship this natively once the pattern is proven, undercutting a standalone adapter's shelf life — the defensible piece is the per-team calibration data, not the hook mechanism itself.
- Evidence here is a single academic paper plus one small, stale reference repo — thinner signal than a trending community thread; worth watching for a second independent occurrence before heavier investment.
