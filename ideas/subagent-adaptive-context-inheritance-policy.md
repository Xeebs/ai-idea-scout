# Context Dial: An Adaptive, Per-Task Context-Inheritance Policy Engine for Subagent Delegation

- **Status**: PROPOSED
- **Date**: 2026-12-22
- **Topic**: Context engineering & memory
- **Source**: research/2026-12-22-context-engineering-memory.md · P5
- **Maturity verdict**: PARTIAL — LangChain's `deepagents` ships only a fixed binary choice (full parent state vs. task-description-only), not a per-task adaptive decision mechanism. Open, unresolved Claude Code feature requests (`claudeissues.com` #9284 "Add context_isolation parameter to Task tool," #4908 "Scoped Context Passing for Subagents") explicitly ask for the middle ground the pattern describes and remain unimplemented. Academic framing (arXiv 2605.08460 "When Child Inherits," arXiv 2610.00041 "The Delegation Danger Band") diagnoses the problem but proposes no shipped mechanism. Real gap; closest prior art is a static two-mode toggle, not adaptive policy.
- **Format**: BOTH — the policy engine that intercepts dispatch and decides inheritance at runtime is infrastructure-shaped; drafting the inheritance scope for one specific delegation step is a separable one-shot judgment task.
- **Data Sources**: CONNECTED — hooks directly into the host framework's own subagent-dispatch mechanism (Claude Agent SDK's Task tool, LangGraph's `Send`/`Command` primitives, OpenAI Agents SDK handoffs) to read the parent agent's already-accumulated context/evidence structures and the subagent task description at the moment of dispatch. These dispatch APIs already exist and are mature; no adaptive policy layer sits on top of them today, which is the gap itself.

## The Gap
Every subagent framework surfaced in the last30days search implements exactly one fixed isolation policy — LangChain's docs describe subagents as always getting "a fresh window," fully stateless by default. Redis's engineering blog names the failure case directly: "a supervisor that traces an error and then delegates a fix... starting the worker in isolation would force it to rediscover its evidence," and calls isolation "an information design choice, not a magic quality multiplier." Two open, unresolved Claude Code feature requests ask for exactly this middle ground and remain unimplemented months later.

## The Project
A policy engine that sits in front of subagent dispatch and decides, per delegation call, how much of the parent's context to pass along: full isolation for independent parallel exploration, but a scoped slice of already-gathered evidence (files touched, errors diagnosed, decisions made) when the subtask is a direct continuation of work the parent already did. The classification step — continuation vs. independent — is the centerpiece, driven by cheap structural signals (shared file paths, recent tool-call overlap, explicit "fix the bug you just found" phrasing) rather than a blanket rule, with an inspectable rationale logged per decision so a human can audit why a given call got full, scoped, or zero inheritance.

Components: a dispatch-interception adapter per host framework (Claude Agent SDK Task tool hook, LangGraph middleware, OpenAI Agents SDK handoff wrapper); a lightweight classifier (rule-based plus LLM-adjudicated edge cases) deciding inheritance tier; a context-scoping serializer that extracts only the relevant evidence slice instead of the full parent transcript; an audit log of inheritance decisions and their rationale.

## Tangible Impact
**Population**: Engineering teams building multi-agent coding and ops pipelines on frameworks with isolated-by-default subagents — the same cohort already generating two published ideas in this index around the adjacent handoff-context problem (Handoff Envelope, Reconcile). Size proxy: LangChain's `deepagents` adoption plus the ≥2 open, unresolved Claude Code feature requests (#9284, #4908) asking for exactly this capability, both still unimplemented months after being filed.
**Mechanism**: Today a supervisor that diagnoses an error and delegates the fix either force-isolates the worker (which must rediscover the same evidence, burning tokens and sometimes missing it entirely) or inherits everything (blowing the worker's context budget on unrelated history for genuinely independent subtasks). A per-task adaptive policy means continuation work keeps its evidence and independent work stays cheap, instead of one fixed rule losing on one side every time.
**Measure**: (1) tokens/time spent on evidence rediscovery for continuation-type delegated subtasks, adaptive policy vs. full-isolation baseline. (2) context-budget overrun rate for independent-parallel subtasks under the adaptive policy, which should stay at or below the full-isolation baseline (no regression on the case the current default already handles well). (3) task success rate on a benchmark mixing continuation and independent delegated subtasks, adaptive policy vs. either fixed-mode baseline.

## Why Now
Two separate Claude Code feature requests asking for this exact middle ground remain open and unimplemented, and LangChain's own `deepagents` ships only the binary choice — the demand is documented and current, but nobody has shipped the adaptive layer, and subagent dispatch APIs mature enough to hook into (Claude Agent SDK, LangGraph, OpenAI Agents SDK) now exist across all three major agent-building stacks, making this buildable today rather than blocked on missing primitives.

## Skill Angle
Given a description of one delegation step — what the parent agent already knows and has done, and what it's asking the subagent to do — Claude classifies it as continuation or independent work and drafts the specific context payload to pass (full transcript slice, a scoped evidence summary, or task-description-only) with a one-line rationale. This is useful immediately as a design aid for anyone wiring up a supervisor-worker pipeline by hand, independent of whether the runtime policy engine is deployed.

## MVP Sketch
A middleware wrapping Claude Code's Task tool (or a generic supervisor loop) that classifies each delegation call via the rubric above and injects either a full context payload or a minimal task-description-only payload accordingly; validate against a small hand-built benchmark of 10–15 real coding delegation sequences (half continuation, half independent), measuring rediscovery cost and context-budget use against both fixed-mode baselines. 2–3 weeks for 1–2 people.

## Risks & Open Questions
- Claude Agent SDK or LangGraph could ship this as a native Task-tool parameter given the open feature requests already ask for it directly — the strongest already-solved risk.
- The continuation-vs-independent classification is itself a judgment call that can misfire: leaking parent context into a subtask meant to stay isolated, or failing to pass evidence a continuation task actually needed.
- No existing benchmark measures "rediscovery cost" — the MVP's own benchmark would need to be built from scratch and could itself be contested as unrepresentative.
- Overlaps conceptually with this index's "Reconcile" idea (post-hoc contradiction resolution between isolated subagents) but is distinct: this is a pre-dispatch policy decision, not an after-the-fact reconciliation layer — worth stating clearly to avoid the two being conflated during review.
