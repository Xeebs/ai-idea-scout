# Bridge Runtime: A Tested Cross-Framework Interop Adapter for LangGraph, AutoGen, and CrewAI

Multi-agent frameworks solved orchestration within a single framework years ago. What they never solved is talking to each other — and in 2026, with A2A standardizing *discovery and transport* between independent agents, that omission has become the more conspicuous gap, not a smaller one.

## The Gap

Teams building multi-agent systems increasingly mix frameworks: a CrewAI customer-support crew that needs an AutoGen-based data-analysis specialist, or a LangGraph pipeline that wants to reuse an AutoGen agent someone already built and tuned. There's no agreed way for one framework's orchestrator to natively invoke another's agent the way HTTP lets independent web services talk to each other. LangGraph, AutoGen, and CrewAI each implement supervision and coordination differently, and they don't interoperate at the runtime level. The current workaround — per LangChain's own documentation — is wrapping an AutoGen or CrewAI agent as a LangGraph node: a bespoke, lossy translation that every team re-derives for itself.

The evidence is not a single hot take. A dev.to post calls out the missing layer directly. An engineering blog separately documents framework non-interop as a recurring pain point. A July 2026 DZone piece states the gap in concrete terms: "an agent built in AutoGen cannot natively receive a task from a deepagents orchestrator." Three independent sources, converging on the same seam — which is exactly the kind of evidence density that got this idea promoted out of the backlog rather than left to sit as a one-off observation.

What makes the gap sharper this year is A2A itself. It has 150+ backing organizations and Linux Foundation governance — real appetite, real resourcing, real standardization. But A2A deliberately scopes itself to discovery and transport, one layer below this problem. It tells two agents how to find and call each other across process boundaries; it says nothing about what happens when the caller is a LangGraph node and the callee is an AutoGen `ConversableAgent` with its own run loop, state model, and error semantics. The layer immediately below gets standardized while the layer people actually feel the pain in stays exactly as fragmented as before.

## The Project

Bridge Runtime is a tested adapter library providing bidirectional wrappers for the three dominant framework pairings: LangGraph↔AutoGen, LangGraph↔CrewAI, and AutoGen↔CrewAI. The point isn't just making the call succeed — a thin wrapper can already do that. The point is preserving what the current ad hoc "wrap as node" approach tends to lose or never even attempts: streaming output across the boundary, mid-task cancellation that actually propagates, structured error types instead of stringified exceptions, and state/context continuity so the receiving framework isn't starting from a blank slate.

Instead of every team writing its own thin shim and discovering the gaps under production load — the classic failure mode where a demo works and the first real cancellation request reveals the wrapper never actually stopped the underlying agent — the library ships pre-built, versioned adapters plus a conformance test suite that proves a given pairing preserves these properties. "Can I actually run my AutoGen specialist from inside this LangGraph graph, not just technically call it" gets a measured answer instead of a hopeful one.

Three components: bidirectional adapter packages implementing each framework's native node/tool/agent interface as a pass-through to the other framework's real run loop; a conformance suite (streaming fidelity, cancellation propagation, error-type preservation, state continuity) run against every adapter and every framework-version bump; and an optional A2A transport mode for pairings that need to run in separate processes — letting the adapter sit cleanly on top of the standard that's already winning at the transport layer, rather than competing with it.

## Tangible Impact

**Population**: Engineering teams combining agents already built on different orchestration frameworks within one organization — a problem significant enough that A2A, a protocol explicitly positioned to help agents interoperate, has attracted 150+ backing organizations under Linux Foundation governance, yet per LangChain's own account, AutoGen/CrewAI agents still interoperate with LangGraph today only by being wrapped as LangGraph nodes, a manual translation every such team currently re-derives for itself.

**Mechanism**: Today, mixing frameworks means either building a from-scratch wrapper with untested streaming, cancellation, and error behavior, or avoiding the mix entirely and rebuilding a working agent in the "wrong" framework just to keep one orchestrator. A tested, pre-built adapter turns that into a dependency install plus a conformance check — converting "does this actually work under real conditions" from a production incident into a pre-adoption test run.

**Measure**: (1) Time to wire a cross-framework delegation — e.g., adding an AutoGen specialist into an existing LangGraph pipeline — using the adapter versus a team's own hand-rolled wrap, measured on a pilot integration. (2) Conformance suite pass rate for streaming, cancellation, and error propagation, versus a baseline hand-rolled wrap tested against the same suite. (3) Number of existing hand-rolled "wrap as node" integrations a pilot team replaces with the adapter within 90 days.

## Why Now

A2A's 2026 standardization proves the appetite for cross-agent interop is real and well-resourced — but it deliberately scopes itself to discovery and transport, leaving the framework-runtime layer exactly as fragmented as before, and now more conspicuous by contrast. At the same time, LangGraph, AutoGen, and CrewAI's orchestration APIs have stabilized enough in 2026 — their run-loop internals changing less often than a year earlier — that building adapters against all three is newly practical without chasing a moving target.

## Try It

No companion skill has been written for this idea yet — it's tagged `Format: BOTH`, and the skill half (reviewing a planned cross-framework integration and drafting the specific wiring plan) is still queued behind the shared daily skill-synthesis slot. When it lands, this section will point to it directly.

## The Honest Risks

The strongest threat to this entire project is that it gets absorbed rather than needed: LangChain's own "Agent Protocol," or a future A2A extension, could move up the stack into runtime-level interop — and both would be backed by the framework vendors themselves, who have more leverage over their own run loops than a third-party adapter ever will.

There's also a real technical ceiling, not just an unbuilt feature. LangGraph's graph execution model, AutoGen's conversation loop, and CrewAI's task/crew abstractions differ enough that some properties — full bidirectional streaming, for instance — may be impossible to preserve losslessly across certain pairings. A conformance suite that pretends parity it can't deliver is worse than useless; it has to be willing to report "this pairing can't do X."

And there's an adoption-timing risk underneath both: if most teams mixing frameworks today are small-scale experiments rather than production deployments, the pain this removes may not yet be acute enough to beat the DIY wrapper status quo. The MVP is built to test exactly that — one adapter pairing, one conformance suite, and a head-to-head against a hand-rolled wrap on the same integration. If the hand-rolled wrap already holds up fine in practice, that's the signal to stop here rather than build the other two pairings.

Surfaced from `research/2026-12-15-multi-agent-architectures.md`, pattern `P3`.
