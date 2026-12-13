# Label Risk: A Risk-Tiered, SME-Gated Ground-Truth Labeling Workflow for Eval Datasets

Everyone building an LLM eval pipeline eventually hits the same wall, and it isn't the eval itself — it's the labeled test set the eval runs against. Teams end up choosing between two bad options: pay subject-matter experts to label every example by hand, or let an LLM generate "ground truth" and hope it's right. Nobody has shipped the obvious third option — spend expert time only where the LLM is actually unsure.

## The Gap

Andrew Ng's DeepLearning.AI newsletter "We need better evals for LLM applications" names the labeled test set as the real bottleneck in building an eval pipeline — slower and more expensive than running the eval itself, especially for free-text outputs that don't have one single right answer. AWS's ML blog on ground-truth generation is blunt about the risk of the shortcut: LLM-generated ground truth "doesn't replace subject-matter experts." Baseten's "The bitter lesson of LLM evals" piles on, arguing generic LLM judges are unstable and that ground truth has to be built per task rather than reused off the shelf.

Put those three together and the pattern is clear: every serious source treats LLM-assisted labeling as a risky practice with caveats attached, not a trusted, shippable tool. A targeted search for anything productizing this (`gh search repos "ground truth generation LLM eval"`) came back empty. What does exist — Microsoft Frontier Engineering's TREC-pooling plus GPT-4o pipeline, AWS's FMEval guidance, an April 2026 arXiv paper called STELLAR-E with a verification-agent-plus-manual-review design — are all internal engineering write-ups, every one of them explicitly caveating that the LLM output still needs an SME to check it. None is packaged as something a team could just pick up and use.

That leaves eval/ML engineers and the SMEs they depend on — legal reviewers, clinicians, customer-support QA leads, whoever actually knows the right answer for a given domain — stuck between two expensive failure modes: labeling everything by hand, or trusting an unverified LLM label and hoping the risk AWS warns about doesn't bite them.

## The Project

The fix isn't "use an LLM to label" or "don't" — it's routing. The workflow takes a batch of raw, unlabeled examples, drafts a candidate ground-truth label for each one with an LLM (conditioned on the team's own rubric, if they have one), and then risk-scores every candidate on the signals that actually predict where a human needs to look: self-consistency across repeated LLM attempts at the same label, how ambiguous the task is (free-text and open-ended vs. closed-form), and how much the candidate diverges from any existing partial labels. Low-risk, high-agreement candidates auto-accept straight into the growing eval set. High-risk candidates get routed to an SME review queue — with the LLM's reasoning attached, so the human is editing a draft instead of starting from a blank page.

The part that keeps this honest over time is a running agreement log: it tracks how often SME review actually overturns an auto-accepted or LLM-drafted label, and that overturn rate is what recalibrates the risk thresholds — not a guessed cutoff someone picked on day one.

Four pieces make this up: an LLM labeling drafter that uses repeated sampling to generate a self-consistency signal; a risk scorer combining consistency, ambiguity, and divergence; an SME review queue built to export into Label Studio or Argilla rather than reinventing a third labeling UI; and the agreement ledger that keeps the auto-accept threshold honest against the team's real disagreement rate.

## Tangible Impact

**Population**: ML/eval engineers and the domain subject-matter experts they depend on (legal reviewers, clinicians, customer-support QA leads) building the initial labeled test set for a free-text LLM application's eval pipeline — the same audience Andrew Ng's newsletter and Baseten's "bitter lesson" post are written for, specifically teams stuck between "too slow to label everything by hand" and "too risky to trust an unverified LLM label," per AWS's own explicit warning.

**Mechanism**: Today a team either absorbs the full cost of manual SME labeling for every example, or takes on unverified risk by trusting LLM-generated labels wholesale, with no structured way to spend SME time only where it's actually needed. Risk-tiering turns "which examples need expert eyes" into a measured, recalibrating score instead of an all-or-nothing policy, so SME time concentrates on the ambiguous, low-consistency cases where it matters most.

**Measure**: (1) SME hours spent per 100 labeled examples, compared to a fully-manual baseline on the same dataset; (2) overturn rate of auto-accepted (low-risk) labels when a sample is independently double-checked by an SME, targeting a low, explicitly-bounded rate rather than an unmeasured one; (3) time from "we have 500 raw examples" to "we have a usable eval set," compared to the team's prior fully-manual process on a pilot dataset.

## The Honest Risks

This isn't a slam dunk, and the idea file is upfront about why. Self-consistency — an LLM agreeing with itself across repeated samples — is not the same thing as correctness: a model that's confidently and consistently wrong would sail through the auto-accept gate under this design. The overturn-rate ledger is the main defense, but it only catches the problem after the fact, on sampled audits, not before a bad label enters the eval set.

There's also a real competitive risk: a well-resourced labeling platform like Label Studio, Scale AI, or Surge could bolt this exact risk-tiering logic on as a feature fast, once it's named explicitly — they already own the review-queue UI this project otherwise has to build or export around. And the right thresholds for "ambiguous enough to need a human" are task-specific and unvalidated by anything cited here; calibrating that sample size is an open question with no shipped answer yet, one this repo's own "Judge Check" idea runs into as well. Worth noting too: the evidence behind this gap is newsletter/blog/paper commentary, not social engagement — a real signal, but a quieter one than a trending complaint thread would be.

## Try It

No companion Claude Code skill has been written for this idea yet — its `Format` is tagged `BOTH` (a one-time "draft and risk-score my labeling batch" pass is skill-shaped; the continuously-growing, self-recalibrating eval set is project-shaped infrastructure), so check back here once one lands.

Surfaced from `research/2026-12-13-llm-evaluation-observability.md`, pattern `P5`.
