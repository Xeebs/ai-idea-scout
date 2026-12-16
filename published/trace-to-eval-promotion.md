# Promote: One-Click Trace-to-Regression-Eval Promotion

Every team running production LLM agents has lived this moment: someone reads a trace, winces, says "that should never happen again" — and then does nothing about it, because turning that one observation into an actual regression test means opening a separate tool, copying inputs and outputs by hand, and writing an assertion before the next Slack message arrives. Multiply that friction by every flagged trace a team reads in a week and you get an industry-wide stat that should be more alarming than it sounds: 89% of teams have agent observability instrumented, but only 52% run offline evaluations. Watching is cheap. Converting what you watched into coverage is not — and almost nobody has automated the step in between.

## The Gap

PostHog's own engineers named this exact gap in a November 2026 PR: "coding agents read a lot of LLM traces through the PostHog MCP, but rarely go on to set up an online evaluation for what they find." Tellingly, even PostHog couldn't land its own fix — a planned "Related" footer nudging toward eval setup was blocked by an unrelated regression that had stripped MCP discovery-hint footers out of the product. If the vendor building the trace viewer can't ship the nudge, that's a strong signal the gap is structural, not a one-team oversight.

It isn't for lack of people trying. A cluster of hobby repos — `wwb-bill/trace-to-eval`, `r-bug-r/trace-to-eval`, `AthenaTheOwl/trace-to-eval-harness`, `a-bhimava/agent-trace-to-evals` — all appeared between July and October 2026, all attacking this exact problem, and all sitting at zero stargazers: genuine attempts, none maintained. Meanwhile the established players solve an adjacent but different problem — Confident AI auto-curates traces into eval datasets, and Langfuse and LangSmith both let you manually link a trace to a dataset example — but none of them offer the specific loop this gap is about: the tool itself offering to promote a trace into a test *the moment* a human or agent flags it as a failure, before the context is lost.

## The Project

The project is a middleware layer that sits on the read path of an existing trace viewer or MCP trace tool. Whenever a trace gets flagged, annotated, or marked as a failure — by a human reviewer or by an agent reading traces via MCP — the layer offers, right there in the same UI or MCP response, to promote that exact trace into a saved regression-eval case. It carries over the inputs, the outputs, and the specific failure annotation, and pre-fills a draft assertion derived from that annotation. One click, or one MCP tool call, turns "I noticed this failed" into "this now runs on every release" — closing the ~37-point gap between instrumentation and systematic evaluation that PostHog's own stat names.

Four pieces make it work: a backend-agnostic "promote" adapter starting with PostHog, Langfuse, and LangSmith; an annotation-to-assertion drafter that infers whether a failure needs exact-match, judge-based, or structural checking from the human's note; a dedupe check against the team's existing eval cases so promotion doesn't quietly bloat the suite with near-duplicates; and a lightweight dashboard tracking promotion rate over time per team, so "are we actually closing the loop" becomes a number instead of a feeling.

## Tangible Impact

**Population**: Engineering teams running production LLM agents who already instrument observability (the cited 89%) but don't yet run systematic offline evals (the cited 52% gap) — concretely, the ~37% of instrumented teams stuck in "trace read once and discarded" mode, spanning any team using PostHog, Langfuse, or LangSmith today.
**Mechanism**: Today, a found failure requires a separate manual workflow (open the dataset UI, copy inputs/outputs, write an assertion) that competes with the next task, so most findings are never converted — the observed drop-off. A one-click promotion collapses that workflow to the moment the failure is already in front of someone, converting observation into regression coverage before the context is lost.
**Measure**: (1) promotion rate — fraction of flagged/annotated failing traces that become saved eval cases, before vs. after adoption, target moving materially above the industry's implied ~15% (52/89... treat directionally) baseline; (2) regression-catch rate — fraction of promoted cases that later fail again on a subsequent deploy, catching a real recurrence; (3) median time from "trace flagged" to "eval case exists," target under 2 minutes vs. today's open-ended manual gap.

## Try It

A companion skill already exists: [`skills/trace-to-eval-promotion/`](../skills/trace-to-eval-promotion/).

> "Turns one flagged/failing LLM or agent trace plus a short failure note into a backend-formatted draft regression eval case (Langfuse, LangSmith, Confident AI, or generic YAML). Use when an engineer says 'this should be a test' about a trace they just read, before the context of the failure is lost."

This is the one-shot version of the idea above: it won't wire itself into your observability backend's read path automatically the way the full project would, but it does the core drafting work — classify the failure, pick a matching assertion type, draft the case, flag overfit risk, check for duplicates if you supply existing case names — the moment you hand it a trace.

To use it: either paste the contents of `skills/trace-to-eval-promotion/README.md` into any AI chat tool along with the failing trace's input/output and a short note on what went wrong, or drop the whole `skills/trace-to-eval-promotion/` folder into `~/.claude/skills/` if you're running Claude Code.

One honest caveat before you reach for either version: the drafted assertion is only as good as the failure note behind it — too loose and it overfits to one trace, too strict and it fails on benign variance. Treat every promoted case as a draft that needs a human edit before it runs in CI, not a finished test.

Surfaced from `research/2026-11-14-llm-evaluation-observability.md`, pattern `P1`.
