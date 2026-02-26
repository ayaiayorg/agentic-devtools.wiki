# Handling Suppressed Copilot Review Comments

Sometimes Copilot's pull request review suppresses suggestions due to low confidence. When this happens, you'll see a message like:

> *Additional comments were suppressed because they didn't meet the confidence threshold.*

In this case the **Implement All Suggestions** button either doesn't appear or only covers the visible (high-confidence) comments. To get Copilot to act on the suppressed suggestions, you need to quote the review thread and prompt Copilot manually.

> **See also:** [Customizing Copilot Apply Changes Comment](Customizing-Copilot-Apply-Changes-Comment) — for the standard flow when all suggestions are visible.

---

## How to Trigger It

1. Go to the Copilot review summary comment on your PR
2. Click **Quote reply** on the review thread that contains the suppressed comments
3. Replace the quoted text with the prompt template below, keeping the quoted thread reference intact

---

## The Prompt (ready to copy)

> **Usage:** Paste this into the PR comment box after quoting the review thread. The `>` quoted block above your comment provides the thread context Copilot needs.

```
@copilot Re-examine the pull request changes covered by the review thread quoted above. Copilot's original review suppressed some comments due to low confidence. I want you to surface and evaluate ALL potential suggestions — including those that were suppressed.

## 1. Understand before acting
Read the surrounding code context thoroughly. Understand the author's intent, the module's conventions, and how the code fits into the broader architecture.

## 2. Generate and evaluate suggestions
Review every file in the PR diff covered by this review thread. For each potential improvement you identify — whether it was originally suppressed or not — determine which category applies:

**Suggest and implement** — the change fixes a genuine bug, improves correctness, strengthens type safety, or meaningfully improves readability/maintainability without introducing risk. Make the change.

**Suggest but flag for review** — the change has merit but involves a judgment call (e.g., stylistic preference, architectural trade-off, or a pattern the codebase is inconsistent about). Describe the suggestion, explain the trade-off, and let the author decide. Do NOT implement it.

**Skip** — the observation is too speculative, purely cosmetic, or would not meaningfully improve the code. Do not mention it.

## 3. Scope guard
Limit your review to the files and changes in this PR. If you notice an unrelated issue, mention it briefly but do not fix it.

## 4. Confidence transparency
For each suggestion you surface, indicate your confidence level:
- 🟢 **High** — clear bug, type error, or correctness issue
- 🟡 **Medium** — likely improvement but context-dependent
- 🔴 **Low** — worth considering but may be subjective

This helps the author prioritize which suggestions to act on.

## 5. Verification
For every change you make, confirm the edit doesn't break surrounding code. If the change is non-trivial, add or update tests to cover the new behavior.

## 6. Documentation
If an implemented suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, add a clarifying inline comment near the changed code. For broader documentation updates, note them but do not implement them in this pass.

## 7. Summarize your findings
After evaluating all files, provide a summary in this format:

### Changes made
- **File** — Brief description of change (🟢 High confidence)

### Suggestions for author review
- **File** — Description of suggestion and trade-off (🟡 Medium confidence)

### No issues found
- **File** — Reviewed, no actionable suggestions

**Bias toward preserving working code. The burden of proof is on the suggestion to demonstrate a clear improvement, not on the existing code to justify itself.**
```

---

## When to Use This vs. the Standard Prompt

| Scenario | Which prompt to use |
|----------|-------------------|
| All suggestions visible, **Implement All Suggestions** button available | [Customizing Copilot Apply Changes Comment](Customizing-Copilot-Apply-Changes-Comment) |
| Some or all suggestions suppressed due to low confidence | **This page** (quote the review thread + paste prompt above) |
| Mix of visible and suppressed suggestions | Use the standard prompt for visible suggestions first, then this prompt for the suppressed ones |

---

## Key Differences from the Standard Prompt

| Standard prompt | This prompt |
|----------------|-------------|
| Evaluates **existing** visible suggestions | Asks Copilot to **generate and surface** suggestions it previously withheld |
| Three categories: accept / partially accept / reject | Three categories: suggest & implement / suggest & flag / skip |
| No confidence indicators | Includes 🟢🟡🔴 confidence levels for transparency |
| Per-comment replies | Summary table organized by file |
| Assumes thread link from button | Requires manual quote-reply of the review thread |