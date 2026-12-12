Tracing finally converged. Eval scores didn't. In 2026 the industry quietly agreed on OpenTelemetry/OpenLLMetry as the shared language for LLM traces — reinforced by ServiceNow buying Traceloop outright — but the scores attached to those traces (faithfulness, toxicity, groundedness, task-success) still speak four different dialects, and the standard that's supposed to unify them has been sitting in an unreleased side repo since mid-2026.

## The Gap

Datadog ships its own `ml_obs.evaluation.count` / `ml_obs.evaluation.score` fields (GitHub PR #40934, merged 2026-10-22). Arize uses its own `eval.<name>.score` / `eval.<name>.label` span-attribute convention via OpenInference. Langfuse has its `scores` object. New Relic's AI Evaluation API is still a preview with its own shape, and the least stable of the four. Meanwhile, the OpenTelemetry GenAI SIG does have a real answer on paper — canonical attributes like `gen_ai.evaluation.name` and `gen_ai.evaluation.score.value` — but that spec moved to a separate repo in June 2026 and, as of this writing, has shipped no official release. The result: a real standardization effort exists, but it's unstable and unreleased, while four vendors have already shipped and locked in their own incompatible eval-score schemas on top of a trace format that otherwise plays nicely across vendors. Teams running more than one observability backend, or weighing a vendor switch, are stuck re-instrumenting every eval-score emission call site by hand — the exact kind of lock-in tracing itself just escaped.

## The Project

Score Bridge is a translation adapter that normalizes eval-score emissions between whichever vendor schema a team currently uses — Datadog, Arize, Langfuse, New Relic to start — and a documented intermediate canonical schema that tracks the draft OTel GenAI evaluation attributes closely enough to not need a rewrite once that spec actually stabilizes. Emit a score once, in the canonical shape, and the adapter handles getting it into whichever backend(s) you actually run — or lets you replay a historical export from one vendor's shape into another's during a migration.

The pieces: per-vendor schema adapters (ingest and emit) for each of the four vendors; a versioned canonical intermediate schema that can be updated in place as the real OTel spec matures; and a migration CLI for replaying historical eval-score data from one vendor's format into another's. None of this waits on the OTel spec to ship — the vendor schemas it bridges are already stable, documented, and shipped today; only the long-term target is still moving.

## Tangible Impact

**Population**: Observability/platform engineering teams running LLM products who use more than one eval/observability backend simultaneously (e.g., Datadog for infra plus a specialized LLM eval tool), or who are actively evaluating a vendor switch — a narrower but real population given that multi-vendor observability setups and vendor re-negotiations are common at the 50-500 engineer company stage, where observability spend is big enough to shop around but eval-score re-instrumentation cost is a real deterrent to actually switching.

**Mechanism**: Today, eval-score schemas are vendor-locked by design — switching from Datadog's LLM Observability to Arize, or running both side by side for a comparison period, means rewriting every eval-score emission call site to match the new vendor's field names and shapes. A canonical-schema adapter means a team emits scores once in the intermediate format and the adapter handles the per-vendor translation, turning a multi-week re-instrumentation project into a config change.

**Measure**: (1) time to add or switch an eval-score destination vendor, from weeks of re-instrumentation to hours of adapter configuration, on a pilot team's real codebase; (2) percentage of a vendor's native eval-score fields that round-trip losslessly through the canonical schema without data loss; (3) number of teams able to run a side-by-side vendor comparison (the same eval scores visible in two backends simultaneously) without duplicating instrumentation code.

## Try It

A companion Claude Code skill already exists at `skills/eval-score-telemetry-schema-adapter/` — the one-time feasibility assessment half of this idea (the always-on adapter itself is the longer-lived engineering project described above).

One-line description from its `SKILL.md`: "Produces a field-by-field feasibility report for moving or duplicating LLM eval-score telemetry (Datadog, Arize, Langfuse, New Relic AI Evaluation) between vendors or onto the draft OTel GenAI evaluation attributes, with a translation-completeness verdict and a draft adapter config. Use when a team is evaluating a vendor switch or a multi-vendor eval setup and wants to know how much re-instrumentation it actually requires before committing engineering time."

To use it: either paste the contents of `skills/eval-score-telemetry-schema-adapter/README.md` into any AI chat tool along with a real sample of how your eval scores are currently emitted (a code snippet or an exported payload), or drop the whole `skills/eval-score-telemetry-schema-adapter/` folder into `~/.claude/skills/` if you're using Claude Code. Either way, it needs a real sample to work from — a vendor name alone isn't enough for it to produce a mapping.

Worth knowing going in: this specific sub-schema layer (eval scores, not core tracing) is newer and less stable than the trace format it sits on top of, and a well-resourced vendor could add native import/export for competitors' schemas as a sales tactic, which would undercut a neutral third-party bridge's reason to exist. The reference table the skill works from is a starting hypothesis, not a permanent guarantee — it says so itself, and tells you to re-verify against vendor docs before building anything on it.

---

Surfaced from `research/2026-11-12-llm-evaluation-observability-ii.md`, pattern `P7`.
