# ToolBridge: A Sandboxed-Coding-Agent Tool-Routing Middleware for Open-Weight Omni Models

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-18-voice-multimodal-agents.md · P5
- **Maturity verdict**: PARTIAL (OmniGAIA, arXiv 2602.22897, reports Gemini-3-Pro at 62.5 Pass@1 vs. Qwen3-Omni at 13.3 on omni-modal agentic tool-use, with OmniGAIA's own training-recipe fix only reaching 20.8; a second, independent technique — "Sandboxed Coding Agents," arXiv 2606.00579 — reaches 43.3% on OmniGAIA with a 27B open model by routing tasks through a sandboxed coding-agent tool interface, more than double OmniGAIA's own fix, but still well short of proprietary ceilings; active, unresolved research area with real partial techniques, not a shipped solution)
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — reads an existing MCP tool catalog and a local/self-hosted open-weight model inference endpoint (e.g., vLLM or Ollama serving Qwen3-Omni) directly; both are mature, already-existing connector types. MANUAL (companion skill) — the user pastes a description of their model/tool setup plus example failure transcripts.

## The Gap
OmniGAIA isolates agentic tool-use specifically (not raw multimodal perception) and finds the open-weight-vs-proprietary gap there is sharper than expected: a ~4.7x difference (13.3 vs. 62.5 Pass@1), with the paper's own proposed training fix closing less than a third of it. A separate paper, "Sandboxed Coding Agents," found a bigger lever than training at all — routing omni agentic tasks through a sandboxed coding-agent tool interface instead of native omni tool-calling lifts a 27B open model to 43.3%, more than double OmniGAIA's own fix. TOBench independently confirms the underlying gap is real even for proprietary models (Claude Opus 4.6 at 32.0% vs. 94.0% human). Nothing in the corpus packages the Sandboxed-Coding-Agents technique as something a team can just install.

## The Project
ToolBridge is an open-source middleware/SDK that sits between an open-weight omni model and its MCP tool catalog and implements the Code-X pattern as a drop-in layer: instead of letting the omni model emit native multimodal tool calls directly (where it badly underperforms), it routes agentic subtasks through a sandboxed coding-agent interface — the model writes and executes code against a sandbox to invoke tools — which the paper shows is the strongest lever found so far for closing the gap. Components: (1) an adapter turning MCP tool definitions into callable code bindings inside a sandbox, (2) a routing layer deciding which subtasks go through the sandboxed-code path vs. direct native tool-calling, (3) a result-injection step feeding sandbox output back into the omni model's multimodal context, (4) a benchmark mode scoring a team's own tasks against OmniGAIA/TOBench-style metrics before and after adoption.

## Tangible Impact
**Population**: engineering teams deploying open-weight omni/multimodal models for agentic tool-use because of data-sovereignty, cost, or on-prem constraints that rule out proprietary APIs — regulated-industry teams (healthcare imaging triage assistants, defense/government deployments, EU-data-residency-bound companies) and cost-sensitive startups running local inference, who today either eat the ~4.7x accuracy gap or are blocked from agentic multimodal tasks on open weights entirely.
**Mechanism**: ToolBridge productizes a published, reproducible technique — shown in the Code-X paper to roughly double OmniGAIA's own best fix — into installable middleware, so a team gets most of the way to closing the gap without retraining or reproducing the research paper's method themselves, while staying on open-weight, self-hosted deployment.
**Measure**: Pass@1 on OmniGAIA/TOBench-style held-out tasks before vs. after adopting ToolBridge on a team's own open-weight model; task success rate on the team's real production tool-use workload before/after; latency/cost overhead the sandboxing layer adds, to confirm the accuracy gain isn't erased by unusable latency.

## Why Now
Both OmniGAIA and the Sandboxed Coding Agents paper are recent, well-specified published results showing the single largest known lever for this gap is an implementable routing pattern, not a training-time fix requiring new model weights — meaning it is buildable as middleware today by wrapping a published, reproducible technique, not a bet on future model capability.

## Skill Angle
A companion skill, "omni tool-use gap triage," takes a description of a team's current open-weight omni setup and tool catalog (model name, the specific agentic tasks it's failing at, example failure transcripts pasted in) and produces a scoped recommendation of which subtasks are good candidates for sandboxed-coding-agent routing vs. which are genuinely perception-only and won't benefit, plus a sketch of the needed code-binding layer — a one-shot design task useful before a team commits to standing up the full middleware.

## MVP Sketch
Reproduce the Code-X paper's method against one open-weight omni model (Qwen3-Omni) and 2-3 MCP tools wrapped as code bindings; measure Pass@1 on a subset of OmniGAIA's public task set before and after. The single experiment: does the reproduction get meaningfully closer to the paper's reported 43.3% than the model's native baseline (13.3%) using a new tool catalog, not just the paper's original setup — i.e., does the technique generalize, or only replicate inside its own benchmark.

## Risks & Open Questions
- The Code-X result comes from one paper; it may not replicate cleanly outside its original benchmark/tool setup, and this idea's core bet rests on that result generalizing.
- Sandboxed code execution adds real latency and infrastructure complexity (a sandbox runtime that must stay up), which could erase the accuracy gain's practical value for latency-sensitive agentic tasks.
- If a near-future open-weight omni release closes most of the gap natively through training, this middleware's value shrinks fast — worth tracking upcoming open-weight releases before over-investing.
- Not every agentic multimodal failure is a tool-use-routing problem; some of OmniGAIA's measured gap may be genuine perception/reasoning deficit that no routing trick fixes, risking an MVP that only helps a subset of real failures.
