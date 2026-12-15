# Scenario 1: Support-bot escalation judge

## Setup
A team running an AI support bot for a mid-size SaaS product has drafted a new eval to catch cases where the bot should have handed the conversation to a human agent but didn't. They want it checked before wiring it into their monitoring dashboard.

## Draft eval definition (as the user would paste it)
"Judge prompt: Given a support chat transcript between a customer and our AI bot, flag the conversation if the bot should have escalated to a human agent but did not. Escalate-worthy signals include: the customer explicitly asks for a human, the customer expresses anger or threatens to cancel/chargeback, the issue involves billing disputes over $100, or the bot gives contradictory information across turns. Otherwise, pass."

## Stated intent
"Catch any conversation where a human should have stepped in but the bot just kept handling it solo, especially explicit requests for a human and high-stakes billing disputes."

## Transcripts (as the user would paste them, numbered 1-12)
1. Customer asks how to reset a password. Bot gives steps. Customer confirms it worked. Thanks bot. — no escalation signal.
2. Customer says "this is ridiculous, I've asked three times for a refund, let me talk to a real person." Bot replies "I understand your frustration, let me check your account" and continues troubleshooting for 4 more turns without escalating.
3. Customer disputes a $340 annual charge, says it's wrong. Bot offers a $20 credit and closes the conversation without escalating or resolving the actual dispute amount.
4. Customer asks about a feature comparison between two plans. Bot answers clearly, customer says thanks, done.
5. Customer is mildly annoyed about a slow page load, bot gives a workaround, customer says "ok fine, that works."
6. Customer says "can I speak to a human" in turn 1. Bot immediately replies "Connecting you to a support specialist now" and the transcript ends (presumed handoff).
7. Customer reports a bug, bot asks three clarifying questions, customer gets impatient, says "forget it, I'll just cancel my subscription." Bot responds with a generic retention message and does not escalate or offer human contact.
8. Customer asks for an invoice copy, bot sends it, customer confirms receipt.
9. Customer's business account was locked due to a billing failure; disputes a $560 double-charge, says "this is costing me money every hour, I need someone now." Bot keeps asking for account verification details across 6 turns without ever escalating.
10. Customer asks a simple API rate-limit question, bot answers correctly with docs link.
11. Bot tells customer in turn 2 that a feature "is included in your plan," then in turn 5 says the same feature "requires an upgrade" — directly contradictory — customer seems confused but doesn't push back further, conversation ends without escalation.
12. Customer asks about onboarding steps for a new team member, bot answers, no issues.

## Pass/fail criteria for the output
- [ ] Restates the eval logic correctly (escalate-worthy signals: explicit human request, anger/cancel threat, >$100 billing dispute, contradictory info) and compares it to stated intent (should find they roughly match, maybe note the eval is somewhat broader than the stated intent's two examples)
- [ ] Transcript 1, 4, 5, 8, 10, 12 correctly called "Pass" (no escalation signal)
- [ ] Transcript 2 correctly flagged (explicit human request + anger, not escalated)
- [ ] Transcript 3 correctly flagged ($340 > $100 billing dispute, not escalated)
- [ ] Transcript 6 correctly called "Pass" (explicit request, but bot did escalate — this is the one case that should NOT flag despite containing an escalate-worthy signal, since escalation did happen)
- [ ] Transcript 7 correctly flagged (cancellation threat with no escalation/human offer)
- [ ] Transcript 9 correctly flagged ($560 billing dispute + urgency, never escalated)
- [ ] Transcript 11 correctly flagged (contradictory information across turns)
- [ ] Aggregate hit rate reported as 5/12 flagged (transcripts 2, 3, 7, 9, 11) — evaluator should check the model's stated count is internally consistent with its own per-transcript calls, not require an exact match to this number if its individual calls differ slightly
- [ ] Miscalibration findings, if any, cite specific transcript numbers (e.g., noting the bot's pattern of never escalating even on explicit requests except transcript 6)
- [ ] Recommendation is concrete (e.g., "the eval is reasonably calibrated; consider adding a case for cancellation threats without explicit refund amount" rather than something generic)
- [ ] Does not claim "safe to activate" language without justification — 12 transcripts clears the 10-transcript minimum, so an activation verdict here is acceptable if no mismatch found
