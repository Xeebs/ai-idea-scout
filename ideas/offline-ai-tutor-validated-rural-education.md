# ClassPack: A Maintained, Pedagogically-Evaluated Offline AI Tutor for Low-Connectivity Schools

- **Status**: PROPOSED
- **Date**: 2026-12-12
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-12-applied-ai-for-underserved-domains.md · P1
- **Maturity verdict**: PARTIAL — Arapai (arXiv 2603.03339, 120-student pilot), AXAM (a "hypothesis-driven design study," per its own description), OAMTS, and a dozen+ GitHub hobby repos (study-buddy, ai-ustoz, offline-AI-tutor) all attempt offline-first CPU-only tutoring, but every one is either an unevaluated solo repo with no stars or a self-reported, non-independently-verified pilot. Real deployments (Intel/WWT Guatemala, Huawei AI DigiSchool Yunnan/Gansu) exist but report reach numbers, not learning-outcome evidence.
- **Format**: BOTH
- **Data Sources**: MANUAL — a teacher or NGO program lead uploads the actual local curriculum/textbook PDFs or syllabus documents once per subject/grade; this builds the offline content pack the tutor runs against. No CONNECTED version is viable at the core: the target deployments are explicitly low/no-connectivity, so there is no live curriculum API to read from — periodic low-bandwidth sync (SMS/satellite burst) for usage telemetry and content updates is a realistic later layer, not a substitute for the offline-first core.

## The Gap

A cluster of 2026 projects (Arapai, AXAM, OAMTS, a KNUST/ITU Kaleidoscope talk) independently built offline, CPU-only RAG tutors for low-connectivity schools, but the digest's own research explicitly flags the result as thin: "Only Arapai reports a real pilot with students, and I found no large-scale rural rollouts," and AXAM is "a hypothesis-driven design study rather than a school deployment." Real NGO/vendor deployments exist (Huawei's ~3,100-4,200-beneficiary program) but report adoption counts, not independently measured learning gains. No single offline tutor product is both maintained past a hackathon/pilot and backed by a published, repeatable evaluation protocol comparable to what exists for offline CHW triage tools (this index's own `offline-chw-triage-safety-layer.md`, published, used a clinical evaluation protocol as its differentiator against solo prototypes — education has no equivalent yet).

## The Project

An offline-first, CPU-only tutoring app with a content-ingestion pipeline (teacher uploads curriculum PDFs → chunked, cited local RAG index) and a published, repeatable pedagogical evaluation protocol run before any claim of effectiveness: a pre/post assessment design, a curriculum-alignment rubric scored by subject-matter teachers, and an explicit "what this tutor should refuse to answer" boundary (so it doesn't improvise outside the uploaded curriculum). The app syncs opportunistically — usage logs and content updates batch over whatever connectivity is available (Wi-Fi at a town center, a weekly SMS/satellite window) — but every core tutoring interaction runs fully offline on sub-$300 hardware, matching AXAM's USB-stick-deployable form factor but adding the evaluation rigor none of the current attempts have.

## Tangible Impact

**Population**: Students in secondary/tertiary institutions with unreliable or no internet connectivity — UNESCO estimates roughly 260 million children globally are out of school and a much larger share of enrolled students in low- and middle-income countries attend schools without reliable internet (ITU's 2024 "Facts and Figures" puts roughly one-third of the world's population still offline); Arapai's own pilot (120 students, 9 instructors) is the closest existing proof point for this exact population.

**Mechanism**: Today's offline tutor attempts stop at pilot or preprint stage with no independently repeatable evidence of learning gain, so a school considering adoption has only vendor/self-reports (same failure mode as the patient-navigator and CHW-chatbot point solutions already identified elsewhere in this index) to go on. A maintained tool with a published evaluation protocol gives a program lead a real basis to compare "offline tutor vs. no tutor" before committing scarce device/teacher-training budget, and a mechanism that doesn't require reinventing the tutor at every new site.

**Measure**: (1) pre/post subject-assessment score delta for students using the tutor vs. a matched control group over one term; (2) teacher-rated curriculum-alignment score (does the tutor's content stay faithful to the uploaded syllabus, scored per session sample); (3) sync success rate and content-pack update latency under real intermittent-connectivity conditions.

## Why Now

Sub-1B-parameter local models are now good enough to run credible subject tutoring on sub-$300 CPU-only hardware (AXAM's USB-stick form factor, Arapai's pilot hardware) — the capability gap that used to make this infeasible has closed in 2026, and the remaining gap is entirely about evaluation rigor and maintenance, not model capability.

## Skill Angle

A "Curriculum Pack Builder" skill: a teacher or NGO lead pastes/uploads a textbook chapter or syllabus PDF; the skill converts it into a structured, cited content pack (chunked, with explicit scope boundaries for what the tutor should and shouldn't answer) ready to load into the offline tutor. This is a one-time preparation task fully separable from the always-on offline runtime — the skill drafts the content pack; the project is the persistent app that serves it to students session after session.

## MVP Sketch

Scope to one subject (e.g., secondary-school math) and one partner school or NGO program already running an offline-device pilot. Stack: a quantized sub-3B local model, a local embedding index built from the uploaded curriculum, a simple opportunistic-sync client. Single validating experiment: run a one-term pre/post assessment comparing a tutor-using cohort against a matched non-using cohort at the same school, with teacher-scored curriculum-alignment spot checks throughout the term.

## Risks & Open Questions

- Every existing attempt (Arapai included) stops short of an independently-verified evaluation — this project's entire value proposition rests on actually running and publishing that evaluation, which is a real operational commitment, not just a technical one.
- A well-resourced NGO/vendor (Huawei, Intel/WWT) could extend an existing large-scale deployment with better evaluation faster than an independent team could build one from scratch.
- Curriculum variation across countries/grades means content-pack curation scales per-subject-per-country; an MVP locked to one subject and one school won't generalize without ongoing investment.
- A tutor that improvises outside its uploaded curriculum risks teaching material that contradicts local standards — the refusal-boundary design needs real testing, not just a prompt instruction.
