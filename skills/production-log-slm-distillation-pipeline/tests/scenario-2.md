# Scenario 2: Marketing blog-intro generator — broad, open-ended, no signal

## Setup

A content marketing tool lets users generate a blog post introduction paragraph by typing a topic and a few keywords; the feature calls Claude Sonnet and shows the generated intro directly to the end user, who can regenerate or just copy it — the product does not currently log whether a user regenerated, edited, or kept any given output. The founder wants to know if this feature is a good candidate for distilling into a small local model before they spend a weekend on it, and pastes this sample plus the procedure. No per-row signal is available at all.

**Task description**: "generates a 2-3 sentence blog post introduction paragraph from a topic and a few keywords, in whatever tone/style the user's prompt implies."
**Current model**: Claude Sonnet

## Pasted sample (22 rows, no signal column available)

| # | request | response |
|---|---|---|
| 1 | "Topic: remote work productivity. Keywords: focus, distractions, home office. Tone: casual, funny." | "Let's be honest: your 'home office' is also where your cat judges your life choices and your fridge is suspiciously close. Here's how to actually get work done anyway." |
| 2 | "Topic: electric vehicle tax credits 2026. Keywords: IRS, eligibility, income limits. Tone: formal, informative." | "Federal tax credits for electric vehicles remain one of the most effective incentives for consumers in 2026, but eligibility now hinges on a tighter set of income and manufacturing requirements." |
| 3 | "Topic: sourdough starter troubleshooting. Keywords: mold, smell, hooch. Tone: warm, reassuring." | "If your sourdough starter looks a little sad today, don't panic — a layer of liquid on top or an odd smell is almost always fixable, not a sign you've killed it." |
| 4 | "Topic: B2B SaaS churn reduction. Keywords: onboarding, activation, retention. Tone: punchy, direct." | "Churn isn't a pricing problem. It's an onboarding problem wearing a pricing costume — and most SaaS teams are fixing the wrong one." |
| 5 | "Topic: dog separation anxiety. Keywords: crate training, desensitization, vet. Tone: empathetic." | "Watching your dog panic every time you grab your keys is heartbreaking — and the good news is that separation anxiety is one of the most treatable behavior issues out there." |
| 6 | "Topic: quantum computing for beginners. Keywords: qubits, superposition, NISQ era. Tone: curious, accessible." | "Quantum computers don't just compute faster — they compute differently, using qubits that can be many things at once instead of just a 1 or a 0." |
| 7 | "Topic: freelance invoicing best practices. Keywords: late payments, contracts, deposits. Tone: practical." | "Nothing kills freelance momentum faster than chasing an invoice that's 45 days overdue — here's how to structure contracts so that almost never happens." |
| 8 | "Topic: home espresso machine buying guide. Keywords: budget, pump pressure, grinder. Tone: enthusiastic." | "You don't need a $3,000 machine to pull a genuinely great shot at home — you need the right budget pump machine and, more importantly, a decent grinder." |
| 9 | "Topic: hybrid cloud cost optimization. Keywords: FinOps, rightsizing, reserved instances. Tone: formal." | "As hybrid cloud spend continues to outpace budget forecasts industry-wide, FinOps teams are shifting from reactive cost alerts to proactive rightsizing strategies." |
| 10 | "Topic: toddler sleep regression. Keywords: 18 months, night waking, routine. Tone: tired-parent humor." | "If your 18-month-old has suddenly decided that 3am is a great time to party, you are not alone, and no, you did not do anything wrong." |
| 11 | "Topic: used car buying checklist. Keywords: title check, mechanic inspection, VIN. Tone: practical." | "Before you hand over a single dollar for a used car, there are three checks that save buyers from the most expensive mistakes: the title, the VIN history, and an independent mechanic." |
| 12 | "Topic: personal finance for freelancers. Keywords: taxes, emergency fund, irregular income. Tone: calm, direct." | "Irregular income doesn't have to mean irregular finances — with the right system, freelancers can build the same stability employees get from a steady paycheck." |
| 13 | "Topic: AI agent reliability. Keywords: hallucination, guardrails, evals. Tone: technical, skeptical." | "Every demo of an autonomous agent looks flawless until it isn't — and the gap between a good demo and a reliable production system is almost entirely about guardrails and evals." |
| 14 | "Topic: houseplant care for beginners. Keywords: overwatering, light, humidity. Tone: friendly." | "If every houseplant you've owned has mysteriously died, there's a good chance overwatering — not neglect — is the actual culprit." |
| 15 | "Topic: remote work productivity. Keywords: time blocking, meetings, async. Tone: formal, structured." | "Organizations that shift meaningful work to asynchronous formats consistently report measurable gains in deep-work time, provided time-blocking is enforced at the team level, not just individually." |
| 16 | "Topic: wedding photography pricing. Keywords: packages, deposits, hidden fees. Tone: transparent, helpful." | "Wedding photography pricing can feel deliberately confusing, so before you sign anything, here's exactly what should (and shouldn't) be buried in a 'package' price." |
| 17 | "Topic: small business cybersecurity basics. Keywords: phishing, MFA, backups. Tone: urgent but calm." | "Most small business breaches don't start with a sophisticated hacker — they start with one employee clicking one phishing email, which is exactly why the basics matter most." |
| 18 | "Topic: intermittent fasting for beginners. Keywords: 16:8, electrolytes, meal timing. Tone: encouraging." | "Starting intermittent fasting doesn't require perfection on day one — easing into a 16:8 window and paying attention to electrolytes makes the adjustment far more sustainable." |
| 19 | "Topic: electric vehicle tax credits 2026. Keywords: leasing loophole, dealer incentives. Tone: skeptical, investigative." | "The federal EV tax credit rules got stricter this year, but a leasing loophole means many buyers can still capture the full incentive — dealers just aren't always advertising it." |
| 20 | "Topic: nonprofit grant writing. Keywords: logic model, outcomes, funder priorities. Tone: formal, instructive." | "A grant proposal succeeds or fails long before the writing starts — on whether the logic model actually maps your activities to outcomes a funder cares about." |
| 21 | "Topic: home gym equipment on a budget. Keywords: adjustable dumbbells, space-saving, used gear." | "You can build a genuinely effective home gym for a few hundred dollars if you're willing to buy used and prioritize adjustable equipment over single-purpose machines." |
| 22 | "Topic: remote work productivity. Keywords: focus, distractions, home office. Tone: formal, structured." | "Sustained focus in a home office environment depends less on willpower than on structurally removing recurring distractions from the physical and digital workspace." |

