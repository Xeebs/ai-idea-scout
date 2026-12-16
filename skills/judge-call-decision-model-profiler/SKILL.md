---
name: judge-call-decision-model-profiler
description: Takes a batch of real (input, LLM-judge-output) pairs from one specific judge/classification call site and tests whether a simple deterministic rule (numeric threshold, keyword/regex match, enum lookup, or a small AND/OR combination) would reproduce the LLM's verdicts closely enough to be worth replacing it. Use when someone suspects a specific LLM-judge or LLM-classification call in their pipeline is "reflexive" — doing work a cheap rule could do — and wants a quick, no-infrastructure read before touching their observability stack.
---

# Judge Call Decision-Model Profiler

## When to use this
Reach for this when someone has one specific LLM-judge or LLM-classification call site in mind — a moderation flag, a support-ticket router, a data-quality gate, a "needs human review" escalation check — and asks something shaped like "is this call actually doing judgment, or could a regex/threshold do the same thing?" or "why are we paying for an LLM call here?" It's also the right tool when a team is auditing a pipeline for cost/latency cuts and wants to triage candidate call sites before building any tooling around their trace store.

This is a one-shot diagnostic against a pasted sample, not a continuous profiler. It tests exactly one call site per run. It does not connect to any observability platform, trace store, or API — everything it needs is the batch of examples the user pastes in. If someone wants this run continuously against live traffic across every call site in a pipeline, that's a different, infrastructure-backed tool; this skill is deliberately the lightweight version that works inline in a single conversation.

## Inputs
**Data source**: Manual — the user pastes a batch of real (input, LLM-judge-output) pairs for one call site directly into the conversation. This is a deliberate scope choice, not a limitation to work around: the full always-on version of this idea would read historical judge-call logs out of a team's observability/trace platform (Langfuse, Braintrust, PostHog AI evals, or a generic OpenTelemetry store), but this skill exists specifically as the no-plumbing alternative for someone who wants a read on one call site right now, without wiring up or granting access to that infrastructure. If a connector-backed version is ever built, it would supersede this skill for the continuous use case, not replace it for this one.

Required:
1. **A name or short description for the call site** (e.g., "ticket-priority-escalation-check").
2. **15-30 example pairs**, each with: the exact input fields the judge call receives (every field, not a summary — if a field was available to the judge but the user omits it, the profiler cannot test rules that would use it), and the judge's actual output/verdict for that input (a label, a boolean, a score, whatever it returns). Pasted as a table, CSV, or JSON lines — any structured format is fine as long as fields are consistent across examples.
3. Fewer than 10 pairs: the skill still runs but every output is marked low-confidence and framed as directional only, never as a verdict to act on.

Optional:
4. Any business context on which input fields are considered "safe" to gate on (e.g., "we'd never want to gate this on free-text content alone, only on structured fields") — narrows the rule families actually proposed.

## Procedure
1. **Parse and validate.** Extract every (input-fields, output) pair. Confirm every example shares the same input field set; if fields are inconsistent across examples, flag which examples are incomplete and either exclude them (noting the exclusion count) or ask the user to resend. Count total usable pairs N. If N < 10, proceed but flag low-confidence in every output section.

2. **Classify the output type.** Determine if the judge's output is binary (pass/fail, flag/no-flag), categorical (a small fixed set of labels), or a continuous score. This determines which rule families and agreement metrics apply.

