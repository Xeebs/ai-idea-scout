# Bedrock Check: A Multi-Maintained, Independently Benchmarked Local RAG Engine for Coding Agents

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: RAG techniques
- **Source**: research/2026-12-15-rag-techniques.md · P3
- **Maturity verdict**: PARTIAL (one real, actively developed implementation exists — Rhebok, github.com/Stellenbosch-Technologies/rhebok, created 2026-11-16, 14 stars, pushed same day as this research — but it is young, narrow, and single-maintainer; no second competing implementation surfaced in GitHub search)
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads the user's own codebase directly from the local filesystem and git history (no API, no third party involved — the most mature possible "connector" since it's just disk access), and serves retrieved context back to the coding agent through a local MCP server, a protocol already mature and natively supported by Claude Code, Cursor, and most other current coding agents.

## The Gap
Hacker News Show HN surfaced "Rhebok – free local RAG for your coding agent," a fresh, single-person launch addressing a real and growing desire (avoiding cloud vector-DB dependencies for proprietary code). The gap-analyst confirmed via `gh api` that it's real and active — but it's 14 stars, one month old, and has no second maintainer or competing implementation. The community's actual want (a trustworthy, load-bearing local RAG layer for day-to-day coding-agent work) is currently staked entirely on one young solo project with unknown retrieval quality, no published benchmark, and no stated bus-factor plan — the exact single-point-of-failure shape this repo has flagged and acted on before for other categories (e.g. the existing "No Cloud Required" idea for self-hosted speech-to-speech translation).

## The Project
Not a from-scratch competitor to Rhebok — a validated, multi-maintained alternative built to the standard a developer would actually trust with daily work on a private codebase. Core loop: index a repo locally (incremental, re-indexing only changed files on save/commit rather than a full rebuild), serve retrieval results to the coding agent via a local MCP server exposing `search_codebase`/`get_related_files` tools, and publish a reproducible benchmark — recall@k against a held-out set of real bug-fix and feature tasks mapped to their actual ground-truth relevant files — instead of a marketing claim. Governance (2+ maintainers, a documented release process) is itself a stated deliverable, not an afterthought, because the gap being closed is trust in a single-maintainer dependency as much as it is a missing feature.

## Tangible Impact
**Population**: individual developers and small teams (roughly 2-20 people) using coding agents (Claude Code, Cursor, Aider, Codex CLI) on proprietary or sensitive codebases who want retrieval-augmented context without sending source code to a cloud vector-DB or embedding API — this is a meaningful subset of the millions of developers now using AI coding agents daily, specifically those for whom "send my code to a third-party API" is a non-starter (regulated industries, pre-IPO startups with IP concerns, government contractors).
**Mechanism**: a benchmarked, multi-maintainer local RAG engine removes two blockers at once — the privacy blocker (no cloud call at all) and the trust blocker (a solo 14-star repo isn't something a team wants load-bearing in its daily dev workflow) — letting this population actually adopt local RAG instead of defaulting to grep-only context or accepting cloud exposure.
**Measure**: recall@k / precision on the published bug-fix/feature benchmark versus Rhebok's own reported numbers (or the absence of any, if none exist yet); p50/p95 incremental re-index latency on a 100k-LOC monorepo; adoption (installs, stars, number of distinct contributors) as a proxy for whether the trust gap was actually closed.

## Why Now
Local, small embedding models (sub-1B parameter, CPU-runnable) only became genuinely practical for full-repo indexing on a laptop in the last year, which is exactly why Rhebok and the broader "local RAG for coding agents" niche are only now being staked out — the technical prerequisite that makes this buildable didn't exist 12-18 months ago.

## MVP Sketch
Three to four weeks, two people: wrap an existing mature local embedding model (e.g. a small sentence-transformer or code-specific embedding model) over a SQLite+vector-extension index, incremental-update it on file-save via a filesystem watcher, expose it through a minimal local MCP server, and build the benchmark set first — 30-50 real GitHub issues from popular open-source repos paired with their actual merged-PR file changes as ground truth. The single experiment that validates or kills this: does recall@k on that benchmark beat a naive grep/ripgrep baseline by enough margin to justify the extra infrastructure? If not, this idea collapses into reinforcing the existing "Grep or Vector" decision-framework idea instead of justifying a new engine.

## Risks & Open Questions
- The strongest reason this might already be adequately solved: if Rhebok's retrieval quality turns out to already be solid and it picks up a second maintainer organically, this project becomes redundant rather than complementary — the MVP's benchmark step should explicitly include benchmarking Rhebok itself before building a parallel engine.
- Coding agents' own built-in context strategies (e.g. Claude Code's reported preference for grep over RAG) may make this a smaller win than it looks on paper for many repos/tasks — the benchmark needs to report honestly if the margin over grep is thin.
- Incremental re-indexing correctness (handling renames, deletes, merge conflicts) is the hard engineering part and the part most likely to quietly break trust if under-built.
