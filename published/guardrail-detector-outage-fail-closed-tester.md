# Fail Closed Check: A Chaos-Tested Resilience Layer for Guardrail Detector Outages

On 2026-11-10, NVIDIA's NeMo Guardrails — the most prominent open-source guardrails framework in production use — merged a one-line-sounding fix with an uncomfortable implication: `fix(jailbreak): fail closed when the detector is unavailable`. Translated, that means until very recently, if the jailbreak detector service behind the flagship open-source guardrails project went down, the pipeline didn't block requests — it quietly let everything through. If the reference implementation only just caught this, what's still sitting unfixed in every custom guardrail stack built on top of it?

## The Gap

The bug itself is dated, public, and unambiguous: GitHub PR `NVIDIA-NeMo/Guardrails#2588` shipped the fail-closed fix on 2026-11-10. What makes it more than a one-off patch note is what surrounds it. A broader sweep of practitioner guidance — Splunk's "AI Guardrails" documentation, a gateway doc describing a `fail_open` flag that defaults to fail-closed, and multiple engineering blogs recommending fail-closed behavior for toxicity/PII/injection checks (reserving fail-open for merely advisory checks) — turns up plenty of prose advice. What it doesn't turn up is a single general, tested, cross-framework pattern or checklist a team can actually run against their own stack to verify it behaves the way the prose says it should.

That's a meaningful gap, not a pedantic one. "Fail closed on detector outage" is advice every vendor agrees with and apparently nobody consistently implements correctly — including, until eleven days before this writeup, NeMo Guardrails itself. Real coverage exists; it's just inconsistent, un-tested, and per-vendor, which is a different thing than solved. It's also worth being honest about the limits of what's confirmed here: the research behind this only found *one* concrete public instance of the bug (the NeMo PR) — everything beyond that is inference about "smaller and custom guardrail stacks almost certainly" sharing the same latent flaw, not a documented second or third case.

## The Project

The build is two pieces working together. First, a fault-injection test harness that deliberately kills, times out, or 500s each configured guardrail detector — one at a time — and asserts that the declared behavior actually happens: categories marked fail-closed must block, categories marked fail-open must log-and-continue. This is a direct, repeatable way to catch exactly the class of bug the NeMo fix patched, before it ships, instead of discovering it during a real outage.

Second, a thin runtime circuit breaker that wraps any guardrail detector call — a classifier API, a judge-LLM call, a rules engine — and enforces a declared default (fail-closed unless a category is explicitly marked fail-open) at the call boundary itself. That matters because it removes the need to get exception handling exactly right by hand in every call site across a codebase; the breaker does it once, consistently. It also emits a structured alert every time a detector-unavailable fail-open actually fires in production, so "the guardrail silently passed everything through for six minutes" becomes a logged, alertable event instead of something a team only learns about during a postmortem — or, worse, never learns about at all.

## Tangible Impact

**Population**: engineering teams running production LLM agents on top of layered guardrail stacks (NeMo Guardrails, Guardrails AI, LLM Guard, or custom gateway middleware) — a proxy for scale is the combined ~18k GitHub stars across those three toolkits, implying thousands of teams with hand-rolled exception handling around detector calls today.
**Mechanism**: without a tested default, a detector outage (crash, deploy, network partition) silently converts a "safety-checked" pipeline into an unchecked one for the outage's duration, exactly as the NeMo bug did — end users get unfiltered model output with no record that protection was off. A chaos-tested circuit breaker turns an invisible failure mode into a declared, alerted, and pre-verified one.
**Measure**: percentage of a team's detector call sites that pass the fault-injection suite (correctly fail-closed/open per declaration) before vs. after adoption; count and duration of real production fail-open events captured by the alert (versus zero visibility today); time-to-detect a silent fail-open incident (target: seconds via alert, not discovered days later via a user report).

## Try It

A companion Claude Code skill exists at [`skills/guardrail-detector-outage-fail-closed-tester/`](../skills/guardrail-detector-outage-fail-closed-tester/):

> Reviews the exception/timeout/error-handling code around a guardrail detector call (classifier API, judge-LLM call, rules engine) against a declared fail-closed/fail-open policy per category, and flags any path that would silently let unchecked content through if the detector service errors, times out, or returns a non-200. Use when adding a new guardrail integration, auditing an existing one, or after any detector outage/incident to confirm the code actually does what the policy says.

This is a one-shot code-review pass, not the always-on circuit breaker and chaos-test suite described above — it reads the call-site code you give it and tells you where the bug is and how to fix it, but it doesn't run anything live or install a runtime enforcement layer itself. To use it: paste the full contents of `skills/guardrail-detector-outage-fail-closed-tester/README.md` into any AI chat tool along with the call-site source (or a diff) for each guardrail detector integration and which categories are meant to be fail-closed vs. fail-open, or drop the whole `skills/guardrail-detector-outage-fail-closed-tester/` folder into `~/.claude/skills/` if you're working in Claude Code.

Two caveats worth carrying over rather than burying: a guardrail gateway vendor (TrueFoundry, agentgateway.dev) could add a native "fail-closed by default" flag quickly once this gap is named, which would narrow the opportunity to just the testing/chaos-harness half rather than the full stack. And a circuit breaker tuned too aggressively — failing closed on a merely transient blip rather than a real outage — risks trading a safety problem for an availability one, which is exactly the kind of tradeoff a fault-injection suite needs to be honest about rather than paper over.

---

Surfaced from `research/2026-11-12-ai-safety-guardrails-production.md`, pattern `P2`.