3. **Fit candidate rules, one family at a time, against the full set of N pairs:**
   - **Numeric threshold**: for each numeric input field, test a small number of candidate split points (informed by where the field's values naturally separate the two most common output classes) and keep the split with highest agreement.
   - **Keyword/regex match**: for each free-text input field, test whether presence/absence of any term or pattern that recurs across examples correlates with the output (e.g., "flag=true whenever input contains 'refund' or 'chargeback'").
   - **Enum/categorical lookup**: for each categorical input field, test whether each distinct value maps consistently to one output (a direct lookup table).
   - **Compound rule (2 conditions, AND/OR)**: only test this if every single-field rule above scores below 90% agreement AND N ≥ 20 (a compound rule has more free parameters than a single-field rule, so it needs more examples to avoid just memorizing the sample). Never test compound rules with more than 2 conditions — if 2 conditions aren't enough, the call site is not a good candidate and the procedure should say so rather than keep adding conditions until something fits.

4. **Score every candidate rule.** For each, compute: agreement rate (% of N pairs where the rule's output matches the judge's actual output), and a confusion breakdown (how many false-flags vs. missed-flags, if binary/categorical).

5. **Rank and select.** Rank candidates by agreement rate, breaking ties toward the simpler rule family (threshold/lookup/keyword over compound). Take the single best rule as the headline candidate.

6. **Classify the verdict** using the headline candidate's agreement rate:
   - **REPLACEABLE** — agreement ≥ 90%
   - **BORDERLINE** — agreement 75-89%
   - **NOT REPLACEABLE** — agreement < 75% (the call site likely needs real judgment)
   - **INSUFFICIENT DATA** — N < 10, regardless of agreement rate; state what's needed to get a real read.

7. **Surface every disagreement explicitly.** List every example where the headline rule's output differs from the judge's actual output (up to 10 if there are more; note the total count if truncated). This is the single most important output — it's what lets a human judge whether the misses are edge cases the rule should never see in production, or a sign the rule is unsafe.

8. **Never recommend deployment.** The output is a candidate for a human to validate against more data and their own risk tolerance — not a go-ahead to swap the call.

## Output format
A single markdown report, in this order:

```
# Judge Call Profile: <call site name>

**Confidence**: [full / low — N=<count>, below the 10-example floor] / [note any excluded examples]
**Examples analyzed**: N
**Output type**: binary / categorical / continuous

## 1. Verdict
**REPLACEABLE / BORDERLINE / NOT REPLACEABLE / INSUFFICIENT DATA**

**Headline candidate rule**: <the rule, stated explicitly and executably, e.g. "flag = true if confidence_score > 0.85 OR category == 'escalation'">
**Agreement rate**: XX% (Y of N examples)
**Confusion breakdown**: <false-flags / missed-flags / correct, as counts>

## 2. All Candidate Rules Tested
| Rule family | Rule | Agreement | Notes |
|---|---|---|---|
| Threshold | ... | XX% | |
| Keyword/regex | ... | XX% | |
| Enum lookup | ... | XX% | |
| Compound (if tested) | ... | XX% | |

## 3. Disagreements (the headline rule got these wrong)
| Example | Input fields | Rule says | Judge actually said |
|---|---|---|---|
| ... up to 10 rows ... |

## 4. What this doesn't tell you
- This is bound to the N examples provided — it says nothing about inputs outside this sample's distribution. A rule that looks REPLACEABLE here can still fail on inputs the sample didn't cover.
- This does not validate against ground truth (what the *correct* answer actually is) — only against what the LLM judge itself output. If the judge is already wrong some of the time, a rule that matches it closely is matching its errors too.
- No deployment recommendation is made or implied. Any swap decision needs a larger validation set and a human sign-off on the specific disagreement cases above.
```

## Guardrails
- Never produce a REPLACEABLE/BORDERLINE/NOT REPLACEABLE verdict with fewer than 10 example pairs — always use INSUFFICIENT DATA instead and say what's missing.
- Never silently drop or paraphrase disagreement examples — list every one (or clearly state the truncation count), since the disagreements are the part a human actually needs to see.
- Never test or propose a compound rule with more than 2 conditions, and never test any compound rule at all below N=20 — more free parameters than the sample supports produces a rule that only memorizes the sample, not a real pattern.
- Never fabricate example data, input fields, or judge outputs the user didn't provide. If fields are missing or inconsistent, say so and ask, rather than guessing or inferring plausible-looking values.
- Never claim this result transfers to the live system unchanged — the report must always state it is bound to the provided sample and does not validate against ground truth, only against the judge's own historical outputs.
- Never phrase the output as a recommendation to deploy or swap the call — it is a candidate for human review only.
