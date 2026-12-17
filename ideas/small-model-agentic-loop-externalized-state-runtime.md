# Outside the Loop: An Externalized State & Loop-Detection Runtime for Small-Model Agentic Loops

- **Status**: EXPLORING
- **Date**: 2026-12-17
- **Topic**: Small & local models
- **Source**: research/2026-12-17-small-local-models.md · P1
- **Maturity verdict**: PARTIAL — the mitigations (move deterministic logic into code, cap tool count, keep state outside the model) are real and cited (WWT's artifact-verification check, Landgraf's app-layer loop detection, a 900-trace academic failure taxonomy at arXiv 2512.07497) but remain scattered per-project blog-post advice; GitHub search found only `antoinezambelli/forge` (a self-hosted tool-calling reliability/retry library) coming close, and it targets malformed tool-call repair, not loop/false-completion detection. No reusable runtime consolidates this.
- **Format**: BOTH — the always-on state tracker and loop breaker must persist across a running agent session (infrastructure); a one-shot "diagnose why this stuck trace looped or falsely claimed completion" review of a pasted transcript is a separable judgment task.
- **Data Sources**: CONNECTED — wraps the local inference server's already-mature OpenAI-compatible/tool-calling API (Ollama, llama.cpp's `server`, or vLLM's endpoint) to intercept every tool call and result in a running session; no new external data source, no manual export. The companion skill (below) accepts a MANUAL paste of a stuck session's tool-call transcript for a one-off diagnosis without installing the runtime.

## The Gap

Multiple independent 2026 write-ups describe the same failure shape when running 7B–20B local models in multi-step agentic loops: the model repeats the identical failed tool call even after seeing the error, loops through the same checklist item, or declares a task complete with no verifiable evidence that it is. dev.to's "Four failure modes you'll hit running a local LLM in a multi-step agentic loop," WWT's "Building Agent Systems on Small Local Models," a HuggingFace Discuss thread ("What if a small LLM didn't have to make every decision?"), and a Lemmy comment about ongoing Ollama-agent frustration all converge on the same diagnosis: frontier-model agent frameworks assume the model itself can track state and judge its own completion, and small models can't reliably do either. Every fix found is a one-off, per-project workaround — nobody has shipped a reusable runtime that does this generically.

## The Project

A middleware layer that sits between an agent loop and a local model's tool-calling API and externalizes exactly the two things small models handle badly: attempt history and completion verification. It maintains a deterministic per-task state machine tracking every tool call signature and result; when it detects a repeated identical call after an error, or a checklist item being re-attempted after it already succeeded, it intervenes — short-circuiting the loop, injecting a "this exact call already failed with X, try a different approach" note, or forcing a branch. Separately, it refuses to mark a task complete on the model's bare narrative claim alone: completion requires a registered evidence check (a tool's own return value, a file existing, a test passing) matched against a declared success condition for that task type.

Core components: a tool-call signature tracker (hash of call + arguments + prior result) with a repeat-detection threshold; a checklist/plan state object the model reads and writes through structured calls instead of free text; a pluggable completion-evidence registry (per task type: file-exists check, exit-code check, explicit tool confirmation); and a session log exporter so a stuck run can be replayed and inspected after the fact.

## Tangible Impact

**Population**: Developers and small teams running agentic workflows (coding assistants, support-ticket processors, data-extraction pipelines) on local open-weight models in the 7B–20B class via Ollama, llama.cpp, or vLLM — the same cost- and privacy-driven builder community (r/LocalLLaMA, 480k+ members) cited across this pipeline's other small-model ideas, specifically the subset hitting the repeat-call/false-completion failure documented across four independent 2026 write-ups in this digest alone.
**Mechanism**: Today a stuck agentic run on a local model either burns tool-call/token budget looping silently until a hard timeout, or a developer notices mid-run and manually kills it — because nothing external to the model is tracking "have we tried this before" or "is this actually done." Externalizing that state catches the loop on the second repeated attempt instead of the twentieth, and blocks a false "done" claim from propagating downstream (e.g., a PR marked ready when tests never ran).
**Measure**: (1) loop-termination catch rate on a labeled corpus built from the cited failure write-ups plus synthetic repeats, measured as turns-to-intervention vs. an unmodified baseline running to timeout; (2) false-completion-claim rate (task marked done with no passing evidence check) before vs. after, on a held-out task set; (3) tool-call/token spend per completed task, comparing the runtime-wrapped loop against the same agent loop unwrapped.

## Why Now

Small local models are being pushed into genuinely multi-step agentic roles (not just single-turn Q&A) faster than the surrounding tooling has adapted — this digest alone surfaced four independent complaint-shaped write-ups inside a 30-day window, and a 900-trace academic failure taxonomy (arXiv 2512.07497) just published this year gives labeled ground truth to validate a runtime against, where none existed before.

## Skill Angle

Trigger: a developer has a local-model agent run that's visibly stuck or that silently claimed success when it shouldn't have, and wants a diagnosis before building or installing any runtime. Inputs: a pasted tool-call transcript (the sequence of calls, arguments, and results) from the stuck session — MANUAL, since this is meant to work without any integration. Output: a classification of the failure (repeat-call loop, checklist re-attempt loop, or unverified false-completion claim), the specific point in the transcript where it recurred, and a recommended fix (a retry-breaking rule or a completion-evidence check for that task type) — a one-time review, distinct from the always-on runtime.

## MVP Sketch

2–3 weeks, 1–2 people: a Python middleware wrapping an Ollama-backed agent loop, implementing the tool-call signature tracker and repeat-detection first (highest-leverage, matches the most common cited failure), then a minimal completion-evidence registry for one task type (e.g., "a file was written and a given test command exits 0"). Validate by replaying the publicly documented failure traces (WWT's, Landgraf's, and synthetic repeats modeled on the HuggingFace Discuss thread) through the wrapped loop and confirming intervention fires before the baseline's timeout, with task-completion correctness unchanged on non-stuck runs.

## Risks & Open Questions

- The strongest reason this might already be solved: if a mainstream agent framework (LangGraph, the OpenAI Agents SDK, Claude Code's own local-model mode) ships native loop detection and evidence-gated completion, this becomes a thin wrapper rather than a standalone product — worth re-checking at build time.
- A completion-evidence check is inherently task-specific; a registry that only covers a handful of common shapes (file write, exit code, HTTP response) will miss many real tasks, and over-promising general coverage would be misleading.
- A forgiving repeat-call breaker risks false positives on a legitimately-retried call with slightly different arguments; the signature-matching granularity needs care to avoid blocking valid retries.
- This is deliberately upstream of `small-model-tool-call-failure-diagnostics.md` in this index (which diagnoses why a single call already failed) and distinct from `local-model-silent-failure-watchdog.md` (which targets unattended batch jobs, not live interactive agentic loops) — worth re-verifying no new entrant has merged these concerns before committing past the MVP.
