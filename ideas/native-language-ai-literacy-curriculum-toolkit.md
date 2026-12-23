# Native Tongue: A Terminology-Consistent, Native-Language-First AI-Literacy Curriculum Co-Authoring Toolkit

- **Status**: PROPOSED
- **Date**: 2026-12-23
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-22-applied-ai-for-underserved-domains.md · P3
- **Maturity verdict**: PARTIAL — FrilAI's bilingual Korean/English textbook is at "Phase 0" foundation-coordination with no chapters shipped (GitHub issue `FrilLab/frilai#1`, 7 comments, 2026-12-21). Gap-analyst's WebSearch found adjacent but non-identical efforts (AI Educademy's 11-language platform, a bilingual English/Spanish lesson library, Microsoft's translated "AI/ML for Beginners," Raspberry Pi's Experience AI localized into Swahili/Croatian) — all post-hoc translations of existing English content or broader/shallower course platforms, none natively authoring hands-on train/evaluate/optimize/deploy technical depth in a non-English language first.
- **Format**: BOTH
- **Data Sources**: MANUAL — contributors upload/paste their own terminology glossary (a spreadsheet or doc mapping English AI/ML terms to agreed native-language equivalents) and the draft chapter outline/notes they're working from; no mature external connector exists for community-maintained curriculum content, so this starts as a manually-fed shared workspace rather than pulling from any platform.

## The Gap
FrilAI's own issue thread is explicitly still at the coordination stage — curriculum scope, terminology, references, and bilingual chapter templates are being debated, not written. Every adjacent project the gap-analyst found solves a different problem: translating already-written English beginner content into another language (Microsoft, Raspberry Pi), or building a shallower, broader multi-language course platform (AI Educademy). None of them is built around FrilAI's actual ask — natively authoring technical, hands-on AI content (training, evaluating, optimizing, deploying real models) in a non-English language first, with English as the companion, not the source.

## The Project
A shared authoring workspace that gives a volunteer bilingual curriculum team the one thing actually missing from "just write it in Google Docs": enforced terminology consistency and a reusable chapter template across contributors and months of volunteer turnover. The tool holds a living, versioned glossary (English term → agreed native-language term → usage notes, since AI terminology is still being coined in many languages) that every chapter draft is checked against; drafting a new chapter section pulls the current glossary automatically so two volunteers three months apart don't invent two different translations for "gradient descent." It also generates the parallel runnable code exercise for a chapter concept (the same exercise, same code, with comments and variable names in the native language) so "hands-on train/evaluate/optimize/deploy" content isn't left to each volunteer's own ad hoc translation of comments.

## Tangible Impact
**Population**: Aspiring AI practitioners and students in language communities outside the English-first AI education pipeline — concretely, Korean-speaking learners (FrilAI's own stated audience) and, if the toolkit generalizes past its pilot language, the broader set of non-English-speaking learners the WEF-cited figure (mainstream AI tooling/education concentrated in roughly 100 of the world's ~7,000 languages) leaves underserved for genuinely technical, not just conceptual, AI education.
**Mechanism**: Today a volunteer curriculum effort either stalls at the coordination stage (FrilAI's current state) because there's no shared infrastructure to keep terminology and exercises consistent across contributors, or it ships a translated version of existing English beginner content that skips the hands-on depth. A shared glossary-and-template tool removes the coordination tax that stalls volunteer projects and lets the resulting content stay at the technical depth FrilAI set out to deliver.
**Measure**: (1) time from project kickoff to first published, terminology-consistent chapter, compared against FrilAI's own still-stalled Phase 0 timeline; (2) terminology-consistency rate across chapters written by different contributors (measured by glossary-conformance checks), before vs. after adopting the tool; (3) number of distinct language communities that successfully stand up their own instance within a year, the generalization test beyond the Korean pilot.

## Why Now
Frontier LLMs are now good enough at technical translation and terminology-aware code-comment generation that a glossary-enforced drafting assist is viable without a professional translator on staff — exactly the kind of volunteer-run effort FrilAI represents, where that capability didn't reliably exist even a year or two ago, is attempting this now.

## Skill Angle
A Claude Code skill version: given a chapter topic, the team's current glossary, and a short outline or source material in English, the skill drafts the native-language chapter section (prose plus a runnable code exercise with native-language comments) flagged against the glossary for any term it couldn't find an agreed translation for, so a human reviewer only has to resolve genuinely new terminology instead of re-deriving the whole chapter. The project is the persistent, versioned glossary and template store across the whole curriculum's lifetime; the skill is what a volunteer invokes per chapter.

## MVP Sketch
Scope to FrilAI's own pilot (Korean/English, one early chapter topic like "what is a gradient"). Stack: a simple shared glossary store (even a version-controlled CSV/YAML in the project's own GitHub repo), a chapter-drafting skill/prompt template that reads the glossary and outputs a draft chapter plus flagged new terms, and a lightweight review workflow (PR-based, reusing GitHub). The validating experiment: have two different volunteers draft sections on related topics using the tool and check whether their terminology actually matches without manual coordination between them.

## Risks & Open Questions
- AI terminology in many languages is genuinely still being coined and contested — a tool that enforces "the" glossary term too rigidly could entrench a bad early choice; it needs an easy correction/propagation path, not a one-way lock.
- Native-speaker volunteer time, not tooling, may remain the real bottleneck — worth validating with FrilAI's own team that tooling is actually their blocker before building.
- Risk that AI Educademy's 11-language platform already has deeper native-authoring tooling internally than its public repos show — worth a direct look at its content-authoring workflow before assuming greenfield.
- A single generalized toolkit may not fit every language's typological needs (e.g. languages with no prior AI terminology tradition at all) as well as it fits Korean, which already has an active technical community.
