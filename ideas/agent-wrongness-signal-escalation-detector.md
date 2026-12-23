# Before They Complain: A Correctness-Signal Escalation Detector for Conversational Agents

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-23-agentic-ai-autonomous-agents.md · P4
- **Maturity verdict**: PARTIAL — Fin (Intercom) runs a live three-way per-turn decision (escalate now / offer handoff / keep answering) via classifier heads for escalation, reason, and guideline; ServiceNow ships a "Proactive Escalation" feature scoring open tickets for risk (SLA proximity, staleness) before breach; ClickUp has a similar "Escalation Prediction Monitor." These are shipped, well-resourced products, so a "100% reactive" framing is overstated — but none of them targets the specific mechanism this pattern names: detecting that an answer is confidently wrong with no behavioral cue. Frustration/SLA-risk/topic-sensitivity are all proxies, not wrongness-detection. Real adjacent coverage exists but doesn't squarely close the specific gap → PARTIAL, not OPEN or SATURATED.
- **Format**: BOTH — the live per-turn detector is PROJECT-shaped (it must run inside the active conversation loop), but auditing one already-captured transcript against its retrieved sources is a one-shot judgment task.
- **Data Sources**: BOTH apply differently by half — the **project** is CONNECTED: it reads the agent's own live retrieval/grounding store and re-invokes the same underlying model API (Claude/OpenAI API, already mature and already in use by the agent) for resampled completions — no new third-party connector needed, it reaches into the already-running agent's own context and retrieval layer. The **skill** is MANUAL: the user pastes the assistant's response transcript plus the retrieved source snippets it had available when answering.

## The Gap
A Sinch-authored piece notes the first signal a company gets that its agent failed is "somebody complaining to customer service or on social media"; a related article argues failure-to-escalate is especially hard to catch because a confidently-wrong answer gives no obvious behavioral cue to transfer. A Sinch survey (cited via CMSWire/Stacker, vendor-sponsored — flagged) reports 22% of organizations running live agents had rolled one back due to hallucination/brand risk. Real proactive products exist (Fin, ServiceNow, ClickUp) but all trigger on behavioral/operational proxies — sentiment, SLA proximity, ticket staleness — none of which fires on a calm customer receiving a wrong-but-confident answer.

## The Project
A detector that runs per-turn alongside the primary response-generation call, using the response's own internal correctness signals rather than any external behavioral proxy: self-consistency across a small number of resampled completions, retrieval-grounding coverage (what fraction of the final answer's claims actually trace to a retrieved source), and an explicit contradiction check against facts already stated earlier in the conversation. These combine into a single wrongness-risk score that feeds a pluggable escalation threshold, stackable alongside — not replacing — existing behavior-proxy triggers like SLA or sentiment. The centerpiece is the detection signal itself: none of Fin, ServiceNow, or ClickUp exposes a correctness-based trigger distinct from their proxy-based ones.

Components: resampling-based self-consistency scorer; retrieval-grounding coverage checker; a contradiction-against-history checker; a combined wrongness-risk score feeding a pluggable escalation threshold.

## Tangible Impact
**Population**: Teams running AI customer-support/assistant deployments at the scale the Sinch-cited survey describes — the 22% of organizations running live agents that had already rolled one back due to hallucination/brand risk (vendor-sponsored, directional only). Specifically, support teams whose assistant answers factual/procedural questions (billing, account status, policy) where a wrong-but-confident answer is costly and currently invisible until a customer complains.
**Mechanism**: Today the first signal of a wrong answer is a complaint, and shipped proactive products only catch triggers correlated with behavioral risk — none of which fires on a single-turn confidently-wrong answer to a calm customer. A correctness-signal detector catches exactly that case before it ever becomes a complaint, closing the specific blind spot proxy-based systems share.
**Measure**: (1) Correctness-escalation catch rate: on a seeded benchmark of correct vs. deliberately-wrong-but-confidently-phrased answers, the percentage of wrong answers flagged that a proxy-only (sentiment/SLA) system would have missed because the customer hadn't yet reacted. (2) Reduction in post-hoc rollback incidents in a pilot deployment vs. a comparable baseline period. (3) False-escalation rate on correct answers, to keep added human-routing load bounded.

## Why Now
Fin, ServiceNow, and ClickUp all shipped proactive escalation features recently, establishing "proactive, not reactive" as the newly mainstream bar — but all three ship proxy-based triggers, leaving the correctness-signal gap newly visible and specific rather than a vague "agents should escalate more" wish.

## Skill Angle
Given a transcript of an assistant's response plus the retrieved/grounding sources it had available, score whether the final answer is actually supported by those sources and flag any unsupported claims stated with unhedged confidence — a design/audit aid for a team checking whether their current escalation triggers would have caught a specific past wrong-answer incident, usable without deploying the live per-turn detector.

## MVP Sketch
Scope to one deployment pattern: a RAG-based support assistant where retrieved-source attribution is already available. Build the grounding-coverage checker and a 3-sample self-consistency check (temperature-varied resampling) as the v1 signal; skip the contradiction-against-history check for the MVP. Validate on a seeded set of 20 Q&A pairs (half genuinely grounded, half deliberately answered confidently without actual source support) and measure catch rate vs. a proxy-only baseline that never fires on these calm-customer cases by construction. 3 weeks, 1-2 people.

## Risks & Open Questions
- Self-consistency resampling adds real latency/cost per turn — may need to run only on a sampled subset of turns (e.g., high-stakes topics) rather than every turn.
- Grounding-coverage checks only work for RAG-style assistants with retrievable sources; agents answering from parametric knowledge alone need a different signal, an open problem out of MVP scope.
- Fin, ServiceNow, or ClickUp could add a correctness-signal trigger to their existing proactive-escalation products and absorb this niche.
- The Sinch-cited 22%/74% figures are vendor-sponsored survey data (flagged in the source digest) — directional only, not an independently verified base rate.
