# Mirror Model: A Personal Coding-Agent Session-Log Distillation Pipeline

- **Status**: PUBLISHED
- **Date**: 2026-12-17
- **Topic**: Small & local models
- **Source**: research/2026-12-17-small-local-models.md · P4
- **Maturity verdict**: PARTIAL — Tom Tunguz's "Distilling Claude into local models" and a dev.to QLoRA write-up are one-off personal blog experiments with no released tooling; `sybil-solutions/skill-distill` and `Infatoshi/traces` prepare agent session logs but distill into a prompt-level SKILL.md or raw dataset, not fine-tuned local weights. No packaged end-to-end "point this at your own agent session logs, get a distilled local model" pipeline exists.
- **Format**: BOTH — the log-ingestion/fine-tuning/evaluation pipeline is infrastructure that runs as a recurring job; a one-time "is your own session history even distillable" go/no-go judgment on a small sample is a separable advisory task.
- **Data Sources**: CONNECTED — reads directly from the user's own local coding-agent session transcript files already written to disk by the agent itself (Claude Code writes per-session JSONL transcripts under `~/.claude/projects/<project>/<session-id>.jsonl`; Codex and Aider write comparable local session/history logs). This is a pure local filesystem read of a file format that already exists today — no new API, no third-party connector, and nothing the user has to export or paste.

## The Gap

Tom Tunguz's blog post logged his own real Claude Code session transcripts and used them as training data to fine-tune a local GPT-OSS 20B model, reporting roughly 93% tool-calling parity on a small tool set — a one-off personal experiment with no released code. A separate dev.to write-up distills an 8B teacher into a 0.6B student via QLoRA over a document corpus, a different (non-agentic) use case. Two real tools surfaced in a deeper search — `skill-distill` and `traces` — both prepare agent session logs for downstream use, but neither fine-tunes actual model weights from them; `skill-distill` outputs a prompt-level SKILL.md instead. Nobody has packaged the specific pipeline of "turn your own recorded agent sessions into a fine-tuned local model that mimics your actual tool-calling patterns."

## The Project

A pipeline that ingests a developer's own coding-agent session transcripts straight from where the agent already writes them, extracts the tool-call sequences, successful task completions, and the developer's own accept/reject/edit decisions as training signal, formats them as SFT examples that preserve the developer's real tool-usage distribution (which tools get called, in what order, with what argument style), and LoRA/QLoRA fine-tunes a small open local base model. The resulting student is evaluated not on a generic coding benchmark but on a held-out slice of the developer's own historical sessions — reporting how often the student reproduces the same tool-call sequence the developer's frontier-model sessions actually took.

Core components: a transcript-log adapter (Claude Code JSONL, with pluggable parsers for other CLI agents' log formats); a filter that keeps only sessions ending in a successful outcome (tests passed, PR merged, no immediate follow-up correction); an SFT data formatter preserving tool-call structure; a LoRA fine-tuning job runner on an open base model (e.g., Qwen2.5-Coder, Llama 3.x); and a held-out-session evaluation harness scoring tool-call-sequence match rate against the developer's own real history.

## Tangible Impact

**Population**: Individual developers and small teams who use Claude Code or an equivalent coding-agent CLI as a daily tool and want a private, offline-capable version of their own agent's tool-calling behavior — JetBrains' 2026 developer survey found 39% of professional developers worldwide were using Claude Code at work by May–July 2026, up from 18% in January 2026, a population large enough that even a modest adoption fraction represents real reach. This is a distinct population from `production-log-slm-distillation-pipeline.md` in this index, which targets engineering teams distilling a shared customer-facing production feature through an observability platform, not an individual developer's own personal agent sessions.
**Mechanism**: Today a developer who wants to run their coding agent locally either accepts a generic local model that doesn't know their project conventions or tool-usage style, or manually re-explains the same conventions every session — nobody can point a tool at their own already-recorded Claude Code history and get a model distilled from it, because that pipeline doesn't exist as packaged tooling. This project turns logs the developer already has sitting on disk into a usable, offline, personalized local model without a cloud fine-tuning service touching that history.
**Measure**: (1) tool-call-sequence match rate of the distilled student against the developer's own held-out real session history, replacing Tunguz's unreplicated 93% self-report with a reproducible per-user number; (2) cost/latency delta running the distilled local model vs. the frontier model on a matched set of real-shaped tasks; (3) time from "point the pipeline at my session logs" to a usable distilled model, targeting under a few hours on consumer hardware for a pilot run.

## Why Now

Claude Code and comparable CLI coding agents now write rich, structured local session transcripts by default as part of normal use, cheap open base models and mature LoRA tooling (axolotl, Unsloth, peft) already exist, and Tunguz's experiment just showed the underlying technique works — but published no code, leaving the pipeline that connects "logs you already have" to "a distilled local model" as the missing piece.

## Skill Angle

Trigger: a developer is considering distilling their own coding-agent history into a local model and wants a go/no-go judgment before running any fine-tuning job. Inputs: a pasted sample of 10–20 of their own recent session transcripts (or a summary of tool-call frequency and task types) — MANUAL for this skill specifically, so the judgment is available before pointing the pipeline at live session files. Output: an assessment of whether the sample shows a consistent-enough tool-usage pattern to distill well, which sessions to exclude (failed/corrected ones), and a rough estimate of how many sessions would be needed for a useful student model.

## MVP Sketch

2–4 weeks, 1–2 people: a CLI that scans a given Claude Code project directory for session JSONL files, filters to successful sessions via a simple heuristic (no immediate re-prompt correcting the same file, exit code 0 on any run commands), formats the survivors as SFT examples, LoRA-fine-tunes a small open coding model, and evaluates it against a held-out set of the same developer's sessions, reporting tool-call match rate. Validating experiment: run it against one real developer's own 2–4 weeks of Claude Code history and confirm the distilled student reproduces a meaningfully higher share of that developer's actual tool-call sequences than the untuned base model does.

## Risks & Open Questions

- "No immediate correction" is a noisy success proxy — a task the developer silently accepted even though it was subtly wrong would get included and faithfully distilled.
- A single developer's session volume may be too small (a few weeks of real use) to produce enough usable examples; the MVP needs to find the realistic minimum before claiming general viability.
- Distilling from one's own history risks baking in and repeating the developer's own bad habits or workarounds, not just their good conventions, with no correction step.
- Session transcript formats are agent-specific and can change between CLI versions without notice — the log adapter is an ongoing maintenance burden, not a one-time build, and a breaking format change could silently corrupt training data.
