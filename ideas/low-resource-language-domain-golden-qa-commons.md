# Golden Set Exchange: A Shared Golden-Q&A Benchmark Commons for Domain-Specific, Low-Resource-Language AI Deployments

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-23-applied-ai-for-underserved-domains.md · P5
- **Maturity verdict**: PARTIAL (gap-analyst: several narrow single-language/single-domain benchmarks exist — e.g. arXiv:2507.16974, arXiv:2608.14886, arXiv:2507.21773 — plus scattered tiny repos, but none cross-domain or adopted as a shared standard; each org, including the AIEP Initiative itself, still builds its own ad hoc eval set)
- **Format**: BOTH
- **Data Sources**: MANUAL (primary) — a domain-and-language pair plus candidate Q&A items or source reference documents, pasted/uploaded by the contributing org's domain expert and native-speaker reviewer, which get structured into a golden-set entry. CONNECTED (mature today) — the HuggingFace Datasets Hub API, queried before any new golden set is drafted, to surface existing public benchmarks for that domain+language combination so teams don't duplicate work that already exists (e.g. AgriTrust-RAG, AgriEval) even if those sets weren't built for this exact purpose.

## The Gap

The AIEP Initiative paper (arXiv:2601.11537, Gates Foundation/GIZ/CLEAR Global), documenting five deployed farmer-advisory MVPs across Kenya and Bihar, India, explicitly names "data sharing, common corpora, better language AI and evaluation and benchmarking" as enablers still missing — and built its own "golden Q&A sets" from scratch precisely because no shared standard existed to adopt instead. A targeted WebSearch confirmed the same pattern elsewhere: a synthetic English/Hindi/Punjabi agri-QA set (arXiv:2507.16974), a Bengali "AgriTrust-RAG" benchmark (arXiv:2608.14886), and a handful of single-digit-star GitHub repos (`Low-Resource_Languages_Benchmarking`, `qLMM-Lua-Eval-Pipeline`, an isiZulu MT-error framework) — each built independently, none cross-domain, none adopted as a reusable standard. Every org building a domain-specific, low-resource-language AI tool re-derives its own eval corpus from zero, with no way to compare results against anyone else's.

## The Project

A community-governed benchmark commons: a versioned registry of "golden Q&A sets" keyed by domain × language (e.g. agriculture × Bihari, maternal health × Chichewa, benefits navigation × Haitian Creole), each entry carrying native-speaker-validated correct answers, a provenance record (who validated it, when, against what source material), and a run-your-model-against-it scoring harness that any team can invoke against their own deployment. The core novel piece is the **contribution and validation protocol**, not just a dataset dump: a structured intake flow requiring a named domain expert and a named native speaker to independently sign off before an entry is marked "validated," so the commons stays trustworthy rather than becoming another unverified scrape. A lightweight web registry lets a team search "does a maternal-health Hausa golden set already exist" before building one, and lets them contribute back what they build.

## Tangible Impact

**Population**: Teams building domain-specific AI advisory tools for low-resource-language communities — the AIEP Initiative's own five MVPs (serving 800+ farmers surveyed across Kenya and Bihar) are a concrete anchor, and CLEAR Global's broader network (80+ language-service partners working across humanitarian, health, and agricultural domains) represents the realistic contributor/user base. Indirectly, the end-users of these tools — smallholder farmers, patients, benefit recipients in low-resource-language communities — whose advisory tools currently ship with no independently verifiable accuracy measurement in their actual language and domain.
**Mechanism**: A team starting a new deployment checks the commons first instead of building an eval set from scratch; if one exists for their domain×language pair, they get a validated accuracy number in days instead of months, and their number is now comparable to every other team using the same set. If none exists, their contribution (once validated) becomes the first reusable entry for the next team in that language, breaking the AIEP-style cycle of every org reinventing the same step.
**Measure**: (1) number of domain×language combinations with a published, independently-reused golden set (baseline today: effectively zero reused across orgs, per the digest's own evidence); (2) time from "starting a new low-resource-language deployment" to "first independently-validated accuracy score," compared against AIEP's own multi-month ad hoc build process; (3) number of distinct orgs whose reported accuracy numbers are now directly comparable because they ran the same commons set.

## Why Now

The AIEP paper (late 2026) is a primary technical report from a well-resourced, multi-country initiative stating plainly that this infrastructure doesn't exist yet and that they had to build a one-off version themselves — a rare case of "why is there no shared benchmark" coming from a funded technical report rather than a social-media complaint, meaning the gap is current, resourced, and unaddressed as of this cycle, not stale.

## Skill Angle

A companion skill, given a target domain and language plus a handful of seed example questions or source reference documents (e.g. a government health guideline, an extension-service crop manual), first queries the HuggingFace Datasets Hub for anything already covering that combination, then — if nothing adequate exists — drafts a candidate set of golden Q&A pairs in the target language for a human domain expert and native speaker to review, correct, and sign off on before submission to the commons. The skill is the drafting-and-search aid; the project is the persistent registry, validation-state tracking, and scoring harness that must survive between contributions — a clean PROJECT/SKILL split.

## MVP Sketch

A static-generator-backed registry (entries as reviewed Markdown/JSON files in a Git repo, a small scoring CLI that loads an entry and runs a target model/API against it reporting exact-match/semantic-similarity scores) plus a simple contribution PR template enforcing the two-signoff rule. No hosting infrastructure needed beyond GitHub Pages for browsing. The validating experiment: recruit 2-3 existing low-resource-language deployment teams (starting with outreach to AIEP-adjacent orgs) to contribute their own already-built eval sets and confirm at least one other team can run the harness against their own model and get a comparable, trusted score.

## Risks & Open Questions

- Contribution incentives are unproven — orgs that spent real effort building a proprietary eval set may see no reason to share it; the commons may need a reciprocity rule (only contributors can query/use others' validated sets).
- Two-person sign-off doesn't guarantee quality if the "domain expert" and "native speaker" roles are filled casually; a reputation/audit layer may be needed before anyone trusts a score.
- Risk this gets built as a one-off academic artifact (like AIEP's own set) rather than an actually-reused commons — the project's success depends entirely on adoption, not just existence.
- "Golden" answers can be domain-contested (e.g. differing regional agronomic advice); the commons needs an explicit mechanism for recording legitimate regional variants rather than forcing one "correct" answer.
