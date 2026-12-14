# RegBench: An Open, Cross-Domain Orchestration-Pattern Benchmark for Regulated Document Processing

If you build multi-agent pipelines for compliance-sensitive documents — financial statements, prior-authorization forms, loan files, insurance claims — you already know the question everyone eventually asks: sequential, parallel, hierarchical, or reflexive? And you already know the answer every team gives today: "we ran our own benchmark, or we guessed." There is exactly one rigorous study of this tradeoff, it covers one domain, and it's sitting in a preprint server instead of a living tool anyone outside finance can use.

## The Gap

The evidence for this gap is as concrete as it gets: a live GitHub issue (KatsuyaITO/indx-autoresearch-financeaiready, filed 2026-10-31) explicitly asks for "Benchmarking Multi-Agent LLM Architectures for Financial Document Processing: Orchestration Patterns, Cost-Accuracy Tradeoffs and Production Scaling Strategies" generalized toward making data "AI-ready" — which is itself a confession that no such generalized benchmark exists yet, not a pointer to one. Around the same time, an AWS guide (Nov 3, 2026) walked through a multi-agent system for regulated engineering workflows — useful, but a single-vendor how-to for one domain, not a comparison anyone else can run against their own domain.

The one piece of real rigor here is an arXiv preprint (Kulkarni, 2603.22651) that ran 500 configurations across 5 models and 4 orchestration patterns on financial-document extraction, and introduced a genuinely useful metric: amortized cost-per-field. That's exactly the kind of number a compliance team needs before committing engineering weeks to an architecture. But it's locked to financial documents, and it lives as an academic paper, not an adopted, maintained standard a healthcare or legal team could point their own corpus at. A separate project, OrchBench (arXiv 2607.25656), simulates orchestration plans in the abstract but is domain-agnostic in a way that strips out exactly the regulated-domain cost-of-error asymmetries that make this decision hard in the first place. The methodology and the demand for it surfaced in the same few weeks — nobody has yet connected the two.

Worth saying plainly: this might get solved out from under this project. A well-resourced vendor or consulting firm could publish their own cross-domain study and set the de facto standard before anyone else ships one, and it's entirely possible Kulkarni's own authors generalize their work across domains first. Those are real risks, not footnotes.

## The Project

The centerpiece isn't "redo the Kulkarni study" — it's making that methodology pluggable. RegBench takes the core measurement approach (amortized cost-per-field, compared across sequential, parallel, hierarchical, and reflexive orchestration patterns, across multiple models) and wraps it in a domain-module interface: a dataset, a ground truth, and a domain-specific error-cost weighting that any regulated vertical can slot into the same comparable harness.

The plan starts where the evidence is strongest — replicating and extending Kulkarni's financial-document benchmark as the first module — then adds a second regulated domain (healthcare prior-authorization forms, legal contract review, or insurance claims processing are the candidates) using the same metric and the same four orchestration patterns. If the metric and methodology genuinely transfer across two very different regulated domains, that's the proof this needs to be a platform and not just a bigger finance study. If it doesn't transfer cleanly, that's useful too — it means regulated domains need their own metrics, not one global number, and that's worth knowing early rather than after building five modules on a bad assumption.

Core components: the orchestration-pattern test harness itself; the domain-module interface; two working domain modules to start; and a published, comparable results table that a new team can check before building anything.

## Tangible Impact

**Population**: Engineering and compliance teams at regulated-industry companies — insurance claims processors, healthcare prior-authorization teams, legal-document review shops, and the financial-services team already represented by the GitHub issue's requester — choosing an orchestration architecture for document-processing pipelines that must meet accuracy and auditability bars.
**Mechanism**: Today a regulated-industry team picking an orchestration pattern has no comparable data outside their own domain, so they either repeat an expensive 500-config-style study from scratch or guess. A maintained, pluggable cross-domain benchmark means a new regulated domain can slot into the existing comparable methodology instead of commissioning its own academic-scale study, cutting the time and cost to make an evidence-based architecture decision.
**Measure**: (1) Time/cost for a new domain team to get a comparable cost-accuracy verdict via the pluggable harness vs. commissioning a from-scratch study (target: days vs. months). (2) Amortized cost-per-field comparability across at least 3 domains on the published benchmark. (3) Number of regulated-domain teams citing or adopting the harness's results in their own architecture decisions.

## Try It

A companion skill exists at [`skills/regulated-orchestration-pattern-benchmark/`](../skills/regulated-orchestration-pattern-benchmark/): **"Recommends which multi-agent LLM orchestration pattern (sequential, parallel, hierarchical, or reflexive) to use for a regulated document-extraction pipeline, grounded in published cost-accuracy benchmark data, before a team commits engineering time to building or benchmarking one from scratch."**

It's a one-shot advisory pass, not a substitute for running the full harness on your own corpus — give it your document type, your field list (flagging which fields are high-stakes to get wrong), a small labeled sample of 3–15 documents, and any known cost/latency constraints, and it returns a ranked recommendation with an honest confidence level (high for financial documents, which have direct benchmark coverage; lower, explicitly flagged as extrapolation, for every other regulated domain).

To use it: paste the contents of `skills/regulated-orchestration-pattern-benchmark/README.md` into any AI chat tool as your prompt, or drop the whole `regulated-orchestration-pattern-benchmark/` folder into `~/.claude/skills/` if you're working in Claude Code.

Surfaced from `research/2026-11-12-multi-agent-architectures.md`, pattern `P6`.
