# Small Harness: A Consolidated Tool-Call-Robust Coding-Agent Harness for Small/Local LLMs

Run a coding agent against an 8B-35B local model and you'll find the harness was never built for it. Frontier-model agent loops assume clean JSON tool calls and stable output quality for the whole session — assumptions that quietly fall apart on a weak local model, and the fix for that mismatch is currently being invented from scratch, separately, by at least five different people.

## The Gap

In the last 30 days, at least five independent single-maintainer projects have each built their own slice of the same fix: a forgiving tool-call parser, local-provider-tuned prompting, or a quant-drift guardrail for coding agents running on weak local models. The seed signal was Harny, a small Show HN project (4 points) building a VSCodium/VS Code agent tuned for small/local LLMs — modest traction on its own, but a broader search turned up the pattern repeating everywhere: two unrelated `smallcode` forks (`giveen/smallcode` and `Zireael/smallcode`) each independently writing a multi-format tool-call parser for 8B-35B models, `itayinbarr/little-coder` doing the same tuning on top of the `pi` framework, and `jukefr/itsy` building guardrails specifically for 4-bit quantization drift.

None of these five projects shares code with any of the others. None has meaningful adoption. And none is solving the whole problem — each has grabbed one corner of it: better parsing, or better prompting, or drift detection, but not all three together. That's the shape of a gap that's genuinely open rather than saturated: real, validated demand (five people independently felt the pain enough to build something), but fragmented, low-adoption execution with nobody consolidating it.

## The Project

The idea is a single, well-tested coding-agent harness purpose-built for the failure modes small and local models actually exhibit — not a frontier-model harness ported over and hoped to work. Three components, each generalizing what one or more of the five seed projects already proved out in miniature:

A **forgiving multi-format tool-call parser** that handles the chat-template quirks and malformed-JSON variations small models actually produce — the exact problem both `smallcode` forks attacked separately, here built once instead of twice. A **quant-drift guardrail** that watches for mid-session degradation in a model's output quality (echoing `itsy`'s narrower attempt) and triggers a retry or a prompt-simplification fallback instead of silently letting a degraded response get acted on. And a **local-provider-tuned prompting layer** that compensates for the reasoning gaps smaller models actually have in tool selection and multi-step planning — rather than assuming the system prompt that works for a frontier model will transfer unchanged.

It's worth being precise about where this sits relative to other work already in this pipeline: it's deliberately upstream of, not a replacement for, a diagnostic tool like a tool-call failure classifier. A failure classifier explains why a tool call already broke, after the fact. This harness exists to stop the broken call from reaching the agent loop in the first place — catching malformed output and degradation before either gets acted on, not analyzing the wreckage afterward.

## Tangible Impact

**Population**: indie and small-team developers building coding agents that run against small/local models (8B-35B parameter range) on consumer hardware — the same r/LocalLLaMA/r/LocalLLM-adjacent builder community whose five independent, low-adoption attempts (Harny, two `smallcode` forks, `little-coder`, `itsy`) are the direct evidence for this gap — plus the end users of those agents, whose task-completion rate depends on whether a malformed tool call or a mid-session quant-drift degradation silently corrupts a run instead of being caught.
**Mechanism**: a developer adopts one maintained, tested harness instead of writing their own forgiving parser and guardrail logic from scratch (or inheriting a frontier-model harness that doesn't compensate for small-model weaknesses at all); end users get fewer silently-corrupted agent runs because malformed tool calls get parsed through instead of crashing the loop, and degraded mid-session output gets caught instead of acted on.
**Measure**: (1) successful-parse rate on a labeled corpus of real malformed tool-call outputs collected from the five cited projects' own issue trackers, harness vs. a vanilla frontier-model-style parser; (2) task-completion rate on a standard small-model coding-agent benchmark (e.g. a subset of SWE-bench-style tasks run against an 8B-35B model) with and without the harness; (3) adoption — forks/integrations by the five seed projects or comparable new entrants within 6 months.

## Try It

No skill version exists for this one — the gap-analyst called it correctly as a **Format: PROJECT**. The value here is a persistent runtime harness: parsing middleware and retry/guardrail state that has to live across an actual running agent session, not a one-shot judgment a prompt could deliver on its own. If you're one of the five builders cited above (or about to become a sixth), the MVP sketch in the idea file is the place to start: a middleware layer between an existing agent framework and an Ollama/llama.cpp endpoint, built against the real malformed-output corpus those projects' own issue trackers already contain.

Worth sitting with the honest risk here too: each of the five cited projects already ships something that works, narrowly, for its own maintainer. A consolidated harness only earns its keep if it's meaningfully easier to adopt than each team's existing code — otherwise there's no reason for any of them to switch. And a forgiving parser cuts both ways: too forgiving, and it risks quietly accepting a tool call that's syntactically salvageable but actually wrong, which is exactly the failure mode the whole project exists to prevent.

---

Surfaced from `research/2026-12-13-small-local-models.md`, pattern `P5` — recurrence confirmed independently as `P3` of `research/2026-12-16-small-and-local-models.md`.
