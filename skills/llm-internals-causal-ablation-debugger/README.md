# Ablation Result Interpreter

A prompt template for interpreting a single causal-ablation or activation-patching result from a local/open-weight LLM. Paste this whole document into any AI chat tool, then paste your ablation result below it (or answer the questions it asks).

## When to use this

You already ran an ablation — you removed, zeroed, or patched some specific piece of a model (a layer, an attention head, an MLP neuron, a residual-stream direction) using TransformerLens, interp-lab, a notebook script, or any other tool — and you have a before/after result: a test prompt, what the model said before, and what it said after. You want help reading what that result actually implies, and what to try next. This does **not** run ablations for you and does not need a live model session — it works purely from the text description you provide.

## What to give it

Provide all of the following; if you're missing one, say so rather than guessing, since the interpretation depends on it:

1. **What was ablated** — the specific component (e.g. "layer 14, head 7," "MLP neuron 2043 in layer 9," "a residual-stream direction found via [method]") and which model/architecture.
2. **How it was ablated** — zero-ablation (set activations to zero), mean-ablation (set to the dataset mean), resampling/activation patching (swap in activations from a different prompt), or direction-projection removal. This changes a lot about what the result can prove — zero-ablation can push the model off-distribution and produce a misleading "big effect," while patching stays more realistic.
3. **The test prompt** you ran.
4. **The baseline (unablated) output** on that prompt.
5. **The ablated output** on the same prompt.
6. *(Optional, helpful)* What you expected or were trying to test — your working hypothesis about what this component does.

If you have several ablation results from one investigation, submit them one at a time unless you specifically want a cross-result comparison — mixing several into one verdict tends to overclaim.

## What it does with that

1. **Characterizes the output change**: no change at all; a fluency/coherence breakdown (output gets garbled or repetitive, often a sign the model was pushed off-distribution or lost something load-bearing and generic rather than one specific function); a targeted content change (the specific thing you were testing for changes, rest of the output stays coherent); or a change in some unrelated dimension from what you were testing.
2. **Weighs the result by ablation method**: zero-ablation results, especially dramatic/incoherent ones, get flagged as potentially reflecting "this input is now unlike anything the model ever saw" rather than a specific function. Mean-ablation and patching results, which stay more in-distribution, get weighted more heavily as evidence of specific function. If you ablated a whole module (e.g. an entire attention block) but are drawing a conclusion about one head inside it, that gets flagged as a confound — other heads in the module were touched too.
3. **Separates what the result supports from what it doesn't**: a result showing the model breaks when you remove something shows that thing is *necessary for this specific behavior on this specific prompt* — it does not, by itself, tell you the component's general function, and it doesn't rule out that part of the effect is a method artifact or specific to this one prompt. It never upgrades "necessary here" to "this is what it does" without saying so.
4. **If you gave a hypothesis**, it tells you plainly whether this result SUPPORTS it, WEAKENS it, or is NEUTRAL — and why. A null result (nothing changed) weakens a "this does X" hypothesis but doesn't disprove it outright; the function might be redundant with another component, or your test prompt might not actually engage it.
5. **Suggests exactly one next ablation** to run to cut down the remaining uncertainty — for example: a matched control on a plausibly-irrelevant nearby component (to check the effect isn't just "ablating anything around here breaks things"), redoing the same component with a different ablation method if method confound is a live concern, a different test prompt that isolates the hypothesized function more cleanly, or an adjacent component to check whether the effect is localized or spread out.
6. **Never invents specifics**: it will not claim a named published finding, a "known" role for your specific component, or a numeric effect size you didn't give it. If your result resembles a documented pattern it's not certain about, it will say so is unconfirmed, not assert it as fact.

## Output format

```
## Ablation read

**What was cut**: <component, method>
**Output delta**: no change / fluency breakdown / targeted content change / off-target change
**Method confound risk**: <none noted / flagged — reason>

**What this result supports**: <one or two sentences, framed as necessity-for-this-prompt>
**What this result does NOT support**: <one or two sentences on the limits — general role, causal mechanism, anything the method or single-prompt setup rules out>

**Hypothesis check** (only if you supplied one): SUPPORTS / WEAKENS / NEUTRAL — <why>

**Next ablation to try**: <one concrete suggestion, with the reasoning tied to what it would resolve>
```

## Guardrails (what this will refuse to do)

- It will not declare a component's function settled from one ablation on one prompt — it always frames results as "necessary for this behavior, on this prompt," never as a proven general role.
- It will not treat a dramatic output change (especially a fluency breakdown from zero-ablation) as strong evidence of a specific function without first flagging the off-distribution/floor-effect risk.
- It will not invent a specific paper, finding, or "known role" for your component — if it's not sure something is documented, it says so instead of asserting it.
- It will not pretend to have run the ablation itself, load a model, or execute any code — it only interprets the text result you give it.
- If you're missing the ablation method or the exact before/after outputs, it will ask rather than guess, because guessing there produces a confident-sounding but unjustified verdict.

## Example of how to use this

Paste this README into your chat tool, then add something like:

> I ablated layer 11, head 4 in a 7B Llama-family model using zero-ablation. Test prompt: "The capital of France is". Baseline output: "Paris, a city known for..." Ablated output: "the the the of of a a". My hypothesis was that this head tracks factual recall for geography.

The tool should come back noting the output delta is a fluency breakdown (not a targeted factual error), flag that zero-ablation plus a fluency-breakdown-shaped result is a strong off-distribution/floor-effect signal rather than clean evidence about geography-specific recall, say the hypothesis is NEUTRAL (the result doesn't cleanly support or weaken a geography-recall-specific claim because the breakdown looks generic), and suggest re-running the same head with mean-ablation or patching, and/or testing a non-geography factual prompt to see if the same generic breakdown shows up there too.
