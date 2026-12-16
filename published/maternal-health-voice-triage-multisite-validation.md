# Multi-Site Proof: An Externally-Validated Deployment Protocol for Maternal-Health Voice Triage

Three different teams, on three continents, have each built a maternal-health voice or chat triage tool for frontline health workers — and every single one of them is stuck at exactly the same wall: one hospital, one pilot, and a backer's own press release calling scale-up "the next phase." Nobody has actually crossed that wall yet. This is the protocol and harness that would let one of them do it, instead of staying a promising single-site anecdote forever.

## The Gap

Awaaz-e-Sehat, in Pakistan, is backed by a Gates Foundation Grand Challenges grant and reports a genuinely striking number: it flagged gestational diabetes and hypertension symptoms 40% of the time, against 7% for doctors working the same cases. That's a real result. But it's a result from one hospital — Shalamar — with a target of 500 patients, and the foundation's own description of what comes next is "expanding to more hospitals and clinics in Punjab," framed explicitly as future, unexecuted work.

NeMa, the smartbot built into India's Safe Delivery App, is in the same position: its second pilot round sampled 60 respondents. WONDER, deployed in Tamil Nadu and parts of southern Africa, claims a 25% reduction in maternal mortality on its MIT Solve listing — but that figure carries no outcome date, no comparison cohort described, nothing that lets an outside reader check it against a second deployment.

Three independent efforts, three encouraging pilots, zero multi-site, externally validated deployments. A direct `gh search repos` for "maternal health voice triage," "frontline health worker AI triage," and "pregnancy risk screening AI low resource" came back empty — there is no open repo, no shared evaluation harness, nothing that would let a second hospital plug in and produce numbers comparable to the first. Each team is reinventing its own metric, in its own pilot, with no way for a funder or ministry of health to compare across them.

## The Project

This isn't a fourth triage model competing with the other three. It's the externally-run validation protocol and deployment harness that lets an *existing* tool generate the multi-site evidence its own backers already say is the prerequisite for scaling — but haven't produced.

Three pieces do the work:

1. **A standardized evaluation protocol** — shared sensitivity/specificity metrics for symptom-flagging against a clinician gold standard, built to apply across different tools and languages, so a second site's numbers are directly comparable to the first instead of each site inventing its own yardstick.
2. **A lightweight multi-site deployment harness** — call routing, informed-consent collection, SMS fallback for low-connectivity settings, and a community-health-worker escalation workflow — built so a new hospital can adopt it in weeks, not rebuild it from scratch.
3. **An independent, published results registry** spanning participating sites, so a funder or health ministry can compare tools on equal footing instead of taking any one foundation's word for its own pilot's numbers.

The centerpiece isn't new AI — it's the missing comparability layer that turns three isolated anecdotes into an actual evidence base.

## Tangible Impact

**Population**: pregnant women in low-resource settings served by frontline, non-doctor health workers doing AI-assisted risk triage — exactly who all three cited tools already target. WHO/UNICEF's 2024 estimate puts roughly 287,000 maternal deaths a year globally, the overwhelming majority in the low-resource settings these tools are built for.

**Mechanism**: supplies the missing peer-review-adjacent, multi-site evidence base and reusable deployment plumbing that the Gates Foundation's own public framing already names as the unexecuted next phase — turning "expanding to more hospitals" from a stated intention into a measured, comparable outcome, instead of leaving it as an unverified single-hospital claim.

**Measure**:
1. Number of additional sites independently validated against the shared protocol within 12 months of a tool's first pilot.
2. Sensitivity/specificity of gestational-diabetes/hypertension flagging across those sites, compared against the original single-site baseline (40% vs. 7%).
3. Time and cost to bring a second site online using the shared harness, versus building a pilot from scratch.

## Why Now

All three data points behind this gap are fresh: Awaaz-e-Sehat's single-hospital pilot with a stated-but-unexecuted Punjab-wide rollout, NeMa's 60-respondent second pilot round, and WONDER's undated MIT Solve listing are all 2026 developments that newly and explicitly document the pre-scale ceiling these tools are stuck at. That gives this project a concrete, citable starting point rather than a speculative problem — the backers themselves are on record saying scale-up is next, and nobody has published evidence that it happened.

## Try It

No companion skill exists for this idea yet — it's tagged `Format: BOTH`, but the skill angle (an "Evaluation Plan Drafter" that takes a new site's language, health-worker cadre, and connectivity profile and drafts a conforming informed-consent script and evaluation plan) hasn't been built out under `skills/` as of this writing. Watch this idea's entry in `ideas/INDEX.md` for a skill directory once one lands.

## Risks worth naming up front

A tool's existing backers may resist external benchmarking of their own reported numbers — the whole point of this project is making those numbers independently comparable, which is a harder ask than it sounds for a team used to reporting its own results. Multi-site validation also requires real clinical and IRB-equivalent partnerships that move on their own timeline no matter how ready the technical harness is. The three cited tools may differ enough in design — chatbot versus voice triage versus a different underlying risk model — that one shared protocol doesn't cleanly fit all three without a scoping pass first. And it's entirely possible one of these projects already has unpublished multi-site data sitting in a drawer somewhere, which would undercut the "nobody has done this yet" framing — worth a direct message to maintainers before committing to building anything.

Surfaced from `research/2026-12-15-applied-ai-for-underserved-domains.md`, pattern `P4`.
