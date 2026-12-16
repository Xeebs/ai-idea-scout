# FarmSpeak Tune: A Vernacular-Term-and-Tone Fine-Tuning Recipe for Agricultural Voice Advisories

- **Status**: EXPLORING
- **Date**: 2026-12-16
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-16-applied-ai-for-underserved-domains.md · P4
- **Maturity verdict**: PARTIAL — real evaluated work exists but is narrow: a Jan 2026 arXiv benchmark (2602.03868) proposes an "Agriculture Weighted WER" metric for Hindi/Telugu/Odia, with best reported WER still 35.1%; Digital Green's FarmerChat (arXiv 2609.20504) fixes crop/pest-term errors via a lexicon-correction layer *without* fine-tuning the ASR itself; AIEP reports a Gikuyu MMS fine-tune on 275 hours of farmer speech. None combine vernacular-term accuracy with the "robotic/textbook tone" fix IFPRI's own program flags as unresolved into one reusable approach.
- **Format**: BOTH
- **Data Sources**: MANUAL — the ag-advisory program's ops team uploads a vernacular term glossary (local crop/pest names and their phonetic/dialectal variants, which most programs already maintain internally for extension staff) plus a sample of existing recorded farmer helpline or field-visit calls in the target dialect (most ag-advisory programs, including IFPRI's cited deployment, already record these for QA); no mature CONNECTED source exists for dialectal agricultural-term lists.

## The Gap
IFPRI's April 2026 write-up on a Telugu-language AI voice agent in India found vernacular crop/pest names were "a hard problem for speech recognition," and that responses sounding "robotic and textbook-like" made even correct answers "feel unnatural" to farmers. A 60 Decibels study of 800+ farmers in the same program found lower-education farmers were disproportionately likely to report the information as not easy to understand. IFPRI frames rural digital-infrastructure and literacy investment as the "necessary first steps" — implying the ASR-term and conversational-tone problems themselves remain open, live pain points in a deployed program, not something a known technique has already closed.

## The Project
A combined fine-tuning and evaluation recipe that any ag-advisory voice deployment can apply to its own ASR+LLM stack: (1) builds a weighted-lexicon correction layer and, where compute allows, an actual ASR fine-tune targeted at the program's own crop/pest vocabulary — scored against the Agriculture Weighted WER metric so improvement on domain terms specifically (not just overall WER) is measurable; (2) a response-tone fine-tune using a small set of real farmer-advisor or peer-farmer conversational recordings, so generated replies sound like a conversation rather than a textbook excerpt. The novel pattern is packaging both fixes — term accuracy and natural tone — as one reusable recipe with a shared eval harness, instead of each program (IFPRI's Telugu deployment, Digital Green's FarmerChat) re-deriving one half or the other in isolation.

## Tangible Impact
**Population**: smallholder farmers using vernacular-language AI voice advisories — concretely the 800+ farmers in the 60 Decibels-studied IFPRI Telugu program, and more broadly the smallholder farmers reached by similar CGIAR- and NGO-backed digital agriculture advisory services, which FAO estimates serve a share of the roughly 500 million smallholder farms worldwide that are increasingly targeted for exactly this kind of voice-first digital advisory.
**Mechanism**: today a farmer who asks about a locally-named pest either gets a misrecognized query (ASR fails on the vernacular term) or a correctly-answered but "robotic" response they report as hard to understand and less trustworthy, per the 60 Decibels finding tying comprehension difficulty to lower-education farmers specifically. Fixing both the term-recognition and tone problems together closes the two failure modes IFPRI's own program is still living with, raising the share of queries that land as both correct and understood as intended.
**Measure**: (1) Agriculture Weighted WER delta on the program's own domain-term set, before vs. after the recipe; (2) farmer-rated naturalness/trust score on generated responses (sampled, before/after) replicating the 60 Decibels survey instrument; (3) correct-advice-followed rate (did the farmer act on the advice correctly) as the outcome metric that actually matters, not just transcription accuracy.

## Why Now
The Agriculture Weighted WER benchmark (Jan 2026) gives a concrete, already-published metric to optimize against instead of inventing one, and IFPRI's own program plus the 60 Decibels study just generated the evidence (and, plausibly, access to real call recordings) needed to build and validate the fix in the same program where the gap was documented, rather than a synthetic benchmark exercise.

## Skill Angle
Trigger: an ag-advisory program has a sample of real call transcripts and a known complaint pattern (misheard terms, "robotic" responses) and wants a first-pass diagnosis before committing to a fine-tuning run. Inputs: a batch of transcripts (anonymized) and the program's existing crop/pest vocabulary list. Output: a draft weighted lexicon of likely-mis-transcribed domain terms (flagged by frequency of ASR disagreement with the known vocabulary) and a tone-mismatch report flagging responses that read as template-like vs. conversational — the diagnostic step before the project's actual fine-tuning pipeline runs.

## MVP Sketch
Partner with one vernacular-language ag-advisory program (ideally the IFPRI Telugu deployment or a comparable Digital Green program), build the weighted-lexicon correction layer first (cheapest, fastest to validate against Agriculture Weighted WER), then layer in a small conversational-tone fine-tune using a sample of real recorded calls. Validate both against a held-out farmer survey replicating the 60 Decibels comprehension/trust questions. 3-4 weeks, 1-2 people plus one program partner.

## Risks & Open Questions
- Real farmer call recordings for tone fine-tuning may be scarce, low-quality, or restricted by program privacy policy — the MVP needs an explicit data-access plan with a partner program before committing to this approach over synthetic alternatives.
- Best reported WER on the cited benchmark is still 35.1% — this recipe should be honest about how far it closes the gap, not framed as a full solve.
- Risk that lexicon-only correction (Digital Green's FarmerChat approach) proves to get most of the accuracy benefit at far lower cost than an actual ASR fine-tune — the MVP should test both independently before assuming the combined approach is worth the extra cost.
- Tone fine-tuning risks overfitting to one program's conversational style in a way that doesn't generalize to a different dialect or crop region — needs validation across at least two distinct deployments before claiming reusability.
