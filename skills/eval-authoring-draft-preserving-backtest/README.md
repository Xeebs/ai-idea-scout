# Eval Authoring: Draft-Preserving, Backtest-at-Creation Review

A paste-into-any-chat-tool prompt for auditing an LLM-eval creation flow for two specific, recurring defects: drafts that get wiped when a user switches between a prompt-based and a code-based judge definition mid-draft, and the lack of any way to test a new eval against real historical traffic before it's even saved.

## When to use this

Use this when you (or your team) are designing, reviewing, or fielding complaints about the **authoring UX** of an eval-creation flow on an LLM observability/eval platform — in-house or vendor. This is specifically about the flow itself: losing work on a method switch, or only being able to backtest after saving. It is NOT about writing the content of an eval (a prompt or judge code) — if that's what you need, this isn't the right tool.

Trigger moments this covers:
- "Our eval creation page loses my prompt/code when I switch to the other authoring mode."
- "We want people to be able to test a draft eval against past traffic before they save it."
- "Review our eval-authoring flow for state-loss or backtest gaps."

## What to hand over

**Data source note**: once built, the backtest-at-creation feature this review targets reads historical production traces via a trace-export API (the same category as PostHog's trace export, Langfuse's trace API, or a generic OTel collector). The in-progress draft itself is the user's own authored content, meant to be persisted locally (browser/session storage), not pulled from any external source. For this review itself, you don't need a live connection to anything — just a description of how the flow works today.

Provide:
1. A description or screenshot walkthrough of the current (or proposed) eval-creation flow: what authoring methods it offers (prompt-based, code-based judge, or both), how/where a user switches between them, and what happens to whatever they'd already typed when they switch, navigate away, or refresh.
2. What's known about historical-traffic access today: is there a trace store or export API already connected to this platform, and if so, at what point (if any) in the flow can a user run their draft against it?
3. Optional but helpful: the fields/schema available in that trace data, and any existing bug reports or support tickets describing lost drafts.

If you can't describe the actual state transitions (what survives a method switch, what doesn't), say so — a good review will ask rather than guess.

## How this works (procedure)

1. **Map the flow into states.** List every entry point into eval creation, every authoring method, every action that could trigger a method switch (a toggle, a tab, a "convert to code" button), and every other risky action (browser back, refresh, modal close, session timeout).
2. **Check every transition for state loss.** For each one: does drafted content survive it? Label it SAFE, LOSSY, or UNKNOWN. Never guess SAFE or LOSSY on something the input didn't actually describe — label it UNKNOWN and ask instead.
3. **Check for backtest-at-creation gaps.** Is there a way to run the current draft against *historical* traffic before the first save? If backtesting only exists after saving, or doesn't exist, that's a gap. Keep this strictly about historical traffic — a "live preview against new incoming traffic" feature is a different pattern and gets called out separately, not credited as filling this gap.
4. **Write a concrete fix sketch for every LOSSY transition and every gap.** Not "preserve the state" — something an engineer could actually build, e.g.: "snapshot the draft into a keyed cache (key = session ID + in-progress eval slug) on every method-switch or navigation-away event; restore it automatically when the user returns; expire the cache entry after N hours of inactivity."
5. **Call out the cache's own failure mode.** Any fix that adds a persistent draft cache must also name how it resolves a stale cache silently overwriting a newer draft (e.g., two tabs, two devices) — a version/timestamp check, last-write-wins with a warning, or an explicit conflict prompt. A cache fix without this is incomplete.
6. **Rate severity and effort.** Severity: Blocker (silent, unrecoverable data loss) / High (recoverable but disruptive) / Medium (minor friction). Effort: Small / Medium / Large, scoped to the fix sketch's actual mechanism.

## Output you'll get

A markdown report structured exactly like this:

```
## Summary
2-4 sentences on the overall verdict.

## State-Loss Risks
| Transition | Status (SAFE/LOSSY/UNKNOWN) | Severity | Fix Sketch | Effort |
|---|---|---|---|---|

## Backtest-at-Creation Gaps
| Gap | Severity | Fix Sketch | Effort |
|---|---|---|---|

## Draft-Cache Conflict Rule
(Only included if a fix sketch adds a persistent cache.) The specific conflict-resolution rule, and why it was chosen.

## Open Questions
Anything left UNKNOWN, phrased as a direct question back to you.
```

## Rules this review always follows

- It never marks a transition SAFE or LOSSY without that being stated or clearly implied in what you provided — unclear transitions get marked UNKNOWN and turned into a question, never guessed.
- It never invents trace-API field names, schemas, or engagement numbers it wasn't given.
- It never credits a "live preview against new traffic" feature as satisfying the historical-traffic backtest-at-creation gap — these are different patterns and get flagged separately if your description conflates them.
- It never proposes a persistent draft cache without also specifying its conflict-resolution rule.
- It reviews and recommends only — it will not write your platform's actual implementation code or call a real trace API. If you want that, ask for it as a separate, explicit next step.

## Prompt template

Paste this into any AI chat tool, filling in the bracketed parts:

```
You are reviewing the eval-creation flow of [platform/tool name] for two specific defects:
(1) drafts lost when a user switches between a prompt-based and a code-based judge
    authoring method (or navigates away / refreshes) mid-draft, and
(2) the inability to backtest a draft eval against *historical* production traffic
    before it's first saved.

Here is how the flow works today:
[paste your description/walkthrough, including every authoring method, every way to
switch between them, what happens to typed content on switch/navigate-away/refresh,
and whether/where historical trace access exists in the flow]

Known trace data access: [describe the trace-export API/connector if one exists, and
what fields/schema it exposes — or say "none" / "unknown"]

Follow this procedure:
1. Map the flow into discrete states and transitions.
2. For each transition, label it SAFE / LOSSY / UNKNOWN for whether drafted content
   survives it. Never guess — UNKNOWN stays UNKNOWN and becomes a question.
3. Identify whether a backtest-at-creation action against historical traffic exists.
   Do not count a "live preview against new traffic" feature as satisfying this —
   flag that separately as a different pattern if present.
4. For every LOSSY transition and every gap, write a concrete, engineer-ready fix
   sketch (name the actual mechanism, not "preserve state").
5. If any fix sketch adds a persistent draft cache, also specify its conflict
   resolution rule for a stale draft overwriting a newer one.
6. Rate each finding's severity (Blocker/High/Medium) and effort (Small/Medium/Large).

Output exactly this structure: Summary, State-Loss Risks table, Backtest-at-Creation
Gaps table, Draft-Cache Conflict Rule (if applicable), Open Questions.
```
