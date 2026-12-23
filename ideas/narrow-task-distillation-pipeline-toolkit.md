# Teacher's Pet: A Maintained End-to-End Teacher-to-Student Distillation Pipeline for Narrow Local Tasks

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Small & local models
- **Source**: research/2026-12-23-small-local-models.md · P4
- **Maturity verdict**: PARTIAL — one real end-to-end implementation, `AniDas10/FastSFT` (also on PyPI), runs the full teacher-generate → quality-filter → format → train → evaluate loop with sensible defaults from a single command, but has 1 star and was last pushed Oct 2026 (stale ~2 months, solo-maintainer scale) — unadopted. Vendor tooling (NVIDIA NeMo AutoModel KD, Meta's distillation guide) requires manual assembly each time, not a one-command tool.
- **Format**: BOTH
- **Data Sources**: CONNECTED — the user's own already-running local teacher-model endpoint (Ollama or an OpenAI-compatible vLLM/llama.cpp-server, both mature) to generate synthetic training data. MANUAL — a small seed set (10-50) of the user's own real task examples, prompts plus ground truth if available, since the narrow task is bespoke per user and there is no external source for it.

## The Gap
A dev.to post ("Distill Your Docs: an 8B Teacher, a 0.6B Student, and What Actually Transfers") documents a hobbyist hand-assembling the teacher-generate/student-learn pipeline, reporting the student "handled format well but struggled on the harder parts." A second dev.to tutorial fine-tunes Qwen3-0.6B on a Linux-commands dataset the same way. A CIKM 2025 workshop paper reports students distilled this way can match or beat teachers 20-30x larger after a cascade of rule-based validators filters the synthetic data. The one project that tried to package this end-to-end, FastSFT, exists but stalled at 1 star within two months — real demand, no adopted tool.

## The Project
A maintained, actively-developed CLI that runs the full teacher-generate → quality-filter → format → train → evaluate loop for narrow-task local distillation, picking up and maturing where FastSFT stalled. A user points it at a local teacher model and a handful of their own task examples; the tool generates synthetic training data, applies the CIKM workshop's rule-based quality filters, QLoRA-fine-tunes a chosen small student, and reports an evaluation against the teacher on held-out examples — removing both the manual-assembly tax the dev.to posts describe and the single-point-of-failure risk of depending on an unmaintained one-star repo.

Components: a teacher-driven synthetic data generator, a pluggable rule-based quality-filter stage (the CIKM workshop's validators as the default set), a QLoRA fine-tuning wrapper (Unsloth/axolotl), and an evaluation report comparing student vs. teacher accuracy on the user's own task.

## Tangible Impact
**Population**: Hobbyists and small teams — the r/LocalLLaMA (500,000+ members) and dev.to "local-AI" crowd — running fully local teacher-to-student distillation on consumer hardware to get a fast, narrow-task sub-1B model for one specific job, such as document classification or command generation, rather than general chat.
**Mechanism**: Today this population either assembles the four-stage loop by hand each time, as the cited dev.to posts describe, or adopts FastSFT knowing it's a single-star, two-months-stale solo project with no maintenance guarantee. A maintained version collapses the loop into one command with validated default filters, and removes the risk of building on an abandoned dependency.
**Measure**: (1) wall-clock time from "I have a task and a teacher model" to a trained, evaluated student, tool vs. the multi-day manual assembly the cited posts describe; (2) student accuracy on the user's own held-out examples, with and without the CIKM-style quality filters, to validate the filtering step's claimed value; (3) number of independent users/forks adopting this tool over FastSFT specifically, as a direct signal that maturing an existing unmaintained attempt beats rebuilding it.

## Why Now
QLoRA/LoRA tooling (Unsloth, axolotl) and capable small open base models (0.5B-3B class) made the full distillation loop cheap enough that hobbyists are running it constantly in public write-ups this year, and the one project that already tried to package it end-to-end stalled within two months at one star — proving demand exists but adoption of the existing attempt hasn't happened, which is the gap this project closes rather than creates from nothing.

## Skill Angle
Given a plain description of a user's narrow task, a handful of example inputs/outputs, and the teacher/student models they have locally available, a companion skill drafts a ready-to-run distillation config — a recommended data-gen prompt template, the CIKM-style filter set appropriate to the task type, and QLoRA hyperparameter starting points — so a user gets a working starting plan immediately instead of assembling one from three separate blog posts. This is a one-time planning judgment distinct from the project, which is the actual data-generation-plus-training infrastructure the drafted config gets run against.

## MVP Sketch
3-4 weeks, 1-2 people. Fork `AniDas10/FastSFT`'s pipeline shape (or rebuild it if forking proves impractical), add the CIKM workshop's rule-based validator set as a pluggable filter stage, and commit to active maintenance (CI, issue triage) that the original lacks. Validate by reproducing the "8B teacher, 0.6B student" dev.to case — does the pipeline's filtering stage fix the "struggled on the harder parts" failure the author reported — on at least one task not covered in the original post.

## Risks & Open Questions
- The strongest reason this might already be solved: if FastSFT picks up maintainers or a company adopts/forks it in the meantime, this idea should contribute to that fork rather than compete for the same niche — worth re-checking its repo activity immediately before starting.
- The CIKM workshop's "match or beat teachers 20-30x larger" claim is a single workshop paper's self-report; the MVP must validate this on the project's own tasks rather than citing it as proven.
- Narrow-task distillation quality is highly task-dependent (format-following transfers better than reasoning, per the cited dev.to tradeoff writeup); the tool risks overpromising on task types the underlying technique doesn't actually suit.
- Overlaps conceptually with the sibling "Capacity Check" idea already in this index (`local-distillation-capacity-feasibility-calibrator.md`), a pre-flight feasibility probe; the two should stay separate products — this one executes the distillation, Capacity Check only predicts whether it's worth attempting — but a build team should coordinate scope so a user doesn't need two disconnected tools for one workflow.
