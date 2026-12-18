# CaseLight: A Free, Citation-Grounded Legal Research Assistant for Self-Represented Litigants

Westlaw and Lexis know exactly how to cite a case correctly — and they charge accordingly. Everyone else doing legal research with an AI assistant today is stuck choosing between a closed, expensive incumbent and a general-purpose chatbot that will, with some regularity, invent a citation that doesn't exist. For a lawyer with a paralegal to catch the error, that's an embarrassment. For a self-represented litigant filing their own eviction defense, it can be the difference between a real argument and a fabricated one a judge catches first.

## The Gap

The signal here started small: a Show HN post, "CaseCite — Free RAG caselaw research and document analysis for lawyers" (github.com/thomasunise/casecite, posted 2026-10-25), picked up a modest 14 points and 2 comments. Modest traction, but it pointed at something real — in a professional vertical where the commercial RAG/legal-tech offerings (Lexis+AI, Casetext/CoCounsel, Harvey) are mature, citation-grounded, and closed, a free, citation-first alternative barely exists.

Digging into what's actually out there confirmed the gap is real but oddly fragmented rather than genuinely empty. Harvard's Library Innovation Lab has OLAW, a RAG workbench for legal-AI UX research. The Free Law Project maintains Eyecite (citation parsing) and Inception (legal embeddings). A Colorado-focused project is explicitly building toward "free legal research for people who can't afford Westlaw." There's even an MIT-licensed eval harness, CrossSource, for scoring this kind of work. Every piece needed to build this already exists — and nobody has put them together into one maintained tool a non-lawyer could actually use.

## The Project

CaseLight is the consolidation: one maintained, free, citation-grounded research assistant aimed squarely at people who can't afford a Westlaw seat — self-represented ("pro se") litigants and the legal aid clinics that serve them.

The design choice that matters most isn't the retrieval stack, it's the generation constraint. Legal AI's worst failure mode isn't a wrong answer, it's a *confident* wrong answer — a citation to a case that was never decided, which has already gotten real filings sanctioned in widely reported incidents. CaseLight closes that off structurally: every claim it generates has to trace to a directly quoted span pulled live from a real case. If it can't find a quote to support something, it says so instead of generating one anyway. No quote, no claim.

Under the hood, that means four pieces working together: a retrieval layer against CourtListener/RECAP (Free Law Project's free, actively maintained API covering the bulk of U.S. federal and most state appellate caselaw), Eyecite for citation parsing and normalization, a strict quote-or-refuse check at generation time, and a plain-language layer that translates legal jargon for a reader who isn't a lawyer — with every sentence of that translation still linked back to the exact source passage it came from.

Notably, the data path here is CONNECTED, not a paste-your-own-caselaw box: the user types their question, but the retrieval corpus is read live from CourtListener itself, not supplied by the user. That's the difference between a thin wrapper and something that actually does the research.

## Tangible Impact

**Population**: Self-represented litigants in U.S. civil courts — commonly cited National Center for State Courts research shows unrepresented parties make up the majority of litigants in high-volume case types like eviction and debt collection (frequently reported in the 70-90% range depending on jurisdiction and case type) — plus the roughly 130 Legal Services Corporation-funded legal aid programs nationally, which by LSC's own reporting can serve only a fraction of income-eligible clients due to capacity constraints and limited paid-database seats.

**Mechanism**: Gives pro se litigants and capacity-constrained legal aid staff a free, citation-verified starting point for case research that today requires either a paid Westlaw/Lexis seat (which clinics ration due to cost) or hours of unguided manual search across public but hard-to-navigate caselaw databases. The quote-or-refuse check specifically targets the known RAG failure mode — a fabricated citation — that makes pointing a pro se litigant at a general-purpose chatbot risky rather than helpful, making CaseLight materially safer for this specific, high-stakes, low-expertise audience than an unconstrained alternative.

**Measure**: (1) citation hallucination rate on a held-out eval set, verified against CourtListener's own database (target: 0% non-existent citations); (2) time-to-first-relevant-case for a sampled set of common pro se scenarios (eviction defense, small claims, protective orders) versus a manual-search baseline; (3) pilot adoption and self-reported researcher-time saved per case among partnering legal aid clinics.

## Try It

There's no packaged Claude Code skill for this one — an earlier attempt to carve out a skill angle returned a novelty failure: the search turned up five or more close, well-adopted public equivalents already covering free, citation-grounded legal research against CourtListener, including the official CourtListener MCP connector (Free Law Project) and Anthropic's own `claude-for-legal` plugin repo (roughly 9K stars) with `research-start`/`case-brief` skills. If you want that workflow today, those are the mature, existing options to reach for. CaseLight's distinct angle is the consolidated, non-lawyer-facing *product* around that same connector — not a new skill, but a different front door.

Worth saying plainly, since it's in the idea's own risk list: if the CaseCite repo that originally surfaced this gap picks up a maintainer and momentum toward this same consolidation, this project becomes redundant — anyone building on this should check CaseCite's trajectory first. And quote-grounding solves hallucinated citations, not misapplication: a correctly-quoted case can still be the wrong jurisdiction or procedural posture for someone's actual situation, which is why any real version of this needs an explicit "this may not apply to you, ask a human" escalation path built in from day one, not citations alone.

Surfaced from `research/2026-11-14-rag-techniques.md`, pattern `P9`.
