# Customizing Copilot Apply Changes Comment

After [Copilot Pull Request Review](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review) generates suggestions, you can click the **Implement All Suggestions** button, which generates a comment like this:

```
@copilot apply changes based on the comments in this thread
```

We prefer to replace that default comment with a more rigorous evaluation prompt. Copy the complete template below, keeping the thread link that GitHub auto-generates.

---

## The Customized Comment (ready to copy)

> **Usage:** Copy everything below. The `[this thread](...)` link is a placeholder — keep the actual link GitHub inserts when you click **Implement All Suggestions**.

```
@copilot For each comment in [this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789), follow this evaluation process:

## 1. Understand before acting
Read the surrounding code context thoroughly before evaluating any suggestion. Understand the author's intent, the module's conventions, and how the code fits into the broader architecture.

## 2. Per-comment evaluation
Before implementing any individual change, check whether it conflicts with or duplicates another suggestion in the thread. Flag any conflicts in your replies.

For each comment, determine which category applies:

**Accept and implement** — the suggestion fixes a genuine bug, improves correctness, strengthens type safety, or meaningfully improves readability/maintainability without introducing risk. Make the change.

**Partially accept** — the core observation is valid but the proposed fix is suboptimal or incomplete. Implement an improved version of the suggestion. Quote the original suggestion alongside your version so the reviewer can compare intent vs. implementation, and explain what you changed and why.

**Reject with rationale** — the suggestion is subjective, would reduce clarity, conflicts with established codebase conventions, introduces unnecessary complexity, or is factually incorrect. Do NOT make the change.

## 3. Scope guard
Do not make changes beyond what is suggested in the thread. If you notice an unrelated issue, mention it in a reply but do not fix it.

## 4. Verification
For every change made, confirm the edit doesn't break surrounding code. If the change is non-trivial, add or update tests to cover the new behavior.

## 5. Documentation
If an accepted suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, add a clarifying inline comment near the changed code. For broader documentation updates, note them in your reply but do not implement them in this pass.

## 6. Reply to every comment
Each comment must receive a reply in one of these formats:

- **Implemented**: Brief description of what changed and why.
- **Partially implemented**: What was changed, what was modified from the original suggestion, and why.
- **No changes made**: Specific technical reasoning for why the existing code is correct or preferable.

**Bias toward preserving working code. The burden of proof is on the suggestion to demonstrate a clear improvement, not on the existing code to justify itself.**
```

---

## What Changed from the Default

| Default behavior | Customized behavior |
|-----------------|---------------------|
| Copilot applies all suggestions without evaluation | Each suggestion is individually evaluated against three categories |
| No conflict detection between suggestions | Cross-suggestion conflicts are flagged before implementation |
| No scope boundary | Changes are limited to what was suggested — no tangents |
| No reply structure | Every comment receives a structured reply with rationale |
| Silent implementation | Documentation gaps are surfaced via inline comments |

---

## Related

- [`/agdt.apply-pr-suggestions.initiate`](https://github.com/ayaiayorg/agentic-devtools/blob/main/docs/copilot-commands.md) — the CLI/agent equivalent for applying PR review suggestions programmatically