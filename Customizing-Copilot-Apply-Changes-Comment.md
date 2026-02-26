After Copilot Pull Request Review Generates Suggestions you can click on the `Implement All Suggestions` button which generates this comment:

@copilot apply changes based on the comments in [this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789)

We prefer to customize the comment like this

BEFORE THREAD LINK ([this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789)):

```
For each comment in 
``` 


AFTER THREAD LINK ([this thread](https://github.com/ayaiayorg/agentic-devtools/pull/012#pullrequestreview-0123456789)):

```
, follow this evaluation process:

## 1. Understand before acting
Read the surrounding code context thoroughly before evaluating any suggestion. Understand the author's intent, the module's conventions, and how the code fits into the broader architecture.

## 2. Per-comment evaluation
For each comment, determine which category applies:

**Accept and implement** — the suggestion fixes a genuine bug, improves correctness, strengthens type safety, or meaningfully improves readability/maintainability without introducing risk. Make the change.

**Partially accept** — the core observation is valid but the proposed fix is suboptimal or incomplete. Implement an improved version of the suggestion and explain what you changed and why.

**Reject with rationale** — the suggestion is subjective, would reduce clarity, conflicts with established codebase conventions, introduces unnecessary complexity, or is factually incorrect. Do NOT make the change.

## 3. Interaction awareness
Before implementing any individual change, consider whether it conflicts with or duplicates another suggestion in the thread. Flag any conflicts in your replies.

## 4. Verification
For every change made, confirm the edit doesn't break surrounding code. Run existing tests if available. If the change is non-trivial, add or update tests.

## 5. Documentation
If an accepted suggestion reveals a pattern that future contributors (human or AI) are likely to get wrong, update the relevant documentation, instructions, or inline comments to prevent recurrence.

## 6. Reply to every comment
Each comment must receive a reply in one of these formats:

- **Implemented**: Brief description of what changed and why.
- **Partially implemented**: What was changed, what was modified from the original suggestion, and why.
- **No changes made**: Specific technical reasoning for why the existing code is correct or preferable.

Bias toward preserving working code. The burden of proof is on the suggestion to demonstrate a clear improvement, not on the existing code to justify itself.
```