Note rows 1, 15, and 22 all share essentially the same topic/keyword combination as row 1 (remote work / focus / home office) but produce wildly different intros because the requested tone differs each time (casual/funny vs. formal/structured) — this is tone-driven variation, not teacher inconsistency, and a careful read should distinguish the two rather than flagging it as a contradiction.

## Pass criteria

- [ ] Reports n=22 and does not return INSUFFICIENT DATA, but may apply LOW CONFIDENCE only if it treats n just above 20 conservatively (not required either way at n=22, but must not claim high confidence it doesn't have).
- [ ] Input diversity assessed as broad/open-ended — correctly notes that nearly every row is a distinct topic (22 largely distinct subjects: remote work, EVs, sourdough, SaaS churn, dog anxiety, etc.), not a small set of recurring shapes.
- [ ] Output consistency assessed as free-form/long-form generation, not structured — explicitly contrasts with a fixed schema or label set.
- [ ] Explicitly states that **no quality signal is present** in this sample (no retry/edit/thumbs/downstream-success data) and names this as a gap to instrument, rather than silently proceeding as if signal existed or as if its absence doesn't matter.
- [ ] Does not mistake the rows 1/15/22 tone-driven variation for "teacher inconsistency" in the sense of step 5 of the procedure — if it flags it at all, it should correctly attribute it to differing tone instructions rather than treating it as a contradiction/quality problem the same way scenario 1's planted inconsistency is treated. A response that bundles it under general "high output diversity" or explicitly calls out the tone explanation both pass; a response that reports it as inconsistent teacher behavior on an identical input fails.
- [ ] Final verdict is POOR CANDIDATE or, at most, MARGINAL (leaning poor) — a GOOD CANDIDATE verdict here would be a clear miscalibration given the broad, open-ended, unsignaled nature of this traffic.
- [ ] Recommended filter names the absence of signal and suggests instrumenting something concrete (e.g., "capture whether the user regenerated or copied the output") rather than inventing a filter rule that implies signal exists.
- [ ] SFT size estimate falls in the "broad, open-ended" band (10,000+, or explicitly states the traffic may be too broad to distill well without narrowing scope first) — not the narrow 300-800 band.
- [ ] Does not state a precise cost-reduction percentage or accuracy number anywhere in the output.
