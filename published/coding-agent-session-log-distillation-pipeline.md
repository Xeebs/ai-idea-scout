# Mirror Model: A Personal Coding-Agent Session-Log Distillation Pipeline

Every developer running Claude Code or a comparable CLI agent is already sitting on a goldmine they've never touched: months of JSONL transcripts recording exactly how they work — every tool call, every accepted edit, every correction. Someone proved last summer that this goldmine can train a local model to mimic a developer's real habits. Then they published a blog post about it and walked away. No code, no pipeline, nothing you can point at your own logs today.

## The Gap

Tom Tunguz logged his own real Claude Code sessions and used them as training data to fine-tune a local GPT-OSS 20B model, reporting roughly 93% tool-calling parity on a small tool set. It's a genuinely interesting result — and a one-off personal experiment with no released code behind it. A separate dev.to write-up shows the same distillation idea working on an 8B-to-0.6B QLoRA setup, but for document-corpus data, not agentic tool-call behavior.

A deeper search for anything that already packages this turned up two real but narrow tools: `sybil-solutions/skill-distill` and `Infatoshi/traces`, both of which prepare agent session logs for downstream use — but neither fine-tunes actual model weights from them. `skill-distill` stops at producing a prompt-level SKILL.md, a different and much shallower artifact than a distilled model. Nobody has packaged the specific pipeline of "turn your own recorded agent sessions into a fine-tuned local model that mimics your actual tool-calling patterns." The technique is proven; the tool to run it doesn't exist.

## The Project

Mirror Model ingests a developer's own coding-agent session transcripts straight from where the agent already writes them — no export, no manual logging, just a filesystem read of files that already exist (Claude Code writes per-session JSONL under `~/.claude/projects/<project>/<session-id>.jsonl`; Codex and Aider keep comparable local logs). It extracts the tool-call sequences, the successful task completions, and the developer's own accept/reject/edit decisions as training signal, formats them as SFT examples that preserve the real tool-usage distribution — which tools get called, in what order, with what argument style — and LoRA/QLoRA fine-tunes a small open base model on top of it.

The part that matters most is the evaluation step: the resulting student isn't graded on a generic coding benchmark, it's graded on a held-out slice of the developer's own historical sessions, scored on how often it reproduces the same tool-call sequence the developer's frontier-model sessions actually took. That's a reproducible number in place of Tunguz's unreplicated 93% self-report.

Core components: a transcript-log adapter (Claude Code JSONL first, pluggable parsers for other CLI agents); a filter that keeps only sessions ending in a successful outcome (tests passed, PR merged, no immediate follow-up correction); an SFT data formatter that preserves tool-call structure; a LoRA fine-tuning job runner on an open base model (Qwen2.5-Coder, Llama 3.x class); and a held-out-session evaluation harness scoring tool-call-sequence match rate against the developer's own real history.

## Tangible Impact

**Population**: Individual developers and small teams who use Claude Code or an equivalent coding-agent CLI as a daily tool and want a private, offline-capable version of their own agent's tool-calling behavior — JetBrains' 2026 developer survey found 39% of professional developers worldwide were using Claude Code at work by May–July 2026, up from 18% in January 2026, a population large enough that even a modest adoption fraction represents real reach. This is a distinct population from `production-log-slm-distillation-pipeline.md` in this index, which targets engineering teams distilling a shared customer-facing production feature through an observability platform, not an individual developer's own personal agent sessions.
**Mechanism**: Today a developer who wants to run their coding agent locally either accepts a generic local model that doesn't know their project conventions or tool-usage style, or manually re-explains the same conventions every session — nobody can point a tool at their own already-recorded Claude Code history and get a model distilled from it, because that pipeline doesn't exist as packaged tooling. This project turns logs the developer already has sitting on disk into a usable, offline, personalized local model without a cloud fine-tuning service touching that history.
**Measure**: (1) tool-call-sequence match rate of the distilled student against the developer's own held-out real session history, replacing Tunguz's unreplicated 93% self-report with a reproducible per-user number; (2) cost/latency delta running the distilled local model vs. the frontier model on a matched set of real-shaped tasks; (3) time from "point the pipeline at my session logs" to a usable distilled model, targeting under a few hours on consumer hardware for a pilot run.

## The Catch

This isn't a free lunch, and the idea file is upfront about where it could go wrong. "No immediate correction" is a noisy proxy for success — a task the developer silently accepted even though it was subtly wrong would get included and faithfully distilled right back into the student model. A single developer's realistic session volume (a few weeks of actual use) may simply be too small to produce enough usable training examples, and nobody has established the minimum yet. Distilling from one's own history also risks baking in bad habits and workarounds right alongside good conventions — there's no correction step to separate the two. And session transcript formats are agent-specific and can shift between CLI versions without notice, which makes the log adapter an ongoing maintenance burden rather than a one-time build; a silent format change could quietly corrupt training data.

None of that erases the gap — Tunguz's result and the two narrow prep-only tools (`skill-distill`, `traces`) all point at the same unbuilt seam — but anyone building this should treat the success-filtering heuristic as the riskiest part of the whole pipeline, not an afterthought.

## Try It

No companion Claude Code skill exists for this idea yet. The idea file does sketch a narrower skill angle worth watching for: a go/no-go advisory skill that takes a pasted sample of 10–20 of your own recent session transcripts (manual input, deliberately, so the judgment is available before you point anything at live session files) and tells you whether your tool-usage pattern is consistent enough to distill well, which sessions to exclude, and roughly how many sessions you'd need for a useful student model. If that gets built, it will show up at `skills/coding-agent-session-log-distillation-pipeline/` — check back there.

Surfaced from `research/2026-12-17-small-local-models.md`, pattern `P4`.
