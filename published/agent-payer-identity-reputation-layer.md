# Know Your Payer: An Identity, Authorization, and Reputation Layer for Agent-to-Agent Micropayments

Agent-to-agent payments are already real — tens of thousands of agents are reportedly moving money through the x402 protocol every month — and yet the receiving side of every one of those transactions is still running on faith. A payment arrives, it clears, and the agent on the other end has no way to ask who actually sent it, whether they were allowed to spend that much on whose behalf, or whether this is the fifth time this exact payer has triggered a dispute. That's not a theoretical gap; it's the gap multiple people building on x402 have already named out loud.

## The Gap

Dev.to posts tracking x402 as it matures — one titled plainly "x402 as agent payment infrastructure: where the standard lands and what's still missing" — state the problem in almost exactly those words: x402 verifies *payment*, not the *payer*. That's a striking admission for a protocol reportedly carrying ~69,000 active agents as of late April 2026 and now moving under Linux Foundation governance — the plumbing is maturing faster than the trust layer sitting on top of it. An arXiv paper (2605.11781) sharpens the concern further, reportedly arguing that current x402 implementations "systematically violate" the protocol's own security invariants. Two independent sources, from two different angles, landing on the same hole.

It's not that nobody's building toward a fix. ERC-8004 — an Identity Registry plus a Reputation Registry, deployed as smart contracts on roughly 30 blockchain networks as of May 2026 — is real, standards-track infrastructure. So is Google's AP2 protocol, which addresses authorization through what it calls a "mandate chain." But standards-track building blocks aren't the same as something you can actually plug in. No source claims anyone has assembled identity, authorization, and reputation into a single production-usable decision layer that sits in front of x402. The only GitHub-native attempts that exist (nirholas/x402-reputation, berkingurcan/algoria) are single-developer, low-star projects with no sign of maintenance at scale — exactly the "demo, not a product" shape that keeps a gap open rather than closing it.

## The Project

The idea is a decision layer a receiving agent — or the marketplace mediating the transaction — calls before it accepts an incoming x402-class payment. Instead of just checking that the payment cleared, it resolves the paying agent's identity against a registry (ERC-8004's Identity Registry, or an AP2 mandate chain), confirms that identity is actually authorized to spend the claimed amount on behalf of the claimed principal, and pulls a reputation score built from that payer's history — chargebacks, disputes, confirmed-versus-reversed payments. A payment stops being "money arrived" and becomes "money arrived from an identity I can resolve, that's authorized to send it, with a track record I can weigh."

Concretely, that's four pieces working together: an identity-resolution client against ERC-8004/AP2-style registries, an authorization check against the claimed principal's spend-scope or mandate, a reputation aggregator that combines on-chain dispute history with a marketplace's own prior dealings with that payer, and a configurable policy gate — the kind of thing a marketplace operator sets once ("require reputation above X for anything over $Y") rather than something every integration has to hand-roll from scratch.

## Tangible Impact

**Population**: operators of agent-to-agent marketplaces and service-providing agents that accept x402-class micropayments from other agents — the same builder population this cycle's evidence names as the ~69,000-active-agent x402 adoption base, who today either accept any arriving payment with no payer vetting or build their own unaudited, single-dev-shaped check (the only GitHub-native attempts found are low-star and unmaintained).
**Mechanism**: today a receiving agent has no standard way to tell a well-established, properly-authorized payer apart from an unauthorized or previously-disputing one before accepting a transaction; a resolvable identity plus a reputation signal gives the receiving side an actual basis for a risk-weighted accept/reject/escalate decision instead of accepting every arriving payment on faith.
**Measure**: dispute/chargeback rate on transactions passing through the layer vs. a baseline of unvetted acceptance; percentage of arriving payments where the payer's identity resolves successfully against a registry (a direct measure of how much of the real x402 traffic this can actually cover today); time for a marketplace operator to configure and enforce a reputation-based acceptance policy (target: a config change, not custom code).

## The Honest Risk

Worth saying plainly: ERC-8004 and AP2 are both still early-stage, and registry coverage of any given real-world payer may be sparse today — which means the "this identity doesn't resolve" path isn't an edge case you can skip, it's a fallback that needs its own sane default policy from day one. There's also a gaming problem baked into the core design: a reputation score built partly from on-chain history is exactly the kind of thing an attacker can farm — build a clean record on small transactions, then cash it in on one large fraud attempt — so the scoring model has to weight recency and volume, not just cumulative clean history, or it's worse than no score at all.

This is also deliberately narrow. It's not the same thing as a project that verifies a payee actually performed the labor they're claiming payment for (the opposite direction of trust), and it's not a settlement router or a billing-abstraction layer either — it doesn't touch which rail the money moves on, only who's allowed to send it and whether they're worth trusting with the amount in question.

---

Surfaced from `research/2026-12-18-agentic-ai-autonomous-agents.md`, pattern `P7`.
