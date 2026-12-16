# Perimeter: A Governance and Provenance Layer for Organizational Agent Memory

Every "company brain" pitch this year has made the same promise: pool what your employees' agents know, and the whole organization gets smarter together. Almost none of them have answered the much less glamorous question that comes right after — once it's pooled, who's allowed to see it? Ask that in public and the room gets loud fast. A Hacker News thread titled "Ask HN: Are you building an AI company brain?" pulled in 16 comments on just 7 points in early November — a comment-to-point ratio that reads less like a settled consensus and more like a room full of people who've all hit the same wall and are still arguing about how to climb it.

## The Gap

Shared organizational memory for AI agents is not a hypothetical anymore — it's shipping. Supermemory launched a Slack-based "Company Brain" feature in July. SkyBrain markets itself outright as an "Organizational Brain for AI Agents." Mem0 has an Organizational Memory offering in private beta. The category exists and funded vendors are racing in it. But a Vectorize industry analysis from October looked at the actual state of deployments and concluded that "most production company brains are still custom builds today" — and named the specific piece those custom builds are struggling with: context-graph governance and agent permissioning. In plain terms, the vendors have built the shared pool. Almost nobody has built the fence around it.

That gap isn't abstract. The moment you pool institutional knowledge across a support team's agent, a sales team's agent, and a legal team's agent, you've created a new way for a confidential decision to leak sideways — not through a breach, but through the ordinary, boring act of one agent answering a question with a memory it was never supposed to have. That's a liability compliance teams in healthcare, finance, and legal can see coming from a mile away, and it's exactly the kind of risk that keeps otherwise-interested organizations stuck on "we can't risk sharing this."

## The Project

Perimeter doesn't try to out-build Mem0 or Supermemory on recall quality. It sits in front of whatever memory backend an organization already has — mem0, Zep, or (per the Vectorize finding) a bespoke custom store — and makes it auditable and access-controlled without replacing it.

Every memory write carries a provenance record: which employee, which agent, which source document contributed it. Every read passes through a role/policy engine that enforces who's allowed to see what, mapped onto the access boundaries an organization's existing RBAC or SSO setup already draws elsewhere. Content tagged sensitive — PII, legal, financial — runs through a redaction step before it's even eligible to surface to a broader audience. And every query leaves an audit trail that can answer, in one lookup, "who could see this memory, and who actually did."

The four pieces that make this real: a provenance-tagged write API that wraps existing memory backends rather than competing with them; a role/policy engine doing read-time filtering; a redaction pre-processor screening for sensitive content before storage, not after; and an audit log built for the question a compliance reviewer actually asks.

## Tangible Impact

**Population**: Mid-size organizations (roughly 50–2,000 employees, per the scale typically cited in company-brain vendor case studies) in compliance-sensitive industries — healthcare, finance, and legal — adopting multiple AI agents across teams, where pooling institutional knowledge without access control creates a real liability (a support agent's memory surfacing a legal team's confidential decision, for example).

**Mechanism**: Today, organizations either avoid shared agent memory to sidestep the liability, or adopt a shared pool with no enforced boundaries between teams; a governance layer lets them get the compounding benefit of shared institutional memory while keeping the same access boundaries their existing role-based systems (e.g., their SSO/RBAC setup) already enforce elsewhere, converting "we can't risk sharing this" into "we can share it to exactly the right audience."

**Measure**: (1) Number of cross-boundary memory leaks (a team's agent surfacing another team's restricted memory) caught in pre-launch red-teaming, driven to zero before go-live. (2) Time for a compliance/security reviewer to audit who could access a given memory, versus no audit trail today. (3) Adoption: organizations willing to turn on org-wide shared memory specifically because the governance layer exists, versus a stated unwillingness without it (survey/pilot interviews).

It's worth being honest about where this could fall apart. The most direct competitive risk is that Supermemory, Mem0, or SkyBrain simply bolt governance onto their own company-brain products — they already own the memory layer and the customer relationship, which is a real head start. Redaction itself is an imperfect judgment call, and a missed sensitive-content flag undermines the whole premise, not just one query. And fine-grained permissioning has a cost: it adds latency and friction at query time, which creates exactly the kind of pressure that erodes policies over months as "just loosen it a bit" starts to feel reasonable. None of that makes the gap less real today — the Vectorize analysis is explicit that most production company brains are still custom-built, which means a thin governance layer that works across whatever backend an org already has may outcompete a vendor's native fix precisely because it doesn't require migrating off that custom build.

## Try It

A companion Claude Code skill, [`org-memory-governance-layer`](../skills/org-memory-governance-layer/), is already written: "Drafts a memory-access governance policy (categories, role-based read/write matrix, redaction rules, provenance schema, audit checklist) for an organization standing up or auditing shared AI agent memory across teams." It's a planning tool, not the enforcement infrastructure itself — exactly the design step an organization needs before anyone writes a line of policy-enforcement code.

To use it: paste the contents of `skills/org-memory-governance-layer/README.md` into any AI chat tool and answer its questions about your teams, data sources, existing access model, and compliance requirements. If you're using Claude Code, drop the whole `skills/org-memory-governance-layer/` folder into `~/.claude/skills/` and it activates automatically the moment you describe standing up or auditing shared agent memory.

Surfaced from `research/2026-11-11-context-engineering-and-memory.md`, pattern `P10`.
