# Exit Receipt: A Process-Exit-Based Completion Protocol for Delegated Subagents

- **Status**: PUBLISHED
- **Date**: 2026-12-14
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-14-multi-agent-architectures.md · P5
- **Maturity verdict**: PARTIAL — WebSearch found this is a widely-hit, actively-discussed gap: multiple distinct Claude Code issue reports (claudeissues.com #54820 "subagent liveness/heartbeat... die silently with no signal", #73372 "terminated mid-task is reported to parent as completed", #92410 silent deadlock, #61994 repeated completion-status events), two dev.to posts on the same problem, and point solutions (`AgentWorkforce/factory` PR #72 adding roster-based exit synthesis; OpenClaw's docs describing a partial receipts/replay-block system) — plus two competing unmerged PRs (`fullsend-ai/epic-creator#130` and `#89`) attacking the same completion-detection gap in the same repo. These are real but partial/competing point fixes, not a settled cross-framework standard.
- **Format**: BOTH
- **Data Sources**: CONNECTED — reads the orchestrating host's own process-lifecycle signals: for Claude Code specifically, the existing `SubagentStop` hook and the subprocess/session exit code; for other frameworks (LangGraph, CrewAI, AutoGen/AG2), the equivalent subprocess/thread exit status each already exposes. A mature hook exists today within Claude Code; a cross-framework normalization layer on top of each runtime's own exit signal would need to be built as part of this idea — no existing library unifies them.

## The Gap
GitHub PR `fullsend-ai/epic-creator#130`, "fix(#85): wave completion by agent process exit (SubagentStop receipts + timeout) — competes with #89" (2026-12-10), is one of two competing, unmerged PRs in the same repo attacking the identical problem: a parent orchestrator currently infers a delegated subagent "wave" finished from output artifacts appearing on disk, which is wrong whenever a subagent dies silently, deadlocks, or gets killed mid-task and the parent still treats it as complete. Four separately filed Claude Code issue reports describe the same failure independently, and this very pipeline's own operating history (per its maintenance log) has repeatedly hit the identical failure mode — a track subagent backgrounds a phase and then stops, silently, with the orchestrator having no definitive signal that it actually finished or died.

## The Project
A small library that any agent orchestrator wires in at the delegation boundary: instead of polling for an expected output artifact to infer "done," it registers a process-exit receipt (the subagent's real exit code, or a `SubagentStop`-style hook where the host provides one) plus a declared per-task timeout, and only reports completion once one of those two unambiguous signals fires. A subagent that dies without emitting an exit receipt and without the artifact appearing is reported as `UNKNOWN/DEAD`, not silently treated as done — forcing the orchestrator to retry, escalate, or fail loudly instead of building on a phantom success.

Components: an exit-receipt listener (host-hook-based where available, process/subprocess exit-code-based as the generic fallback); a per-task timeout-and-retry policy; a normalized three-state completion result (`DONE` / `TIMED_OUT` / `DIED_NO_RECEIPT`) any orchestrator can branch on; a thin adapter per supported host (Claude Code first, given the mature `SubagentStop` hook already available there).

## Tangible Impact
**Population**: Teams building multi-stage agent-delegation pipelines on Claude Code, Codex-style CLI harnesses, and comparable coding-agent orchestrators — evidenced by at least four independently filed issue reports (claudeissues.com #54820, #73372, #92410, #61994) plus two competing unmerged PRs in a single repo attacking this exact gap within the same month.
**Mechanism**: Replaces inferring completion from an output artifact — which can look identical whether the subagent genuinely finished or died partway through producing it — with a definitive process-exit-or-timeout signal, so an orchestrator never silently builds subsequent steps on a subagent that actually died, hung, or was killed mid-task.
**Measure**: (1) false-completion rate — percentage of subagent runs falsely reported `DONE` versus a ground-truth harness that deliberately kills processes mid-task at known points; (2) mean time-to-detect a genuinely hung/dead subagent versus relying on an eventual outer wall-clock timeout alone; (3) count of downstream-corruption incidents (a later step built on a phantom "done") in a before/after pilot on a real multi-stage pipeline.

## Why Now
Claude Code's `SubagentStop` hook and similar lifecycle hooks in other 2026 agent harnesses are new enough that no library has yet wrapped them into a reusable completion protocol — the raw signal exists today in a way it didn't when teams started hand-rolling artifact-polling as the only option, which is exactly why two competing unmerged PRs are racing to solve it in the same repo right now.

## Skill Angle
Given a pasted transcript/log excerpt from a subagent run that behaved oddly (timestamps, tool calls, the point where the parent treated it as "done"), diagnose whether the available evidence is consistent with a genuine completion, a silent death before completion, or a timeout the parent never noticed, and state which of the three applies with the specific evidence lines that support the call — useful immediately for diagnosing a past incident before any instrumentation library is installed.

## MVP Sketch
Wrap Claude Code's `SubagentStop` hook plus a declared per-task timeout into a three-state result library; instrument a real multi-wave pipeline (this repo's own orchestrator is a candidate test subject) and deliberately kill subagents at 10 different points mid-task. Experiment: compare the false-completion rate of artifact-polling alone versus the exit-receipt-plus-timeout protocol on the same 10 injected failures. 2–3 weeks, 1–2 people.

## Risks & Open Questions
- Claude Code or a competing host could ship a built-in completion guarantee directly, making a third-party wrapper redundant — worth checking the two competing unmerged PRs' intended resolution before committing to a separate library.
- Exit-code/hook semantics differ enough across hosts (Claude Code, Codex, raw subprocess frameworks) that the "normalized three-state result" may need a bespoke adapter per host rather than one universal hook.
- A subagent that hangs without ever exiting (true deadlock, not death) still needs the timeout half of the protocol to do the real work — the exit-receipt half alone doesn't solve that failure mode.
- If the artifact itself is cheap and reliable to verify (e.g., a checksum or schema check), some teams may reasonably prefer hardening artifact verification over adopting a new completion protocol.
