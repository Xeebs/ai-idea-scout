# Ground Truth, Twice: A Pre-Tool-Call Visual Grounding Verifier for Multimodal Agents

- **Status**: EXPLORING (promoted cycle 464: evidence density — independently raised across 3 separate sources, M3-Bench (arXiv 2511.17729), AgentVista (arXiv 2602.23166), and arXiv 2602.05671)
- **Date**: 2026-12-15
- **Topic**: Voice & multimodal agents
- **Source**: research/2026-12-15-voice-multimodal-agents.md · P2
- **Maturity verdict**: PARTIAL (gap-analyst: WebSearch surfaced only research-stage mitigations, not products — OpenVLHarness (arXiv 2610.26860, SAM 3-based grounding), Simple-VGC (ACL 2026, no confirmed code release), ToolScope (ACL 2026 Findings, adds a "Perceive" tool), and MM-ToolSandBox (an eval framework, not a fix). No maintained open-source library or shipped product addresses visual-grounding-caused tool-use failures directly.)
- **Format**: BOTH
- **Data Sources**: CONNECTED — intercepts the agent's own vision-to-tool-call pipeline (the image/frame the agent just perceived, plus the parameters it's about to pass to a tool) via the agent framework's existing multimodal tool-dispatch hook — e.g., Claude's computer-use action stream or an MCP tool-call interceptor. These hook points are mature and already exposed by shipped agent frameworks; no grounding-verification layer sits on them today, which is what this project builds. The companion skill is MANUAL — the user pastes a failed tool-call trace (the source image, the extracted parameters, and what the tool call actually did).

## The Gap
Three independent 2026 sources converge on the same failure mode: M3-Bench (arXiv 2511.17729) states that in real MCP tool-use trajectories, "multimodal tool invocation hinges on correctly interpreting the image before any tool can be parameterized"; AgentVista (arXiv 2602.23166) reports many agent failures "start with visual misidentification" and compound into unreliable multi-step tool use; a comparison of remote sighted assistance to multimodal voice agents (arXiv 2602.05671) concludes voice+vision agents lack the "environmentally occasioned vision-based actions" human assistants rely on. A getstream.io engineering post recommends shared turn-taking/tool-use/fallback rules across modalities but explicitly poses — without answering — "what happens when vision input arrives late or is missing." Every cited mitigation (OpenVLHarness, Simple-VGC, ToolScope) is academic and unshipped.

## The Project
A middleware gate that sits between a multimodal agent's "look at the image" step and its tool-call dispatch. Before a tool call whose arguments were derived from image content is allowed to fire, the gate runs a lightweight re-verification pass: crop-and-zoom to the specific region the extracted value came from, re-ask a targeted confirmation question against that crop, or cross-check the extracted value with a second, cheaper specialist pass (OCR or a dedicated grounding model). On disagreement between the first read and the re-check, the gate blocks the call and either retries with the corrected value or escalates to a clarifying question, logging exactly what the first pass misread. Ships as a wrapper around MCP tool dispatch and as a Claude-computer-use-compatible hook.

Components: a grounding-verification gate (confirm/re-check pass), a disagreement-triggered retry/escalate policy, a misgrounding decision log, and a benchmark adapted from M3-Bench/AgentVista failure trajectories measuring tool-call parameter accuracy with vs. without the gate.

## Tangible Impact
**Population**: engineering teams building computer-use, browser-use, and document-processing agents that combine image perception with tool-calling for consequential actions — reading a quantity or price off a screenshot before placing an order, clicking a UI element identified from a screen capture, extracting a field from a scanned document before submitting a form — the same deployment class M3-Bench and AgentVista's own benchmarks target, and the same action space already shipped to end users via Claude's and OpenAI's computer-use-class products.
**Mechanism**: today a misread image — a wrong digit, wrong label, wrong button — propagates silently into a tool call's parameters because nothing re-checks the visual read before acting; the gate catches the mismatch before the action executes, turning a silent wrong action into either a corrected one or a flagged one a human reviews.
**Measure**: tool-call parameter accuracy with vs. without the gate on a held-out set of real vision+tool-use trajectories adapted from M3-Bench/AgentVista; rate of consequential wrong-actions (wrong click, wrong extracted value) caught pre-execution vs. reaching execution; added per-tool-call latency from the verification pass, which must stay within the agent's existing turn budget.

## Why Now
Computer-use and browser-use agents moved from research demo to shipped product in 2026, and the academic record (M3-Bench, AgentVista, the remote-sighted-assistance comparison) now documents visual grounding — not reasoning — as the dominant tool-use failure mode. No cited mitigation has yet been packaged into something these shipped agents can drop in.

## Skill Angle
A one-shot diagnostic skill: given a pasted failed-tool-call trace (the source image, the parameters the agent extracted, and what the tool call actually did), the skill determines whether the failure traces to a misread image versus a downstream reasoning/planning failure, and recommends which specific re-check (crop-and-reconfirm, OCR cross-check, or a clarifying question) would have caught it — a one-time triage task distinct from the always-on runtime gate.

## MVP Sketch
Build the gate as a wrapper around a sample MCP tool-dispatch loop, implementing one re-check strategy (crop-and-reconfirm via a second cheap vision call) for a narrow task class — reading a quantity or price from a screenshot before calling an "add to cart" or "submit form" tool. Validate against ~30 real or constructed failure cases adapted from M3-Bench/AgentVista's documented misreading patterns, measuring parameter-accuracy improvement and added latency. Target: 3–4 weeks for one person.

## Risks & Open Questions
- The verification pass itself adds latency/cost that could outweigh its value for low-stakes tool calls — needs a severity-gating story (verify only consequential actions), not blanket re-checking of every call.
- If next-generation multimodal models substantially close the grounding gap natively (the open question getstream.io poses), this layer's value window could shrink — worth re-checking model-capability trendlines before a large build commitment.
- Academic mitigations (ToolScope's "Perceive" tool, Simple-VGC) solve overlapping sub-problems; this project should differentiate as the shipped, general-purpose wrapper rather than re-deriving their research from scratch.
- The underlying evidence is benchmark/research literature, not a practitioner complaint thread — real but less direct demand signal than a "has anyone built this" post; worth validating with practitioner interviews before committing beyond the MVP.
