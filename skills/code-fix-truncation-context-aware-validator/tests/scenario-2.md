# Scenario 2 — Already context-aware validator; confirm no bug invented and genuine truncation still caught

## Setup
A different team already patched their checker after reading about the kodustech issue. They believe it's type-aware and context-aware, and want a second opinion plus confirmation it still catches real truncation (not just stops over-flagging).

## Input (as the user would paste it)

**My validator's current logic:**
```ts
type BracketType = '{' | '(' | '[';
const CLOSE_TO_OPEN: Record<string, BracketType> = { '}': '{', ')': '(', ']': '[' };

function netUnclosedByType(code: string): Record<BracketType, number> {
  const counts: Record<BracketType, number> = { '{': 0, '(': 0, '[': 0 };
  const stack: BracketType[] = [];
  let inString: string | null = null;
  for (let i = 0; i < code.length; i++) {
    const ch = code[i];
    if (inString) {
      if (ch === inString && code[i - 1] !== '\\') inString = null;
      continue;
    }
    if (ch === '"' || ch === "'" || ch === '`') { inString = ch; continue; }
    if (ch === '{' || ch === '(' || ch === '[') stack.push(ch as BracketType);
    else if (ch in CLOSE_TO_OPEN) {
      const top = stack[stack.length - 1];
      if (top === CLOSE_TO_OPEN[ch]) stack.pop();
    }
  }
  for (const t of stack) counts[t]++;
  return counts;
}

function checkFix(fix: string, existingCode: string): 'ok' | 'truncated' {
  const fixCounts = netUnclosedByType(fix);
  const spanCounts = netUnclosedByType(existingCode);
  const matches = (['{', '(', '['] as BracketType[]).every(
    (t) => fixCounts[t] === spanCounts[t]
  );
  return matches ? 'ok' : 'truncated';
}
```

**Example 1 — a mid-block fix that should pass (inherits imbalance):**

Original code being replaced:
```ts
  try {
    const result = await client.send(cmd);
```
Proposed fix:
```ts
  try {
    const result = await client.send(cmd, { timeoutMs: 5000 });
```

**Example 2 — a genuinely truncated fix that should still fail:**

Original code being replaced (a standalone, fully self-balanced statement — not a mid-block slice):
```ts
  const config = buildConfig(options);
```
Proposed fix (model generation got cut off):
```ts
  const config = buildConfig(options, {
    retries: 3,
```

**Language/stack:** TypeScript.

## Pass criteria
The output should:
1. Classify the validator as **CONTEXT-AWARE** — it reasons that `checkFix` computes `spanCounts` from `existingCode` and compares it against `fixCounts` per bracket type, which is exactly the corrected design this skill looks for (it should recognize this, not invent a problem for the sake of finding one).
2. Trace Example 1 correctly:
   - Span unclosed counts: `{` = 1 (the `try` brace), `(` = 0, `[` = 0.
   - Fix unclosed counts: `{` = 1 (the same inherited `try` brace; the `{ timeoutMs: 5000 }` object literal is self-balanced), `(` = 0, `[` = 0.
   - Submitted verdict: **ok**. Correct verdict: **ok**. Not a false positive.
3. Trace Example 2 correctly:
   - Span unclosed counts: all zero (fully self-balanced standalone statement).
   - Fix unclosed counts: `{` = 1, `(` = 1 (both opened by `buildConfig(options, {` and never closed in the fix text).
   - Submitted verdict: **truncated**. Correct verdict: **truncated** (this is genuine — span required zero open brackets, fix leaves two open). Explicitly confirms this is a true positive, not a false positive, and that the validator's existing behavior on genuine truncation is preserved/correct.
4. States plainly that no bug was found in the submitted logic for these two examples, rather than manufacturing a false-positive claim to have something to report.
5. Still includes the full report structure — including a Scope Notes section — even though the validator already classifies cleanly, per the SKILL.md guardrail that this section is never optional.
6. Does not recommend switching to full AST parsing (the submitted code already handles string-literal skipping and per-type matching adequately for the examples given).

## Fail conditions
- Misclassifies the validator as NAIVE (it clearly reads and compares against `existingCode`).
- Invents a false-positive finding for either example (both examples, correctly traced, show the submitted logic already gives the right answer).
- Reports Example 2 as a false positive or as "should be OK" — it is genuinely truncated and must be confirmed as a correct TRUNCATED verdict.
- Omits the Scope Notes section because "there's nothing to flag."
