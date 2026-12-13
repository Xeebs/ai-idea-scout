# Expert Server: A Guided Packaging Platform That Turns a Solo Consultant's Domain Knowledge Into a Well-Built MCP Server

- **Status**: EXPLORING
- **Date**: 2026-12-13
- **Topic**: Tool use & MCP ecosystem
- **Source**: research/2026-12-13-tool-use-mcp-ecosystem.md · P6
- **Maturity verdict**: PARTIAL (three single-vendor HN launches — Pandex, Versine, Avva — plus Lenny Zeltser's open-source `mcp-expertise-toolkit` YAML template and early no-code builders MCPCore/MCP-Builder.ai aimed at wiring workflows/APIs, not packaging written expertise. No mature, general-purpose, cross-vendor tool for turning expertise into a well-built MCP server exists.)
- **Format**: BOTH
- **Data Sources**: MANUAL (MVP) — the expert pastes/uploads their own source material (regulatory text excerpts, SOP documents, pricing/rate sheets, FAQ transcripts, worked examples) and answers a structured elicitation interview the platform runs to fill gaps the documents don't cover. CONNECTED upgrade path: a mature Notion API, Google Drive, or Confluence connector could ingest an expert's existing knowledge base directly and re-sync the server when the source changes — genuinely viable since many consultancies already keep their working docs in one of these — but the MVP ships manual-first because most solo experts' knowledge isn't centrally stored anywhere connectable yet; onboarding assumes a paste-and-interview flow until that's proven wrong for a given customer.

## The Gap

Three independent, single-vendor Hacker News launches in the last 30 days — Pandex (European law over MCP, 141 pts/38 cmt), Versine (money movement over MCP, YC F26, 112 pts/116 cmt), and Avva (Show HN, "compress your expertise available to AI agent via MCP," 4 pts/5 cmt) — all converge on the same move: instead of publishing a document, API, or SaaS dashboard, package specialized knowledge directly as something an agent calls into. The gap-analyst found only Zeltser's YAML template and two thin no-code builders oriented at workflow/API wiring, not written-expertise packaging specifically — no cross-vendor standard or tool exists for taking a consultant's actual know-how and shipping it as a correctly-built MCP server (versioned, documented, with a sane tool surface instead of one giant "ask me anything" blob).

## The Project

A guided platform that walks a domain expert — a customs broker, a niche tax specialist, an actuary, a compliance consultant — through turning their knowledge into a properly scoped MCP server, then hosts and versions it. The core loop: (1) ingest source material plus a structured interview that surfaces the tacit rules experts never write down ("when does this exception actually apply?"); (2) decompose that into a small set of well-named, well-scoped tools (not one `ask_expert` catch-all) with explicit input/output schemas, each traceable to source passages for auditability; (3) generate the server, a changelog, and a pricing/metering hook; (4) host it with versioning so an update to the expert's rules ships as a reviewable diff, not a silent edit.

Key components: an elicitation interview engine, a tool-decomposition step that proposes a schema (not a single blob), a source-citation layer binding every tool's output to the passage that justifies it, and a hosting/versioning backend.

## Tangible Impact

**Population**: Independent subject-matter consultants and boutique advisory firms — IBISWorld counts roughly 1.1 million management-consulting businesses in the U.S. in 2026 (most single- or few-person) — who today monetize expertise only through $100-500/hr calls, static PDFs, or webinars, and have no accessible path to let an AI agent query that expertise directly and repeatedly.

**Mechanism**: A consultant who previously had to be on every call now packages their rules once; an agent (and the client paying for agent access) can query it at any hour for a fraction of the hourly rate, while the consultant collects metered revenue without re-answering the same question. The source-citation layer means the output is auditable, not a black-box paraphrase of the expert's knowledge — important when the output is being used for compliance or financial decisions.

**Measure**: (1) time from "I have a folder of docs" to a working, queryable server — target under a day versus the weeks a bespoke build (Pandex/Versine) took; (2) number of tools correctly scoped per server (not collapsed into one oversized tool) versus a baseline hand-rolled attempt; (3) revenue-per-query or active-query count for a cohort of pilot experts after 60 days, as a direct proxy for "is an agent actually calling this instead of the consultant's calendar."

## Why Now

MCP's May-launch metering/billing primitives (already covered by other ideas in this index, e.g. `mcp-billing-abstraction-layer`) and the just-surfaced wave of expertise-as-MCP launches (Pandex, Versine, Avva, all within 30 days) show both the willingness and the first awkward attempts — but each is a bespoke single-vendor build for one knowledge domain, not a reusable packaging tool any expert could use.

## Skill Angle

A companion Claude Code skill takes a dump of an expert's raw material (notes, a policy PDF, a rate sheet) and drafts the proposed tool manifest — tool names, input/output schemas, and a citation map back to source passages — as a reviewable design document before any hosting or deployment happens. This is a one-shot judgment/drafting task, clearly separable from the platform's persistent hosting-and-versioning infrastructure, and lets an expert sanity-check the decomposition before committing to the build.

## MVP Sketch

A single-consultant pilot: a web form for document upload plus a chat-driven elicitation interview, output as a draft tool schema the expert reviews and edits, then a one-click deploy to a shared hosting shim exposing it as an MCP server with a flat per-query metering counter (no real billing integration yet — just usage logging). The validating experiment: recruit 3-5 consultants across different niches, measure time-to-working-server and whether each produces a sensibly-scoped (not one-blob) tool set without platform-team hand-holding.

## Risks & Open Questions

- The three cited launches (Pandex, Versine, Avva) could each generalize their own tooling into a platform faster than a new entrant, since they've already solved the hard part (one real domain) — this idea bets on horizontal reuse beating vertical depth.
- Elicitation quality is the real bottleneck: a bad interview produces a confidently-wrong expert server, which is worse than no server for compliance/financial domains — needs a strong "flag low-confidence coverage" signal, not just a form.
- Pricing/liability: who's responsible when the packaged expertise gives a wrong answer that the consultant never explicitly wrote down but the interview inferred? Needs a clear disclaimer/liability model before any compliance-adjacent pilot.
- Risk this is actually a thin wrapper around existing no-code MCP builders (MCPCore, MCP-Builder.ai) rather than a differentiated product — the differentiation has to be the elicitation-plus-citation layer, not just server hosting.
