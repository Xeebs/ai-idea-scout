# Repeat Judge: A Repeated-Sampling Reliability Score for LLM-as-Judge Verdicts

Run the same LLM judge on the same output twice, and you should get the same score. You usually don't — even at temperature 0. One practitioner tried this fifty times on a single fixed output and wrote up the results under the title "I ran LLM-as-judge 50 times on the same output — it failed more than I'd like to admit." Multiple 2026 arXiv papers have since put numbers on exactly how bad it is. And yet none of the eval platforms teams already use to run their judges — LangSmith, Langfuse, Dynatrace's dt-evals — will tell you, before you trust a score, how much of it is signal and how much is noise.

## The Gap

That dev.to post is the human-shaped version of a problem the research has already quantified. "Reliability without Validity" found that raw agreement between judge runs overstates real, chance-corrected discrimination by 33 to 41 points across 21 models tested — meaning a judge that looks consistent is often just lucky, not actually discriminating well between good and bad outputs. "TrustJudge" and a third paper, "When the Judge Changes, So Does the Measurement," treat this instability as an open research problem rather than a solved one. One of the papers reports an intraclass correlation (ICC) of just 0.58–0.77 on repeated judge runs, with roughly 45% of the variance in a judge's pointwise score attributable to pure sampling noise — not to the output actually being better or worse.

Despite that, nobody ships the check. A search across the major eval platforms turned up research-only diagnostic code (projects like `penfever/judgment-to-noise`) and a couple of niche, low-star GitHub repos, but no vendor tool that surfaces run-to-run judge variance to a user before they act on a score. So teams who've wired an LLM judge into a CI gate or a model-comparison dashboard are, by default, treating a single noisy sample as ground truth — and when a score moves, there's no quick way to tell whether that's a real regression or just the judge rolling differently this time.

## The Project

Repeat Judge is a one-shot diagnostic you point at an existing judge setup: hand it your judge prompt/rubric, the model and settings you run it with, and a batch of 10–30 outputs you want graded. It re-runs the judge N times per item (5–10 by default, configurable) at your actual production temperature, then reports back a per-item and aggregate reliability score — standard deviation, an ICC-style metric, and a ranked list of the specific items whose score is too unstable to trust from a single run.

It doesn't stop at "your judge is noisy." It sizes a fix to the measured instability: majority-vote across N samples, a confidence band attached to the reported score, or routing the shakiest items to human review, depending on how bad the wobble actually is for your setup. The three pieces — a repeated-sampling runner wrapping your existing judge call, a variance/ICC calculator, and a report generator that ranks items by instability and recommends a mitigation tier — are deliberately small and composable, because the whole point is to answer one question cheaply rather than to become another eval platform.

## Tangible Impact

**Population**: ML/eval engineers running an LLM-as-judge in a CI gate, model-comparison report, or production quality dashboard — the same practitioners reading the 2026 judge-noise arXiv papers and the 50-run dev.to post, but with no accessible way to get a concrete instability number for their own specific judge setup rather than a general "judges can be noisy" warning.

**Mechanism**: Today a team trusts a single judge run's score as ground truth, so a model/prompt change that looks like a regression (or an improvement) might just be judge noise on an unchanged output — there's no way to tell without manually re-running the judge several times, which almost nobody does by default. This tool turns "is this score real" into a measured reliability number per judge setup, with majority-voting or human-routing recommendations sized to the actual measured noise rather than a guess.

**Measure**: (1) measured score variance (SD, ICC) per audited judge setup, reported against the 0.58–0.77 ICC baseline from the cited research; (2) reduction in false-regression/false-improvement CI alerts on a labeled test set after adopting the recommended mitigation (majority-vote-of-N vs single-run); (3) number of audited setups where the tool surfaces instability large enough to explain a previously-unexplained score swing the team had already flagged as suspicious.

## Try It

No companion Claude Code skill exists for this idea yet — it's tagged `Format: SKILL` and is a good candidate for one (a self-contained diagnostic: paste a judge prompt and a batch of outputs, get a reliability report back), but none has been synthesized as of this writing. Check back at `skills/llm-judge-repeated-sampling-reliability-score/` once one lands, or build the MVP sketch above directly: a script that repeat-runs your judge N times per item and computes the SD/ICC report described in the idea file.

## The honest caveats

This isn't a clean greenfield problem. It sits right next to two other diagnostics already proposed in this pipeline — a bias-calibration check ("Judge Check") and a format-sensitivity check ("Format Check") — and a buyer could reasonably ask why they'd need all three instead of one combined audit; this one isolates pure stochastic run-to-run noise on an identical input, a genuinely separate axis from either of those, but the positioning has to be made explicit, not assumed. Running N extra judge calls per item also multiplies the cost of the audit itself, which is real friction for a team already watching judge-call spend. And the differentiation window may be short: a well-resourced eval vendor — Braintrust, Galileo, LangSmith — could fold repeated-sampling reliability into an existing dashboard quickly now that the gap has a name. The underlying evidence here is paper and blog-post based rather than a trending social thread, which is a legitimate kind of evidence under this project's research rules, but it means real-world adoption pressure is less directly visible than an upvoted HN post would make it.

Surfaced from `research/2026-12-13-llm-evaluation-observability.md`, pattern `P1`.
