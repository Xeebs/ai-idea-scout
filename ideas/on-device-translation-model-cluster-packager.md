# Cluster Pack: Combining Small On-Device Translation Models With a Matched Data-Collection Pipeline Per Language Cluster

- **Status**: PROPOSED
- **Date**: 2026-12-14
- **Topic**: Applied AI for underserved domains
- **Source**: research/2026-12-14-applied-ai-for-underserved-domains-2nd.md · P6
- **Maturity verdict**: PARTIAL — `gh search repos` for "offline translation model low resource language on-device" returned zero results. WebSearch confirms shipped small-offline-model products exist per region/cluster (Tether/QVAC's sub-50MB packages, one covering 19 African languages; Google ML Kit's 50+ on-device language packs), and a separate arXiv paper ("Model as a Library," 2609.38574) proposes on-device, speaker-sourced data collection for low-literacy populations — but no source ties a per-cluster small model and a community data-collection pipeline together into one reusable workflow; a LoResMT 2026 paper confirms quality remains "severely limited" for the low-resource end.
- **Format**: BOTH
- **Data Sources**: CONNECTED (deployment) — Google ML Kit's existing on-device language-pack distribution format is a mature, already-shipping channel the project can target for deployment. MANUAL (training data) — the language community or partner org uploads/pastes available text and audio samples plus any existing parallel data, since no mature API exists for sourcing genuinely low-resource parallel text; that data simply doesn't exist anywhere to "connect" to.

## The Gap
Coverage of Tether's translation release describes models that "work entirely offline, requiring no connection to any network," with "a European package occupy[ing] only 36MB" and another covering 19 African languages. An alt-hn mirror of a Hacker News thread on Meta's Omnilingual MT (1,600 languages) surfaced commenter concern specifically about low-resource data-gathering difficulty, citing a Mayan-language project and Common Crawl's multi-year low-resource effort. Per the digest's own gap-analyst finding, the HN-thread commentary (data gathering) and the offline-small-model releases (Tether, ML Kit) address two different halves of the same underserved-language problem, and no source connects them into one pipeline.

## The Project
A combined packaging pipeline that, for a target low-resource-language cluster, (1) assesses linguistic relatedness and feasible bundling of related languages into one on-device package, (2) runs a community-sourced data-collection pass modeled on the "Model as a Library" speaker-sourced approach for whatever text/audio doesn't already exist, and (3) distills/fine-tunes a small (sub-50MB-class) translation model from the combined data, packaged for a mature on-device distribution channel (e.g., Google ML Kit's format). The novel part is connecting the two already-mature-but-separate halves — on-device model packaging and low-resource data collection — into one workflow, not re-solving either half from scratch.

## Tangible Impact
**Population**: speakers of low-resource languages in regions with low/no mobile connectivity who need translation on commodity phones without a network connection — the digest's concrete evidence covers a European package and a package covering 19 African languages (Tether/QVAC); more broadly, Meta's own Omnilingual MT initiative scoping to 1,600 languages is direct evidence of how large the underlying low-resource-language population is once connectivity is set aside as the constraint.
**Mechanism**: today teams solve either "make it small enough to run offline" or "gather enough data for a low-resource language" as two separate problems with no connecting workflow. A combined pipeline lets a new language cluster go from "some scattered text/audio exists" to "a working sub-50MB offline translation package" without separately re-solving both halves — which matters most for exactly the languages too small to attract either a big-tech on-device team or a dedicated data-collection grant on their own.
**Measure**: (1) BLEU/chrF translation-quality score for a newly-packaged cluster against the LoResMT 2026 paper's documented "severely limited" baseline, to show measurable improvement rather than just existence; (2) on-device package size and inference latency on a representative low/mid-tier phone, benchmarked against Tether's published ~36MB reference point; (3) number of distinct new language clusters successfully packaged within a year, versus the effectively-zero rate today per the digest's own finding that no combined pipeline exists.

## Why Now
Tether/QVAC and Google ML Kit already prove sub-50MB offline packages are technically achievable today, and Meta's Omnilingual MT plus the HN-thread discussion both landed in the last 30 days, putting fresh attention on exactly this problem's data-gathering half — the two mature halves are sitting unconnected right now, which is the moment to connect them before a closed, non-portable vendor product does it first.

## Skill Angle
Trigger: a team or community org is deciding whether to pursue an offline translation package for a set of related low-resource languages. Inputs: the target languages/region, any known existing text/audio resources, and the intended deployment device tier. Procedure: assess linguistic relatedness and feasible bundling, estimate realistic model-size/accuracy tradeoffs given available data volume, and draft a data-gathering plan modeled on the digest's cited speaker-sourced-collection approach. Output: a scoping report (recommended cluster composition, size/accuracy estimate range, data-gap list, collection plan) a team can act on or hand to a grant proposal — a one-time planning consult, distinct from the project's ongoing training/packaging/update pipeline.

## MVP Sketch
Pick one real under-covered language cluster (not yet in Tether's or ML Kit's coverage list), assemble whatever public text/audio exists plus a small native-speaker-sourced data pass, distill/fine-tune a small open translation model to the sub-50MB class, and benchmark its BLEU score against the LoResMT 2026 baseline. 4 weeks, 1-2 people plus native-speaker reviewers for the target cluster.

## Risks & Open Questions
- Translation quality for truly low-resource languages may remain "severely limited" regardless of packaging cleverness — this project improves access/delivery, not the underlying data-scarcity ceiling.
- Google ML Kit or a similar big-tech effort could absorb this exact niche at any time, given they already cover 50+ languages.
- Clustering languages for a shared package risks quality tradeoffs for the less-resourced language in a cluster if not done carefully.
- Sourcing genuinely new parallel data for a near-zero-resource language is still the dominant cost/time driver; this project streamlines rather than eliminates it.
