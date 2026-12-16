# Durable Relay: Agent-to-Agent Messaging as a Durable Queue, Not a Function Call

- **Status**: PROPOSED
- **Date**: 2026-12-16
- **Topic**: Multi-agent architectures
- **Source**: research/2026-12-16-multi-agent-architectures.md · P5
- **Maturity verdict**: PARTIAL — no major framework (LangGraph, AutoGen, CrewAI) ships a built-in durable inter-agent queue (a DZone piece explicitly notes "no published schema, no HTTP transport, no cross-framework interoperability" between them). Real but narrow/early pieces exist around the edges: a solo open-sourced "agent inbox" project, an IETF draft for agentic-AI messaging (still a draft, not ratified), and generic infrastructure (AWS SQS, Kafka) manually repurposed by teams as a durability layer rather than a purpose-built agent-messaging product.
- **Format**: BOTH
- **Data Sources**: CONNECTED (project) — provides a durable message-bus service that agents publish to and consume from instead of calling each other as synchronous function calls; it wraps mature, already-existing durable-queue primitives (Redis Streams, or a managed queue like SQS, both of which already guarantee at-least-once delivery and persistence) and adds the agent-specific semantics (typed message envelopes, per-conversation ordering, retry-on-agent-crash resumption) that neither raw queue infra nor any current orchestration framework provides today. MANUAL (skill) — the user pastes a description of an existing agent-to-agent integration (what calls what, synchronously or not) for a durability-gap review.

## The Gap
MindStudio's "agent orchestration: biggest unsolved problem" piece argues leading frameworks (LangGraph, AutoGen, CrewAI) "treat agent communication as function calls and return values rather than as infrastructure with message durability and delivery guarantees" — naming specific popular frameworks as lacking this, not describing a niche problem. A DZone piece independently confirms no published schema or cross-framework transport exists between them. The real implementations found are either a single solo-maintained "agent inbox," a non-ratified IETF draft, or teams manually wiring generic queue infrastructure (SQS, Kafka) themselves because nothing purpose-built exists.

## The Project
A durable message-bus layer purpose-built for agent-to-agent communication: agents publish a request or result to a named conversation topic instead of calling each other directly, and the bus guarantees at-least-once delivery, survives a consuming agent's crash or process restart (the message waits, it isn't lost), and preserves per-conversation ordering across retries. Unlike raw SQS/Kafka, the bus understands agent semantics natively — a typed envelope (sender, recipient role, conversation ID, payload, status), automatic dead-lettering of messages no agent ever acknowledges, and a "replay this conversation" primitive for debugging — so a crashed or restarted agent resumes a mid-conversation exchange exactly where it left off instead of the caller needing to re-derive state from a return value that never came back.

Components: a message-bus server (built on Redis Streams or a managed queue backend) exposing publish/subscribe/ack with agent-aware envelopes; framework adapters (LangGraph, AutoGen, CrewAI) that let an agent send/receive through the bus instead of a direct call; a dead-letter view for unacknowledged messages; a conversation-replay tool.

## Tangible Impact
**Population**: Engineering teams running production multi-agent systems on LangGraph, AutoGen, or CrewAI where agent-to-agent calls currently fail silently or lose state on a crash — the population MindStudio's piece addresses by name, and the same cohort manually repurposing SQS/Kafka themselves today for lack of a purpose-built alternative.
**Mechanism**: Today, if the agent on the other end of a function call crashes or restarts mid-conversation, the caller gets an exception or a hang with no record that the message was ever sent, and recovering means re-deriving what happened from logs; routing that same exchange through a durable bus means the message itself survives the crash, is still there when the recipient comes back, and the caller can query its delivery/ack status instead of guessing.
**Measure**: (1) Message-loss rate across an injected mid-conversation crash-and-restart test (target: zero, vs. total loss today with direct function calls). (2) Time to resume a crashed multi-agent conversation to its last acknowledged state (target: automatic, under the restart time, vs. manual re-derivation today). (3) Fraction of a pilot team's existing hand-rolled SQS/Kafka wiring that can be replaced by the bus without losing functionality.

## Why Now
MindStudio's piece and the DZone comparison both surfaced in the last 30 days naming this as the biggest unsolved problem in mainstream orchestration tooling, while durable-queue primitives (Redis Streams, managed SQS) have been production-grade for years — meaning the hard infrastructure problem is already solved generically; what's missing, and newly worth building now that multi-agent systems are hitting real production crash scenarios, is the agent-semantics layer on top.

## Skill Angle
Given a description of an existing agent-to-agent integration (which agents call which, synchronously or async, and what happens today if the receiving agent crashes mid-call), flag the specific points where a crash would silently lose state or require manual recovery, and draft a migration plan for routing that exchange through a durable bus instead — a one-shot design review useful before committing to the bus infrastructure.

## MVP Sketch
3–4 weeks, 1–2 people: build a message-bus server on Redis Streams with publish/subscribe/ack and a typed envelope schema, one framework adapter (LangGraph), and a dead-letter view. Experiment: run a two-agent conversation through the bus, kill the receiving agent's process mid-exchange, restart it, and confirm it resumes consuming from where it left off with zero message loss — versus a baseline direct-function-call version that loses the in-flight call entirely on the same crash.

## Risks & Open Questions
- The strongest reason this might already be solved: a framework vendor could add durable delivery semantics to its own handoff primitive directly, since MindStudio's critique names them specifically and they already own the call path.
- Adding a message-bus hop introduces latency and a new failure mode (the bus itself) into every agent-to-agent call — needs to be validated as a net reliability win, not just a theoretical one.
- The one existing solo "agent inbox" project and the non-ratified IETF draft suggest real but early-stage demand; worth tracking whether the IETF draft matures into something this project should adopt rather than compete with.
- Teams already manually wiring SQS/Kafka themselves may see limited value in a wrapper unless the agent-specific semantics (typed envelopes, replay, dead-lettering) are demonstrably better than their own glue code.
