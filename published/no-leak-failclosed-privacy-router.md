# No Leak: An Automatic Sensitivity Classifier for Fail-Closed Local/Cloud Routing

A developer running a "local-first" AI tool hit a timeout on their local model and watched their own fallback logic quietly send the request to a cloud provider instead — "to ensure high availability." They called it the wrong trade for a privacy-first system. They were right, and the part that should bother anyone building one of these tools isn't that the fallback existed — it's that nothing decided whether that specific request was safe to fall back on. It just happened.

## The Gap

Every local/cloud hybrid router in circulation today — including the one close match we could find, `shaxzodbek-uzb/llm-localfirst` ("fail-closed privacy routing + manager-worker delegation, MCP-native") — still depends on the caller to declare a request sensitive before any privacy logic kicks in. `llm-localfirst` itself is a 0-star solo project with no commits since mid-August, and it's narrow: it pins a flagged call to local-only, but it never asks whether the flag was set correctly, or at all. The Cactus hybrid router, which pairs a small local Gemma model with a cloud fallback and matches larger-model quality while routing only 15–55% of traffic to the cloud, is a genuinely different animal: it's optimizing for cost and quality, not privacy, and it was never built to refuse a fallback. Across GitHub, the web, and papers, nobody has shipped a tool that automates the actual sensitivity call. Every example we found relies on a developer remembering to tag the request — which is exactly the step the community's own incident reports say breaks under a timeout.

## The Project

The idea is routing middleware that sits between an application and its local/cloud model calls, and it changes one load-bearing thing: the decision about whether a request is sensitive is no longer the caller's job. A small, locally-run classifier makes that call in real time, on every outbound request, calibrated from a few hundred labeled examples pulled from the developer's own domain — clinical notes, legal intake text, source material, whatever the app actually handles. Anything the classifier flags as sensitive gets hard-pinned to the local model path. Not "preferred" — pinned, meaning a local failure results in a queue or an error, never a silent handoff to the cloud. Policy is configurable per field and per domain rather than a single global switch, so a clinical deployment and a legal-intake deployment can run different sensitivity profiles, and every routing decision gets logged so a leak — or a near-miss — is auditable after the fact.

The centerpiece is the classifier doing the work a flag used to do, not a flag with better intentions behind it.

## Tangible Impact

**Population**: Solo and small-practice mental-health therapists in the U.S. adopting AI session-note tools — the APA's 2025–2026 Practitioner Pulse Survey found only 44% of psychologists had never used an AI tool in practice, down sharply from 71% the prior year, and a separate industry report found 40% of therapists already use at least one AI tool with note-taking the second most common use (Ensora Health, 2026) — plus the comparable population of small-practice immigration/criminal-defense lawyers and investigative journalists building or adopting similar local-first tools. Transitively, every client/source whose disclosures pass through one of these tools is exposed by the exact failure mode this project closes.
**Mechanism**: These solo practitioners have no IT/security team to catch a "local-first" tool's hybrid router silently defaulting to a cloud model on a timeout. Replacing the caller-declared sensitivity flag with an automatic classifier, and making the sensitive path physically incapable of falling back to the cloud, removes the single point where a developer's or integrator's oversight leaks a client disclosure to a third-party API.
**Measure**: (1) Leak rate on a red-team benchmark — planted sensitive requests injected during simulated local-inference outages; target 0% cloud fallback for sensitive-labeled requests. (2) Classifier precision/recall on a labeled held-out set of clinical/legal/journalistic example requests, benchmarked against the miss rate of a caller-declared-flag baseline. (3) Adoption — integrations/forks by local-first tool builders within 6 months of release.

## The Risk Worth Naming

The honest failure mode here isn't the obvious one. A classifier false negative — a sensitive request the model doesn't catch — reproduces exactly the leak this project exists to prevent, and recall on novel phrasing outside the calibration set is the hardest number to get right. Defining "sensitive" is also domain-specific; a classifier tuned on clinical notes won't transfer cleanly to legal filings or source-protection material without its own re-calibration. And there's a real chance this gets solved out from under a standalone build: a well-resourced local-first tool vendor, or `llm-localfirst` itself if it ever picks up a maintainer, could ship an equivalent feature and make a separate project redundant. Worth weighing against the alternative failure mode too — an overly cautious classifier that routes too much to the slow local path undermines the cost and latency case for going local-first in the first place.

## Try It

A companion Claude Code skill exists at [`skills/no-leak-failclosed-privacy-router/`](../skills/no-leak-failclosed-privacy-router/):

> "Audits an existing local/cloud LLM hybrid-routing setup (fallback logic, timeouts, sensitivity flags) for silent cloud-fallback leak risk, and drafts a fail-closed policy config to fix what it finds. Use before deploying, or after inheriting, any app that routes between a local model and a cloud model."

This is a one-shot audit, not the always-on router itself — paste in your actual fallback/timeout/retry code and whatever sensitivity logic (or lack of it) you currently have, and it walks the code against known failure modes and drafts a fail-closed policy config you can use to seed the real runtime router. To use it: either paste the full contents of `skills/no-leak-failclosed-privacy-router/README.md` into any AI chat tool along with your code, or drop the whole `skills/no-leak-failclosed-privacy-router/` folder into `~/.claude/skills/` if you're using Claude Code.

---

Surfaced from `research/2026-11-14-small-and-local-models.md`, pattern `P1`.
