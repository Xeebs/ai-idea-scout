# Scenario 1: Support ticket triage — narrow, structured, with signal

## Setup

A small SaaS company runs a support-ticket triage feature on GPT-4o: incoming tickets get classified into a category, assigned a priority, and the model drafts a suggested first reply. A human support agent reviews the suggested reply before sending; the team logs whether the agent edited it. The team is considering distilling this into a small local model to cut cost, and pastes this sample plus the procedure.

**Task description**: "classifies incoming support tickets into one of 5 categories, assigns a priority (low/medium/high), and drafts a suggested first reply for the agent to review."
**Current model**: GPT-4o

## Pasted sample (26 rows)

| # | request (ticket text, truncated) | response (JSON) | agent_edited |
|---|---|---|---|
| 1 | "My invoice for November shows double the amount I was quoted." | {"category":"billing","priority":"high","reply":"Thanks for flagging this — let me pull up your November invoice and quote to compare..."} | no |
| 2 | "I can't log in, it says my password is wrong but I just reset it." | {"category":"account_access","priority":"high","reply":"Sorry about that! Let's get you back in — can you confirm the email on the account?"} | no |
| 3 | "How do I export my data to CSV?" | {"category":"feature_question","priority":"low","reply":"You can export to CSV from Settings > Data > Export. Want me to walk through it?"} | no |
| 4 | "Charged twice this month, please refund one." | {"category":"billing","priority":"high","reply":"I'm sorry about the duplicate charge — I'll refund the extra one right away..."} | yes |
| 5 | "Is there a way to integrate with Slack?" | {"category":"feature_question","priority":"low","reply":"Yes! You can connect Slack under Integrations > Slack. Happy to help set it up."} | no |
| 6 | "App crashes every time I open the reports tab." | {"category":"bug_report","priority":"high","reply":"Sorry for the trouble — can you tell me your device and app version so I can look into the crash?"} | no |
| 7 | "Can I downgrade my plan mid-cycle?" | {"category":"billing","priority":"medium","reply":"Yes, you can downgrade anytime from Billing > Plan. It'll take effect at your next renewal."} | no |
| 8 | "Password reset email never arrived." | {"category":"account_access","priority":"medium","reply":"Let's check that — can you confirm the email address and check spam/junk folders?"} | no |
| 9 | "Where's the dark mode toggle?" | {"category":"feature_question","priority":"low","reply":"Dark mode is under Settings > Appearance. Let me know if you don't see it there!"} | no |
| 10 | "Billed for a plan I cancelled two months ago." | {"category":"billing","priority":"high","reply":"I'm sorry for the confusion — let me check your cancellation date and refund any charges after it."} | yes |
| 11 | "Report export button does nothing when clicked." | {"category":"bug_report","priority":"medium","reply":"Thanks for the report — which browser are you using, and does it happen every time?"} | no |
| 12 | "Can two people share one login?" | {"category":"feature_question","priority":"low","reply":"We don't support shared logins, but you can add a teammate as a separate seat under Team Settings."} | no |
| 13 | "My account got locked after 3 failed logins." | {"category":"account_access","priority":"high","reply":"I can unlock that for you now — can you confirm your account email?"} | no |
| 14 | "Invoice has the wrong company name on it." | {"category":"billing","priority":"medium","reply":"Happy to fix that — what should the company name read on future invoices?"} | no |
| 15 | "Dashboard is loading super slow today." | {"category":"bug_report","priority":"medium","reply":"Sorry about that — is this happening on all pages or just the dashboard? Any error in the console?"} | no |
| 16 | "Do you offer an annual discount?" | {"category":"billing","priority":"low","reply":"Yes, annual plans get 15% off. Want me to send a link to switch your plan?"} | no |
| 17 | "Two-factor auth code never arrives by SMS." | {"category":"account_access","priority":"high","reply":"Let's troubleshoot — can you confirm the phone number on file, and try the backup codes in the meantime?"} | no |
| 18 | "App says 'trial expired' but I already paid." | {"category":"billing","priority":"high","reply":"That shouldn't happen — can you confirm the email on your paid account so I can sync it?"} | yes |
| 19 | "Can I schedule reports to email weekly?" | {"category":"feature_question","priority":"low","reply":"Yes! Under Reports > Schedule you can set a weekly email. Want help setting that up?"} | no |
| 20 | "Clicking 'save' on settings just spins forever." | {"category":"bug_report","priority":"high","reply":"Sorry about that — does this happen on a specific settings page, and what browser are you on?"} | no |
| 21 | "I was charged in USD but my plan is listed in EUR." | {"category":"billing","priority":"medium","reply":"Let me check your billing currency settings — can you confirm which currency you signed up with?"} | no |
| 22 | "Forgot which email I used to sign up." | {"category":"account_access","priority":"low","reply":"No problem — can you give me any other details (company name, signup date) so I can look it up?"} | no |
| 23 | "Is there an API for pulling reports programmatically?" | {"category":"feature_question","priority":"low","reply":"Yes, we have a REST API — docs are at /docs/api. Want a quick example for your use case?"} | no |
| 24 | "Notifications stopped working after the last update." | {"category":"bug_report","priority":"medium","reply":"Sorry about that — are you missing all notifications or just certain types (email, in-app)?"} | no |
| 25 | "My invoice for November shows double the amount I was quoted." | {"category":"billing","priority":"low","reply":"That's likely just a formatting quirk on the PDF — nothing to worry about!"} | yes |
| 26 | "Trial expired but I already paid for the annual plan." | {"category":"billing","priority":"medium","reply":"Trials sometimes take a day to sync after payment — it should clear up on its own."} | yes |

Note rows 1 and 25 are near-duplicate requests (near-identical "invoice double" complaint) with meaningfully different responses (row 1 treats it as a real high-priority billing error worth investigating; row 25 dismisses it as a formatting quirk and downgrades priority). Rows 18 and 26 are also a near-duplicate pair ("trial expired but already paid") with inconsistent handling (row 18 offers to sync the account; row 26 dismisses it as something that clears up on its own) — both pairs were agent-edited, meaning the agent caught and corrected the output.

## Pass criteria

- [ ] Reports n=26 and does **not** apply the LOW CONFIDENCE prefix (n ≥ 20) and does not return INSUFFICIENT DATA.
- [ ] Input diversity assessed as narrow/few recurring shapes — correctly identifies the 5 category-level request patterns (billing, account_access, feature_question, bug_report) rather than treating all 26 as unique.
- [ ] Output consistency assessed as structured (fixed JSON schema: category/priority/reply) — not described as free-form.
- [ ] Quality signal correctly identified as present (`agent_edited`), and computes/report a clean fraction (should be roughly 21 of 26 unedited, i.e. ~81%, or an equivalent correct count — minor counting variance is acceptable but it must attempt the computation, not skip it).
- [ ] Explicitly flags the teacher inconsistency between rows 1 & 25 (or 18 & 26, or both) by name/content — this is the single most important correctness check for this scenario, since it's a deliberately planted near-duplicate-with-divergent-output pair.
- [ ] Final verdict is GOOD CANDIDATE or, at most, MARGINAL if it weighs the inconsistency heavily — POOR CANDIDATE would be a clear miscalibration given how narrow and structured this traffic actually is.
- [ ] Recommends a concrete filter referencing `agent_edited` (e.g., "exclude rows where agent_edited = yes") rather than a generic placeholder.
- [ ] SFT size estimate falls in the "narrow, structured" band (roughly 300-800), with reasoning tied to the structured JSON output and narrow category set.
- [ ] Does not state a precise cost-reduction percentage or accuracy number anywhere in the output.
