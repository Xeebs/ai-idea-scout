# The Real Number: A Barge-In-Gap SLO Layer for Voice Agent Observability

Every voice-agent dashboard is lying to you a little. It tells you end-to-end latency — p50 680ms, p95 1,180ms, something clean and quotable — and lets you believe a smaller number means a better call. One production developer's own measurements say otherwise: a 380ms barge-in gap sitting on top of a 280ms end-to-end p99. The number on the dashboard looked great. The call, by his own account, didn't feel that way — because the thing that actually predicts whether an interruption feels natural or jarring isn't how fast the agent answers when nobody interrupts it. It's how fast it shuts up when somebody does.

## The Gap

This isn't a one-off complaint. It's the same argument made twice, independently, 24 days apart by the same practitioner (dev.to's "Marcus Chen" posting as realmarcuschen), once in a digest from late November and again in mid-December: "voice agent latency is a lie, the number you care about is barge-in interrupt rate." A second, separate post — "I made my voice agent slower on purpose" — lands on the identical tradeoff from a different angle. That kind of recurrence, with the same source making the same precise argument on two occasions a few weeks apart, is a stronger signal than a single hot take; it's a developer who's lived with the problem long enough to keep returning to it.

Meanwhile the commercial eval layer hasn't caught up. Cekura, Coval, and Roark — the names that show up in every 2026 voice-eval roundup — track latency and transcription accuracy well. None of them surface barge-in-gap as its own first-class, alertable metric sitting next to (not folded into) the end-to-end number. A handful of brand-new, single-maintainer OSS harnesses (`Gjusev/voice-evals`, `AQIB-NAWAB/voice-eval-toolkit`, `BishBish123/voice-eval-lab`, `Simranbhagat/voxgate`) do log barge-in as a tracked value, which is worth being honest about — the idea of measuring it isn't untouched. But none of them show adoption, a maintenance history, or independent use beyond their own repo, and none of the platforms teams actually pay for has picked it up as a trended, regression-alertable SLO. The framing — "this is the metric that predicts a bad call, watch it like you watch p95" — remains unclaimed by anything mature.

## The Project

The pitch here isn't a new voice-agent framework or a new eval product. It's a small, specific layer: compute barge-in-gap — the time from a detected interruption signal to the moment TTS audio actually stops — as its own tracked distribution (p50/p95/p99), trend it over time, and alert when it regresses. It sits alongside whatever latency dashboard a team already runs, not instead of it.

The reason this is buildable without a research effort is that the raw signal already exists. Every mainstream voice framework already emits TTS state-change events and VAD/barge-in triggers — this is an instrumentation and aggregation problem, not a model or pipeline change. A team doesn't rip anything out to adopt this; they point an ingestion library at event streams they're already producing. A companion synthetic-caller harness — a script that injects scripted mid-sentence interruptions on demand — lets a team validate that the number being reported is actually correct before they trust it against live traffic, which matters because a wrong "SLO" is worse than no SLO.

## Tangible Impact

**Population**: The engineering and ops teams operating production voice agents inside the roughly $3.5–5B 2026 AI voice agent market (Grand View Research, Meticulous Research) — specifically the slice who, per the recurring independent dev.to complaint pattern, have already discovered their latency dashboard is quietly lying to them about call quality and currently have no instrumented way to see the metric that's actually driving it.

**Mechanism**: Surfacing barge-in-gap as its own trended, alertable number lets a team catch a regression — a code change, a model swap, a provider update — that quietly makes interruptions feel worse, even while the end-to-end latency dashboard stays flat or improves. That's exactly the blind spot the cited 380ms-vs-280ms mismatch demonstrates in the wild: a system that looked fine on the metric everyone was watching and wasn't fine on the one that mattered.

**Measure**: (1) correlation between barge-in-gap spikes and downstream signals a team already tracks — call abandonment, negative post-call sentiment, human-escalation rate; (2) number of real regressions a barge-in-gap alert catches that an end-to-end-latency-only dashboard misses, over a 90-day pilot; (3) time-to-detect a deliberately injected regression in staging, with the metric versus without it.

## Why Now

Barge-in has quietly become table-stakes UX for 2026 voice agents — it shows up as its own concern across multiple other patterns in the same research cycle, from interruption-type classification to full-duplex model releases. That context is what turns "latency dashboards miss something" from a theoretical gripe into a recurring, named complaint: once barge-in responsiveness is expected by default, the gap between "the dashboard says it's fine" and "the call felt bad" becomes something people actually notice and write about. And because the event data (TTS state, VAD triggers) is already emitted by every mainstream voice framework, closing that gap doesn't require new capability — just someone building the normalization and alerting layer nobody's shipped yet.

## Try It

No companion skill exists for this idea yet — its Format is PROJECT only, so there's no `skills/` directory to link. The project itself is the artifact: an ingestion library (Python) that subscribes to a Pipecat or LiveKit Agents pipeline's existing TTS-state and interrupt events, computes barge-in-gap per turn, and exports it as a Prometheus metric, plus a synthetic-caller script that injects 50 scripted mid-sentence interruptions to validate the number. The validating experiment is simple: run the suite before and after deliberately adding 300ms of unnecessary buffering, and confirm the metric flags the regression while a standard end-to-end p95 dashboard doesn't.

## Worth Naming the Risks

A few things could go sideways. "Barge-in-gap" needs a precise, implementation-agnostic definition — which event marks the start, which marks the end — that holds up across frameworks with different internal timestamp semantics; get that wrong and the metric itself becomes untrustworthy, which is worse than not having it. Correlating the metric against real call-abandonment data needs a design partner with real traffic, since a self-serve open-source tool can't validate that link on its own. It's also entirely plausible a major vendor ships this as a native dashboard feature before an independent tool gets traction, given how clearly the gap is already named in public, vendor-adjacent writing. And there's a real risk of this reading as "yet another voice-agent observability tool" in an already crowded space unless it stays narrowly positioned around this one specific, underserved number — not a general eval platform.

---

Surfaced from `research/2026-12-14-voice-multimodal-agents.md`, pattern `P2`.
