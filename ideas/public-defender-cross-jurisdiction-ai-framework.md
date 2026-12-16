# Defender Commons: A Reusable, Cross-Jurisdiction AI Framework for Public Defender Offices

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-15-applied-ai-for-underserved-domains.md · P5
- **Maturity verdict**: PARTIAL — `gh search repos` for "public defender AI framework", "public defender case research AI", "legal aid open source AI defender" returned zero released repos. WebSearch found Princeton Polaris Lab actively building a free, open-source public-defender AI tool with no code released yet; NJ OPD's "Resource Library" is real but explicitly a one-off, state-specific build; commercial options (CoCounsel, Westlaw AI, Lexis+ AI) are not public-defense-specific or free/reusable across jurisdictions.
- **Format**: BOTH
- **Data Sources**: CONNECTED — public case-law retrieval via CourtListener's free API (mature, already used elsewhere in this index for pro se legal research) scoped per-jurisdiction. MANUAL — the confidential case facts and client details an attorney pastes in for a given motion or research task; these are never sent to a third-party API, which is the entire point of the self-hosted deployment model this idea requires.

## The Gap

New Jersey's Office of the Public Defender launched its own "OPD Resource Library" (July 2026), with its Princeton-affiliated developers stating plainly that commercially available AI systems were "not designed for the language, legal reasoning or security requirements of public defense" — the explicit reason they built custom rather than bought. A companion Princeton/arXiv study on public defenders' perspectives on AI adoption (arxiv.org/html/2510.22933) finds adoption "constrained by costs, restrictive office norms, confidentiality risks, and unsatisfactory tool quality." NJ's solution is real but state-specific and non-reusable; the study's named barriers remain open for every office that isn't NJ's well-resourced one.

## The Project

A self-hostable, confidentiality-first AI framework purpose-built for public defense case research and motion drafting — configurable by jurisdiction instead of rebuilt by each office. Core loop: an office configures its jurisdiction and case-type profile; the framework retrieves and cites relevant precedent from a jurisdiction-scoped, continuously-updated case-law corpus; it drafts motion/brief sections grounded in those retrieved citations; a grounding check flags any generated claim that isn't traceable to a retrieved source, refusing to assert it uncited rather than letting it slip through. Key components: (1) a self-hostable or air-gapped deployment package, so confidential client details never leave office infrastructure or reach a commercial vendor's logs or training data; (2) a jurisdiction-pack system so a new county or state configures against an existing corpus rather than engineering one from scratch; (3) the quote-or-refuse citation-grounding layer.

## Tangible Impact

**Population**: public defender offices — especially the smaller, under-resourced ones the Princeton study names as still blocked by cost and tool-quality barriers — and their clients. Roughly 80% of criminal defendants nationwide qualify for indigent defense (a widely cited DOJ/NACDL estimate), served across thousands of county- and state-level public defender offices, the large majority of which have nothing close to NJ OPD's resources to build a custom tool.

**Mechanism**: Gives smaller offices access to the same caliber of jurisdiction-aware research and drafting tooling that only a well-funded state office could build for itself — without each office replicating NJ's from-scratch engineering investment, and without trusting a commercial tool with case law and client facts the way the study's cited confidentiality concerns warn against.

**Measure**: (1) number of distinct offices/jurisdictions onboarded via a configured jurisdiction-pack vs. requiring custom engineering; (2) attorney-reported time saved per motion or brief drafted; (3) citation-accuracy rate of drafted motions against a legal-aid-reviewer gold check (an independent generation-side measure, distinct from this index's existing VerifyAid idea, which verifies claims in already-drafted material rather than generating grounded drafts itself).

## Why Now

NJ OPD's July 2026 launch and the Princeton arXiv study are both freshly citable 2026 developments that together establish a working precedent (proof this is buildable) and a documented, still-open barrier for everyone else (proof smaller offices remain stuck) in the same window — giving this project both a feasibility signal and an unmet-need signal at once.

## Skill Angle

A "Jurisdiction-Scoped Motion Drafter" skill: an attorney at a smaller office supplies a jurisdiction, offense type, and case facts (pasted, never retained beyond the session). The skill drafts a cited motion outline grounded in retrieved public case law for that jurisdiction, flagging any unsupported claim — a one-shot task an attorney can use to test the concept on a single case before any full framework or jurisdiction-pack deployment exists. The full project additionally maintains the jurisdiction-pack corpus and self-hosted deployment across many offices over time, infrastructure the skill alone doesn't need.

## MVP Sketch

Build a single-jurisdiction pilot (one county) self-hosted and wired to CourtListener's API for that jurisdiction's case law; test with 2-3 volunteer public defenders drafting real, anonymized motions, comparing time and citation accuracy against their normal process. 3-4 weeks for the retrieval-plus-drafting pipeline, plus attorney review time.

## Risks & Open Questions

- Princeton Polaris Lab may release its own open-source tool before this is built, which would directly compete or duplicate it — worth checking their release timeline before committing resources.
- Public case-law corpora like CourtListener don't cover every jurisdiction equally well; sparse state trial-court coverage would limit jurisdiction-pack quality in smaller states or counties.
- The self-hosting requirement for confidentiality may be a nonstarter for cash-strapped offices with no IT staff — this needs a genuinely turnkey deployment story, not a DIY one, or it recreates the "good tool nobody can run" problem.
- It's plausible some better-funded defender offices already quietly use commercial tools (CoCounsel, Lexis+ AI) despite the confidentiality concerns the study raises — worth confirming actual adoption before assuming total greenfield.
