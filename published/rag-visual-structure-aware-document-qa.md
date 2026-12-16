# Chart Sense: A Structure-Preserving Retrieval Layer for Chart- and Table-Dependent Document Questions

Ask a RAG system "which region had the highest Q3 growth" and watch it fail in one of two ways: either the OCR step flattened the bar chart into meaningless text and silently dropped the axis values, or a vision model glanced at the chart and produced a plausible-sounding caption that may or may not actually reflect the numbers on the page. Either way, the answer you get back is a guess wearing the costume of a fact — and right now, that's true even for the newest, most capable multimodal retrieval systems on the market.

## The Gap

This isn't a hunch about an under-served corner of RAG — it's the documented, named finding of UniDoc-Bench, a benchmark built specifically to evaluate document QA across text, tables, and charts. The benchmark states plainly that OCR "can discard spatial and visual details in figures, such as axes, bar lengths, and color encodings," and that "questions requiring images remain hard for all systems" it tested. Crucially, that includes page-image-embedding approaches like ColPali and VisRAG — the current state of the art for multimodal retrieval — which were specifically evaluated and still failed to close the gap. The benchmark's own authors flag image-dependent queries as a priority for future work, not a solved problem waiting to be packaged.

There's substantial tooling in this space already: `illuin-tech/colpali` (2,869 stars), `morphik-org/morphik-core` (3,723 stars, actively maintained), and `liweiphys/layra` (896 stars) all tackle multimodal retrieval seriously. But they attack it generally, via page-image embeddings — none of them target the specific sub-problem of actually comprehending a chart's or table's internal structure. One 2026 paper, MM-BizRAG, claims a 32-point accuracy improvement from structure-aware ingestion — but it's a single unreplicated result, not a library you can `pip install`. The gap UniDoc-Bench names is real, recent, and still open.

## The Project

The fix isn't a better caption — it's refusing to throw away the structure in the first place. This project is an extraction and indexing layer that pulls out exactly the signal a chart or table actually encodes: axis labels paired with their numeric values, relative bar or column magnitudes, legend-to-color mappings, and table cell-to-header relationships. That structure gets stored as queryable data alongside the page's normal embedding, instead of being collapsed into OCR'd or vision-model-captioned prose that drops precisely the detail a question like "which region had the highest Q3 growth" depends on.

At query time, a question like that gets answered by querying the preserved structure directly — not by hoping a captioning step happened to notice the right value. The initial scope is deliberately narrow: tables plus the two most common chart types, bar/column and line charts, with everything else (scatter plots, composite axes, infographics) explicitly deferred rather than half-handled.

## Tangible Impact

**Population**: teams building document-QA or RAG over report-heavy corpora where answers routinely hinge on a chart or table's visual encoding, not just surrounding prose — financial-analysis internal tools, procurement and compliance teams parsing spec sheets and technical datasheets, and ESG/sustainability-reporting assistants, all domains UniDoc-Bench itself draws its evaluation documents from.
**Mechanism**: replaces an answer that's either silently wrong (OCR dropped the axis values) or a guess from a vision model's unreliable free-text caption with an answer traceable to an explicitly extracted, queryable structure — so questions about specific chart/table values stop depending on whether a general-purpose captioning step happened to notice the right detail.
**Measure**: accuracy on UniDoc-Bench's own image-dependent question subset (the benchmark's documented current weak point) before vs. after adoption; accuracy on text-only questions from the same corpus, which should not regress; cost and latency per document versus a vision-model-only extraction baseline.

## Try It

No companion skill has been written for this idea yet — it's currently a project-only build. Once a `skills/rag-visual-structure-aware-document-qa/` directory exists, this section will link it directly.

## The honest caveat

Worth saying plainly, because it's the single biggest risk on this idea: UniDoc-Bench found image-dependent questions hard for *every* system it tested, including the vision-model approaches that were purpose-built for exactly this. A from-scratch structure extractor isn't guaranteed to clear that bar either. The MVP's validation against UniDoc-Bench's own image-dependent subset is the real go/no-go gate here, not a victory lap — and MM-BizRAG's 32-point claim should be treated as a hypothesis worth testing, not a result to simply reproduce.

---

Surfaced from `research/2026-12-16-rag-techniques.md`, pattern `P6`.
