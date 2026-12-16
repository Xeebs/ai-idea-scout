# Fleet Pool: A Cross-Account Quota Pooling Broker for Agent Fleets

- **Status**: PROPOSED
- **Date**: 2026-12-15
- **Topic**: Agentic AI & autonomous agents
- **Source**: research/2026-12-15-agentic-ai-autonomous-agents.md · P2
- **Maturity verdict**: PARTIAL — an open, unresolved GitHub feature request against a maintained fleet-automation tool; only narrow/early attempts at subscription-account pooling exist (an unverified indiehackers project, a 1-star Google-account pooling plugin, an unadopted Rust crate); enterprise API-key gateways (bifrost, Gravitee) solve the adjacent but different problem of pooling provider *API keys*, not multiple paid *subscription accounts*, for a bot fleet.
- **Format**: PROJECT
- **Data Sources**: CONNECTED — reads live per-account usage/rate-limit state from each provider's own usage API (e.g., Anthropic's usage/console API, OpenAI's usage API) for every subscription account a team authenticates into the pool, and reads the team's own job/worker definitions (schedule, provider, priority) from whatever automation config they already run (e.g., Orca's job registry, a cron table, a custom scheduler). The per-provider usage APIs already exist and are mature; the cross-account pooling/distribution layer itself does not exist anywhere as a usable product today.

## The Gap
GitHub feature request `stablyai/orca` issue #47954 (2026-11-24, 2 reactions, 16 comments) describes a real operator running "several subscription accounts per provider... plus a dozen bots with weekly routines, automations and orchestration workers running in parallel," explicitly noting the tool already tracks per-account usage but has no mechanism to distribute load or enforce per-account limits across the fleet. The issue remains open and unresolved. Enterprise API gateways close the nearby "pool many API keys" problem, but nothing closes "pool many paid subscription seats for a scheduled bot fleet" — the exact thing this operator is asking for.

## The Project
A self-hosted broker that sits in front of a team's scheduled agent/bot fleet. Operators register multiple subscription accounts per provider (credentials stay local, never leave the operator's own infra). Each job submission declares its provider and estimated cost; the broker polls each account's live usage via the provider's own usage endpoint, applies configurable per-account caps and priority/weight rules, and routes the job to whichever account currently has headroom — failing over automatically instead of surfacing a 429 or silently queuing. Core components: an account registry + local credential vault, a per-provider usage poller, a routing/scheduling policy engine (round-robin / least-loaded / priority-weighted), a pool-wide headroom dashboard, and a thin CLI/SDK wrapper a team drops into existing bot-launch scripts in place of calling the provider SDK directly.

## Tangible Impact
**Population**: operators running fleets of scheduled AI agents/bots across multiple paid subscription seats per provider — a real, named behavior evidenced by the cited Orca feature request itself ("several subscription accounts per provider... plus a dozen bots"). A precise population size can't be responsibly invented; the honest claim is a nonzero and apparently growing subset of agent-fleet operators, evidenced by this specific commented-on, still-open feature request against a maintained tool with an active install base, not a made-up figure.

**Mechanism**: without pooling, an operator either over-provisions extra paid seats "just in case" or accepts intermittent failed/throttled runs whenever several bots collide on one account's cap. The broker turns N isolated accounts into one elastic pool, so the same job volume clears with fewer seats and without an operator manually reassigning jobs to a different account after a rate-limit hit.

**Measure**: (1) subscription seats required to sustain a fixed weekly job volume, before vs. after pooling; (2) rate of failed/throttled job runs per week; (3) median manual-intervention time per rate-limit incident (target: drops to zero, since the broker fails over automatically).

## Why Now
Agent fleets running a dozen-plus scheduled bots per operator are now common enough that a live, upvoted/commented feature request sits open against a maintained product asking for exactly this capability, and the enterprise-grade gateways that already exist deliberately address a different problem (API-key pooling, not subscription-seat pooling) — leaving a real, currently open gap a small team could ship into before any major vendor's own "team seats" feature quietly closes it.

## MVP Sketch
A self-hosted CLI/daemon (Python or Go) wrapping 2-3 major providers' existing CLIs/SDKs. MVP scope: register accounts via the providers' own login flows, poll each account's documented usage endpoint, implement least-loaded routing with a hard per-account rate-limit floor, and expose a single `pool run <job>` command any existing bot script calls instead of the provider SDK directly. Single experiment: run a synthetic 10-job fleet across 3 accounts with and without the broker and compare throttled-run rate and manual-intervention count.

## Risks & Open Questions
- Provider terms of service may restrict or forbid software that pools and automates across multiple subscription accounts for one operator — needs an explicit per-provider ToS review before shipping, not discovered after.
- Usage-API polling latency could lag real quota state enough to still cause collisions under bursty load; the routing policy needs headroom buffers, not just the raw polled number.
- If a provider ships native multi-seat pooling for its own team/enterprise tier, this gap could close from underneath the project — worth monitoring provider roadmaps.
- Storing credentials for multiple accounts in one broker is a real security surface; a broken implementation here is a worse outcome than the rate-limit problem it was built to solve.
