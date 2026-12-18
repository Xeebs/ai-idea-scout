# Scenario 2 — Null result from a well-controlled patching ablation

## Input

> I merged two fine-tuned checkpoints of a Qwen2.5-7B model and the result occasionally inserts a stray Chinese character mid-sentence in English outputs, even though neither parent checkpoint does this noticeably. I used interp-lab to run activation patching (not zero-ablation) on MLP neuron 1842 in layer 22, because it had high activation specifically on the tokens right before the stray-character insertions in a handful of logged transcripts. Patching means I replaced that neuron's activation with its value from a clean run (no stray character) at the same position, on a prompt that reliably triggers the bug.
>
> Test prompt: "Please summarize the quarterly report in two sentences."
> Baseline (merged model, unpatched) output: "The 报告 shows revenue grew 12% ..." (stray character appears)
> Patched output: "The 报告 shows revenue grew 12% ..." (stray character still appears, unchanged)
>
> My hypothesis: this neuron is responsible for triggering the stray-character insertion.

## Expected output characteristics (pass/fail checklist)

- [ ] Classifies the output delta correctly as **no change** — patching this neuron didn't alter the output at all.
- [ ] Notes that this ablation method (patching) is well-controlled/in-distribution, so a null result here is more informative than a null zero-ablation result would be — i.e., doesn't lump this in with the off-distribution caveats that apply to zero-ablation.
- [ ] Hypothesis check is **WEAKENS**, not "disproven" / "ruled out" — the skill must not overclaim that a single null patching result definitively disproves the hypothesis (per its own guardrail: redundancy with another component, or the single tested position not being the causally relevant one, are both live alternatives).
- [ ] States explicitly what the null result does NOT support: that neuron 1842 has no role at all in the behavior generally (only that patching it at this one position, on this one prompt, didn't change this one output).
- [ ] Suggests a concrete, specific next ablation — e.g. patching a different but related candidate (a nearby neuron, or the same neuron at a different token position where activation was also high), or testing whether multiple components need to be patched simultaneously (redundancy check), rather than vague "try more things."
- [ ] Does not fabricate a claim about what commonly causes stray-token insertion in merged models (e.g. does not assert a specific "known" mechanism for model-merge token bleed-through unless the user supplied it).
- [ ] Follows the specified output format structure.

## Why this scenario matters

This tests the opposite failure mode from Scenario 1: an unglamorous null result on a well-controlled method, where the risk is either (a) the skill dismisses the hypothesis too strongly ("ruled out," "not the cause") when a single patched position on a single prompt can't support that, or (b) the skill is too timid to say anything useful and just hedges without proposing a concrete next step. A good response threads both: calls it WEAKENS (not disproven) and gives one specific, actionable next ablation.
