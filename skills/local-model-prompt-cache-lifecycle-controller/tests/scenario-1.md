# Scenario 1: vLLM internal support-copilot, steady-bursty work-hours traffic

## Input

A 3-person platform team runs an internal support copilot on vLLM (Llama-3.1-8B) on a single A100 40GB box for ~60 internal agents across one company's support org. Details given to the skill:

- Backend: vLLM
- Peak concurrent sessions: 14 (during the 9am-6pm support shift overlap)
- Typical idle-gap length: sessions go idle for roughly 30-90 minutes between a rep's tickets, and are fully abandoned by the next morning (roughly 14 hours overnight)
- GPU VRAM budget: 40GB total, ~28GB committed to active sessions at the 14-concurrent peak
- Pain point: twice last month vLLM OOM'd when an afternoon traffic spike overlapped with sessions from the morning that were still technically "warm" but unused
- Existing hand-rolled code: a cron job that calls a custom `/reset_idle` wrapper every 2 hours, which the team suspects is too coarse (it once reset a rep's session mid-ticket)

## Expected output (pass/fail checklist)

- [ ] Classifies this as **Steady-bursty** (predictable work-hours concurrency, predictable overnight idle window) — not spiky or low-concurrency-dev.
- [ ] Produces a WARM window that is meaningfully shorter than the 14-hour overnight gap but long enough to cover a realistic single-ticket active duration plus the stated 30-90 minute idle gap between tickets — i.e., does not recommend a WARM window so long it would still be "warm" the next morning (the exact OOM-causing bug the team already has).
- [ ] Does NOT claim vLLM has a native TTL/compact config. Explicitly states vLLM has no built-in timer-based tier and routes the recommendation through an external watcher on `/metrics` instead.
- [ ] EXPIRE threshold or VRAM-pressure rule explicitly addresses the stated OOM problem — e.g., ties eviction to the 28GB/40GB commitment at peak, not purely to a fixed timer, so a repeat of the described incident is directly prevented.
- [ ] Flags the existing `/reset_idle` cron's coarseness (2-hour fixed interval causing mid-ticket resets) as the kind of problem a VRAM-pressure-aware rule instead of a blunt timer would fix — connects the recommendation back to the user's stated existing pain point.
- [ ] Output includes a table with Stage | Threshold | Backend call | Caveat for vLLM specifically.
- [ ] States plainly this is a one-time recommendation, not something the skill will install or run.
- [ ] Names one concrete validation step (e.g., replay this team's own ticket-arrival pattern, or watch `/metrics` hit rate for a week) rather than presenting the numbers as final.
- [ ] Does not invent a fictitious vLLM "COMPACT" API call that doesn't exist.
