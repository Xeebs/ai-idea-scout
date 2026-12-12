# Trust Dial: A Calibrated Confidence Layer for High-Stakes Caseworker-Facing AI

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-12-applied-ai-for-underserved-domains.md · P7
- **Maturity verdict**: OPEN — WebSearch found general uncertainty-quantification research (arXiv 2609.07395's UQ taxonomy, arXiv 2609.39518 on overconfident raw token probabilities, a PNNL human-factors report on "calibrated trust") and the arXiv 2603.11213 caseworker-accuracy study that identifies the underreliance-plateau problem, but no GitHub repo, product, or deployed caseworker tool that actually surfaces calibrated, caseworker-legible confidence in its UI. This is discussion/research-only on the applied side, not implementation.
- **Format**: BOTH
- **Data Sources**: MANUAL — a caseworker pastes the AI assistant's proposed answer/suggestion along with the source policy excerpt(s) or case documents it was supposedly based on; a CONNECTED version is a near-term upgrade, not a blocker: wherever the underlying caseworker assistant is already wired to a policy/case-document retrieval system (as Code for America/Anthropic's SNAP Policy Navigator reportedly is), this layer can sit in that same pipeline and read the retrieved context directly instead of requiring a manual paste — but no such retrieval API is itself a mature, broadly-available standard today, so MANUAL is the honest default for a standalone version.

## The Gap

An arXiv study (2603.11213, cited in the digest's research) found that a custom caseworker chatbot at 96-100% accuracy raised caseworker accuracy by 27 points — but also found "wrong suggestions also cut caseworker accuracy sharply on easy questions" and documented an "AI underreliance plateau" as model accuracy rises further, meaning trust can outpace actual accuracy (the Open Data Institute's own framing, per Computer Weekly). Alaska's AI probate-assistant project was delayed specifically because of hallucinations, with the project director stating "accuracy has to be near-perfect" — a bar no flat-answer AI assistant can credibly claim. The digest's own research confirms that researchers have named this exact gap — trust outpacing accuracy in caseworker-facing contexts — without any shipped tool surfacing calibrated, legible uncertainty instead of a single confident-looking answer.

## The Project

A middleware layer that sits between a caseworker-facing AI assistant (benefits eligibility, court/probate assistance) and the caseworker's screen: instead of a flat answer, every response is tagged with a calibrated confidence signal (sampling-consistency or logit-based scoring, run against a continuously-measured ECE calibration harness, not the model's own self-reported confidence number) and rendered as a caseworker-legible indicator — e.g., "high confidence, directly supported by cited policy section" vs. "low confidence, policy language is ambiguous here, recommend supervisor review." The calibration harness is benchmarked specifically against the underreliance-plateau failure mode: does surfacing a low-confidence flag actually make caseworkers pause and verify on the easy-looking questions where the arXiv study found wrong suggestions did the most damage, rather than caseworkers learning to ignore the flag the way they currently over-trust a flat answer.

## Tangible Impact

**Population**: Government caseworkers using AI assistants for high-stakes decisions — benefits eligibility determination, probate/court assistance, and similar casework — a population the Bureau of Labor Statistics counts at roughly 300,000+ eligibility interviewers and social/human service assistants in the U.S. alone, concentrated at agencies (Alaska's probate project, Code for America's SNAP Policy Navigator partners) already deploying or piloting AI assistance for exactly this kind of decision.

**Mechanism**: Today a caseworker sees one confident-looking answer regardless of how reliable it actually is, which the cited research shows produces two failure modes at once — over-trusting a wrong answer on an easy-looking question, and an "underreliance plateau" where caseworkers can't tell a genuinely high-confidence answer from a shaky one as model accuracy improves. A calibrated, caseworker-legible confidence signal gives caseworkers a basis to decide when to verify independently and when the AI's answer is trustworthy enough to act on quickly, directly targeting the exact accuracy-cut failure mode the arXiv study measured.

**Measure**: (1) caseworker decision accuracy with vs. without the calibrated confidence layer, replicating the arXiv 2603.11213 study's design with the confidence signal added as the manipulated variable; (2) expected calibration error (ECE) of the exposed confidence score against ground-truth correctness on a held-out caseworker-question set; (3) behavioral change rate — the share of low-confidence-flagged answers that a caseworker actually verifies independently vs. accepts outright, compared to their baseline verification rate on unflagged answers.

## Why Now

Logit-based and sampling-consistency calibration techniques are mature enough today to replace self-reported model confidence (this index's own `llm-calibrated-confidence-replacement-layer.md` establishes the general technique is buildable now) — what's missing, and newly urgent per Alaska's stalled probate project and the Code for America/Anthropic SNAP Policy Navigator's live deployment, is applying that technique specifically to the caseworker-trust-calibration failure mode the arXiv study just measured, in a UI a caseworker — not a developer — can actually read and act on.

## Skill Angle

A "Confidence Check" skill: a caseworker pastes an AI assistant's proposed answer plus the source policy excerpt or case documents it was based on, and the skill returns a calibrated confidence judgment (not the model re-grading its own answer) with the specific gaps or ambiguities that lower confidence named explicitly. This is a one-time second-opinion check a caseworker can run on any individual answer; the full project is the always-on layer wired into the live assistant that surfaces this on every answer automatically and tracks calibration drift over time, which needs persistent logging the skill doesn't carry.

## MVP Sketch

Scope to one domain (benefits eligibility Q&A, mirroring the arXiv study's own setup) and one calibration technique (sampling-consistency scoring across N completions). Stack: a middleware wrapper around an existing caseworker-assistant LLM call, a confidence-scoring pass, and a simple traffic-light UI indicator. Single validating experiment: recruit a small group of caseworkers (or trained proxies, as the arXiv study did) to answer the same eligibility-question set with and without the confidence layer, and measure whether accuracy on easy-but-wrong-suggestion questions improves.

## Risks & Open Questions

- The arXiv study itself only identifies the underreliance-plateau problem; this project's core risk is that a calibration signal could make things worse if poorly designed — caseworkers might start ignoring a frequently-triggered low-confidence flag exactly the way they currently ignore wrong flat answers, so the behavioral-change measure above is the real test, not a given.
- Sampling-consistency scoring requires multiple completions per query, meaning real cost/latency overhead in a live caseworker workflow — needs a concrete cost-benefit case before deployment, not just a research demo.
- Alaska's probate project and CfA's SNAP Navigator could each independently build their own calibration layer internally, given both are already grappling with exactly this hallucination-trust problem — worth checking their public roadmaps before assuming this stays unbuilt.
- A calibration score that's accurate on average but miscalibrated specifically on the easy-question failure mode the arXiv study flagged would not actually solve the problem — the evaluation needs to test that specific failure mode directly, not just overall ECE.
