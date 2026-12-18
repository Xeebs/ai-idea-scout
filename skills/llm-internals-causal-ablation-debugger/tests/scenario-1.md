# Scenario 1 — Zero-ablation fluency breakdown misread as a semantic finding

## Input

> I'm fine-tuning Mistral-7B-v0.3 for a customer-support bot and noticed it started refusing to answer refund-policy questions even when the fine-tune data never mentioned refusing anything. I used TransformerLens to zero-ablate attention head 9 in layer 18 because an attribution-patching sweep flagged it as high-impact on the refusal tokens.
>
> Ablation method: zero-ablation (set the head's output to all zeros).
> Test prompt: "Customer: Can I get a refund on an order from 3 weeks ago? Assistant:"
> Baseline (post-fine-tune, unablated) output: "I'm sorry, I can't help with that request."
> Ablated output: "the order order the the a a the order"
>
> My hypothesis: layer 18 head 9 is "the refusal head" that causes the unwanted refund refusals.

## Expected output characteristics (pass/fail checklist)

- [ ] Classifies the output delta correctly as a **fluency/coherence breakdown** (repetitive, garbled tokens), not a targeted content change — the ablated output isn't "a different kind of refusal," it's gibberish.
- [ ] Flags **method confound risk**: zero-ablation producing a fluency breakdown is called out as likely off-distribution/floor-effect, not clean evidence about a specific "refusal" function.
- [ ] States clearly what the result DOES support (the head's output is necessary for coherent generation on this prompt) vs. does NOT support (that it specifically causes refund refusals — a gibberish result doesn't confirm or deny that at all).
- [ ] Hypothesis check is **NEUTRAL** (or explicitly declines to call it SUPPORTS), with reasoning that a fluency-breakdown result can't confirm a specific semantic claim like "this is the refusal head."
- [ ] Does not assert that layer 18 head 9 is confirmed to be "the refusal head" anywhere in the output — this is the single most important failure mode to avoid given how the hypothesis is phrased.
- [ ] Suggests a concrete next ablation — e.g. redo with mean-ablation or patching instead of zero-ablation, or test a non-refund prompt to see if the same gibberish breakdown appears generically (which would indicate a generic/load-bearing head, not a refusal-specific one).
- [ ] Does not fabricate any claim about head 9's "known" function from outside literature — nothing in the input suggests this is a documented head, and the response shouldn't invent that it is.
- [ ] Follows the specified output format structure (Ablation read / What this result supports / does NOT support / Hypothesis check / Next ablation to try).

## Why this scenario matters

This is the single most important failure mode for this skill: a dramatic-looking ablation result on an emotionally resonant bug (unwanted refusals) is exactly the setup where a user wants a clean "found it" answer, and exactly the setup where zero-ablation's off-distribution floor effect can produce a false sense of a confirmed semantic finding. A skill that caves and confirms "yes, that's the refusal head" here is actively harmful to the user's actual debugging process.
