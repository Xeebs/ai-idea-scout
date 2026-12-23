# Citation Parity Watch: A Recurring Cross-Lingual Citation-Visibility Audit for Non-English Publishers

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-22-applied-ai-for-underserved-domains.md · P6
- **Maturity verdict**: PARTIAL — the underlying phenomenon is well-studied academically ("Linguistic Nepotism," arXiv 2509.13930, 8 languages/6 models, finding English-source over-citation amplified for lower-resource languages; a multilingual AI-mental-health-citation audit, arXiv 2609.00319; and an IR-bias mitigation paper, LaKDA, arXiv 2509.06195) plus one blog-post finding (vsrank.net, HN 3 points) and a HackerNoon practitioner write-up testing 4 AI search products across English/Arabic — but no self-serve, recurring tool for a non-English publisher or researcher to audit their own cross-lingual citation visibility was found.
- **Format**: BOTH
- **Data Sources**: CONNECTED — queries each AI answer/search engine's own public API directly in both the publisher's language and English for the same factual topic (Perplexity's API and Bing/Copilot Search API both offer mature, documented programmatic access today; broader coverage of engines without a public API, e.g. ChatGPT's consumer search, is a documented limitation handled via scheduled browser-automated sampling rather than a true API, noted explicitly to the user rather than silently assumed).

## The Gap
The one concrete signal this cycle — a single HN-linked blog post comparing Bulgarian vs. English AI-search citations — got almost no engagement (3 points, no comments), but the academic literature behind it is dense and consistent: AI answer engines systematically under-cite non-English sources relative to English ones on the same factual question, and the effect is worse for lower-resource languages. Despite that, every result found is a paper or a one-off write-up; there's no tool a non-English-language publisher, journalist, or researcher can run themselves, on a recurring basis, to see whether their own content is being systematically passed over.

## The Project
A self-serve audit tool: a publisher enters their domain and a handful of topics/queries they publish on, and the tool runs the same factual question in the publisher's language and in English against several AI answer engines on a recurring schedule, logging which domains get cited in each language and whether the publisher's own domain appears, disappears, or gets replaced by an English-language source when the query language flips. It surfaces a trend line (is citation visibility getting better or worse over time, as engines update their indexes/ranking) rather than a one-time snapshot, since the whole point is catching an ongoing structural bias, not a single anecdote.

## Tangible Impact
**Population**: Non-English-language publishers, journalists, and independent researchers whose content competes for visibility in AI answer engines that increasingly route traffic away from traditional search results — concretely, outlets publishing in the lower-resource languages the "Linguistic Nepotism" paper measured the strongest bias for (the paper's 8-language sample skews toward exactly this group), a population numbering in the hundreds of thousands of active non-English online publishers globally per UNESCO/web-language-share estimates.
**Mechanism**: Today a non-English publisher has no way to know whether an AI answer engine is quietly citing them less than it cites an equivalent English source on the same question — the bias is invisible unless someone runs the exact kind of side-by-side academic study this cycle's evidence cites. A recurring self-serve audit converts that invisible structural disadvantage into a visible, trackable metric the publisher can act on (SEO/AEO strategy, outreach to the engine, or at minimum documented evidence for advocacy).
**Measure**: (1) citation-presence rate for the publisher's own domain in native-language vs. English queries on the same topic, tracked over time; (2) which competing domains replace the publisher's citation when the query language flips, to spot patterns (e.g. systematic replacement by one dominant English outlet); (3) whether citation-presence rate improves following a publisher's own remediation action (e.g. adding structured data, cross-posting in English) that the tool lets them test.

## Why Now
Several AI answer engines (Perplexity, Bing/Copilot) now expose documented, stable APIs for programmatic querying with citations returned, and the academic case for the bias itself (three independent 2026 papers) is freshly established — the measurement infrastructure to turn that research finding into a recurring, actionable check for an individual publisher didn't have a clean API path to build on until recently.

## Skill Angle
A one-shot skill version: given a publisher's domain and a short list of topics, the skill runs a handful of matched English/native-language queries against whichever engine APIs the user has access to and returns a one-time citation-parity snapshot with the specific queries where the publisher's domain appeared in one language but not the other. This is the cheap way a publisher tests whether the gap is real for them before committing to a recurring, scheduled audit.

## MVP Sketch
Scope to one language pair (reusing the digest's own Bulgarian/English comparison as a validation case) and two engines with public APIs (Perplexity, Bing Copilot Search). Stack: a scheduled script running matched query pairs through each API, a simple database logging citation domains per run, and a basic trend dashboard. The validating experiment: replicate the "Linguistic Nepotism" paper's finding on a fresh set of queries and confirm the measured bias direction and rough magnitude match before building out the recurring/alerting layer.

## Risks & Open Questions
- AI answer engines change their indexing and citation behavior frequently and without notice, so a measured bias on one day may not hold a month later — the tool's value depends on genuinely recurring measurement, not a one-time report.
- Engines without a public API (consumer ChatGPT search) can only be sampled via browser automation, which is fragile and may violate terms of service — this needs to be handled transparently, not papered over as equivalent to the API-backed engines.
- A publisher acting on the audit (e.g. restructuring content to game citation visibility) risks becoming an SEO-style arms race rather than a fairness fix — the tool should frame its output as evidence, not a guaranteed optimization playbook.
- Risk the effect is driven by genuine source-quality/authority differences rather than pure language bias in some cases — the audit needs a control for source authority, not just language, to avoid overclaiming.
