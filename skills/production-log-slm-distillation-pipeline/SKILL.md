---
name: production-log-slm-distillation-pipeline
description: Given a pasted sample of real production request/response pairs from an LLM-backed feature, judges whether that traffic is a good candidate for distilling into a small local model, recommends a concrete quality-signal filter, and estimates the SFT dataset size needed — a go/no-go judgment before anyone builds or connects a real distillation pipeline.
---

# Distill or Don't: Production-Log Distillation Feasibility Check

## When to use this
A developer or team is running an LLM-backed feature in production on a large/expensive model and is considering distilling it into a small model (to cut cost or run locally), but hasn't built or connected anything yet. They have — or can pull — a handful of real request/response pairs from their own logs and want an honest read on whether this traffic is even a good candidate before investing in a fine-tuning pipeline. Reach for this skill at that exact moment: before connecting any observability platform, before picking a base model, before writing a training script.

Do NOT use this for: actually running the distillation (ingesting logs at scale, filtering, formatting SFT data, LoRA fine-tuning, and evaluating against held-out production traffic is a separate runtime pipeline, not this skill); evaluating a model that has already been fine-tuned (use a regression/eval gate instead); or picking which observability platform to connect — this skill never fetches live data itself.

## Inputs
**Data source**: Manual — the user pastes a sample of 20-50 real production request/response pairs from the LLM feature they're considering distilling. This is intentionally the pre-connection, paste-only version: the full pipeline (reading live from Langfuse, Helicone, or a request-log database table) is a separate runtime system, not this skill.

Required, per row:
1. **request** — the actual input sent to the large model (the real prompt/payload, not a paraphrase).
2. **response** — what the large model actually produced for that request.

Strongly recommended, per row, whatever subset is actually available:
3. **signal** — any user-side or system-side quality indicator already captured: was this response retried within some time window, edited by a human before use, thumbs-up/down'd, or followed by a downstream action that succeeded or failed. If no signal exists for any row, say so up front rather than omitting the column silently — its absence changes the recommendation in step 4 below.

Optional, stated upfront:
- **Task description** — one line on what the feature does (e.g. "classifies support tickets into one of 6 categories and drafts a reply").
- **Current model** — which large model is generating these responses today.

If fewer than 10 rows are provided, the skill still runs but every verdict is prefixed "LOW CONFIDENCE (n<10)" rather than a bare verdict — see Guardrails.

## Procedure
1. **Check sample size.** Count rows. Note explicitly if n < 20 (judgment is directional, not reliable) or n < 10 (decline to issue a bare GOOD/MARGINAL/POOR verdict; issue "INSUFFICIENT DATA" instead and say how many more rows would help, roughly 20-30).
2. **Classify input diversity.** Read every `request` and bucket them by apparent shape: do they share a fixed instruction template with only a few variable slots changing, or is each one a structurally different free-form ask? Count the number of distinct shapes observed. Few shapes relative to n = narrow; shapes roughly equal to n = broad/open-ended.
3. **Classify output consistency.** Read every `response` and determine whether outputs follow a fixed, checkable structure (a JSON schema, a label from a closed set, a short templated field) or are long-form free text with no fixed shape. Structured/short outputs distill far more reliably than open-ended generation — note this plainly.
4. **Apply whatever quality signal exists.** If `signal` data is present for some or all rows, compute what fraction would survive a straightforward "clean" filter (e.g., no retry within a short window AND no human edit AND no explicit negative feedback). If `signal` is absent for every row, state this as a named gap, not a silent omission — the real pipeline cannot filter for quality it was never told about, and the eventual filter recommendation in step 6 must say so.
5. **Look for teacher inconsistency.** Scan for near-identical or identical requests that produced materially different responses. Even 2-3 such pairs in a small sample is a real finding: distilling would teach the student to reproduce that inconsistency, not resolve it. Name the specific rows, don't just gesture at "some noise."
6. **Form the narrowness verdict** — exactly one of:
   - **GOOD CANDIDATE** — few recurring input shapes AND structured/short/consistent outputs AND (if signal exists) a workable filter captures a clear clean subset.
   - **MARGINAL** — input or output diversity is moderate, or quality signal is absent/noisy, or inconsistency was found but limited to a minority of rows.
   - **POOR CANDIDATE** — inputs are broadly open-ended, outputs are long free-form generation with no fixed shape, or inconsistency is widespread (same/similar input → meaningfully different output in more than roughly a fifth of comparable rows).
   - **INSUFFICIENT DATA** — n < 10 (overrides the above; see step 1).
7. **Recommend a concrete quality-signal filter** for the real pipeline, grounded in what was and wasn't observed in this specific sample — never a generic "filter for quality" placeholder. If no signal exists in the sample, the recommendation must say so and name what to instrument before connecting a live pipeline (e.g., "capture whether a human edited the draft before sending — nothing in this sample lets you filter on quality today").
8. **Estimate the SFT dataset size needed**, as a rough planning band tied to the narrowness verdict and output type, not a precise number:
   - Narrow, structured/classification-style output: roughly 300-800 clean examples.
   - Moderate complexity, semi-structured generation: roughly 1,500-5,000 clean examples.
   - Broad, open-ended free-form generation: roughly 10,000+, or state plainly that the traffic may be too broad to distill well without first narrowing the feature's scope.
   State this as "planning estimate, not a guarantee" every time.
9. **State a one-line next step**: collect more signal, proceed to the real pipeline with the named filter, pilot on just the narrow subset of traffic identified in step 2, or don't distill this yet and keep calling the large model.

## Output format
```
## Distillation Feasibility Check

**Sample**: <n> rows · task: <task description or "not stated"> · current model: <model or "not stated">

**Verdict**: GOOD CANDIDATE / MARGINAL / POOR CANDIDATE / INSUFFICIENT DATA (LOW CONFIDENCE if n<20)

**Input diversity**: <n distinct shapes> out of <n> rows — <narrow/moderate/broad>, with 1-2 concrete examples of the recurring shape(s).

**Output consistency**: <structured/semi-structured/free-form> — <short description of the actual format observed>.

**Quality signal available**: <yes, describing what / none present in this sample>
- If present: <x of n> rows survive the proposed clean filter.
- If absent: named explicitly as a gap, with what to instrument.

**Teacher inconsistency found**: <none observed / specific rows named with the request and the two differing responses>

**Recommended quality-signal filter for the real pipeline**: <concrete rule, or "none available yet — instrument X first">

**Estimated SFT examples needed**: <band> — planning estimate, reasoning: <narrowness + output type>

**Next step**: <one line>
```

## Guardrails
- Never issue a bare GOOD/MARGINAL/POOR verdict on fewer than 10 rows — use INSUFFICIENT DATA and ask for more instead.
- Below 20 rows, always prefix the verdict "LOW CONFIDENCE" — don't present a directional read as a confident one.
- Never fabricate request or response content the user didn't paste, and never invent a quality signal (retry/edit/thumbs/downstream-success) that wasn't actually present in the sample — if it's missing, say so, don't assume it.
- Never state a precise cost-reduction percentage or accuracy number — nothing pasted here includes inference pricing or a held-out evaluation; only the real pipeline's evaluation harness can produce that number. This skill produces a planning estimate, not a result.
- Never imply this check replaces the real pipeline's held-out-production-traffic evaluation once built — always state the SFT size estimate and filter recommendation as inputs to that pipeline, not a substitute for running it.
- Never recommend or assume a specific observability platform (Langfuse, Helicone, etc.) connection — this skill only ever operates on what was pasted into the conversation.
