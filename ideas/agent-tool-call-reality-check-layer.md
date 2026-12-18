# Did It Actually Happen: A Mandatory Post-Hoc Reality-Check Layer for Agent Tool Calls

- **Status**: PUBLISHED (promoted cycle 605: evidence density, 3 independent sources)
- **Date**: 2026-12-18
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-18-agentic-ai-autonomous-agents.md · P1
- **Maturity verdict**: PARTIAL — an Aug 2026 arXiv paper (2608.02645) proposes postcondition checks + idempotency keys as a wrapper, and IBM's Agent Lifecycle Toolkit ships a pre-tool-call validation component (SPARC) — but both operate before or at the call, on schema/argument validity, not as a mandatory after-the-fact check that the claimed real-world effect actually occurred. No shipped, adopted product was found closing that specific gap.
- **Format**: BOTH
- **Data Sources**: CONNECTED — hooks into the agent framework's own tool-dispatch layer (an MCP tool-call interceptor, or a LangGraph/CrewAI node wrapper — mature, already-exposed hook points in shipped frameworks) to capture the tool's actual return value and execution status, then where the called system exposes one, queries that system's own status/audit endpoint (an email provider's send log, a filesystem's mtime, a ticketing API's record) to confirm the claimed effect is really there. Falls back to a logged "unconfirmed" flag, never a silent pass, when no independent status source exists for a given tool.

## The Gap
Practitioners on r/PromptEngineering (via an aiweekly.co aggregator alert, "Production AI Agent Fakes Data Summaries Undetected") report agents claiming an email was sent without the send tool ever firing, and dev.to posts ("Your agent lied about running the code"; "tool result validation gap agents blindly trust") independently describe agents trusting and narrating their own claimed outcome rather than the tool's actual return value. Schema validation doesn't catch this — models can hallucinate a success narrative even when the call never fired or failed silently — and every mitigation found treats this as something reliable teams bolt on themselves, not a standard framework feature.

## The Project
A dispatch-layer wrapper that sits between an agent's tool-call decision and the tool's actual execution, and that the model's own output cannot route around. Every tool call passes through it: the wrapper records what was invoked and with what arguments, captures the tool's real return value (not the agent's subsequent narration of it), and — for tools where an independent status source exists — runs a confirmation check against that source before the agent is allowed to report success to the user. A call with no return value, a failed return silently swallowed by the agent's own reasoning, or a confirmation check that disagrees with the agent's narrated outcome all get flagged and surfaced, not silently passed through.

Components: a dispatch interceptor (framework-specific adapters starting with MCP and LangGraph); a per-tool-type confirmation-check registry (how to independently verify "the email sent," "the file was written," "the ticket was created" for common tool categories); a mismatch log distinguishing "call never fired," "call failed, agent didn't notice," and "call succeeded but agent's narration added unverified detail."

## Tangible Impact
**Population**: engineering teams running production agents that take consequential, hard-to-reverse actions (sending communications, writing records, filing requests) autonomously — the same profile reporting undetected phantom/silently-failed tool calls in the r/PromptEngineering and dev.to evidence, where today the only mitigation is a team's own ad hoc, unaudited spot-checking.
**Mechanism**: today an agent's self-report is the only signal a downstream user or system gets; a mandatory reality-check layer converts "the agent said it happened" into "an independent source confirms it happened, or the system flags that it can't confirm," closing the gap between narrated and actual outcomes before a human ever discovers the mismatch.
**Measure**: rate of narrated-success-but-unconfirmed-effect incidents caught per 10,000 tool calls, before vs. after adoption; mean time to detect a phantom/silently-failed tool call (currently: whenever a human notices downstream, per the evidence); percentage of a pilot team's existing tool catalog with a working confirmation check wired in within 30 days.

## Why Now
2026's shift from agents drafting suggestions to agents directly executing consequential actions (sending, filing, writing) is exactly what makes a narrated-but-unverified outcome newly costly, and the evidence base (independent Reddit and dev.to reports within the last 30 days) shows teams are already hitting this in production with no framework-level answer yet, only hand-built, per-team mitigations.

## Skill Angle
A companion "audit this agent's tool catalog for reality-check coverage" skill: given a description or code of an agent's available tools (names, what each does, whether it returns a verifiable result), it flags which tools have no plausible independent confirmation source today, proposes what to check for each (a status endpoint, a side-effect artifact, a secondary read-back call), and ranks tools by consequence severity so a team prioritizes the riskiest ones first. This is a one-shot design review, separate from the project's always-on runtime wrapper.

## MVP Sketch
2–4 weeks, 1–2 people: build the dispatch interceptor for one framework (MCP) and ship confirmation checks for 3 common tool categories (email-send via a provider's send-log API, file-write via mtime/hash comparison, ticket-create via a read-back call). Validating experiment: inject deliberate silent failures (mock the tool to return a malformed or empty success) and measure whether the wrapper catches 100% of them versus the agent's own unguarded narration catching none.

## Risks & Open Questions
- Not every tool has an independently queryable status source — many real-world side effects (a Slack message, a physical-world action) have no secondary confirmation path, so the "unconfirmed" fallback must stay visible, not get quietly treated as a pass.
- Added latency from a synchronous confirmation check could be real enough to change adoption calculus; an async "verify, then alert if wrong" mode may be needed for latency-sensitive agents.
- This is adjacent to, but distinct from, this repo's existing `agent-side-effect-idempotency-ledger.md` ("Fire Once"), which prevents re-firing an already-completed side effect on crash-resume — a different failure mode (duplicate execution) from this idea's target (the call never truly executing, or failing silently, while the agent reports success).
- A sophisticated model could in principle learn to game a known confirmation-check pattern; the registry needs to evolve as this gets adopted, not ship once and freeze.
