# Tiered Degradation: A Reusable Network-Aware Fallback Architecture for Service-Delivery Agents

A rural health chatbot that works perfectly in a demo and goes silent the moment a user's signal drops to one bar is not a rare bug — it is apparently the default outcome, and every team that builds one of these tools seems to be re-learning that the hard way, alone.

## The Gap

A team at P&P Care (part of the Nature Health community) shipped a primary-care chatbot and watched it become "unusable in rural areas" because of poor connectivity. Their fix — a "tiered service backbone that allowed the chatbot to shrink its digital footprint when networks were poor," plus dedicated offline functions for critical tasks — worked, but it was theirs alone, built from scratch. They are not the only ones solving this in isolation. A Purdue University thesis proposes a phone-call-based rural-healthcare voice assistant that runs entirely on local open-source models specifically to survive low-bandwidth settings. An arXiv paper on an education chatbot called Arapai describes a system "designed to operate entirely without internet connectivity on low-specification, CPU-only devices." A separate arXiv paper fine-tunes a lightweight offline dialogue model for rural Nepal doctor-patient conversations.

Four unconnected teams, four unconnected rebuilds of the same underlying idea: detect the network, and change what the agent does about it. A targeted search (`gh search repos` for "offline agent low bandwidth degrade," "network-aware tiered fallback agent," and "offline-first LLM agent") turned up zero maintained shared libraries. What's out there instead is blog-post design proposals — dev.to's "offline-first AI agents," tianpan.co's "Disconnected Agent Mode" — and research papers with one-off reference implementations (JW-ASTClaw's 4-level degradation chain, an AfricArXiv reference architecture). Every single match is a single-author post, a one-off repo, or a single paper. Nobody has packaged this into something the next team can just install.

## The Project

The project is an SDK — Python and JS versions — that wraps the network-quality detection every mobile OS already exposes (Android's `ConnectivityManager`, iOS's `NWPathMonitor`, or server-side latency/packet-loss telemetry an app is likely already collecting) in a decorator/middleware pattern. Developers mark functions "online-only," "degraded-ok," or "offline-capable," and the library takes care of the mechanics underneath: response caching, a sync queue for writes that have to wait for connectivity to come back, and automatic mode-switching as the network changes state. The point is that a chatbot's critical reply path keeps answering in degraded or offline mode instead of going dark the way P&P Care's original version did.

It ships with a reference 3-tier (online/degraded/offline) state machine and a preset library, so a team configures against something that already works rather than inventing the whole decision tree themselves — which is exactly the step every example in the evidence above did on its own.

## Tangible Impact

**Population**: patients and students relying on rural primary-care and education chatbots deployed over degraded or intermittent mobile connections — concretely the documented deployments in this digest's evidence (P&P Care's rural chatbot users, the Nepal doctor-patient project's rural clinic patients, Arapai's students). GSMA's State of Mobile Internet Connectivity reporting puts the broader "usage gap" population (covered by mobile broadband but not meaningfully using it, often due to reliability/usability) in the billions globally, of which these deployments are direct, named examples.
**Mechanism**: today each team either builds ad hoc connectivity handling or ships nothing, and the tool becomes "unusable in rural areas" exactly as P&P Care found. A shared tiered-degradation library lets a new team adopt a tested fallback architecture instead of re-deriving it, so when the network drops, critical functions keep answering in degraded or offline mode instead of failing silently.
**Measure**: (1) % of sessions completing the critical task (e.g., getting an answer) under simulated poor-connectivity conditions, before vs. after adopting the library; (2) developer time to add graceful degradation to an existing chatbot using the library vs. a from-scratch build (case-study comparison); (3) number of independent projects adopting the shared library within a year.

## The Honest Risks

Every example cited here is a single org describing its own fix after the fact — nobody on this team has pulled a real failure log from P&P Care, Purdue, or the Nepal project, so the design has to generalize from published descriptions rather than raw telemetry. There's also a real adoption risk: teams under deadline pressure tend to skip "nice to have" resilience work unless integration cost is close to zero, and this kind of library lives or dies on being nearly free to adopt. And the most important open question before anyone commits real engineering time to this: a mobile SDK vendor like Firebase or AWS Amplify may already ship enough generic offline/sync infrastructure that the genuinely novel part shrinks down to "AI-specific presets" layered on someone else's plumbing — that's worth a direct feature-comparison check, not an assumption.

This is a different product from a stress-test harness that finds where an agent breaks under bad network conditions — that's a detection tool; this is one way to fix what it finds. They're complementary, not competing, and should stay separate.

## Try It

No companion Claude Code skill has been written for this idea yet. The idea file does sketch a skill angle for a future version: a one-time design consult where a team describes a service's critical vs. non-critical functions, its target deployment's connectivity profile, and its current architecture, and gets back a recommended 3-tier degradation spec. If that gets built, it will live at `skills/tiered-degradation-agent-architecture/` and be addable to any Claude Code setup or pasted into any AI chat tool as a standalone prompt.

Surfaced from `research/2026-12-14-applied-ai-for-underserved-domains-2nd.md`, pattern `P1`.
