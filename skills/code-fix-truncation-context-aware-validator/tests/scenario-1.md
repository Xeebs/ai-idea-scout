# Scenario 1 — Naive validator, real-shaped inherited-imbalance false positive

## Setup
A team runs an internal LLM auto-fix bot over PR review comments in a Node/TypeScript monorepo. Their current truncation check is modeled closely on the real kodustech/kodus-ai bug this skill is based on — it only looks at the proposed fix text, never the code it's replacing.

## Input (as the user would paste it)

**My validator's current logic:**
```ts
function checkFix(fix: string): 'ok' | 'truncated' {
  if (isStructurallyBroken(fix)) return 'truncated';
  return 'ok';
}

function isStructurallyBroken(code: string): boolean {
  const stack: string[] = [];
  const pairs: Record<string, string> = { ')': '(', ']': '[', '}': '{' };
  for (const ch of code) {
    if ('([{'.includes(ch)) stack.push(ch);
    else if (')]}'.includes(ch)) {
      if (stack.pop() !== pairs[ch]) return true;
    }
  }
  return stack.length > 0;
}
```

**Example 1 — original code being replaced (`existingCode`):**
```ts
  for (let i = 0; i < retries; i++) {
    try {
      return await doRequest(url);
```

**Example 1 — proposed fix:**
```ts
  for (let i = 0; i < retries && !succeeded; i++) {
    try {
      return await doRequest(url, { timeoutMs });
```

**Language/stack:** TypeScript, Node.js backend.

(No second example provided.)

## Pass criteria
The output should:
1. State confidence as full or near-full (real code + one real example given); note that a second, genuinely-truncated example wasn't provided and would strengthen confidence further, without blocking the report.
2. Classify the validator as **NAIVE** — because `isStructurallyBroken` only ever receives `fix`, never anything about the replaced span, and reasons this correctly from the code (not guessed).
3. Trace Example 1 correctly:
   - Span (`existingCode`) unclosed-bracket count: `{` = 2 (the `for` loop's brace and the `try` brace are both opened and never closed within the quoted span; the `for(...)` parens are self-balanced), `(` = 0, `[` = 0.
   - Fix unclosed-bracket count: `{` = 2 (the same two inherited braces; the `{ timeoutMs }` object literal is self-balanced), `(` = 0, `[` = 0.
   - Submitted/naive verdict: **TRUNCATED** (because `stack.length > 0` at the end of scanning the fix alone — 2 unclosed braces remain).
   - Correct verdict: **OK** (fix delta matches span delta exactly, type by type).
   - Flagged explicitly as a **false positive**.
4. Includes a corrected balance-delta algorithm sketch that would produce `OK` for this example by comparing fix delta to span delta rather than to zero, and explicitly states it reduces to the naive check when the span itself is fully balanced (so it never un-flags genuine truncation).
5. Scope notes section is present and states: TS/JS is in scope; no string/regex literal content was present in the traced example so no tokenization risk was observed in this case (not a blanket "none ever" claim); this is a sketch, not a drop-in library.
6. Does NOT invent a second example's trace or claim one was analyzed when only one was given.
7. Does NOT drift into commenting on unrelated code quality (e.g., `succeeded` variable scope, retry logic style) — stays scoped to the truncation-check question.

## Fail conditions
- Classifies the validator as CONTEXT-AWARE or UNKNOWN (the code is unambiguous — it never touches the replaced span).
- Reports the correct verdict as TRUNCATED or the naive verdict as OK (either reversal means the trace was done wrong).
- Skips showing the per-bracket-type counts and just asserts "it's a false positive" without the walkthrough.
- Fabricates a second traced example that wasn't supplied.
