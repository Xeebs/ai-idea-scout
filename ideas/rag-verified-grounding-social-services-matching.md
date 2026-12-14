# Ground Rule: A Quote-or-Refuse Grounding Layer for Life-Essential Resource-Matching Assistants

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: RAG techniques
- **Source**: research/2026-12-14-rag-techniques.md · P5
- **Maturity verdict**: PARTIAL — the gap-analyst found generic grounded nonprofit chatbot products (CustomGPT.ai-powered NonprofitAMA; BBB Wise Giving Alliance's AskGive) claiming citation-backed answers, but these are vendor-reported with no independent accuracy evaluation, and none target the specific safety-critical case here — matching people to food/housing/education/healthcare help, where a wrong answer has real-world consequences — rather than general FAQ/donor-info grounding. The evidenced org (`saayam-for-all/docs` issue #7) is itself only at the "we are implementing" planning stage with no architecture settled.
- **Format**: BOTH
- **Data Sources**: CONNECTED (primary) with MANUAL fallback — the core corpus is an org's own structured program/eligibility records, reachable via: (1) the Open Referral Human Services Data Specification (HSDS), an open, actively-maintained standard many 2-1-1 affiliates already publish through; or (2) findhelp.org's (formerly Aunt Bertha) Social Care API, a mature, paid-subscription platform already covering 550,000+ verified U.S. program locations. Smaller orgs without either feed (like the evidenced Saayam for All) fall back to MANUAL: uploading their own curated CSV/spreadsheet/Airtable export of programs and eligibility rules.

## The Gap

A volunteer-coordination platform connecting people needing food, housing, education, and healthcare help with volunteers and organizations is, per its own GitHub planning issue, "implementing RAG to ground our AI responses in verified data instead of model memory" — explicitly because a wrong answer here has real consequences, not just an annoyed user. The gap-analyst confirmed that while generic "grounded nonprofit chatbot" products exist, they're vendor-reported with no independent accuracy evaluation and built for general FAQ/donor-info use, not for the specific failure mode this domain needs solved: an AI confidently answering an eligibility or availability question from pretrained knowledge instead of refusing when the verified record doesn't support an answer.

## The Project

A drop-in grounding middleware purpose-built for safety-critical resource-matching assistants: every answer must trace to a specific, timestamped record in the org's verified program/eligibility corpus, or the system abstains and routes to a human coordinator instead of guessing. Three components make this different from a generic RAG-with-citations wrapper: (1) a **quote-or-refuse** generation constraint that rejects any answer the retrieved records don't directly support (not just "cite your source" — actually refuse when there's no support); (2) a **freshness gate** tuned to this domain's volatility (shelter beds, open enrollment windows, and hours change daily, unlike donor FAQs), so a stale record is treated as "unverified" rather than confidently served; (3) an **eligibility-rule parser** that distinguishes a hard disqualifying criterion (income cutoff, geographic boundary) from a soft preference, so the abstention logic doesn't over-refuse on fuzzy cases or under-refuse on hard ones.

## Tangible Impact

**Population**: People contacting community-referral and volunteer-coordination services for food, housing, healthcare, and education help — the same population served by the U.S. 2-1-1 network, which fielded roughly 16.8 million requests for help in 2024 alone (United Way Worldwide), plus the smaller volunteer-matching nonprofits (like the evidenced Saayam for All) adopting AI triage without that scale's resources to build or validate grounding themselves.

**Mechanism**: Replacing an assistant that can confidently answer from pretrained knowledge (e.g., guessing at eligibility rules or asserting a shelter has space based on stale or generic training data) with one that only answers from a verified, freshness-checked record — and explicitly refuses and escalates to a human coordinator otherwise — directly reduces the rate at which a vulnerable person is sent toward help that isn't actually available or isn't actually eligible for them.

**Measure**: (1) citation-traceability rate — % of served answers with a verifiable link to a specific, non-stale verified record; (2) abstention precision/recall against a held-out eval set of "answer genuinely not supported by the corpus" cases, to confirm the system refuses when it should without over-refusing; (3) wrong-referral rate on a labeled benchmark of real eligibility/availability questions, compared against an ungrounded baseline assistant.

## Why Now

The evidenced org is actively at the architecture-decision stage right now — this is the window where a purpose-built grounding layer, rather than a generic RAG-with-citations library, determines whether their (and similar orgs') launch ships something independently verifiable or another self-reported "grounded" claim like the existing nonprofit chatbot products the gap-analyst found. Open Referral's HSDS standard and findhelp's API have matured enough in the last couple of years that a CONNECTED build no longer requires every small org to hand-curate its own corpus from scratch.

## Skill Angle

A pre-launch audit skill: given an org's draft chatbot system prompt and a sample export of its program/eligibility data, Claude checks whether each sample answer the prompt would currently generate actually traces to a specific record, flags any answer that would come from model memory instead, and drafts the quote-or-refuse constraint and freshness-threshold config to close the gap. This differs from the project (the runtime middleware that enforces grounding live) by being a one-time pre-launch or periodic review aid a small nonprofit can run without standing up the full middleware first.

## MVP Sketch

Scope: one org's program corpus (start with the evidenced Saayam for All's own data or a public HSDS-compliant 2-1-1 export), a quote-or-refuse prompt/retrieval wrapper, and a 50-100 question labeled eval set covering both answerable and deliberately unanswerable eligibility/availability questions. Stack: a standard vector/keyword hybrid retriever over the HSDS-shaped records, a generation step constrained to quote retrieved fields verbatim or abstain, and a freshness-timestamp check gating retrieval. Single experiment: measure abstention precision/recall and wrong-referral rate against an ungrounded baseline on the same eval set.

## Risks & Open Questions

- Over-refusing is its own harm in this domain — a system that abstains too often just pushes more load onto already-scarce human coordinators, so the eligibility-rule parser's hard-vs-soft distinction is load-bearing, not a nice-to-have.
- findhelp's API being paid/proprietary limits the CONNECTED path for the smallest orgs (exactly the ones most likely to need this); the MANUAL/HSDS-open-standard path needs to be a first-class option, not an afterthought, or this only serves well-funded orgs.
- This is adjacent to, but distinct from, this index's existing resource-navigation ideas (e.g., Commons Line's multi-tenant pooling model, GroundLine's market-price freshness layer) — the differentiator here is the quote-or-refuse/abstention architecture itself, not a platform or pooling model; if a future build blurs into "yet another resource-navigation chatbot," it has drifted off the actual gap.
- No independently-evaluated prior art exists to benchmark against yet, which cuts both ways: it's a genuine opportunity, but also means the eval set itself (what counts as "unanswerable") has to be built from scratch and could be a harder problem than the grounding mechanism.
