# Catalog Forge: A Bring-Your-Own-Tool-Catalog Distillation Pipeline for Tiny Tool-Routing Models

Two Show HN posts a month apart proved something genuinely useful: you can distill a frontier model's tool-calling judgment into a 14-26MB student that fits on a phone, a wearable, or a robot — and it works. Then the trail goes cold. Every working example of this technique, from Needle and Needle2 to Salesforce's xLAM to an ICLR 2026 paper's own reference code, is a finished artifact tied to its original author's own teacher model, tool catalog, and target hardware. A different team with a different catalog can't reuse any of it. They can only read the paper and start over.

## The Gap

The underlying problem this escape hatch is dodging is well documented: small, quantized local models reliably fall apart at tool calling as catalog size or conversation length grows — one practitioner's benchmark put a 3.5B model at "100% to 0%" reliability as tool diversity and chain length increased, and a Comet engineering post traced the same collapse to catalog growth from 18 to 108 tools. The fix that actually works isn't a bigger local model; it's a purpose-built, tiny model trained to do exactly one narrow job — pick the right tool — nothing else.

Needle ("distilled Gemini tool calling into 26M parameters, zero hype") and its follow-up Needle2 ("14MB agentic LLM for phones, wearables, smart home and robots") demonstrate the technique works. Tom Tunguz's blog points to the same pattern in Salesforce's xLAM. But a search across cactus-compute/needle (now folded into a different repo at just 15 stars), Qwen-Applications/STAR (ICLR 2026, paper-tied code), Nardien/agent-distillation (283 stars, but built around one paper's specific setup), and NVIDIA's Data Flywheel Blueprint found the same thing every time: a finished, single-use artifact, never a generalized recipe. No repo lets a team point the pipeline at their own catalog and get their own tiny router out the other end.

## The Project

Catalog Forge is a config-driven pipeline, not another finished model. Point it at a tool catalog — names, descriptions, parameter schemas, a handful of example correct-usage queries — and it runs the whole distillation loop: query a frontier teacher model to generate a large synthetic dataset of query-to-correct-tool-call pairs, deliberately seeding adversarial near-miss examples built from similarly-named or similarly-described tools so the student has to learn real discrimination rather than shallow pattern matching; train a tiny (14-30M parameter class) student reusing the open Needle-class architecture rather than inventing a new one; validate the student's accuracy against the teacher on held-out queries, and against real production logs where a team has them; export the result in a deployable ONNX/GGUF-style format that sits in front of a larger local or cloud model, invoked only to decide which tool to call.

The pipeline's four pieces — a teacher-query dataset generator with a near-miss adversarial augmenter, a student training harness on an open small-architecture reference, a student-vs-teacher evaluation suite, and a packaged export adapter for phone/wearable/smart-home/robotics targets — are each individually unremarkable. What's missing from the ecosystem is the thing that stitches them into one run a team can point at their own catalog instead of reverse-engineering four separate papers.

## Tangible Impact

**Population**: Developers building tool-using agents for resource-constrained deployment targets — phones, wearables, smart-home hubs, small robotics platforms — who today either burn battery and compute running a full 1-7B local model just to decide which tool to call, or skip local tool-routing entirely and round-trip to a cloud LLM for every decision.

**Mechanism**: Right now, getting Needle-class 14-30MB routing accuracy for your own catalog means re-deriving the whole recipe from scratch, because every existing artifact is single-catalog and single-author. Catalog Forge turns that from a from-scratch research effort into a config-driven run that typically completes in hours.

**Measure**: (1) The distilled student's tool-selection accuracy against the frontier teacher on a held-out query set, targeting parity within a few points of what Needle and xLAM report for their own catalogs. (2) Model size, latency, and battery/compute savings versus running a full local LLM for routing alone. (3) The number of genuinely different tool catalogs successfully distilled by teams other than this project's own authors — the generalization proof none of the existing single-catalog artifacts can offer.

## Try It

No companion skill has been built for this idea yet — it's tagged `Format: BOTH`, meaning a design-review skill is planned but not yet synthesized: a one-time check, separate from the pipeline itself, that takes a tool catalog and target hardware and returns a recommended training-data generation plan (how many synthetic examples, how aggressive the near-miss augmentation needs to be given the catalog's actual name/description overlap) plus an honest expected accuracy ceiling — before a team commits to a full training run. Check back in `skills/tiny-tool-router-distillation-pipeline/` once it exists; when it does, use it by pasting its README into any AI chat tool for a one-off design pass, or dropping the folder into `~/.claude/skills/` for repeated use inside Claude Code.

**Data sources**: Manual — the developer's own tool catalog (names, descriptions, parameter schemas, example correct-usage queries), pasted or uploaded as JSON, OpenAPI, or an MCP server's own tool manifest; nothing generic can supply this, since it's the exact catalog the router is built for. Connected — the frontier teacher model used to generate synthetic training data is reached via a standard, already-mature hosted LLM API (Anthropic or OpenAI), not a self-hosted teacher the user has to stand up.

## A reason for caution

The near-miss adversarial data is the part that actually determines whether this works: weak near-misses produce a student that's overconfident on genuinely ambiguous real queries instead of learning real discrimination. There's also a circularity risk in validation — the teacher model is both the labeler and the thing the student is graded against, so a small, independently human-labeled validation set is necessary to avoid the pipeline grading its own homework. And the historical adoption signal for even the finished single-catalog artifacts is weak: cactus-compute/needle folded into another repo at just 15 stars. Real proof of value here requires two genuinely external teams distilling their own, different catalogs — not just another demo from this project's own authors.

Surfaced from `research/2026-12-12-small-local-models.md`, pattern `P3`.
