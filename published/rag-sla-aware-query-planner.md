# Budget-Aware Retrieval Planner: Meeting RAG Quality SLAs at Minimum Cost

Every RAG pipeline running in production today makes the same wasteful bet: it runs the trivial query "what's your return policy?" through the exact same expensive retrieval-and-model stack it uses for the genuinely hard, multi-hop question buried three documents deep. Someone already tried to fix this in the open — and their own first real-data test missed the mark, which is the most honest evidence yet that the problem is real and still open.

## The Gap

On r/Rag, a developer posted "I built an open-source query planner for RAG in TypeScript... First real-data result: 60% cheaper, but it missed my quality target" (2026-11-11). Their tool, Pathwise, picks the cheapest retrieval-depth-plus-model combination predicted to meet a quality SLA for each incoming query — optionally certifying that guarantee with a statistical confidence bound. It's the right idea. But their own first real test, run on HotpotQA dev data with BM25 retrieval, missed the quality target it was supposed to hit. That's not a failed experiment to dismiss — it's a working admission, from the person closest to the problem, that calibrating cost against quality is harder than the pitch makes it sound.

It's not for lack of people thinking about it. A broader search turns up an SLO-conditioned reinforcement-learning routing paper with a public repo, a "Cost-Aware" evidence-selection repository, a RAG-Stack cost-model paper, and a CA-RAG preprint — but the preprint's own benchmark covers only 28 queries, and none of the four has been independently verified as maintained or production-grade. This is a live academic research area, not a shipped, evaluated product. The gap isn't "nobody's thought of this" — it's "nobody has made the calibration actually hold up on real data yet."

## The Project

The project is a planner that sits in front of an existing RAG pipeline and, for every incoming query, picks the cheapest combination of retrieval depth, re-ranking, and model tier predicted to clear an explicit, operator-set accuracy floor — not a hand-tuned guess, but a plan that carries a calibrated confidence bound on its own prediction, so a team can actually trust the SLA rather than discovering it was wrong in production the way Pathwise's own author did.

Three pieces make it work: a per-query difficulty/cost predictor trained on a calibration set; a tiered execution plan spanning cheap-fast retrieval+model combos up through expensive-accurate ones; and a conformal-prediction-style calibration layer whose whole job is to report the SLA violation rate it actually expects, rather than hiding behind a single confident-sounding point estimate. The calibration layer is the centerpiece, not an add-on — it's precisely the piece that was missing when the first public attempt at this missed its target.

## Tangible Impact

**Population**: Engineering teams operating production RAG systems at meaningful query volume where per-query LLM and retrieval cost is a material operating expense — SaaS help-desk and support-automation vendors serving many end-customers, document-search vendors billing per seat, and internal enterprise-search deployments processing well over 100,000 queries/day. These teams' infrastructure costs directly affect the price, availability, and sustainability of the AI features their own downstream users depend on.

**Mechanism**: Routing easy queries to cheap plans and hard queries to expensive ones — with a calibrated, verifiable bound instead of guesswork — cuts serving cost at a given quality floor, which either lowers the cost of running the assistant or frees budget to raise the quality floor instead.

**Measure**: dollar cost per query at a fixed quality floor (e.g., F1 on a HotpotQA-style eval) versus a fixed-pipeline baseline; SLA violation rate (how often a predicted-safe plan actually under-shoots the target quality); calibration error of the confidence bound against observed outcomes.

## Try It

A companion skill already exists: [`skills/rag-sla-aware-query-planner/`](../skills/rag-sla-aware-query-planner/).

> "Audits a production RAG (retrieval-augmented generation) pipeline's cost structure against a sample of real query logs and drafts a difficulty-tiered routing plan — cheap retrieval+model for easy queries, expensive retrieval+model for hard ones — with an estimated savings range and a validation plan. Use when a team wants to know whether tiered routing is worth building before committing engineering time to a runtime planner, not a calibrated production classifier."

It's deliberately scoped as a go/no-go audit, not the runtime classifier itself — the point is to estimate whether tiering is worth building before you sink engineering time into it, with the same honesty about calibration uncertainty that this gap demands.

To use it: either paste the contents of `skills/rag-sla-aware-query-planner/README.md` into any AI chat tool along with your pipeline description and a sample of real query logs (15+ queries, ideally 30-100), or drop the whole `skills/rag-sla-aware-query-planner/` folder into `~/.claude/skills/` if you're running Claude Code.

Worth knowing going in: the one shipped public attempt at the full runtime version already missed its own quality target on first real-data test, and the academic point-solutions this builds on are unverified at production scale — so treat any savings estimate from the audit skill as a hypothesis to validate, not a guarantee, until you've run the calibration step yourself.

Surfaced from `research/2026-11-11-rag-techniques.md`, pattern `P5`.
