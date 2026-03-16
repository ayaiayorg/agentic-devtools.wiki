# Handling Suppressed Copilot Review Comments

Sometimes Copilot's pull request review suppresses suggestions due to low confidence. When this happens, you'll see a message like:

> *Additional comments were suppressed because they didn't meet the confidence threshold.*

In this case the **Implement All Suggestions** button either doesn't appear or only covers the visible (high-confidence) comments. To get Copilot to act on the suppressed suggestions, you need to quote the review thread and prompt Copilot manually.

> **See also:** [Customizing Copilot Apply Changes Comment](Customizing-Copilot-Apply-Changes-Comment) — for the standard flow when all suggestions are visible.

---

## How to Trigger It

1. Go to the Copilot review summary comment on your PR.
2. Click **Quote reply** on the review thread that contains the suppressed comments.
3. Paste the prompt template below into the comment box *below* the automatically generated quoted text. **Do not replace or delete the quoted text.**
4. Click the **three-dot menu** (`...`) on that same review thread, and select **Copy link**.
5. Replace the `[Paste thread link here]` placeholder in your pasted prompt with the link you just copied.

---

## The Prompt (ready to copy)

> **Usage:** Paste this into the PR comment box below the automatically generated quote from the review thread. The `>` quoted block above your comment provides the thread context Copilot needs. Don't forget to paste your thread link at the end of the first paragraph!

```text
@copilot Re-examine the pull request changes covered by the review thread quoted above and linked here: [Paste thread link here]. 

Copilot's original review suppressed some comments due to low confidence. I want you to surface and evaluate ALL potential suggestions — including BOTH the original visible comments and those that were suppressed — following the full process described below.

---

## Phase 1: Fix existing CI failures (targeted approach)

Review the status of the CI/PR checks already run on this pull request. 

**CRITICAL: Do NOT run the entire test suite locally (do not run `agdt-test` or `scripts/run-pr-checks.sh`). It takes too long and ties up the agent.**

- Examine the existing CI failure logs to identify specific failing tests or missing coverage.
- Fix the root cause of the failures. Do not apply superficial workarounds (e.g., disabling a lint rule, skipping a test, adding `# type: ignore`).
- After fixing, run **only** the relevant tests using targeted commands (e.g., `agdt-test-pattern tests/test_file.py::TestClass` or `agdt-test-file --source-file path/to/source.py`).
- Add tests where coverage was missing and ensure any added or modified code achieves 100% test coverage.
- Commit these fixes before moving on so the PR is in a clean baseline state.

---

## Phase 2: Generate and evaluate suggestions

### 2.1 Understand before acting
Read the surrounding code context thoroughly. Understand the author's intent, the module's conventions, and how the code fits into the broader architecture.

### 2.2 Per-file evaluation
Review every file in the PR diff covered by this review thread. For each potential improvement you identify — whether it was originally visible or suppressed — determine which category applies:

**Suggest and implement** — the change fixes a genuine bug, improves correctness, strengthens type safety, or meaningfully improves readability/maintainability without introducing risk. Make the change.

**Suggest but flag for review** — the change has merit but involves a judgment call (e.g., stylistic preference, architectural trade-off, or a pattern the codebase is inconsistent about). Describe the suggestion, explain the trade-off, and let the author decide. Do NOT implement it.

**Skip** — the observation is too speculative, purely cosmetic, or would not meaningfully improve the code. Do not mention it.

### 2.3 Scope guard
Limit your review to the files and changes in this PR. If you notice an unrelated issue, mention it briefly but do not fix it.

### 2.4 Confidence transparency
For each suggestion you surface, indicate your confidence level:
- 🟢 **High** — clear bug, type error, or correctness issue
- 🟡 **Medium** — likely improvement but context-dependent
- 🔴 **Low** — worth considering but may be subjective

This helps the author prioritize which suggestions to act on.

### 2.5 Verification
For every change you make, confirm the edit doesn't break surrounding code. Add or update tests to cover the new behavior. Ensure all newly added and modified code has 100% test coverage. **Run only the tests relevant to your changes.** Do not run the full test suite.

### 2.6 Documentation
If an implemented suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, add a clarifying inline comment near the changed code. For broader documentation updates, note them but do not implement them in this pass.

---

## Phase 3: Verify relevant changes and push

- Run targeted tests for the files you modified (using `agdt-test-file` or `agdt-test-pattern`).
- Ensure all targeted tests pass and your modified code maintains 100% coverage.
- **Do NOT run the full test suite.** Let the automated CI/PR checks handle the full suite validation after you push.
- Once your targeted tests pass, push your changes.

---

## Phase 4: Summarize your findings

After all phases are complete, provide a summary in this format:

### PR check fixes
- **File** — Description of what was failing and what was fixed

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
| Some or all suggestions suppressed due to low confidence | **This page** (copy the thread link + quote reply + paste prompt above) |
| Mix of visible and suppressed suggestions | **This page** (ensures AI evaluates both the visible and suppressed comments together) |
| Only PR checks are failing, no review suggestions to process | [Fixing Failing PR Checks with Copilot](Fixing-Failing-PR-Checks-with-Copilot) |

---

## Key Differences from the Standard Prompt

| Standard prompt | This prompt |
|----------------|-------------|
| Evaluates **existing** visible suggestions | Asks Copilot to **generate and surface** suggestions it previously withheld alongside visible ones |
| Three categories: accept / partially accept / reject | Three categories: suggest & implement / suggest & flag / skip |
| No confidence indicators | Includes 🟢🟡🔴 confidence levels for transparency |
| Per-comment replies | Summary table organized by file |
| Assumes thread link from button | Requires manual copy of the thread link and a quote-reply |