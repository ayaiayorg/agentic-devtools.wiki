# Customizing Copilot Apply Changes Comment

After [Copilot Pull Request Review](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review) generates suggestions, you can click the **Implement suggestion** or **Implement all suggestions** button (depending on whether there is one or multiple suggestions — see [image examples below](#implement-suggestion-or-implement-all-suggestions-button-image-examples)), which generates a comment like this:

```
@copilot apply changes based on the comments in [this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789)
```

We prefer to replace that default comment with a more rigorous evaluation prompt. The steps below explain how.

---

## How to Use

1. Click **Implement suggestion** or **Implement all suggestions** on a Copilot PR review. GitHub opens a comment box pre-filled with:

   ```
   @copilot apply changes based on the comments in [this thread](<actual-link-to-your-review>)
   ```

   > **If this auto-generated text ever changes**, this wiki page needs updating — the template below assumes it exists exactly as shown above. See [Expected Auto-Generated Comment](#expected-auto-generated-comment-for-change-detection) for the current baseline.

2. Place your cursor at the end of that auto-generated line.
3. Copy **everything** from the template below and paste it immediately after the auto-generated line.
4. Submit the comment.

The result will be the auto-generated `@copilot apply changes based on the comments in [this thread](...)` line followed by the full evaluation process below.

---

## The Customized Comment (ready to copy)

> **Usage:** Copy everything in the code block below and paste it directly after the auto-generated `@copilot apply changes based on the comments in [this thread](...)` line. Do **not** copy that first line — GitHub already inserted it for you.

```
, following the full process described below.

---

## Phase 1: Fix ALL failing PR checks (run once before evaluating suggestions)

Check the status of all CI/PR checks (build, lint, test, type-check, etc.) on this pull request.

**CRITICAL: Fix EVERY failing check. It does not matter whether the failure was introduced by this PR, by a previous commit on main, or by anyone else. Failing checks block merge. All of them must be fixed. DO NOT skip a fix because you determined it is "pre-existing" or "not attributable to this PR." If it is red, fix it.**

- Examine the failure logs, identify the root cause, and fix it.
- Do not apply superficial workarounds (e.g., disabling a lint rule, skipping a test, adding `# type: ignore`) — fix the actual problem.
- If a fix requires changes that conflict with a suggestion later in this thread, flag the conflict when you reach that suggestion.
- Commit these fixes before moving on. This ensures the PR is in a clean, passing state as your baseline.

---

## Phase 2: Evaluate each comment in the thread

### 2.1 Understand before acting
Read the surrounding code context thoroughly before evaluating any suggestion. Understand the author's intent, the module's conventions, and how the code fits into the broader architecture.

### 2.2 Per-comment evaluation
Before implementing any individual change, check whether it conflicts with or duplicates another suggestion in the thread. Flag any conflicts in your replies.

For each comment, determine which category applies:

**Accept and implement** — the suggestion fixes a genuine bug, improves correctness, strengthens type safety, or meaningfully improves readability/maintainability without introducing risk. Make the change.

**Partially accept** — the core observation is valid but the proposed fix is suboptimal or incomplete. Implement an improved version of the suggestion. Quote the original suggestion alongside your version so the reviewer can compare intent vs. implementation, and explain what you changed and why.

**Reject with rationale** — the suggestion is subjective, would reduce clarity, conflicts with established codebase conventions, introduces unnecessary complexity, or is factually incorrect. Do NOT make the change.

### 2.3 Scope guard
Do not make changes beyond what is suggested in the thread. If you notice an unrelated issue, or if a suggestion is valid but out of scope for this PR, create a follow-up GitHub issue capturing the observation and link it in your reply. Do not fix it in this pass.

### 2.4 Verification
For every change made, confirm the edit doesn't break surrounding code. If the change is non-trivial, add or update tests to cover the new behavior.

### 2.5 Documentation
If an accepted suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, add a clarifying inline comment near the changed code. For broader documentation updates, note them in your reply but do not implement them in this pass.

### 2.6 Reply to every comment
Each comment must receive a reply in one of these formats:

- **Implemented**: Brief description of what changed and why.
- **Partially implemented**: What was changed, what was modified from the original suggestion, and why.
- **No changes made**: Specific technical reasoning for why the existing code is correct or preferable.
- **Out of scope — follow-up issue created**: The suggestion is valid but falls outside the scope of this PR. Link to the newly created issue (e.g., `Tracked in #123`).

---

## Phase 3: Re-verify PR checks (run once after all suggestions are processed)

Check the CI/PR checks one more time.

- If any checks are failing, fix them. No exceptions — same rule as Phase 1.
- Continue iterating until all checks pass.

---

**Bias toward preserving working code. The burden of proof is on the suggestion to demonstrate a clear improvement, not on the existing code to justify itself.**
```

---

## What the Final Comment Looks Like

After pasting, the full comment in the GitHub text box should read as one continuous block:

```
@copilot apply changes based on the comments in [this thread](<actual-link>), following the full process described below.

---

## Phase 1: Fix ALL failing PR checks (run once before evaluating suggestions)
...
```

The auto-generated line flows directly into `, following the full process described below.` — forming one complete sentence.

---

## **Implement suggestion** or **Implement all suggestions** Button Image Examples

> Click a thumbnail to expand. Click again to collapse.

<details>
<summary>
<img width="400" alt="Implement suggestion button example — shown when a Copilot review has a single suggestion" src="https://github.com/user-attachments/assets/545f27d0-1a65-4c33-855a-8f71783c1b27" />
</summary>

<img alt="Implement suggestion button — full size" src="https://github.com/user-attachments/assets/545f27d0-1a65-4c33-855a-8f71783c1b27" />

</details>

<details>
<summary>
<img width="400" alt="Implement all suggestions button example — shown when a Copilot review has multiple suggestions" src="https://github.com/user-attachments/assets/4dda3f0a-3979-48c6-8cfa-6743c07672df" />
</summary>

<img alt="Implement all suggestions button — full size" src="https://github.com/user-attachments/assets/4dda3f0a-3979-48c6-8cfa-6743c07672df" />

</details>

---

## What Changed from the Default

| Default behavior | Customized behavior |
|-----------------|---------------------|
| Copilot applies all suggestions without evaluation | Each suggestion is individually evaluated against three categories |
| No pre-work on failing checks | ALL failing PR checks are fixed first — regardless of origin (Phase 1) |
| No conflict detection between suggestions | Cross-suggestion conflicts are flagged before implementation |
| No scope boundary | Changes are limited to what was suggested — no tangents |
| No tracking of valid but out-of-scope suggestions | Valid out-of-scope observations get a follow-up issue linked in the reply |
| No reply structure | Every comment receives a structured reply with rationale |
| Silent implementation | Documentation gaps are surfaced via inline comments |
| No post-implementation verification | PR checks are re-verified and fixed until all pass (Phase 3) |

---

## Expected Auto-Generated Comment (for change detection)

As of February 2026, clicking **Implement suggestion** or **Implement all suggestions** produces exactly:

```
@copilot apply changes based on the comments in [this thread](<review-url>)
```

If GitHub changes this auto-generated text, update the instructions above accordingly. The template assumes it can append `, following the full process described below.` directly to the end of that line.

---

## Related

- [`/agdt.apply-pr-suggestions.initiate`](https://github.com/ayaiayorg/agentic-devtools/blob/main/docs/copilot-commands.md) — the CLI/agent equivalent for applying PR review suggestions programmatically
- [Handling Suppressed Copilot Review Comments](Handling-Suppressed-Copilot-Review-Comments) — for when Copilot suppresses suggestions due to low confidence
- [Fixing Failing PR Checks with Copilot](Fixing-Failing-PR-Checks-with-Copilot) — for when you just need Copilot to fix failing checks without any review suggestions