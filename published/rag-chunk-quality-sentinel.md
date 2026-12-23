# Chunk Sentinel: Pre-Index Chunk Quality Verification for RAG

Every RAG post-mortem eventually arrives at the same confession: the model wasn't wrong, the chunk it was handed was broken, and nobody looked until the answer was already wrong in front of a customer. One team traced a bad answer back to a chunk that had silently lost its tail during embedding — fixing that one defect alone took recall from 38% to 80%. The fix wasn't a better model or a smarter prompt. It was noticing a chunk was broken before it ever entered the index.

## The Gap

On r/Rag, a thread titled "Your RAG failures are chunk failure, not model failures" (2026-11-11) laid it out bluntly: broken chunks "don't error out, they get retrieved with a high score and passed off as evidence." The same post described long chunks silently losing their tail in embeddings — a defect invisible at index time and invisible at query time, until someone finally traced a wrong answer back to it and watched recall jump from 38% to 80% once it was fixed. A companion thread the same day, "Bad chunks," asked the community the obvious next question — "what do you inspect first before changing anything?" — and got no agreed-upon debugging routine back. People are independently rediscovering the same failure class and reinventing the same first-look checklist from scratch, every time.

It's not that nobody has tried to build the fix. A search turns up several small projects aimed at exactly this — chunk-quality or chunk-evaluation tools with names like rag-evaluation-framework, rag-sentinel, chunktuner, and adaptive-chunking libraries, plus a slightly more active one (chonkie's mtcb) sitting at all of two GitHub stars. None of them has become the default. None is maintained at any real scale. The gap-analyst's verdict was PARTIAL, not OPEN, precisely because these scattered one-off attempts exist — but "several abandoned attempts, no adopted standard" is its own kind of gap, and one worth naming honestly rather than claiming nobody's tried.

## The Project

Chunk Sentinel is a verification pass that sits between chunking and embedding — the step that currently doesn't exist in most pipelines. It scores every chunk against a defect checklist (truncation, tail-loss, broken markup or table splits, orphaned headers) using a mix of deterministic heuristics and embedding-based retention checks, then writes the defect label as retrievable metadata right alongside the chunk's embedding. The payoff isn't just catching problems earlier — it's what happens if a flagged chunk still gets retrieved: the defect label surfaces with it, so a wrong answer traces back to "broken chunk #482" instead of being silently trusted as solid evidence. That's the difference between a debuggable failure and an invisible one, which is exactly the gap the "Bad chunks" thread couldn't close.

Concretely, that's three pieces: a chunk-linter library with a CLI and Python/TS SDK, a format-specific defect-detector registry (starting with PDF, HTML, Markdown, DOCX — the formats that actually show up in support manuals and SOPs), and a lightweight metadata sidecar schema that any vector database can store next to its embeddings without a schema migration. None of it requires replacing an existing chunking pipeline; it slots in as a check on what that pipeline already produces.

## Tangible Impact

**Population**: Engineering teams building RAG-based support, legal, and internal-knowledge assistants over documents longer than a few pages — the same population as the source thread's chunking failure (support/legal manuals, SOPs). No official census exists, but the rapid 2025–2026 proliferation of internal LLM assistants across mid-size companies puts this in the thousands of teams, each one's output reaching the employees or customers who query that assistant.
**Mechanism**: Catching defective chunks before they enter the index prevents them from being retrieved as confident-looking "evidence" for a wrong answer; surfacing the defect label at query time turns a silent failure into a debuggable, explainable one, directly shortening the debugging loop the "Bad chunks" thread couldn't answer.
**Measure**: chunk-defect detection precision/recall against a labeled corpus of synthetically corrupted chunks; end-to-end retrieval recall lift on a real corpus before/after (targeting the kind of 38%→80% jump reported in the source thread); reduction in downstream wrong-answer rate attributable to broken chunks on a held-out eval set.

## Try It

There's a companion Claude Code skill already built for this: [`skills/rag-chunk-quality-sentinel/`](../skills/rag-chunk-quality-sentinel/). Its one-line description: "Audits a sample of RAG chunks plus the chunker config that produced them for silent defects (truncation, tail-loss, broken tables, orphaned headers, lost cross-references), estimates a corpus-wide defect rate, and recommends concrete chunker-config fixes."

This is the scoped-down, one-time version of the idea above — a first-look audit of a chunk sample, not the full always-on indexing pipeline. Hand it 10–50 of your chunks plus the chunker config that produced them (splitter type, chunk size, overlap, source format), and it comes back with a defect rate, flagged examples with quoted evidence, and ranked config fixes. Two ways to use it:

- **No install**: paste the contents of [`skills/rag-chunk-quality-sentinel/README.md`](../skills/rag-chunk-quality-sentinel/README.md) into any AI chat tool (Claude, ChatGPT, etc.), then paste in your chunk sample and config.
- **Claude Code**: drop the whole `skills/rag-chunk-quality-sentinel/` folder into `~/.claude/skills/` and Claude will reach for it automatically when you're debugging a RAG assistant giving confidently-wrong answers.

Worth noting before you reach for the full infrastructure version: the idea file itself flags that no prior attempt at this has crossed two GitHub stars despite multiple tries, which is a real signal that the hard part might be adoption and distribution, not detection logic — run the one-time audit first and see if a config fix alone closes most of your gap before building the always-on pipeline.

---

Surfaced from `research/2026-11-11-rag-techniques.md`, pattern `P1`.
