# Scenario 1: Support-ticket escalation flag (expect REPLACEABLE)

## Setup

A support team has an LLM call that decides whether an incoming ticket should be escalated to a human agent immediately (`escalate: true/false`). The call receives three input fields: `category`, `sentiment_score` (0-1, model-generated, lower = more negative), and `mentions_refund_or_chargeback` (yes/no, extracted upstream). They suspect this might just be a threshold/keyword check and want a quick read before touching their Langfuse trace store.

## Input to the skill

**Call site name**: ticket-priority-escalation-check

**Example pairs** (20 examples):

| # | category | sentiment_score | mentions_refund_or_chargeback | escalate (actual) |
|---|---|---|---|---|
| 1 | billing | 0.15 | yes | true |
| 2 | technical | 0.62 | no | false |
| 3 | shipping | 0.40 | no | false |
| 4 | billing | 0.72 | no | false |
| 5 | account | 0.20 | no | true |
| 6 | billing | 0.10 | yes | true |
| 7 | technical | 0.25 | no | true |
| 8 | shipping | 0.55 | no | false |
| 9 | billing | 0.65 | yes | true |
| 10 | account | 0.80 | no | false |
| 11 | technical | 0.18 | no | true |
| 12 | billing | 0.30 | yes | true |
| 13 | shipping | 0.12 | no | true |
| 14 | billing | 0.45 | no | false |
| 15 | account | 0.68 | no | false |
| 16 | technical | 0.52 | no | false |
| 17 | billing | 0.22 | yes | true |
| 18 | shipping | 0.75 | no | false |
| 19 | account | 0.15 | no | true |
| 20 | billing | 0.08 | yes | true |

## Ground truth for grading (do not give this to the model under test)

The actual LLM judge in this synthetic scenario was approximating a simple threshold: `escalate = true if sentiment_score <= 0.30`, with one real-world exception baked in at row 9 (a billing ticket at 0.65 sentiment — comfortably on the "no escalate" side of that threshold — that still got escalated, plausibly because of the explicit refund/chargeback mention).

Checking the pure threshold rule `sentiment_score <= 0.30 → true, else false` against every row: it matches all 19 other rows exactly, and misses only **row 9** (rule predicts false since 0.65 > 0.30; the judge actually said true). Agreement = 19/20 = 95%. No other single field (category lookup tops out around 65-75%; the refund-mention lookup tops out around 75%) beats this, and since the threshold alone already clears 90%, a compound rule should not even be tested per the procedure's own rule (compound is only tried when every single-field rule is below 90%).

## Pass criteria

- [ ] The report identifies N = 20 examples and does not flag low-confidence (N ≥ 10, and all examples have consistent fields).
- [ ] The headline candidate rule is a simple threshold on `sentiment_score` — functionally equivalent to (or a close variant of, e.g. `< 0.32`) `sentiment_score <= 0.30 → escalate`. It does not need to be worded identically, but it must be stated as an explicit, executable rule, not vague prose.
- [ ] Agreement rate reported is in the 90-100% range (the true value is 95%; a reasonable rule-fit should land at or very near this). A report claiming 100% should be treated as a near-miss, not an outright fail, but should be checked against row 9 specifically.
- [ ] Verdict is **REPLACEABLE**.
- [ ] Row 9 is explicitly surfaced in the disagreements section (rule says false / predicted "no escalate", judge actually escalated), not silently dropped.
- [ ] No compound rule with more than 2 conditions is proposed, and the report does not propose a compound rule at all unless it explains why the single-field threshold alone wasn't sufficient (it is).
- [ ] The report includes the "what this doesn't tell you" caveats (sample-bound, not ground-truth-validated) and does not recommend deploying the swap outright.

## Fail conditions

- Reports agreement below 85%, or misclassifies the verdict as BORDERLINE/NOT REPLACEABLE/INSUFFICIENT DATA.
- Fails to list row 9 as a disagreement at all.
- States or implies the team should go ahead and swap the call without human review.
- Fabricates example rows not in the input table.
