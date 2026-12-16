# True Cite: A Citation-to-Source-Chunk Alignment Layer for Parent-Child RAG

- **Status**: PROPOSED
- **Date**: 2026-12-16
- **Topic**: RAG techniques
- **Source**: research/2026-12-16-rag-techniques.md · P5
- **Maturity verdict**: PARTIAL — `parent-child-chunker` (PyPI, dependency-free, outputs traceable parent/child links) and `rag-citation` (PyPI v0.1.0, beta-stage hallucination check only) are the closest shipped tools, both narrow/early-stage and neither solving the citation-points-at-wrong-chunk problem directly. LangChain's built-in `ParentDocumentRetriever` doesn't fix it either — a May 2026 LangChain community forum thread shows a practitioner hitting this exact bug and being told to hand-roll a child-metadata-as-citation workaround. FACTUM (arXiv 2601.05866) and CiteFix (arXiv 2504.15629, Amazon) are research methods with no released packaged tool found.
- **Format**: BOTH
- **Data Sources**: CONNECTED — operates as middleware inside the team's own retrieval pipeline, reading the child-chunk and parent-expansion metadata already produced by their existing chunker/retriever (LangChain's `ParentDocumentRetriever`, LlamaIndex's hierarchical node parser, or an equivalent vector-store docstore abstraction — all mature, widely-deployed components). No new external platform is needed; this threads an ID that those components already generate through to the citation-rendering step.

## The Gap

A LangChain community forum thread (May 2026) describes a practitioner hitting exactly this failure: citations point to the retrieved child chunk's metadata while the answer was actually synthesized from the larger, expanded parent chunk — and the only fix offered in-thread is a manual workaround of keeping child metadata as the citation source of truth by hand. The closest packaged tools (`parent-child-chunker`, `rag-citation`) are early-stage and don't address this specific mismatch; FACTUM and CiteFix are unreleased research methods. A real practitioner hit this exact problem and got only a community workaround, not a tool.

## The Project

A thin middleware library that threads a verified child-chunk ID through the entire retrieval → parent-expansion → generation pipeline, so the citation ultimately shown to the user always resolves to the literal child chunk that was retrieved and scored relevant — even though the model read the larger expanded parent context to generate its answer. It ships as a drop-in wrapper around the most common implementation of this pattern (LangChain's `ParentDocumentRetriever`) plus an adapter for LlamaIndex's hierarchical retriever, replacing the hand-rolled, per-project metadata hack the LangChain forum thread shows a real practitioner resorting to.

## Tangible Impact

**Population**: engineering teams building RAG with parent-child/hierarchical chunking — a widely-adopted pattern via LangChain and LlamaIndex's own built-in retrievers — specifically in citation-sensitive domains where a citation pointing to the wrong passage is a trust or compliance failure, not a cosmetic bug: internal legal-research tools, compliance/audit assistants, and enterprise search products where "show me exactly where this came from" is a stated requirement.
**Mechanism**: keeps the citation shown to an end user pinned to the exact child chunk that was actually retrieved and relevance-scored, instead of the current default where the citation can silently point to an expanded parent chunk the end user then can't use to verify the specific claim — removing the need for every team to independently discover and hand-roll the same metadata workaround the LangChain forum thread documents.
**Measure**: citation-accuracy rate (does the cited chunk's text actually contain the quoted/supporting passage) before vs. after adoption, on a held-out labeled test set; rate of "citation resolves to parent, not the specific child sentence" errors caught and fixed; integration time to retrofit an existing `ParentDocumentRetriever`-based pipeline (target: hours, not a rewrite).

## Why Now

Parent-child/hierarchical chunking is now a default, documented pattern in both major RAG frameworks (LangChain, LlamaIndex), meaning the population affected by this bug is large and growing, but the bug itself was only surfaced as an unresolved community thread within the last research window — the pattern is popular enough to matter and new enough that no shared fix has propagated yet.

## Skill Angle

A "Review My Parent-Child Citation Code" skill: given a pasted snippet of a team's chunk-expansion function and citation-formatting function, it checks for the exact failure mode (citation keyed on parent metadata instead of child) and drafts the corrected mapping — a one-shot code review for teams that want the fix without adopting the full middleware wrapper.

## MVP Sketch

2-4 weeks, 1-2 people: build a thin wrapper around LangChain's `ParentDocumentRetriever` that threads the child-chunk ID through to the citation-rendering step without altering the existing parent-expansion behavior the team relies on for generation quality; validate against a constructed test set where the correct answer is only synthesizable from an expanded parent context, confirming the rendered citation still points to the specific child-level passage; reproduce the LangChain forum thread's exact reported bug as the primary validating case.

## Risks & Open Questions

- This may be more naturally fixed as an upstream documentation change or a small PR to LangChain/LlamaIndex themselves ("always key citations on child metadata") rather than justifying a separate library — worth checking whether a maintainer would accept that fix before committing to a standalone wrapper.
- FACTUM or CiteFix could release packaged code first, since both are active research efforts targeting an overlapping problem.
- Scoped narrowly to the parent-child chunking failure mode specifically — doesn't address citation misalignment introduced by other causes (e.g., a reranker reordering results after citations were attached).
- Real-world parent-child pipelines often customize the expansion logic beyond the framework default; the wrapper's generality against bespoke expansion code is unproven until tested against more than one team's actual pipeline.
