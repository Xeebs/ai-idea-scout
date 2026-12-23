# Premise Audit: A Claim-Grounding Challenge Layer for Agent-to-Agent Handoffs

- **Status**: PUBLISHED (promoted cycle 637: recurrence — same confident-error-propagation-with-no-verification-gate gap (P7) surfaced independently in research/2026-12-23-multi-agent-architectures.md, a second cycle naming the same gap; published cycle 638)
- **Date**: 2026-12-23
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-23-agentic-ai-autonomous-agents.md · P2
- **Maturity verdict**: PARTIAL — GitHub search found handoff-contract tools checking procedural compliance only (`rogerchappel/agent-handoff-contract-skill`, 1 star, validates ownership/approvals/blockers/evidence; `VIKRAM-1318/agent-handoff-contract-kit`, 1 star, sold as a $19 Agensi skill with a "machine-checkable validator"), and WebSearch found blog-level proposals (Fiddler's handoff-confidence tracing, a dev.to per-handoff "context-utilization" check, explicit provenance tagging of constraint source) plus trace-study analyses (a Pisama review of 7,000+ traces for silent-failure modes, and the MAST taxonomy's 1,642-trace study finding inter-agent misalignment at 32.3% of failures) — but none implements actual detection of a confidently-wrong handoff silently accepted as true. Narrow + unevaluated → PARTIAL, not OPEN.
- **Format**: BOTH — the always-on runtime audit is PROJECT-shaped (it must intercept every live handoff), but auditing one already-captured handoff transcript is a one-shot judgment task.
- **Data Sources**: BOTH apply differently by half — the **project** is CONNECTED: it intercepts the host orchestration framework's own handoff/state object (LangGraph graph state, CrewAI `Task` context) via the framework's existing Python API, mature today for LangGraph specifically — no new external API required. The **skill** is MANUAL: the user pastes the upstream agent's full output verbatim plus the downstream agent's consuming prompt/system message verbatim.

## The Gap
A devgenius post ("what breaks when you run AI agents in production") names a confidently-wrong handoff silently accepted as true as the failure Reddit threads keep circling back to; Splunk's "7 common multi-agent failure types" documents it as a named class; a DEV Community "fleet of agents in production" post discusses architecture meant to "keep them honest" specifically to counter it. Existing handoff tooling (the two GitHub repos above) checks that a handoff is procedurally complete — ownership, approvals, evidence fields present — but never checks whether the content those fields point to is actually grounded. A run with a wrong premise accepted downstream still logs as a clean success.

## The Project
A "handoff skeptic" layer, distinct from this index's existing structural handoff tools (which diff for dropped data or validate schema compliance): it requires each claim an upstream agent passes downstream to carry a claim/evidence-pointer/confidence tag, then audits at the handoff boundary whether the claim is traceable to an actual tool output, document, or explicit low-confidence flag — versus the agent's own unhedged inference dressed as settled fact. Untraceable, unhedged claims the downstream agent is about to treat as ground truth get flagged for either an automatic spot-check call to a differently-prompted verifier or a human review queue, turning the "nothing pages anyone" symptom into a visible event at the exact moment it would otherwise propagate silently.

Components: claim-tagging schema (claim text / evidence-pointer / confidence); the premise-audit middleware intercepting each handoff; a rules-based ungrounded-claim detector (no citation + no hedge language); an escalation path (auto spot-check vs. human review).

## Tangible Impact
**Population**: Engineering teams running sequential multi-agent production pipelines with more than one hop (research-agent → writer-agent, extraction-agent → decision-agent) — the population the MAST taxonomy's 1,642-trace study measured losing 32.3% of failures to inter-agent misalignment, and the population a separate Pisama analysis of 7,000+ traces found littered with silent-failure modes.
**Mechanism**: Today a downstream agent has no way to distinguish a grounded upstream claim from a confident inference dressed as fact, and the only shipped tooling checks procedural completeness, not truthiness — so a wrong premise still logs as a clean run. Forcing claim/evidence/confidence tags to be visible at the handoff boundary converts a silent compounding error into a flagged, reviewable event before it propagates further downstream.
**Measure**: (1) Ungrounded-claim catch rate on a seeded benchmark — the percentage of deliberately-inserted wrong-but-confident claims the audit layer flags before they reach the final output. (2) Reduction in "clean-looking but wrong" final outputs in a pilot pipeline vs. a no-audit baseline run. (3) False-flag rate on legitimately-grounded claims, to keep the layer from becoming noise nobody triages.

## Why Now
In the last 30 days, three independent sources (devgenius, Splunk, DEV Community) converged on naming this exact failure class, and the MAST/Pisama trace studies gave the first evidenced base rate — turning "feels common" into a number worth building against, right as teams scale past the 2-3 agent hops where this starts compounding instead of vanishing.

## Skill Angle
Hand the skill a logged handoff — the upstream agent's full output plus the downstream agent's prompt/system message that consumes it — and it flags every claim the downstream prompt treats as settled fact but that has no traceable citation back to a tool call, document, or explicit confidence tag, with a suggested one-line challenge question per flagged claim. This differs from the project: the skill is a one-off audit of a single captured transcript a developer pastes in; the project is the always-on runtime layer auditing every handoff in a live pipeline.

## MVP Sketch
Scope to one framework adapter (LangGraph), a fixed claim-tagging schema, and a rules-based ungrounded-claim detector. Seed 10-15 handoffs mixing deliberately-inserted wrong-but-confident claims with genuinely grounded ones, and measure catch rate vs. false-flag rate. If catch rate doesn't meaningfully beat "just read the transcript yourself," narrow to the skill-only audit tool and drop the runtime middleware. 2-3 weeks, 1-2 people.

## Risks & Open Questions
- Hedge-language heuristics are brittle — a confidently-wrong claim phrased with hedges ("likely X") could slip past a naive detector; the MVP's catch-rate experiment must test this directly.
- Requiring upstream agents to emit claim/evidence/confidence tags is itself an adoption cost — teams may resist instrumenting prompts just for this.
- The existing handoff-contract tools could extend into content-truthiness checking and absorb this niche.
- The MAST/Pisama figures describe inter-agent misalignment broadly, not specifically "silently accepted wrong premise" — the true incidence of this exact subtype is unverified and could be smaller than the headline numbers suggest.
