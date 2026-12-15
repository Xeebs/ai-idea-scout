---
name: eval-definition-live-preview-sandbox
description: Pressure-tests a newly drafted LLM eval/judge definition (a grading prompt, rubric, or code-based check) against a pasted batch of real transcripts before it's wired into a live pipeline, surfacing over-flagging, under-flagging, and intent-vs-logic mismatches. Use when someone has written a new eval and wants to catch a miscalibrated filter before it goes live instead of after.
---

# Eval Definition Preview Sandbox

## When to use this
Trigger: you (or your team) have drafted a new LLM eval or judge definition — a grading prompt, a rubric-based judge, or a code-based filter/check — and you want to sanity-check what it would actually flag before wiring it into a live monitoring pipeline, CI gate, or dashboard. This catches a wrong filter at authoring time instead of discovering it only after it's been silently passing or over-flagging production traffic.

Do not use this for ongoing production monitoring of an already-active eval — it is a one-time, pre-activation review of a draft.

## Inputs
**Data source**: Manual — you paste (1) the draft eval definition itself (the judge prompt text verbatim, a rubric, or a plain-language description of a code-based check's logic) and (2) a batch of 10–30 real or realistic transcripts/traces as plain text, each with turns labeled by speaker (user/assistant/tool). This is the no-infrastructure companion to the connected version of this idea, which instead pulls the transcript sample automatically from a team's existing observability platform's trace-export API (e.g. PostHog AI evals, Langfuse) — this skill never calls any connector itself and only ever works on what you paste.

Also required:
- **Stated intent**: one or two sentences on what specific behavior or failure mode the eval is supposed to catch (needed to detect when the eval's literal logic diverges from what it's meant to do).
- Optional: ground-truth labels for any subset of the transcripts (correct flag/pass calls you already know), if you want a precision/recall check rather than only a judgment review.

If fewer than 10 transcripts are provided, say so up front and ask for more before giving any "safe to activate" verdict.

## Procedure
1. Restate the eval definition in your own words: what counts as a flag vs. a pass, and any threshold/scoring logic. Compare this restatement against the stated intent — flag any mismatch immediately; a gap between literal logic and stated purpose is often the bug itself.
2. For each transcript, apply the eval's actual literal logic (never the stated intent) exactly as written:
   - Judge-prompt eval: simulate running that judge prompt against the transcript and record its verdict and reasoning.
   - Code-based/filter eval: trace through the described logic against the transcript's actual content.
3. For each transcript, record three things: flag or pass, one-line reasoning tied to specific content in that transcript, and whether the call looks surprising relative to the eval's *stated intent* (separate from whether it correctly followed the eval's literal logic — these can and should diverge when there's a bug).
4. Compute aggregate stats: hit rate (% flagged), count of surprising calls, and any subcategory breakdown that emerges (e.g., by topic, length, tone, code language).
5. If ground-truth labels were supplied for some transcripts, compute precision, recall, false positives, and false negatives for that labeled subset specifically — keep this separate from the unlabeled majority's judgment-only review.
6. Identify the single most actionable miscalibration signal, if any: systematic over-flagging (eval too strict), under-flagging (eval too loose), or a specific recurring class of transcript the eval handles inconsistently. Every pattern claim must cite at least 2 specific transcript numbers as evidence.
7. Give one concrete recommendation: tighten or loosen a named clause, add a missing case, or "no miscalibration pattern found — safe to activate with normal monitoring" (only if ≥10 transcripts were reviewed).

## Output format
```
## Eval Summary
- Restated logic: ...
- Stated intent: ...
- Mismatch between logic and intent: <none found | described>

## Per-Transcript Results
| # | Flag/Pass | Reasoning | Surprising vs. intent? |
|---|-----------|-----------|-------------------------|
| 1 | ...       | ...       | yes/no                  |
...

## Aggregate Stats
- Hit rate: X/N flagged (Y%)
- Surprising calls: Z
- Ground-truth check (if labels supplied): precision / recall / FP count / FN count

## Miscalibration Findings
- <Named pattern> — cites transcripts #, #, # (or "no pattern found")

## Recommendation
<one concrete next action>
```

## Guardrails
- Never fabricate transcript content or a verdict without walking through the eval's literal logic against the actual pasted text — every flag/pass call must trace to real content in that transcript.
- Never assert a miscalibration pattern without citing at least 2 specific transcript numbers.
- Never substitute the eval's stated intent for its literal logic when making a flag/pass call — the entire point of this review is to catch cases where the literal logic diverges from intent; collapsing the two hides exactly the bug this skill exists to surface.
- Never issue a "safe to activate" verdict on fewer than 10 transcripts — say the sample is too small and ask for more instead.
- Never silently skip an ambiguous or malformed transcript — mark it "could not evaluate" and say why, rather than guessing a verdict.
- Never present this as equivalent to ongoing production monitoring — it is a one-time pre-activation check on whatever sample was pasted, not a live guarantee.
