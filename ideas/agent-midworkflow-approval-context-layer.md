# Decision Pause: A Context-Rich Mid-Workflow Approval Layer for Agents

- **Status**: EXPLORING (promoted 2026-12-16 cycle 480: evidence density — ≥2 independent threads)
- **Date**: 2026-12-16
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-16-agentic-ai-autonomous-agents.md · P2
- **Maturity verdict**: PARTIAL — the pause/resume plumbing (LangGraph's `interrupt()` + checkpointer, Oracle Locus's `interrupt_before`, Cloudflare Agents' durable-workflow wait) is mature and widely shipped, but none of it surfaces evidence, risk level, named alternatives, or a rollback path at the pause point; AutoGen's UserProxy has no suspension at all and OpenAI's Agents SDK exposes only a bare needs-approval interrupt.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads the agent framework's own live run state at the pause point (LangGraph checkpointer state, Oracle Locus `interrupt()` payload, or an OTel span trail already being emitted) to auto-assemble the evidence and alternatives shown to the approver; the one MANUAL input is a per-tool rollback-action mapping the team supplies once for tools that have no automatic undo (e.g., "refund = POST /refunds/{id}/reverse").

## The Gap
A DEV Community post on human-in-the-loop patterns names the harder, unsolved problem as interrupting a *multi-step* workflow mid-execution — not gating one discrete action — while a Gravitee piece on approval UX calls for exposing a diff when an agent revises a request. Another DEV post warns that without evidence, risk level, named alternatives, and a rollback path, the human approving a pause "becomes a rubber stamp with anxiety." The resume mechanism is solved; what gets shown to the person who has to decide is not.

## The Project
A middleware layer that sits on top of an existing interrupt/checkpointer primitive (LangGraph, Oracle Locus, Cloudflare Agents) and, the instant a workflow pauses for approval, assembles a structured decision packet from data the framework already has: the triggering evidence (the preceding trace steps and tool outputs that led here), a computed risk level (reusing an ambiguity/reversibility/blast-radius scorer rather than re-deriving one), the alternatives the agent considered and rejected, and — critically — what rollback looks like if this is approved and turns out wrong. The approver sees one packet, not a bare action string, and the framework's own resume call fires once they decide. Core components: a pause-event adapter per supported framework, a risk/evidence assembler, a rollback-mapping registry, and a thin approval UI (web or Slack) that renders the packet.

## Tangible Impact
**Population**: Operations, compliance, and finance staff at companies running production multi-step agent workflows with a human-approval gate — per LangChain's own 2026 practitioner survey, a majority of production LangGraph deployments now include at least one HITL interrupt step. These are the people who, dozens of times a day, see a bare "agent wants to: transfer $4,200" and must decide with no context beyond that string.
**Mechanism**: Replacing a bare action string with evidence + risk + alternatives + rollback at the exact pause point turns an uninformed rubber-stamp click into an actually-informed decision, and gives the approver a documented undo path the moment something goes wrong instead of scrambling to invent one after approving blind.
**Measure**: (1) median time-to-decision at a pause point, (2) rate of "approve without expanding the evidence panel" (a proxy for rubber-stamping) before vs. after adoption, (3) post-approval incident rate — how often an approved action still produces a bad outcome specifically traceable to missing context at decision time.

## Why Now
LangGraph's `interrupt()`/checkpointer, Oracle Locus, and Cloudflare Agents' durable-workflow wait all shipped and matured in 2026, giving every major agent framework a standard pause/resume primitive for the first time — this project only needs to build the context layer on top, not reinvent durable interruption itself.

## MVP Sketch
Scope: one framework integration (LangGraph, the most widely adopted) plus a Slack-based approval UI. Stack: a Python middleware package that hooks LangGraph's `interrupt()` call, pulls the last N trace spans and tool outputs from the existing checkpointer state, scores risk with a simple reversibility/blast-radius heuristic, and posts a formatted Slack message with Approve/Reject/Request-Alternative buttons. The validating experiment: run a seeded set of ambiguous/risky workflow pauses past a small group of real approvers with and without the context packet, and measure decision time and self-reported confidence. Buildable by 1-2 people in 3-4 weeks.

## Risks & Open Questions
- Auto-assembled "risk level" could be wrong or overconfident, training approvers to trust a score that's really just a heuristic — needs an explicit low-confidence state, not a false precision number.
- Rollback-path accuracy depends entirely on the registry a team fills in; an unmapped tool silently degrades to "no rollback known," which must be loud, not quiet.
- The strongest reason this might already be solved: some enterprise agent platforms (Salesforce Agentforce, ServiceNow) may have proprietary approval-context UX inside their own walled gardens that a framework-level search wouldn't surface — worth one more targeted check before committing resources.
- Risk of becoming "yet another approval dashboard" if the evidence/alternatives assembly logic isn't genuinely better than what a well-instrumented trace viewer already shows a motivated approver who clicks through.
