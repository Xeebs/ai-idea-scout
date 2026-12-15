# Eval Definition Preview Sandbox

A paste-in prompt for pressure-testing a newly drafted LLM eval or judge definition against real transcripts *before* you wire it into a live pipeline. Catches a miscalibrated filter (too strict, too loose, or just inconsistent) at authoring time instead of after it's already been running against production traffic.

Works in any AI chat tool — no installation, no connectors. You paste the draft eval and a batch of transcripts; the tool reviews them and reports back.

## When to use this

You've just written a new LLM eval — a grading prompt, a rubric-based judge, or a code-based check/filter — and before you flip it on in a live monitoring pipeline, CI gate, or dashboard, you want to know what it would actually have flagged on real conversations. This is a one-time pre-activation review, not ongoing production monitoring of an eval that's already live.

## What you need to provide

This is a fully manual tool — you paste everything, nothing is fetched automatically:

1. **The draft eval definition itself** — the judge prompt text verbatim, a written rubric, or a plain-language description of what a code-based check/filter does.
2. **A batch of 10–30 real or realistic transcripts/traces** — plain text, each one clearly separated and with turns labeled by speaker (user/assistant/tool). Fewer than 10 is too small a sample for a confidence verdict — the tool should tell you that rather than giving a false "all clear."
3. **The eval's stated intent**, one or two sentences — what specific behavior or failure mode it's actually supposed to catch. This matters because the review needs to check whether the eval's literal logic matches what you meant it to do, not just assume they're the same thing.
4. **Optional**: ground-truth labels for any of the transcripts (the flag/pass call you already know is correct), if you want a precision/recall-style check instead of only a judgment review.

## The prompt

Paste the block below into any AI chat tool, then paste your draft eval definition, stated intent, and transcript batch where indicated.

```
You are reviewing a draft LLM eval/judge definition against a batch of real transcripts, to catch miscalibration before this eval goes live. Follow this procedure exactly:

1. Restate the eval's actual logic in your own words — what counts as a flag vs. a pass, including any threshold or scoring rule. Compare that restatement against the stated intent I give you below. If they don't match, say so immediately — that mismatch is often the bug itself.

2. For every transcript I paste, apply the eval's LITERAL logic exactly as written (not what you think I meant it to do) and record:
   - Flag or Pass
   - One-line reasoning that points to specific content in that transcript
   - Whether the call feels surprising given the eval's STATED INTENT (this can differ from whether it correctly followed the literal logic — that gap is what we're hunting for)

3. Compute aggregate stats: hit rate (% flagged), count of surprising calls, and any pattern by subcategory you notice (topic, length, tone, language, etc.).

4. If I give you ground-truth labels for any transcripts, compute precision, recall, false positives, and false negatives for just that labeled subset, reported separately from the rest.

5. Name the single most actionable miscalibration pattern, if one exists — over-flagging, under-flagging, or a specific recurring case the eval handles inconsistently — and cite at least 2 specific transcript numbers as evidence for every pattern you claim. If nothing problematic turns up, say so explicitly.

6. End with one concrete recommendation: a specific clause to tighten or loosen, a missing case to add, or "no miscalibration found — safe to activate with normal monitoring" (only say this if I gave you at least 10 transcripts).

Rules you must follow:
- Never invent transcript content or a verdict — every flag/pass call must trace to real text in the transcript I pasted.
- Never claim a miscalibration pattern without citing at least 2 transcript numbers.
- Never use my stated intent instead of the eval's literal logic when deciding flag/pass — I need to see where they diverge, not have them silently reconciled.
- Never tell me it's safe to activate if I gave you fewer than 10 transcripts — tell me to send more instead.
- If a transcript is ambiguous or malformed, mark it "could not evaluate" and say why rather than guessing.
- Remind me this is a one-time pre-activation check, not a substitute for ongoing monitoring once the eval is live.

Output using this structure:

## Eval Summary
- Restated logic: ...
- Stated intent: ...
- Mismatch between logic and intent: <none found | described>

## Per-Transcript Results
| # | Flag/Pass | Reasoning | Surprising vs. intent? |
|---|-----------|-----------|-------------------------|

## Aggregate Stats
- Hit rate: X/N flagged (Y%)
- Surprising calls: Z
- Ground-truth check (if labels supplied): precision / recall / FP count / FN count

## Miscalibration Findings
- <named pattern> — cites transcripts #, #, # (or "no pattern found")

## Recommendation
<one concrete next action>

---

DRAFT EVAL DEFINITION:
<paste here>

STATED INTENT:
<one or two sentences>

GROUND-TRUTH LABELS (optional):
<paste any known-correct flag/pass calls by transcript number>

TRANSCRIPTS:
<paste 10-30 transcripts, numbered and separated>
```

## What you get back

A structured report with a per-transcript flag/pass call and reasoning, aggregate hit-rate stats, a named miscalibration pattern (if one exists) backed by specific transcript citations, and one concrete next action — tighten a clause, add a missing case, or proceed to activation. You should walk away knowing exactly whether your draft eval is ready, and if not, exactly what to fix.

## Guardrails this prompt enforces

- No fabricated verdicts — every call traces to real pasted transcript content.
- No miscalibration claim without at least 2 cited transcript numbers.
- No conflating the eval's literal logic with its stated intent — the gap between them is the whole point.
- No "safe to activate" verdict on a sample under 10 transcripts.
- No silent skipping of ambiguous transcripts.
- No pretending this one-time review is equivalent to live production monitoring.
