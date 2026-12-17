# Swap Proof: A Model-Agnostic Local Agent Runtime Abstraction Layer

- **Status**: PROPOSED
- **Date**: 2026-12-17
- **Topic**: Small & local models
- **Source**: research/2026-12-17-small-local-models.md · P7
- **Maturity verdict**: PARTIAL — purpledoubled's two dev.to posts frame the gap but are single-author blog-stage work; GitHub search beyond them found real but fragmented single-author/beta attempts (`Design-Arena/agent-runner`, `Contexter/LocalAgent`, `mz24cn/agents`, `contenox/runtime`, LM-Kit's C# SDK), none a widely-adopted standard abstraction layer — each is narrow or pre-1.0.
- **Format**: PROJECT — the value is a persistent compatibility layer sitting inside a running agent's tool-dispatch loop (per-model adapters, capability negotiation), not a one-shot judgment a prompt alone can deliver.
- **Data Sources**: CONNECTED — wraps the user's already-running local inference endpoints (Ollama, llama.cpp's `server`, or vLLM's OpenAI-compatible API, all mature and widely adopted) to detect each model's native tool-calling format, chat template, and capability profile at connection time; no manual export, no third-party data platform involved.

## The Gap

A dev.to post, "Your local AI agent shouldn't care which model you run," and its companion, "Making local LLMs use tools even when they weren't designed for it," argue that swapping a local agent from one model to another — different size, different tool-calling convention — routinely breaks the agent's tool integrations, because today's agent code is written against one specific model's quirks rather than against a stable abstraction. Beyond the original author's two posts, a broader search found real engineering attempts at exactly this (`agent-runner`, `LocalAgent`, `mz24cn/agents`, `contenox/runtime`, LM-Kit's SDK) — confirming the demand is genuine — but every one is narrow, single-author, or pre-1.0, and none has become the adopted standard the ecosystem converges on.

## The Project

A compatibility layer that sits between an agent's tool-dispatch logic and whichever local model is currently serving requests, abstracting away three things that differ model-to-model: the native tool-calling format (OpenAI-style function-calling JSON vs. Hermes-style XML-tagged prompting vs. no native support at all), the chat template's quirks (including known per-family bugs, like a template rendering a tool-call example with literal doubled braces that a small model then copies verbatim), and a declared capability profile (does this model reliably handle parallel tool calls, nested JSON arguments, long tool catalogs) that the agent's own routing logic can query instead of assuming. Swapping the backing model becomes a one-line config change instead of a rewrite of the agent's tool-handling code.

Core components: a model-capability probe that runs once per new model/quant and records its native tool-calling mode and known template issues; a format-translation adapter (native function-calling first, falling back to a structured-prompting mode with a repair step for models with no native support); a capability-profile registry an agent's own planning logic can consult before deciding how many tools to expose or whether to attempt parallel calls; and a regression test harness that replays a fixed set of tool-call scenarios against any newly added model to catch compatibility breaks before a swap ships.

## Tangible Impact

**Population**: Developers building local-first agent applications — coding assistants, home-lab automation, personal data tools — who want to swap between local open-weight models (for cost, capability, or licensing reasons) without rewriting their agent's tool-integration code each time; the same cost- and privacy-driven r/LocalLLaMA/r/LocalLLM builder community (480k+ members) cited across this pipeline's other small-model ideas, specifically the subset maintaining more than one model configuration for the same agent.
**Mechanism**: Today, an agent's tool-dispatch code is implicitly written against one model's tool-calling behavior; trying a different model — to cut cost, try a newer release, or route around a licensing change — means re-testing and often rewriting the integration from scratch, which is exactly the friction the fragmented single-author attempts (agent-runner, LocalAgent, mz24cn/agents) are independently trying to remove. A maintained abstraction layer collapses that rewrite into a config swap plus an automated regression check.
**Measure**: (1) number of local model swaps a developer can perform with zero tool-integration code changes, on a fixed agent and a fixed tool catalog, across at least three model families (e.g., Qwen, Llama, Hermes-tuned); (2) regression-harness catch rate for known per-family template/parsing issues (reproducing the digest's cited doubled-brace Qwen bug and comparable issues in other families) before a swap ships, vs. discovering them live; (3) adoption — stars/forks/integrations relative to the existing fragmented attempts' current baselines within 6 months.

## Why Now

Local model releases now arrive fast enough, and differ enough in tool-calling convention, that model-swapping has become a routine (not occasional) operation for cost-conscious local-agent builders — exactly the moment several independent single-author projects converged on patching pieces of this same gap within the same window, with no one yet consolidating it into a maintained standard.

## MVP Sketch

3–4 weeks, 1–2 people: a Python middleware library implementing the capability probe and format-translation adapter first for two model families (an OpenAI-function-calling-native model and a Hermes-style XML-tagged model served via Ollama), plus a regression harness seeded with the digest's cited known template bugs and a handful of synthetic tool-call scenarios. Validating experiment: take one working agent (a simple file-edit-and-test-run coding assistant) built against model A, swap its backing model to model B through the abstraction layer alone, and confirm all tool calls still dispatch correctly with no changes to the agent's own code — then repeat the swap without the layer to measure how much breaks.

## Risks & Open Questions

- The strongest reason this might already be solved: if Ollama, llama.cpp, or vLLM themselves ship a converged tool-calling compatibility standard across model families, this project narrows to the capability-registry piece those servers don't cover.
- This is distinct from `cross-model-swap-persistent-context-cache.md` in this index, which caches compacted conversation state across a swap for cost/latency reasons — that project assumes tool calls already dispatch correctly post-swap; this one is what makes that assumption true in the first place. Worth keeping the boundary explicit so the two aren't built as a mushy combined platform.
- Capability probing and template-bug detection are inherently per-model-family and need ongoing maintenance as new model releases ship — this is a continuous-maintenance commitment, not a one-time build.
- A translation layer that silently "fixes" a model's malformed tool call risks masking a genuine model-capability gap as a compatibility bug; the capability-profile registry needs to clearly distinguish "this model's output was fixable" from "this model just can't do this reliably," or users will over-trust a weaker model.
