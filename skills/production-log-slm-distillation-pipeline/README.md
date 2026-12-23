# Distill or Don't: Production-Log Distillation Feasibility Check

Paste this whole document into any AI chat tool (Claude, ChatGPT, Copilot, etc.) along with your data, and it will run the check described below.

## What this is for

You're running an LLM-backed feature in production on a large/expensive model (GPT-4o, Claude Sonnet, etc.) and you're considering distilling it into a small model — to cut inference cost or run it locally — but you haven't built or connected anything yet. Before you spend time wiring up a fine-tuning pipeline, you want an honest read on whether your actual traffic is even a good candidate for this.

This is **not** the distillation pipeline itself. It doesn't ingest logs at scale, fine-tune anything, or evaluate a trained model. It's the 10-minute judgment call you make *before* any of that, using a small pasted sample of your own real production data.

Don't use this to evaluate a model you've already fine-tuned — that needs a proper held-out evaluation harness, not a judgment call on a sample.

## What to paste along with this prompt

**Data source: Manual.** You paste a sample of your own real production data directly into the chat — nothing is fetched automatically from any logging platform.

1. **20-50 rows** of real request/response pairs from the feature you're considering distilling:
   - `request` — the actual input sent to the large model (the real prompt, not a paraphrase of it)
   - `response` — what the large model actually produced for that request
2. **Whatever quality signal you already have**, for any subset of rows — this is strongly recommended but not required:
   - was the response retried within some time window, edited by a human before being used, thumbs-up/down'd, or followed by a downstream action that succeeded or failed
   - if you have none of this for any row, say so explicitly rather than leaving it blank — it changes the recommendation
3. **Optional**: one line on what the feature does, and which large model is generating the responses today.

If you have fewer than 10 rows, say so — the check still runs but will decline to give a confident verdict and will tell you roughly how many more rows would help (usually 20-30).

## What it does — the procedure

1. **Checks sample size.** Notes if you're under 20 rows (directional only) or under 10 (declines a bare verdict, asks for more).
2. **Classifies input diversity.** Looks at every request and groups them by shape — do they share a fixed instruction template with only a few variable slots, or is each one structurally different? Counts distinct shapes relative to the total.
3. **Classifies output consistency.** Looks at every response and checks whether outputs follow a fixed, checkable structure (a JSON schema, a label from a closed set, a short template) versus open-ended free text with no fixed shape. Structured/short outputs distill far more reliably than long free-form generation.
4. **Applies whatever quality signal you gave it.** If you provided retry/edit/thumbs/downstream-success data, it computes what fraction of rows would survive a straightforward "clean" filter. If you gave none, it names that as a real gap rather than silently skipping it.
5. **Looks for teacher inconsistency.** Scans for near-identical requests that got meaningfully different responses. Even a couple of these in a small sample is a real finding — it means distillation would teach the small model to reproduce that inconsistency, not fix it.
6. **Gives one verdict**: GOOD CANDIDATE, MARGINAL, POOR CANDIDATE, or INSUFFICIENT DATA (if under 10 rows), based on how narrow and consistent your actual traffic is.
7. **Recommends a concrete quality-signal filter** for a real pipeline, grounded specifically in what was or wasn't in your sample — never a generic "filter for quality" placeholder. If no signal existed in your sample, it tells you exactly what to start capturing before connecting a real pipeline.
8. **Estimates how many clean training examples you'd likely need** as a rough planning band (roughly 300-800 for narrow structured output, 1,500-5,000 for moderate-complexity generation, 10,000+ or "probably too broad yet" for open-ended generation) — always labeled as a planning estimate, never a guarantee.
9. **Gives you one next step**: collect more signal, proceed to a real pipeline with the named filter, pilot on just the narrow subset of your traffic, or don't distill this yet.

## Exact output format

```
## Distillation Feasibility Check

**Sample**: <n> rows · task: <description or "not stated"> · current model: <model or "not stated">

**Verdict**: GOOD CANDIDATE / MARGINAL / POOR CANDIDATE / INSUFFICIENT DATA (LOW CONFIDENCE if n<20)

**Input diversity**: <n distinct shapes> out of <n> rows — narrow/moderate/broad, with 1-2 concrete examples.

**Output consistency**: structured/semi-structured/free-form — short description of the actual format observed.

**Quality signal available**: yes (describing what) / none present in this sample
- If present: <x of n> rows survive the proposed clean filter.
- If absent: named explicitly as a gap, with what to instrument.

**Teacher inconsistency found**: none observed / specific rows named with the request and the two differing responses.

**Recommended quality-signal filter for the real pipeline**: concrete rule, or "none available yet — instrument X first".

**Estimated SFT examples needed**: band — planning estimate, reasoning given.

**Next step**: one line.
```

## Rules this check always follows

- It will never give you a confident GOOD/MARGINAL/POOR verdict on fewer than 10 rows — it asks for more data instead.
- Under 20 rows, the verdict is always labeled LOW CONFIDENCE.
- It never invents request/response content you didn't paste, and never assumes a quality signal (retry, edit, thumbs, downstream success) existed if you didn't provide it.
- It never states a precise cost-reduction percentage or accuracy number — that requires real inference pricing and a held-out evaluation, which this check doesn't have. Everything here is a planning estimate.
- It never tells you this check replaces the real pipeline's eventual evaluation against held-out production traffic — treat its output as inputs to that pipeline, not a substitute for running it.
- It never assumes you're connected to Langfuse, Helicone, or any other logging platform — it only works on what you actually paste into the chat.
