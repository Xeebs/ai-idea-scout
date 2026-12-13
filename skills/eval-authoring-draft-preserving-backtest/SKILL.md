---
name: eval-authoring-draft-preserving-backtest
description: Audits an LLM-eval creation flow for two specific defects — drafts lost when a user switches between prompt-based and code-based judge authoring, and the absence of a way to test a draft against historical production traffic before it's first saved — and returns concrete, keyed fix sketches for both. Use when someone is designing or reviewing their own eval-creation UI/flow, not when they want help writing the eval content itself.
---

# Eval Authoring: Draft-Preserving, Backtest-at-Creation Review

## When to use this
Reach for this skill the moment someone is designing, auditing, or filing bugs against an **eval-creation flow** on an LLM observability/eval platform (in-house or vendor) — specifically when the conversation is about the *authoring UX itself* (losing work, switching between a prompt-based judge and a code-based judge, or not being able to check a draft against real traffic before saving), not about the content of the eval they're writing. Typical trigger phrases: "our eval creation page loses my work when I switch to code mode," "we want to let people test an eval against past traffic before they save it," "can you review our eval-authoring flow for gaps." This is a one-shot design-review task — it produces a report, not running code or infrastructure.

## Inputs
**Data source**: Connected — reads historical production traces via a trace-export API (the same class of API as PostHog's trace export, Langfuse's trace API, or a generic OTel collector) once the design is implemented. The in-progress draft itself (the prompt text or judge code being authored) is the user's own authored content, persisted locally by the eventual implementation in session/local storage, not read from any external source. For *this skill's own review task*, no live API connection is required — you work from the flow description the user provides; you are checking whether their design *will* correctly use such a connector, not calling one yourself.

Hand over:
1. A description or screenshot walkthrough of the current (or proposed) eval-creation flow: what authoring methods exist (prompt-based, code-based judge, or both), where/how a user switches between them, and what happens to in-progress content on switch, navigation-away, or refresh.
2. Whatever is known about historical-traffic access today: is there a trace store/export API already wired into this platform, and if so, at what point in the flow (if any) can a user run a draft against it?
3. Optional: the trace schema/fields available (helps scope what a backtest-at-creation action could realistically check), and any existing bug reports or support tickets about lost drafts.

If (1) is missing or too vague to locate concrete state transitions, say so explicitly and ask for the missing detail — do not invent a flow.

## Procedure
1. **Map the flow into discrete states.** From the input, enumerate: entry point(s) into eval creation, every authoring method offered, every user action that could trigger a method switch (an explicit toggle, a tab change, a "convert to code" button), and every other action that risks losing state (browser back, page refresh, closing a modal, session timeout).
2. **Hunt for state-loss risks.** For each transition identified in step 1, determine: does drafted content (prompt text, code, config fields already filled in) survive it? Classify each transition as SAFE (content survives), LOSSY (content is dropped or reset), or UNKNOWN (input didn't say). Do not guess SAFE or LOSSY for an UNKNOWN transition.
3. **Hunt for backtest-at-creation gaps.** Determine whether the flow lets a user run the current draft against *historical* production traffic (via the described/implied trace-export access) at the create step, before first save. If backtesting only exists after save, or doesn't exist at all, record it as a gap. Keep this strictly to *historical* traffic — if the input describes a *live/going-forward* preview instead (streaming new traffic through the draft), note that separately as a different pattern, not as satisfying this gap.
4. **Write a fix sketch for every LOSSY transition and every gap.** Each sketch must be concrete enough to hand to an engineer: name the mechanism (e.g., "snapshot draft state into a keyed cache — key = session ID + eval-slug-in-progress — on every method-switch and navigation-away event; restore on return; expire after N hours of inactivity"), not just "preserve state."
5. **Flag the draft-cache's own failure mode.** Any fix sketch that introduces a persistent draft cache must explicitly call out the stale-draft-overwrite risk (an old cached draft silently clobbering a newer one, e.g. across two browser tabs or devices) and name a concrete resolution rule (version/timestamp check, last-write-wins with a warning, or explicit conflict prompt) — never leave this as an implicit afterthought.
6. **Rate severity and effort** for each finding: Severity = Blocker (silent data loss with no recovery) / High (recoverable but disruptive) / Medium (minor friction). Effort = Small / Medium / Large, judged against the fix sketch's mechanism, not the whole platform.
7. **Assemble the report** per the Output format below.

## Output format
A single markdown report with these sections, in order:

```
## Summary
2-4 sentences: overall verdict (e.g., "2 Blocker state-loss risks, 1 backtest-at-creation gap, 0 UNKNOWN transitions left to clarify").

## State-Loss Risks
| Transition | Status (SAFE/LOSSY/UNKNOWN) | Severity | Fix Sketch | Effort |
|---|---|---|---|---|

## Backtest-at-Creation Gaps
| Gap | Severity | Fix Sketch | Effort |
|---|---|---|---|

## Draft-Cache Conflict Rule
(Only if any fix sketch introduces a persistent cache.) The specific conflict-resolution rule recommended, and why.

## Open Questions
Anything marked UNKNOWN in step 2, listed as a direct question back to the user.
```

## Guardrails
- Never mark a transition SAFE or LOSSY without it being stated or clearly implied in the input — mark it UNKNOWN and ask, rather than guessing to fill out the table.
- Never fabricate trace-API capabilities, field names, or engagement numbers — if the input doesn't say what trace data is available, say that's unknown rather than inventing a schema.
- Never conflate a historical-traffic backtest-at-creation gap with a live/going-forward traffic preview feature — they are different patterns; call out the distinction if the user's description blurs them.
- Never produce a fix sketch for a persistent draft cache without also naming its conflict-resolution rule — a cache without one is a known failure mode, not a complete fix.
- This skill reviews and recommends; it does not write the platform's actual implementation code, run live infrastructure, or call a real trace-export API — if asked to go further than a review, say so and treat it as a separate request.
