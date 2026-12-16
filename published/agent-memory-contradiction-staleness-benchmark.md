# Fork Check: A Practitioner Benchmark for Agent-Level Memory Contradiction and Staleness Handling

Every long-term-memory benchmark anyone ships asks the same question: can the agent find the right fact? Almost none of them ask the harder one — once it's found, does the agent actually believe the right thing? A support bot that confidently restates a customer's old shipping address, or treats a high similarity-retrieval score as if it were a trust score, isn't failing at retrieval. It's failing at judgment, one step downstream of where every existing benchmark stops measuring.

## The Gap

A practitioner opinion piece names "stale beliefs, unresolved contradictions, and retrieval scores being treated as trust scores" as exactly the gaps existing memory benchmarks like LoCoMo don't catch — LoCoMo and its peers mostly test whether a relevant memory *can be surfaced*, not what the agent does with it once it's wrong or outdated. That complaint didn't stay isolated. The MEMFAIL benchmark paper independently argues that existing benchmarks "treat memory systems as end-to-end black boxes, providing aggregate metrics that obscure the distinct failure modes inside," and goes on to evaluate named systems — Mem0, A-MEM, SimpleMem, StructMem — against named failure categories. AMA-Bench corroborates with a hard number: even the best frontier model, GPT-5.2, scores only around 72% on tasks that require this specific kind of reasoning, with errors from lossy compression and similarity retrieval compounding the longer a task runs.

Two independent benchmark efforts converging on the same named gap, inside the same 30-day window, is the kind of signal worth building against. This repo already has an idea covering backend-level conformance testing — session persistence, dedup, drift, TTL (`ideas/agent-memory-eval-harness-cross-backend.md`, "MemBench Commons"). The distinct gap here sits one level up the stack: does the *agent's reasoning* correctly resolve a contradiction or discount a stale fact, independent of whether the backend technically stored and retrieved it correctly in the first place.

## The Project

Fork Check is a benchmark harness that runs a fixed set of adversarial memory scenarios against a team's own agent-plus-memory-backend pairing and scores the agent's downstream decision — not just whether retrieval succeeded. Three scenario categories do the work: contradiction scenarios, where two stored facts directly conflict and the correct move is to flag the conflict or prefer the more recent/authoritative one; staleness scenarios, where a fact was true when written but a later event quietly superseded it without any explicit delete or update; and confidence-miscalibration scenarios, where a high similarity-retrieval score is deliberately paired with a wrong or outdated fact, to check whether the agent's stated confidence tracks actual correctness or just retrieval similarity.

The centerpiece is the scoring target itself: the agent's final answer and its stated confidence, graded against ground truth — not whether the memory layer handed back the "right" chunk. Retrieval can succeed completely and the agent can still answer wrong, and today nothing measures that gap directly. Around that core sit a scenario-definition DSL for the three categories, a synthetic scenario generator plus a loader for bring-your-own (de-identified) transcripts, an agent-response scorer, and a report that lines a team's own stack up against the MEMFAIL and AMA-Bench named failure categories so they can see where they stand relative to the frontier.

## Tangible Impact

**Population**: Engineering teams shipping customer-facing agents with persistent, long-term user memory — support bots, personal assistants, account-management agents — where a wrong confident answer built on a superseded fact (an old shipping address, a cancelled subscription, a revoked permission) has a real cost to the end user, not just an internal metric.

**Mechanism**: Today a team can validate that their memory backend technically stores and retrieves facts correctly — the backend-conformance harness already in this repo covers that — and still ship an agent that confidently restates a stale fact or can't distinguish a high-similarity-wrong-answer from a high-similarity-right-answer, because nothing tests that specific reasoning step before production. Running this harness pre-launch surfaces exactly which of the three failure categories the agent actually fails on, turning an abstract "memory might be unreliable" worry into a named, fixable defect.

**Measure**: Per-category pass rate (contradiction / staleness / confidence-miscalibration) on a held-out scenario suite, reported the way AMA-Bench reports its ~72% ceiling, so a team can see exactly where they stand against the frontier. Calibration error between an agent's stated confidence and its actual correctness, specifically on the confidence-miscalibration scenarios — does confidence track similarity score instead of truth. And, for a pilot team, the number of real production incidents (a stale fact stated as current) caught pre-launch versus their prior rate with no such test in place.

## Why Now

Two independent benchmark efforts — MEMFAIL and AMA-Bench — converged on naming this exact gap within the same 30-day window: agent reasoning over contradictory or stale memory, as distinct from retrieval recall. That convergence supplied both a concrete failure taxonomy and a frontier baseline number (~72%) to build a practitioner harness against. Before those two papers landed, this wasn't yet a well-posed, buildable problem — there was no named set of failure categories and no evidence that it's unsolved even at the frontier.

## Why This Might Already Be Solved (and isn't)

The honest risk here is a close relative already living in this repo: the backend-conformance harness tests dedup, drift, and TTL at the storage layer, and it would be easy for this project to blur back into that one if the scoping isn't held firmly at the agent-decision layer. There's also a harder dependency risk — MEMFAIL's own repository has no releases yet and an unfinished citations section, so the named failure taxonomy this project leans on for credibility hasn't been independently validated outside the paper itself. And "confidence miscalibration" scenarios need a ground-truth-correctness judge that's separate from the agent under test, which risks inheriting the same judge-reliability problems this repo's own LLM-as-judge ideas have already flagged elsewhere. Finally, a well-resourced memory vendor like Mem0 could simply fold agent-decision scoring into its own benchmark (DolphinBench), closing the gap this project is aimed at before an independent, neutral version ever ships.

## MVP Sketch

The smallest version that tests the hypothesis: implement the three scenario categories as scripted test cases against one memory backend (Mem0), with a scorer comparing the agent's final answer and stated confidence against ground truth. The experiment that validates or kills it: reproduce at least one of AMA-Bench's or MEMFAIL's reported failure patterns on a held-out scenario suite, confirming the harness surfaces a real, known failure mode rather than measuring noise. Target: 3 weeks, 1-2 people.

Surfaced from `research/2026-12-16-context-engineering-memory.md`, pattern `P5`.
