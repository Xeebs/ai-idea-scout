# Expert Server: Turning a Consultant's Head Into an MCP Server Agents Can Actually Query

Three different startups just launched, independently, with the same unlikely pitch: don't publish your expertise as a document, a dashboard, or a $300/hour call — publish it as an MCP server an agent can call into directly. One does European regulatory law. One does money-movement rails. One, with barely any traction yet, is literally pitched as "compress your expertise available to AI agent via MCP." Three different domains, three different teams, the same instinct, all in the same 30-day window. That's not a coincidence — it's a category trying to be born, and right now it's being built one bespoke, single-vendor server at a time.

## The Gap

The evidence is concrete: three independent Hacker News launches surfaced in the same run — Pandex ("Official European Law for AI Agents, over MCP," 141 points, 38 comments), Versine (YC F26, "MCP to send and receive money," 112 points, 116 comments), and Avva (Show HN, "Compress your expertise available to AI agent via MCP," 4 points, 5 comments). All three skip the usual monetization playbook — document, API, SaaS dashboard — and go straight to packaging specialized knowledge as something an agent queries directly.

What's missing is the tool that lets anyone else do this without re-solving it from scratch. The closest things that exist are Lenny Zeltser's open-source `mcp-expertise-toolkit` — a YAML template for turning domain knowledge into a queryable server — and a couple of early no-code builders, MCPCore and MCP-Builder.ai, aimed at wiring up workflows and APIs rather than packaging written expertise specifically. None of it adds up to a cross-vendor standard. There's no general-purpose platform that takes a consultant's actual know-how — the kind that lives in a folder of PDFs, rate sheets, and the stuff they've never bothered to write down because every client just asks them directly — and ships it as a correctly scoped MCP server instead of one giant "ask me anything" blob.

## The Project

Expert Server is a guided platform that walks a domain expert — a customs broker, a niche tax specialist, an actuary, a compliance consultant — through turning what's in their head into a properly built MCP server, then hosts and versions it.

The core loop has four steps. First, ingest whatever source material the expert has, plus a structured interview designed to surface the tacit rules experts never write down — the "when does this exception actually apply?" knowledge that lives in their head, not their documents. Second, decompose that into a small set of well-named, well-scoped tools instead of a single catch-all, each one traceable back to the specific passage or interview answer that justifies its output. Third, generate the server itself, a changelog, and a metering hook so usage can eventually be billed. Fourth, host it with real versioning, so when the expert updates a rule, that ships as a reviewable diff instead of a silent, unauditable edit to what the agent is telling people.

The part that actually differentiates this from "another no-code MCP builder" is the elicitation-plus-citation layer: the interview that gets at what the expert hasn't written down, and the binding of every tool's output to the exact source that backs it up.

## Tangible Impact

**Population**: Independent subject-matter consultants and boutique advisory firms — IBISWorld counts roughly 1.1 million management-consulting businesses in the U.S. in 2026, most single- or few-person — who today monetize expertise only through $100-500/hr calls, static PDFs, or webinars, and have no accessible path to let an AI agent query that expertise directly and repeatedly.

**Mechanism**: A consultant who previously had to be on every call now packages their rules once; an agent (and the client paying for agent access) can query it at any hour for a fraction of the hourly rate, while the consultant collects metered revenue without re-answering the same question. The source-citation layer means the output is auditable, not a black-box paraphrase of the expert's knowledge — important when the output is being used for compliance or financial decisions.

**Measure**: (1) time from "I have a folder of docs" to a working, queryable server — target under a day versus the weeks a bespoke build (Pandex/Versine) took; (2) number of tools correctly scoped per server (not collapsed into one oversized tool) versus a baseline hand-rolled attempt; (3) revenue-per-query or active-query count for a cohort of pilot experts after 60 days, as a direct proxy for "is an agent actually calling this instead of the consultant's calendar."

## Try It

There's no companion Claude Code skill shipped for this one yet — the idea file's skill angle (a companion skill that takes a dump of an expert's raw material and drafts the proposed tool manifest — names, input/output schemas, and a citation map back to source passages — as a reviewable design document before any hosting happens) hasn't gone through skill synthesis. If that changes, this section will point to `skills/mcp-expertise-packaging-platform/` and its `SKILL.md`. For now, the idea file itself (linked below) has the full MVP sketch if you want to build the platform side directly.

## The Honest Risks

The three companies that inspired this idea could just as easily out-execute it: Pandex, Versine, and Avva have each already solved the hard part — one real domain, end to end — and any of them could generalize their own tooling into a horizontal platform faster than a new entrant starting from zero. This idea is explicitly betting that horizontal reuse beats vertical depth, which is a bet, not a certainty.

The bigger risk sits in the elicitation step itself: a bad interview produces a confidently wrong expert server, and a confidently wrong server is worse than no server at all in a compliance or financial domain. That demands a real "flag low-confidence coverage" signal, not just a longer form. And there's an unresolved liability question underneath all of it — who's responsible when the packaged expertise gives a wrong answer that the consultant never explicitly wrote down, but the interview process inferred on their behalf? That needs a clear answer before this gets anywhere near a compliance-adjacent pilot. Finally, there's a real chance this turns out to be a thin wrapper around existing no-code MCP builders like MCPCore or MCP-Builder.ai rather than something meaningfully different — the whole bet is that the elicitation-and-citation layer is the differentiator, not server hosting by itself.

Read the full idea, including the MVP sketch and data-sources plan, at [`ideas/mcp-expertise-packaging-platform.md`](../ideas/mcp-expertise-packaging-platform.md).

Surfaced from `research/2026-12-13-tool-use-mcp-ecosystem.md`, pattern `P6`.
