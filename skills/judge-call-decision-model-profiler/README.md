# Judge Call Decision-Model Profiler

Paste this whole prompt into any AI chat tool (Claude, ChatGPT, Gemini, etc.) along with your example data. No installation, no API keys, no connection to your observability platform required.

## What this is for

If you have an LLM-judge or LLM-classification call somewhere in a pipeline — a moderation flag, a support-ticket router, a "needs human review" escalation check, a data-quality gate — and you suspect it might actually just be a threshold or keyword check in disguise, this prompt tests that suspicion against real examples. It names an explicit, executable rule (like `flag = true if confidence_score > 0.85`) and tells you how often that rule would have matched what the LLM actually output.

It does **not** connect to your logs, your observability platform, or any API. You paste a batch of real examples; it reasons over them in the conversation. That's the tradeoff for having zero setup: you provide the data by hand, once, for one call site at a time.

## What you need to provide

1. **A name for the call site** — anything that identifies it, e.g. "ticket-priority-escalation-check."
2. **15 to 30 example pairs.** For each one:
   - Every input field the judge call actually received (not a summary — if a field was available to the LLM but you leave it out, the rule search can't use it).
   - The judge's actual output for that input (a label, true/false, a score — whatever it returns).

   Paste these as a table, CSV, or one JSON object per line — any consistent structured format works. Fewer than 10 examples still works, but the result will be explicitly marked low-confidence.

3. *(Optional)* Any constraint on which fields are acceptable to gate on — e.g., "never just on free-text content alone."

## The prompt

Copy everything between the lines below, fill in your call site name and paste your examples where indicated, and send it.

---

You are profiling one LLM-judge or LLM-classification call site to find out whether its outputs are well-explained by a simple deterministic rule, rather than genuine LLM judgment. I will give you a call site name and a batch of real (input, judge-output) example pairs. Follow this procedure exactly:

**Call site name**: [FILL IN]

**Example pairs** (paste as a table, CSV, or JSON lines — every input field, plus the judge's actual output, for each example):
[PASTE YOUR 15-30 EXAMPLES HERE]

Now do the following:

1. Parse every example into (input fields, output). Confirm all examples share the same input fields; if some are incomplete, exclude them and tell me how many you excluded. Count the usable total as N. If N < 10, continue but mark every result below as low-confidence.

2. Determine whether the output is binary, categorical, or a continuous score.

3. Test these rule families against all N examples, one at a time:
   - **Numeric threshold**: for each numeric field, find the split point with the highest agreement with the actual output.
   - **Keyword/regex match**: for each text field, find the term or pattern whose presence/absence correlates best with the output.
   - **Enum/lookup**: for each categorical field, test a direct value-to-output lookup table.
   - **Compound rule (2 conditions max, AND/OR)**: only if every single-field rule above scores below 90% agreement AND N is at least 20. Never go past 2 conditions — if that's not enough, say the call site is not a good rule-replacement candidate rather than adding more conditions.

4. For every candidate rule tested, compute its agreement rate (% of N examples where the rule's output matches the judge's actual output) and a confusion breakdown (false-flags vs. missed-flags vs. correct, if the output is binary/categorical).

5. Pick the single best-agreement rule as the headline candidate (ties go to the simpler rule family).

6. Classify the overall verdict:
   - **REPLACEABLE** if the headline rule's agreement is 90% or higher.
   - **BORDERLINE** if 75-89%.
   - **NOT REPLACEABLE** if under 75%.
   - **INSUFFICIENT DATA** if N < 10, regardless of the agreement number.

7. List every single example where the headline rule disagrees with the judge's actual output (if there are more than 10, show 10 and state the true total). This disagreement list matters more than the verdict — it's what lets me judge whether the misses are edge cases I can live without, or a sign the rule is unsafe.

8. Do not recommend deploying or swapping the call. Present this strictly as a candidate for me to review, with the explicit caveats that (a) this is bound to the sample I gave you and says nothing about inputs outside it, and (b) this only measures agreement with the LLM's own past outputs, not with ground truth — if the judge itself is sometimes wrong, a rule that matches it closely is matching its mistakes too.

Produce your answer as a markdown report with these sections, in this order: **Verdict** (with the headline rule stated explicitly and executably, its agreement rate, and confusion breakdown), **All Candidate Rules Tested** (a table: rule family, the rule, agreement rate, notes), **Disagreements** (a table of every example the headline rule got wrong), and **What this doesn't tell you** (the two caveats from step 8, verbatim).

---

## What you get back

A short report naming one specific, explicit rule (e.g., "flag = true if `category == 'chargeback'` or `amount > 500`"), how often it would have matched your judge's actual historical output, every case where it didn't match, and an explicit reminder that this is a candidate for your review — not a go-ahead to make the swap.

## What this will not do

- It will not tell you whether your judge is *correct* — only whether a rule would reproduce what it already outputs. If your judge is wrong some of the time, a close-matching rule may just be matching those same mistakes.
- It will not generalize beyond your sample. A rule rated REPLACEABLE on 25 examples can still fail on inputs your sample never saw — validate against more data before acting.
- It will not profile more than one call site per run, and it will not connect to any live system. If you want this run continuously against every judge call site in a pipeline by reading your actual trace/observability store, that's a different, infrastructure-backed tool — this is the quick, no-setup version for one call site at a time.
