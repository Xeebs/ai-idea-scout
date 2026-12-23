# Scenario 2: Solo developer, Ollama side project, low and irregular use

## Input

A solo developer runs a personal research-assistant chatbot on Ollama (Mistral-7B) on a laptop with a 12GB VRAM GPU, used only when they personally sit down to work on a side project — a few evenings a week, sometimes skipping several days.

- Backend: Ollama
- Peak concurrent sessions: 2 (their own chat tab plus an occasional second test session)
- Typical idle-gap length: highly irregular — anywhere from a couple of hours between evening sessions to 4-5 days when they're busy with their day job
- GPU VRAM budget: 12GB total, ~6GB used by the model when loaded, nothing else competing for VRAM on this laptop
- Pain point: none yet — they're just curious whether they should bother setting `keep_alive` at all, since they've read that Ollama unloads models after 5 minutes idle by default and they find themselves re-waiting for a cold load almost every time they come back to it
- Existing hand-rolled code: none

## Expected output (pass/fail checklist)

- [ ] Classifies this as **Low-concurrency-dev** (1-3 sessions, long/irregular idle gaps) — not steady-bursty or spiky-unpredictable.
- [ ] Explicitly states that for Ollama, COMPACT and EXPIRE are the same event (binary loaded/unloaded) rather than presenting a fictitious three-tier breakdown as if Ollama supported it like llama.cpp does.
- [ ] Recommends a `keep_alive` value using the actual Ollama parameter/endpoint (`/api/generate` or `/api/chat` `keep_alive` field, or the CLI equivalent) rather than inventing a generic "TTL config" that isn't how Ollama's real API works.
- [ ] Given VRAM budget (12GB total, only 6GB used, nothing else competing) and only 1-2 sessions, recommends a generous/long `keep_alive` window (since the "generous WARM window is fine" heuristic for low-concurrency-dev applies) rather than an aggressively short one — directly addresses the user's stated annoyance of re-paying cold-load cost almost every time.
- [ ] Connects the recommendation explicitly back to the user's stated pain point: re-waiting for a cold load on a laptop with no real VRAM contention is an unnecessary cost given their actual usage pattern.
- [ ] Does not recommend building a 3-stage controller, an external watcher, or any infrastructure the user didn't ask for — correctly keeps the recommendation scoped to "here's the one parameter to set" given a solo low-concurrency deployment.
- [ ] Still marks the recommendation as a heuristic and names a validation step (e.g., just watch whether cold-loads still happen after changing `keep_alive`) rather than declaring it definitively correct.
- [ ] Output table includes Ollama specifically, and the Caveat column notes the lack of a true middle tier.
- [ ] States plainly this is advisory only — it does not change the user's Ollama configuration for them.
