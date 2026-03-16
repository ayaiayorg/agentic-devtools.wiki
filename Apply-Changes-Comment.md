# Customizing Copilot Apply Changes Comment

After [Copilot Pull Request Review](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review) generates suggestions, you can click the **Implement suggestion** or **Implement all suggestions** button (depending on whether there is one or multiple suggestions — see [image examples below](#implement-suggestion-or-implement-all-suggestions-button-image-examples)), which generates a comment like this:

```
@copilot apply changes based on the comments in [this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789)
```

We prefer to replace that default comment with a more rigorous, yet efficient evaluation prompt. The steps below explain how.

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

```text
, following the full process described below.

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
For every change made, confirm the edit doesn't break surrounding code. Add or update tests to cover the new behavior. Ensure all newly added and modified code has 100% test coverage. **Run only the tests relevant to your changes.** Do not run the full test suite.

### 2.5 Documentation
If an accepted suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, add a clarifying inline comment near the changed code. For broader documentation updates, note them in your reply but do not implement them in this pass.

### 2.6 Reply to every comment
Each comment must receive a reply in one of these formats:

- **Implemented**: Brief description of what changed and why.
- **Partially implemented**: What was changed, what was modified from the original suggestion, and why.
- **No changes made**: Specific technical reasoning for why the existing code is correct or preferable.
- **Out of scope — follow-up issue created**: The suggestion is valid but falls outside the scope of this PR. Link to the newly created issue (e.g., `Tracked in #123`).

---

## Phase 3: Verify relevant changes and push

- Run targeted tests for the files you modified (using `agdt-test-file` or `agdt-test-pattern`).
- Ensure all targeted tests pass and your modified code maintains 100% coverage.
- **Do NOT run the full test suite.** Let the automated CI/PR checks handle the full suite validation after you push.
- Once your targeted tests pass, push your changes.

---

**Bias toward preserving working code. The burden of proof is on the suggestion to demonstrate a clear improvement, not on the existing code to justify itself.**
```

---

## What the Final Comment Looks Like

After pasting, the full comment in the GitHub text box should read as one continuous block:

```text
@copilot apply changes based on the comments in [this thread](<actual-link>), following the full process described below.

---

## Phase 1: Fix existing CI failures (targeted approach)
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
| No pre-work on failing checks | Existing failing PR checks are fixed based on CI logs (Phase 1) |
| Inefficient full-suite testing | AI explicitly targets only relevant tests (`agdt-test-file` / `agdt-test-pattern`) and enforces 100% coverage on modified code to save time |
| No conflict detection between suggestions | Cross-suggestion conflicts are flagged before implementation |
| No scope boundary | Changes are limited to what was suggested — no tangents |
| No tracking of valid but out-of-scope suggestions | Valid out-of-scope observations get a follow-up issue linked in the reply |
| No reply structure | Every comment receives a structured reply with rationale |
| Silent implementation | Documentation gaps are surfaced via inline comments |
| No post-implementation verification | Target tests and coverage are verified locally, leaving full-suite runs to CI (Phase 3) |

---

## Expected Auto-Generated Comment (for change detection)

As of February 2026, clicking **Implement suggestion** or **Implement all suggestions** produces exactly:

```text
@copilot apply changes based on the comments in [this thread](<review-url>)
```

If GitHub changes this auto-generated text, update the instructions above accordingly. The template assumes it can append `, following the full process described below.` directly to the end of that line.

---

## Related

- [`/agdt.apply-pr-suggestions.initiate`](https://github.com/ayaiayorg/agentic-devtools/blob/main/docs/copilot-commands.md) — the CLI/agent equivalent for applying PR review suggestions programmatically
- [Handling Suppressed Copilot Review Comments](Handling-Suppressed-Copilot-Review-Comments) — for when Copilot suppresses suggestions due to low confidence
- [Fixing Failing PR Checks with Copilot](Fixing-Failing-PR-Checks-with-Copilot) — for when you just need Copilot to fix failing checks without any review suggestions