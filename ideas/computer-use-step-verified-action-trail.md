# Prove the Step: A Closed-Loop, Per-Step Verified Action Trail for Computer-Use Agents

- **Status**: PUBLISHED (promoted cycle 605: evidence density, 2 independent sources; published 2026-12-18)
- **Date**: 2026-12-18
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-18-agentic-ai-autonomous-agents.md · P5
- **Maturity verdict**: PARTIAL — Microsoft Copilot Studio's computer-use Transcript view ships a real, maintained per-step record (reasoning, screenshots, action types, coordinates, timestamps), but it is a visibility/logging feature, not a closed-loop check confirming the intended effect actually occurred in page/OS state. VerificAgent and a CUA traceability-framework paper address adjacent verification problems but are research-stage, not shipped.
- **Format**: BOTH
- **Data Sources**: CONNECTED — intercepts the computer-use agent's own action-dispatch loop: the screenshot or accessibility-tree snapshot immediately before and after each action, already captured by shipped computer-use frameworks (Claude's computer-use tool, OS-level accessibility APIs on Windows/macOS/Linux). These hook points are mature and already exposed; no new external connector is introduced, since this project's novelty is the closed-loop effect-verification layer on top of snapshots the framework already takes.

## The Gap
A LA Weekly piece on computer-use researcher Neel Somani states individual steps work with "reasonable consistency" but errors compound as steps chain, and that "the audit trail is often weak" — asking the agent what it did gets an unsatisfying answer. An April 2026 arXiv paper ("On the Reliability of Computer Use Agents," 2604.17849) reports Pass@10 near 78% while Pass^10 (consistency across repeated runs of the same task) is reportedly much worse, attributing the gap to stochastic decoding, environment noise, and ambiguous instructions. The cited practical workaround — inspecting network requests, then having a separate coding agent write a replay script — is a manual, bespoke hybrid, not a built-in general verification layer; Amazon's claimed 90%+ reliability is explicitly framed as achieved through a team's own bespoke structured-state practices, not an adoptable tool.

## The Project
A middleware layer that sits inside a computer-use agent's action loop: before an action, it records the relevant page/OS state (the target element's properties, the screen region, the accessibility-tree node); after the action fires, it re-reads that same state and checks it against the action's declared intended effect (a click should change focus or navigate; a form field entry should show the typed value; a file save should produce a new mtime) — not just "did the API call return 200," but "did the thing visibly change the way the agent expected." A mismatch is flagged at that exact step, before downstream steps compound on top of a false premise, rather than surfacing only as an unsatisfying post-hoc "what did you do" answer.

Components: a before/after state-snapshot capturer keyed to each action type; a per-action-type effect-check library (click, type, navigate, file-save, each with its own "what changed" definition); a step-level verified action trail that an operator or auditor can replay, showing exactly which steps were confirmed, which were flagged, and what the disagreement was; an escalation hook that halts the chain on a flagged step rather than letting errors compound silently.

## Tangible Impact
**Population**: engineering teams deploying browser- and desktop-automation computer-use agents for multi-step tasks (form-filling, data entry, cross-application workflows) — the same deployment class M3-Bench/AgentVista and the Pass@10/Pass^10 reliability paper target, and the same population Somani's cited critique says gets "an unsatisfying answer" when asking an agent what it actually did.
**Mechanism**: today, errors in a chained computer-use task are discovered only once a downstream step fails outright or a human manually audits a recording; a per-step closed-loop check catches the first point where the agent's belief about the world diverged from reality, at the moment it happens, converting a compounding multi-step failure into a single flagged, correctable step.
**Measure**: Pass^10 consistency rate on a standard computer-use benchmark task set, with vs. without the verification layer; number of steps into a chain before an error is caught, before vs. after adoption (target: at the step itself, not N steps downstream); operator time to diagnose a failed multi-step run using the verified action trail vs. the status quo "unsatisfying answer" baseline.

## Why Now
The Pass@10 vs. Pass^10 reliability gap was only measured and published this year (arXiv 2604.17849, April 2026), giving this project a quantified baseline to build against and improve on for the first time, and the underlying screenshot/accessibility-tree capture this relies on only became a standard, already-shipped feature of mainstream computer-use frameworks within the same window.

## Skill Angle
A companion "diagnose this failed run" skill: given a pasted action trail from a failed or suspicious multi-step computer-use run (the sequence of actions, before/after snapshots if captured), it identifies the earliest step where the recorded effect doesn't match the action's intended outcome, explains the likely cause (a misclick, a race condition, a stale element reference), and recommends the specific step to re-run or correct — a one-shot diagnostic distinct from the project's always-on runtime verification layer.

## MVP Sketch
2–4 weeks, 1–2 people: build the before/after snapshot capturer and effect-check library for 3 common action types (click, type, navigate) wrapped around one computer-use framework (Claude's computer-use tool), and a verified action trail viewer. Validating experiment: run a standard multi-step benchmark task set with deliberately injected failures (a stale element reference, a race condition) and measure whether the layer flags the correct step versus the baseline agent silently proceeding.

## Risks & Open Questions
- Distinct from this repo's existing `multimodal-agent-tool-call-grounding-verifier.md` ("Ground Truth, Twice"), which re-verifies a visual read *before* a tool call fires to catch misread images; this idea verifies *after* an action executes that its intended real-world effect actually occurred — a different failure mode (wrong input vs. unconfirmed output) at a different point in the loop.
- Defining "intended effect" per action type is inherently approximate — a click's success criteria differ across apps and UI frameworks, so the effect-check library will need ongoing expansion rather than a fixed, closed set.
- Added latency from a synchronous before/after check on every action could matter for latency-sensitive interactive agents; a sampling mode (verify every Nth step, or only high-consequence steps) may be needed as a tradeoff.
- A verification layer built on the agent's own perception (screenshots, accessibility tree) inherits any systematic blind spot in that perception — it catches disagreement between expectation and observation, not every possible failure mode.
