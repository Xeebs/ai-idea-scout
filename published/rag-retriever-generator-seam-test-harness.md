# Seam Test: An Integration-Test Harness for the Retriever/Generator Handoff in RAG

Your RAG pipeline's retriever has a green test suite. Your generator has a green test suite. Production still hands users an answer that quietly leaked a near-duplicate noisy chunk, or picked one side of two contradicting sources without telling anyone. Nobody's CI caught it, because nobody's CI was looking at the handoff between the two components — only at each one in isolation.

## The Gap

The clearest signal here is a Hacker News post that got almost no engagement and even less of an answer: a first-person question, "How to control unit tests in Agentic Pipelines," drew one comment and no resolution. That silence is the data point. Two independent practitioner write-ups fill in why nobody had a good answer: Netguru argues that in an agent, the real "unit" under test is no longer a function but a prompt/reasoning-chain/tool-call sequence, and tianpan.co names the actual mechanism — "Testing the Retrieval-Generation Seam" — pointing out that unit tests only ever evaluate a component against inputs *you* control, which means the exact moment a retriever's real, messy top-k output meets the generator is structurally invisible to both halves of the suite.

Existing eval tooling doesn't close this. DeepEval's own documentation flags the trap directly: feed it an idealized `retrieval_context` and all you've measured is the generator in isolation, not the real handoff. Ragas and LangSmith have the same shape — composable building blocks for precision, recall, and faithfulness, but no assertion that treats the seam itself as a thing that can fail on its own terms. LangWatch's "Agent Testing Pyramid" even names this as a conceptual layer in its own diagram — and stops there, a drawn box with nothing built inside it.

## The Project

The idea is to stop treating "the handoff works" as an assumption and start treating it as its own test class — a library, usable inside existing runners like pytest or Jest, purpose-built for assertions that component tests structurally can't express:

- Feed the generator a deliberately mixed bag of relevant, borderline, and irrelevant chunks, and assert the answer actually ignores the noise instead of letting a near-duplicate distractor leak in.
- Feed the generator the retriever's *actual* top-k output — not a hand-picked `retrieval_context` — and assert faithfulness holds against what really got retrieved, not an idealized stand-in.
- Inject two chunks that contradict each other and assert the generator surfaces the conflict rather than silently committing to one side.

The core novelty isn't a new eval metric — it's the framing. Noise-poisoning, chunk-misuse, and contradiction-blindness become named, independently-failing assertion classes, distinct from "does retrieval score well" and "does generation score well" taken separately. Underneath that framing sit four concrete pieces: a fixture-corpus format for clean/noisy/conflicting chunk sets, a thin adapter interface for wiring in any retriever/generator pair, a library of seam-specific assertion helpers, and CI-runner integration so a seam regression blocks a pull request exactly the way a failed unit test already would.

## Tangible Impact

**Population**: small-to-mid engineering teams (the same practitioner population posting the HN question and the two blog write-ups) shipping a RAG pipeline with component-level test coverage but no integration-layer coverage — teams past the prototype stage who already have CI but keep shipping seam-level regressions that neither their retriever tests nor their generator tests catch.
**Mechanism**: gives these teams a concrete, named failure-mode class to write tests against (noise poisoning, chunk-misuse, contradiction-blindness) instead of relying on ad hoc mocking (the HatchWorks-recommended stopgap) or hoping end-to-end evals happen to catch it; a seam regression that would previously only surface as a confusing production answer quality drop instead fails a specific, debuggable CI assertion.
**Measure**: number of seam-class regressions caught in CI vs. in production after adoption; time-to-diagnose a seam failure (should drop sharply once the failing assertion names the mechanism, vs. starting from "the answer looked wrong"); percentage of a team's RAG pipeline test suite that is seam-level vs. component-level after adoption (a proxy for real uptake, not just installation).

## Try It

There's a companion Claude Code skill: `skills/rag-retriever-generator-seam-test-harness/`. Its one-line description from `SKILL.md`:

> Reviews a described RAG pipeline's retriever/generator handoff and drafts concrete seam-level test cases (noise poisoning, chunk-misuse, contradiction-blindness, structural mismatch, attribution erasure) that component-level retrieval or generation tests structurally can't express. Use when a team has retrieval tests and generation tests but no test layer for the handoff between them, or after a production answer-quality bug that neither test suite caught.

This is a one-shot design-review task, not the ongoing CI harness itself — it hands you draft test cases to wire in and maintain yourself, not finished infrastructure. To use it: paste the full contents of its `README.md` into any AI chat tool along with a description of your retriever (type, reranker, top-k, chunking strategy), your generator's prompt template, and your current test coverage; or, if you're on Claude Code, drop the `rag-retriever-generator-seam-test-harness/` folder into `~/.claude/skills/` and invoke it the next time you're reviewing a RAG pipeline's test coverage.

Two honest caveats carried over from the idea file: this harness leans on LLM-as-judge for the faithfulness and contradiction assertions, which inherits judge-bias and flakiness risk unless it's paired with real calibration — and if a mainstream framework like DeepEval or Ragas ships a native seam-assertion feature first, this narrows fast to a thin wrapper. Worth watching their release notes before investing heavily here.

---

Surfaced from `research/2026-11-18-rag-techniques.md`, pattern `P5`.
