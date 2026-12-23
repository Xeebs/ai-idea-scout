# Failure Ledger: An Operationalized Five-Category Audit Harness for On-Device SLM Integrations

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Small & local models
- **Source**: research/2026-12-23-small-local-models.md · P3
- **Maturity verdict**: PARTIAL — a mobile-app case study (arXiv 2604.24636) defines a five-category failure taxonomy, and four more independent academic taxonomies converge on similar categories, but none is operationalized as a tool a developer could run; a NeurIPS 2026 listing claims a released model-agnostic audit protocol as "reusable infrastructure," unconfirmed whether its code is actually public. This is contested territory, not a blank slate — a build here must differentiate from several research prototypes.
- **Format**: BOTH
- **Data Sources**: MANUAL — the user pastes representative sample interactions (prompts and the on-device model's actual responses) and a short code excerpt of how the response is parsed/handled downstream from their own app. No mature external API exists for "this specific app's on-device LLM integration," so there is nothing to connect to.

## The Gap
An arXiv case study of a real Android app defines a five-category taxonomy of on-device SLM failure modes — output format violations, constraint violations, context quality degradation, latency incompatibility, and model-selection instability — concluding "the most reliable on-device LLM feature is one where the LLM does the least work." Four more independent 2026 papers converge on similar categories. No tool operationalizes this into a checklist or test harness a team can run against their own integration; teams appear to be rediscovering these categories independently rather than reusing one.

## The Project
A harness that ingests a small set of sample prompt/response pairs and a short integration-code excerpt from a team's own on-device LLM feature, scores the integration against the five converged-upon failure categories, and returns a per-category pass/fail with a concrete, named mitigation pattern (e.g., a constrained-decoding fallback for format violations, a timeout-and-cache fallback for latency incompatibility). The centerpiece is turning five independently-rediscovered research categories into one checkable, versioned corpus and scoring rubric instead of a sixth team rediscovering them from scratch.

Components: a versioned taxonomy/scenario corpus (seeded from the cited case study's own documented bugs plus the four corroborating papers), a scoring pass (rule-based checks plus an LLM-judged pass for subjective categories like context quality degradation), and a mitigation-recommendation library mapped to each category.

## Tangible Impact
**Population**: Small mobile/app development teams (1–10 engineers) shipping an on-device LLM feature inside a consumer Android or iOS app — the exact profile of the case study's own Android team — who today discover failures like format violations or latency incompatibility one production bug report at a time rather than against a published checklist.
**Mechanism**: Instead of each team independently rediscovering the same five failure categories (as at least five separate papers/case studies have now done), a team runs their integration's sample interactions and handling code through the harness before shipping, gets a scored report naming which categories their design is exposed to, and a concrete mitigation per flagged category.
**Measure**: (1) number of the five categories correctly flagged on a labeled corpus of known real-app on-device LLM bugs, compared against a team's own pre-launch manual review; (2) reduction in post-launch on-device-LLM-related bug reports for teams running the harness before shipping vs. a baseline cohort that didn't; (3) time-to-identify a given failure category, harness vs. the weeks-long manual rediscovery the cited case study describes.

## Why Now
On-device SLM features in consumer apps went from rare to common enough in 2026 that five independent teams/papers separately rediscovered the same failure taxonomy within the same 12-month window — the categories are stable and converged-upon; what's missing is only the step of turning that convergence into a tool a team can run instead of a paper they read.

## Skill Angle
Trigger: a developer is about to ship or is debugging an on-device LLM feature and wants to know which known failure modes apply. Inputs: a handful of representative prompt/response pairs from their integration, ideally including a few known-bad cases, plus a short description or code excerpt of how the response is parsed and handled downstream. Output: a scored report against the five-category taxonomy, each with a concrete, named mitigation pattern drawn from the published case studies — distinct from the project, which is the maintained, versioned taxonomy/scenario corpus and scoring rubric the skill's judgments draw on.

## MVP Sketch
2-3 weeks, 1-2 people. A CLI/web tool that ingests pasted prompt/response pairs plus a short integration-code excerpt, applies a rule-based plus LLM-judged scoring pass against the five published categories, and outputs a report with per-category pass/fail and a mitigation suggestion. Validate against the original case study's own documented Android app bugs (does the harness correctly flag the bugs that app actually shipped with?) plus one additional real app, to confirm the taxonomy transfers beyond the single founding case study.

## Risks & Open Questions
- The strongest reason this might already be solved: if the NeurIPS "Confidently Wrong, Silently So" protocol has public code and real adoption, this project should fork/extend it rather than rebuild from the case-study taxonomy alone — needs a direct check before committing to build.
- The five categories were derived from one Android case study; validating they generalize across iOS, different app categories, and different SLM runtimes is unproven and is the MVP's central open question.
- Scoring subjective categories like context quality degradation may require an LLM judge itself, importing the same reliability problems the harness is trying to diagnose in the target app.
- A major mobile SDK vendor (Google's ML Kit GenAI, Apple's Foundation Models framework) could ship first-party diagnostics covering the same categories, narrowing this to a cross-platform-only niche.
