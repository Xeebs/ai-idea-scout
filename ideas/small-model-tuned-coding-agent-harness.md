# Small Harness: A Consolidated Tool-Call-Robust Coding-Agent Harness for Small/Local LLMs

- **Status**: PROPOSED
- **Date**: 2026-12-13
- **Topic**: Small & local models
- **Source**: research/2026-12-13-small-local-models.md · P5
- **Maturity verdict**: PARTIAL — broader WebSearch beyond the single Show HN seed (Harny, 4 points) found several other small/single-maintainer repos attacking the same gap — `giveen/smallcode` and `Zireael/smallcode` (forgiving multi-format tool-call parser for 8B-35B models), `itayinbarr/little-coder` (built on pi, tuned for local providers), `jukefr/itsy` (guardrails for 4-bit quant drift), `Daeliel/pi-client` — all narrow, low-adoption, single-maintainer efforts with no dominant/well-adopted harness.
- **Format**: PROJECT — the value is a persistent runtime harness (parsing middleware, retry/guardrail state across a running agent session), not a one-shot judgment a prompt alone can deliver.
- **Data Sources**: CONNECTED — wraps directly around the user's existing local inference server (Ollama or llama.cpp's OpenAI-compatible endpoint, already mature, no new connector needed), intercepting raw model output before it reaches the agent's tool-call parser. Optionally calibrated with a MANUAL seed of a few dozen of the user's own observed malformed tool-call outputs from their specific model/quant, to tune per-model parsing rules beyond the harness's generic defaults.

## The Gap
At least five independent single-maintainer projects in the last 30 days are each building their own forgiving tool-call parser, local-provider-tuned prompting, or quant-drift guardrail for coding agents running on weak local models — Harny (VSCodium/VS Code agent tuned for small/local LLMs), the two parallel `smallcode` forks (multi-format tool-call parser for 8B-35B models), `little-coder` (pi-based, local-provider-tuned), and `itsy` (4-bit quant-drift guardrails). None has real adoption; all are solving overlapping slices of the same underlying problem (porting a frontier-model agent harness to a weak local model degrades badly without compensating glue), and none shares code with another.

## The Project
A consolidated, well-tested coding-agent harness purpose-built for the failure modes small/local models actually exhibit — not a frontier-model harness ported as-is. Core components: a forgiving multi-format tool-call parser (handles the chat-template and malformed-JSON variations small models actually produce, generalizing what `smallcode`'s two independent forks each built separately); a quant-drift guardrail that detects when a model's output quality has degraded mid-session (echoing `itsy`'s narrower attempt) and triggers a retry or a prompt-simplification fallback instead of silently accepting garbage; and a local-provider-tuned prompting layer that compensates for smaller-model reasoning gaps in tool selection and multi-step planning, rather than assuming the same system prompt that works on a frontier model will work here.

This is deliberately upstream of (not a replacement for) the already-published `small-model-tool-call-failure-diagnostics.md` idea in this index: that tool diagnoses why a tool call already failed; this harness exists to prevent the failure from reaching the agent loop in the first place, by parsing more forgivingly and catching degradation before a bad output gets acted on.

## Tangible Impact
**Population**: indie and small-team developers building coding agents that run against small/local models (8B-35B parameter range) on consumer hardware — the same r/LocalLLaMA/r/LocalLLM-adjacent builder community whose five independent, low-adoption attempts (Harny, two `smallcode` forks, `little-coder`, `itsy`) are the direct evidence for this gap — plus the end users of those agents, whose task-completion rate depends on whether a malformed tool call or a mid-session quant-drift degradation silently corrupts a run instead of being caught.
**Mechanism**: a developer adopts one maintained, tested harness instead of writing their own forgiving parser and guardrail logic from scratch (or inheriting a frontier-model harness that doesn't compensate for small-model weaknesses at all); end users get fewer silently-corrupted agent runs because malformed tool calls get parsed through instead of crashing the loop, and degraded mid-session output gets caught instead of acted on.
**Measure**: (1) successful-parse rate on a labeled corpus of real malformed tool-call outputs collected from the five cited projects' own issue trackers, harness vs. a vanilla frontier-model-style parser; (2) task-completion rate on a standard small-model coding-agent benchmark (e.g. a subset of SWE-bench-style tasks run against an 8B-35B model) with and without the harness; (3) adoption — forks/integrations by the five seed projects or comparable new entrants within 6 months.

## Why Now
Small/local coding agents are now common enough that five unrelated single-maintainer projects converged on patching the same frontier-model-harness mismatch within the same 30-day window, but each is solving it alone and at low adoption — exactly the "validated demand, fragmented execution" shape the gap-analyst's PARTIAL verdict describes, and the moment to consolidate before a sixth and seventh fork appear.

## MVP Sketch
3-4 weeks, 1-2 people: a middleware layer sitting between an existing agent framework (e.g. a minimal fork of an open coding-agent loop) and an Ollama/llama.cpp endpoint, implementing the forgiving multi-format parser first (highest-leverage, most duplicated piece across the five cited repos) and the quant-drift guardrail second. Validate by replaying the real malformed-output corpus collected from `smallcode`'s and `itsy`'s own issue threads and measuring parse-success and false-retry rates against each project's own reported numbers.

## Risks & Open Questions
- The five cited projects each ship a working, if narrow, solution already — the harness has to be meaningfully easier to adopt than each team's own existing code, or there's no reason to switch.
- A forgiving parser risks silently accepting a genuinely wrong tool call just because it's syntactically recoverable — the guardrail layer needs a clear boundary between "parse this malformed-but-salvageable call" and "this output is wrong, don't execute it."
- If a major agent framework (Claude Code, Cursor, an OpenAI Agents SDK release) ships its own small-model-aware mode, this project's standalone value narrows to whatever gap remains outside those frameworks.
- Chat-template and malformed-output patterns are model-family-specific; a harness that works well for Qwen-class models may need real re-tuning for Llama- or Gemma-class ones, which is ongoing maintenance, not a one-time build.
