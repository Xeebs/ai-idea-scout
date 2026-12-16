# Chart Sense: A Structure-Preserving Retrieval Layer for Chart- and Table-Dependent Document Questions

- **Status**: EXPLORING
- **Date**: 2026-12-16
- **Topic**: RAG techniques
- **Source**: research/2026-12-16-rag-techniques.md · P6
- **Maturity verdict**: PARTIAL — substantial maintained multimodal-RAG tooling exists (`illuin-tech/colpali`, 2,869 stars; `morphik-org/morphik-core`, 3,723 stars, pushed yesterday; `liweiphys/layra`, 896 stars) but all address multimodal retrieval generally via page-image embeddings, not the specific image/table-structure-comprehension sub-problem. UniDoc-Bench (arXiv 2510.03663), the benchmark that names this gap, explicitly reports image-dependent questions "remain hard for all systems" tested — including ColPali/VisRAG-style approaches. MM-BizRAG's claimed 32-point fix (arXiv 2606.04231) is one unreplicated 2026 paper, not an adopted library.
- **Format**: BOTH
- **Data Sources**: MANUAL (MVP) with a clearly-scoped CONNECTED upgrade path — the MVP ingests a sample of the team's own chart/table-heavy PDFs (uploaded or pointed at a local folder) plus a handful of example questions that require reading the visual structure; the upgrade path connects directly to the document store those files already live in (S3, SharePoint, Google Drive — all mature, well-documented APIs), mirroring the same upgrade pattern already scoped for this index's `rag-pdf-ingestion-strategy-router.md`.

## The Gap

UniDoc-Bench explicitly states OCR "can discard spatial and visual details in figures, such as axes, bar lengths, and color encodings" and that "questions requiring images remain hard for all systems" across the benchmark — including page-image-embedding approaches like ColPali and VisRAG, which were specifically tested and still failed to close the gap. The benchmark recommends image-dependent queries as a priority for future work. MM-BizRAG reports a 32-point improvement using document-structure-aware ingestion, but this is a single paper's claim, not a widely available tool — the problem is explicitly named as unsolved by the very benchmark that defines it, not just under-discussed.

## The Project

An extraction and indexing layer that preserves the structural signal a chart or table actually encodes — axis labels and their numeric values, relative bar/column magnitudes, legend-to-color mappings, and table cell-to-header relationships — as queryable structured data stored alongside the page's embedding, instead of collapsing everything to OCR'd or vision-model-captioned text that drops exactly that signal. A question like "which region had the highest Q3 growth" gets answered by querying the preserved structure directly rather than hoping a vision model's free-text description happened to capture the right value. Scoped initially to tables and the two most common chart types (bar/column and line charts), with other visualization types explicitly deferred.

## Tangible Impact

**Population**: teams building document-QA or RAG over report-heavy corpora where answers routinely hinge on a chart or table's visual encoding, not just surrounding prose — financial-analysis internal tools, procurement and compliance teams parsing spec sheets and technical datasheets, and ESG/sustainability-reporting assistants, all domains UniDoc-Bench itself draws its evaluation documents from.
**Mechanism**: replaces an answer that's either silently wrong (OCR dropped the axis values) or a guess from a vision model's unreliable free-text caption with an answer traceable to an explicitly extracted, queryable structure — so questions about specific chart/table values stop depending on whether a general-purpose captioning step happened to notice the right detail.
**Measure**: accuracy on UniDoc-Bench's own image-dependent question subset (the benchmark's documented current weak point) before vs. after adoption; accuracy on text-only questions from the same corpus, which should not regress; cost and latency per document versus a vision-model-only extraction baseline.

## Why Now

UniDoc-Bench's finding that image-dependent questions remain hard for every tested system — including the newest page-image-embedding approaches — surfaced within the last research window, meaning there is now a credible, cited benchmark gap to build and measure against rather than an assumption that "a bigger vision model will eventually fix this." Structure-extraction techniques (table-to-schema parsers, chart-data-extraction models) have matured enough individually to be composed into a pipeline rather than requiring new research.

## Skill Angle

A one-shot triage skill: given a handful of sample pages containing charts/tables, classify which chart/table types are present and which specific questions a team is likely to ask of them, then recommend whether the full structure-preserving pipeline is worth building or whether the corpus's visual complexity is simple enough that standard OCR already suffices.

## MVP Sketch

2-4 weeks, 1-2 people: build a table-to-schema extractor and a bar/line-chart-to-data-series extractor, store the extracted structure as a queryable JSON object keyed to the page alongside its standard embedding, and wire a query-time step that checks the structured store before (or alongside) standard retrieval. Validate against UniDoc-Bench's own image-dependent question subset, targeting a measurable accuracy improvement over a pure-OCR and a pure-vision-model-captioning baseline on that specific subset — the same subset the benchmark reports every existing system currently fails.

## Risks & Open Questions

- UniDoc-Bench found this hard for *all* systems tested, including vision-model approaches — a from-scratch structure extractor is not guaranteed to clear that bar either; the MVP's benchmark validation is the real go/no-go gate, not an assumption of success.
- MM-BizRAG's 32-point claim is a single unreplicated paper; this project should treat it as a hypothesis to test, not a result to simply reproduce.
- Adjacent to this index's `rag-pdf-ingestion-strategy-router.md` (which routes pages to native/OCR/vision extraction backends) — this project must stay scoped to the structure-preservation and extraction technique itself, not re-litigate which backend handles which page, or the two ideas collapse into overlapping scope.
- Chart-type coverage will always be partial; the long tail of visualization types (scatter plots, composite/multi-axis charts, infographics) is explicitly out of scope for the MVP and may never be fully addressed by a general technique.
