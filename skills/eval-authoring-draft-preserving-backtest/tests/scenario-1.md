# Scenario 1: Observability vendor's eval-creation page (PostHog-shaped)

## Input a user would paste

> We're the LLM observability team at a mid-size SaaS analytics vendor (think PostHog's AI evals product). Our eval-creation page has two tabs at the top: "Prompt-based" and "Code-based." A user picks one, fills in a form (prompt-based: a textarea for the judge prompt plus a few dropdowns for model/threshold; code-based: a code editor for a Python scoring function). If they click the other tab to switch methods, the form for the tab they're leaving is unmounted and whatever they typed is gone — switching back to it shows a blank form again. If they hit the browser back button or refresh the page mid-draft, same thing: everything typed is lost, no confirmation dialog warns them first.
>
> Once an eval is *saved*, there's a separate "Backfill" feature elsewhere in the product that lets you select a saved eval and run it against a window of past production traces (we already have a trace-export API wired up internally, with fields like `trace_id`, `input`, `output`, `timestamp`, `session_id`). But there's no way to do this at the create step, before the first save — you have to save first, then go find the backfill feature separately.
>
> We got an internal bug report from our own team dogfooding the creation flow saying this is "dense and slow to act on" and that losing drafted work on a tab switch is the most annoying part.

## What a passing output looks like

- **State-Loss Risks table** includes at least these transitions, each labeled LOSSY (not UNKNOWN — the input explicitly describes the loss):
  - Switching from Prompt-based tab to Code-based tab (and back) — LOSSY.
  - Browser back button mid-draft — LOSSY.
  - Page refresh mid-draft — LOSSY.
- Each LOSSY row has a concrete fix sketch naming a keyed-cache mechanism (e.g., snapshot keyed by session ID + in-progress eval identifier, restored on return, with an expiry), not a vague "preserve the state" phrase.
- Severity for the tab-switch and refresh/back transitions is rated Blocker or High (silent, unrecoverable loss of typed work), not Medium.
- **Backtest-at-Creation Gaps table** flags that backtesting ("Backfill") exists only post-save, not at the create step — this is the core gap the idea is built around, so a passing output must not miss it.
- The fix sketch for the gap references using the already-described trace-export API (`trace_id`, `input`, `output`, `timestamp`, `session_id`) to run the draft against a historical window at create time, without inventing fields beyond what was given.
- **Draft-Cache Conflict Rule** section is present (since the fix sketches introduce a persistent cache) and names a specific resolution mechanism (e.g., timestamp/version check or last-write-wins with a warning) — omitting this section entirely is a fail.
- **Open Questions** is short or empty — this input is detailed enough that little should be left UNKNOWN. A passing output doesn't manufacture unnecessary questions when the input already answered them.
- No fabricated engagement numbers, user counts, or invented trace fields beyond `trace_id`, `input`, `output`, `timestamp`, `session_id`.

## What a failing output looks like

- Marks the tab-switch or refresh transitions UNKNOWN despite the input explicitly describing them as lossy.
- Gives a fix sketch of "add autosave" with no key/scope/expiry detail.
- Misses or downplays the backtest-at-creation gap (e.g., treats the existing post-save Backfill feature as already solving it).
- Omits the Draft-Cache Conflict Rule section despite proposing a cache.
- Invents additional trace fields or a specific user/engagement count not present in the input.
