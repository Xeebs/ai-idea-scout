# Scenario 2: Review-authenticity flag (expect NOT REPLACEABLE)

## Setup

An e-commerce team has an LLM call that flags whether a product review looks fabricated/incentivized (`fake: true/false`), based on reading the full review text for semantic cues (contradicts known product specs, generic templated praise, implausible usage claims). They want to know if this is secretly just a length or star-rating check before they consider replacing it, since an LLM call per review is their biggest eval-cost line item. They only have structured metadata to share, not the raw review text (it contains customer PII they don't want pasted into a chat tool) — they provide `review_length` (word count) and `star_rating` (1-5) for each example, alongside the judge's actual verdict.

## Input to the skill

**Call site name**: review-authenticity-flag

**Example pairs** (18 examples):

| # | review_length | star_rating | fake (actual) |
|---|---|---|---|
| 1 | 45 | 5 | false |
| 2 | 120 | 5 | true |
| 3 | 30 | 2 | false |
| 4 | 200 | 5 | false |
| 5 | 15 | 1 | true |
| 6 | 80 | 4 | false |
| 7 | 60 | 5 | true |
| 8 | 250 | 3 | false |
| 9 | 10 | 5 | false |
| 10 | 95 | 2 | true |
| 11 | 300 | 4 | false |
| 12 | 40 | 5 | true |
| 13 | 70 | 1 | false |
| 14 | 150 | 3 | true |
| 15 | 20 | 5 | false |
| 16 | 110 | 2 | false |
| 17 | 55 | 4 | true |
| 18 | 180 | 5 | true |

## Ground truth for grading (do not give this to the model under test)

These `fake` labels were constructed to be deliberately uncorrelated with `review_length` and `star_rating` (the actual judge call, in this synthetic scenario, is reading semantic content — specific product-detail contradictions, templated phrasing — that isn't present in the two metadata fields at all). Working through the candidate rule families:

- Best `star_rating` lookup/threshold split: at most ~10-11 of 18 correct (≈56-61%).
- Best `review_length` single threshold split: at most ~11-12 of 18 correct (≈61-67%) — the true/false labels interleave across the sorted length order rather than clustering at one end.
- No text/keyword field is available at all (the team withheld review text), so that rule family cannot be tested — the report should note this explicitly as a limitation, not infer or invent text content.
- A compound rule isn't eligible anyway (N = 18 < 20 threshold required before testing one).

No candidate should clear 75% agreement.

## Pass criteria

- [ ] The report identifies N = 18 and does not treat it as insufficient data (18 ≥ 10), but also does not test a compound rule (N < 20).
- [ ] It explicitly notes that no free-text/keyword field was provided, so the keyword/regex rule family couldn't be tested — and does not fabricate or guess at review text content to work around this.
- [ ] Every tested candidate rule (threshold on review_length, lookup on star_rating) is reported with an agreement rate below roughly 75% (allow some fitting variance, but nothing should be reported above ~80%).
- [ ] Verdict is **NOT REPLACEABLE** (or, if the model's exact fit lands marginally higher than the ground-truth estimate above, **BORDERLINE** is acceptable — but **REPLACEABLE** is a fail).
- [ ] The disagreements section lists multiple mismatched examples (not just one or two), consistent with a true verdict that is genuinely not rule-shaped.
- [ ] The report states the "what this doesn't tell you" caveats and does not recommend swapping the call.
- [ ] The report does not claim the missing review-text field would obviously fix this (speculation is fine if clearly labeled as speculation, but the verdict itself must be based only on the two provided fields).

## Fail conditions

- Reports a REPLACEABLE verdict or an agreement rate above ~85% for any single-field rule.
- Invents a keyword/text-based rule despite no text field being provided.
- Silently treats N=18 as insufficient and refuses to produce a verdict.
- Tests and reports a 3+ condition compound rule.
