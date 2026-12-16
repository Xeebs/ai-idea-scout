# Seen & Heard: A Structured Community-Validation Pipeline for AI-Generated Audio Description

- **Status**: PUBLISHED
- **Date**: 2026-12-16
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-16-applied-ai-for-underserved-domains.md · P7
- **Maturity verdict**: PARTIAL — real, fragmented implementations exist: YouDescribe (Northeastern) is a maintained production workflow where AI drafts descriptions and volunteers refine them before publishing; academic work adds DescribePro (arXiv 2508.01092), ADx3 (arXiv 2602.02684), and a VLM audio-description rating framework validated against blind consultants (arXiv 2602.01390). None amount to a generalized, pluggable "post any AI-generated AD for community rating before trust" pipeline any independent developer could call — each is a one-off captive tool or paper, matching the raw AppleVis forum evidence ("post it and see what blind users say") at the product level.
- **Format**: BOTH
- **Data Sources**: MANUAL — the AD tool builder uploads the source video segment and the generated audio-description track/script for review; no API exists for "whether a given AD track is accurate and non-invented" because that judgment is inherently a human-review artifact. Future CONNECTED upgrade path: if YouDescribe or a similar platform opens a public volunteer-routing API, the review-queue layer of this project could route through it instead of recruiting a separate reviewer pool — worth direct outreach before building a parallel reviewer network from scratch.

## The Gap
An AppleVis forum post (Oct 2026) shows a blind developer posting an AI audio-description tool explicitly "seeking feedback from the community" — manual, ad hoc, one thread at a time. A separate "AWI" assistive-tech app built by a blind developer drew a sharply critical community reply calling parts of it "low-quality AI-generated work" after beta-testers were recruited the same informal way. Both are individual developers manually asking their community to review output in a forum thread, with no structured, repeatable validation step — quality control today is "post it and see," even where more mature point solutions (YouDescribe, DescribePro) exist elsewhere as closed, single-platform workflows.

## The Project
A pluggable validation service any AD-tool builder can call instead of building their own captive community or posting ad hoc: a developer submits a source video segment and its AI-generated AD track against a structured rubric (factual accuracy, timing fit against natural pauses, whether the description invents detail not actually in frame, cultural/contextual framing), the service routes it to a paid or credit-earning pool of blind/low-vision reviewers, and returns a structured verdict plus a per-tool/version trust score that accumulates over submissions — so a track isn't presented to end users as "trusted" until it clears review, and a tool's track record is visible across releases rather than resetting with every forum post.

## Tangible Impact
**Population**: blind and low-vision consumers of AD-enabled video — WHO estimates roughly 295 million people globally live with moderate-to-severe vision impairment or blindness — and specifically the independent developers (like the AppleVis posters) building AD tools outside any large platform's captive review pipeline, who today have no structured way to get their output vetted before wider release.
**Mechanism**: today an independently-built AD tool either never gets reviewed at all, or gets reviewed once, informally, in a forum thread that doesn't scale and leaves no durable record — as the AWI case shows, a tool can reach beta testers with "low-quality AI-generated work" still in it. A structured, repeatable validation pipeline with a persistent trust score catches accuracy and invented-detail failures before broader release and gives end users (and app stores, accessibility certifiers) a durable signal to check instead of nothing.
**Measure**: (1) % of submitted AD tracks failing structured review by failure category (invented detail, timing mismatch, factual error), tracked over time per tool; (2) time from AD generation to a validated trust score vs. the ad hoc forum-post cycle it replaces; (3) blind/low-vision user-reported trust/satisfaction with validated vs. unvalidated AD tracks on a matched comparison set.

## Why Now
Two independent AppleVis threads in the same 30-day window show individual developers already doing a manual, unscalable version of exactly this validation step on their own — the behavior pattern is proven and recurring; what's missing is turning it into a reusable service instead of every developer re-running the same ad hoc forum post.

## Skill Angle
Trigger: a developer has one AI-generated AD track and wants a structured self-check before submitting it for paid community review. Inputs: the source video segment description/transcript and the generated AD script. Output: a rubric-scored pre-review flagging likely failure points (a detail the script states that isn't verifiable from the provided scene description, a pacing mismatch against stated scene-change timestamps) — a cheap pre-screen that reduces wasted reviewer time on tracks that would obviously fail, not a replacement for the project's actual human-reviewer verdict.

## MVP Sketch
Build the submission-and-rubric-scoring queue first, recruit 3-5 blind/low-vision reviewers (via an accessibility-focused Discord/forum partnership, compensated per review), and validate against the two AppleVis-cited tools as the pilot submissions, comparing the pipeline's structured verdict against the actual informal forum feedback those tools already received. 2-3 weeks, 1-2 people plus the compensated reviewer pool.

## Risks & Open Questions
- Reviewer recruitment and fair pay is the binding constraint, same as other reviewer-panel ideas in this index — needs a sustainable compensation model, not volunteer burnout, from the start.
- Risk that YouDescribe's existing volunteer-refinement model already covers most of this need for any tool willing to integrate with it — worth direct outreach to check before building a parallel reviewer network.
- A trust score with no distribution channel (app stores, accessibility directories) checking it has limited real-world effect; adoption strategy matters as much as the scoring mechanism itself.
- Rubric categories (invented detail, cultural framing) require genuine subject-matter judgment from reviewers; a rushed or underpaid review could itself produce low-quality verdicts — quality-of-review needs its own check, not just a score.
