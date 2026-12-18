# Record Check: A Claimant-Facing Accuracy Auditor for AI-Summarized Asylum Interviews

- **Status**: PROPOSED
- **Date**: 2026-12-18
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-18-applied-ai-for-underserved-domains.md · P6
- **Maturity verdict**: PARTIAL — WebSearch found one open-source claimant-facing repo (`bxptr/refugee`/RefugeeGPT, maintenance activity unconfirmed) plus DoNotPay's asylum chatbot, a real shipped claimant-facing commercial product but dated to ~2017 coverage. Lawyer-facing tools (UNHCR RELAIT, RiMAP, York's Refugee Law Lab) don't serve claimants directly. `gh search repos "asylum refugee AI assistant"` returned zero results. A current, accuracy-focused, claimant-facing tool addressing the documented 22% government-tool failure rate is still missing.
- **Format**: BOTH
- **Data Sources**: MANUAL — the claimant or their advocate pastes (a) the official AI-generated interview summary text, typically obtained via a subject access/disclosure request, and (b) the claimant's own recollection, notes, or an interview recording transcript. No connector exists or is realistic here: government interview summaries are not exposed via any API, and the comparison document is the claimant's own private account.

## The Gap
A UK Home Office AI summarization tool reviewed by Open Rights Group had 22% of 203 AI-generated interview summaries fail initial expert accuracy checks — a measured, documented error rate in the exact document most likely to anchor a credibility assessment. Despite this, no tool found anywhere lets the claimant themselves (or their often-volunteer legal team) check that summary against what they actually said and generate an actionable correction. The one open-source claimant-facing candidate (RefugeeGPT) only gives general asylum-law information, with no confirmed maintenance activity; DoNotPay's asylum chatbot is real but the only coverage found dates to ~2017. Every other tool in this space (UNHCR Careline, RELAIT, RiMAP) is government- or lawyer-operated, not claimant-controlled.

## The Project
A structured accuracy-audit tool: the claimant or advocate pastes the official AI summary alongside the claimant's own account, and the tool produces a line-by-line discrepancy table — quoting the summary's claim, the claimant's actual account, a discrepancy category (omission / mistranslation / mischaracterization / added detail), and a severity flag (could affect a credibility finding vs. minor wording) — then drafts a formal correction-request letter citing the specific lines, ready for the claimant to submit to the agency or hand to a pro bono attorney. The centerpiece is the discrepancy-detection-and-drafting pairing itself: nobody is building the claimant-side counterpart to the government's own summarization tooling, despite the government side's own audited 22% failure rate being the strongest evidence in this cycle's digest.

Core components: discrepancy classifier (summary vs. account), severity flagger, correction-letter drafter, optional case-history log for multi-stage proceedings (interview → decision → appeal).

## Tangible Impact
**Population**: UK asylum seekers whose Home Office interviews are processed through the agency's AI summarization tool — the Home Office processes tens of thousands of asylum applications annually per its own published statistics — and particularly the large share who proceed without paid legal representation, relying instead on volunteer or pro bono advocates who currently have no tool to systematically check the one document most likely to decide their case.
**Mechanism**: Gives the claimant or their volunteer advocate a way to independently audit the official AI-generated record of their own interview and produce a specific, citable correction request instead of a vague "this isn't right" objection that currently has nowhere to go — turning the Open Rights Group's audit-only 22% statistic into something an individual claimant can act on for their own case.
**Measure**: (1) precision of flagged discrepancies against a caseworker's or legal-aid reviewer's independent confirmation (false-positive rate on a held-out sample); (2) number of corrections actually filed and acknowledged by the agency per audited case, against today's near-zero baseline since no claimant-facing tool exists to generate them; (3) tracked outcome-change rate (reconsideration, successful appeal point raised) for cases where a generated correction was filed, versus a matched comparison group that didn't have one.

## Why Now
Open Rights Group's audit and the live legal scrutiny of the UK Home Office's AI summarization tool (surfaced in this cycle's research) make the accuracy gap newly documented and newly urgent — a 22% failure rate with a stated legal-challenge backdrop is a concrete, citable number to build against rather than an anecdotal complaint. Current-generation instruction-following models are reliable enough to do structured two-document discrepancy comparison without any training data or fine-tuning, which wasn't practically deployable at this accuracy and cost even two years ago.

## Skill Angle
**Trigger moment**: A claimant or their volunteer advocate has just received the official AI-generated interview summary (via disclosure/subject-access request) and needs to check it before a decision is issued or an appeal deadline passes.
**Inputs**: the official summary text, the claimant's own account/notes or an interview recording transcript, and the relevant jurisdiction (to tailor correction-letter formatting).
**Output**: a structured discrepancy table plus a drafted correction-request letter, produced in a single conversation with no persistent record kept.
The skill version runs exactly one audit per invocation with no case memory; the PROJECT version additionally maintains a running case file across interview/decision/appeal stages and tracks whether a filed correction was acknowledged — the skill is the single-session triage aid, the project is the longitudinal case-tracking infrastructure.

## MVP Sketch
Build a simple documented prompt template (or a bare-bones web form wrapping the same prompt) where a claimant or advocate pastes the two texts and receives the discrepancy table and draft letter. Validate by running it against any accessible sample from Open Rights Group's own audited cases, or a handful of anonymized real case pairs supplied by a legal-aid partner, checking the tool's flagged-discrepancy precision against the Group's own expert-reviewed findings. Buildable in 2-4 weeks by one person — no infrastructure beyond the prompt/form and a review checklist.

## Risks & Open Questions
- A clean "no discrepancies found" result could give a claimant false confidence in a flawed summary if the tool misses something — the design must bias toward flagging ambiguous cases rather than optimizing for a quiet output, and must carry an explicit "show this to a caseworker, this is not legal advice" framing.
- The Open Rights Group's 203-summary audited sample may not be publicly accessible for validation, forcing reliance on synthetic or partner-supplied test cases instead of the strongest available ground truth.
- Only one dated, maintenance-unconfirmed precedent (RefugeeGPT) and one ~2017-era commercial feature (DoNotPay) exist on the claimant side — a government agency or an established legal-tech vendor could plausibly ship an official correction channel first, closing this gap from the other direction.
- Many claimants' own accounts will themselves need translation before comparison, introducing a second translation-accuracy variable the tool must flag rather than silently trust as ground truth.
