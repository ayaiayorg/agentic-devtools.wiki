# Fixing Failing PR Checks with Copilot

When your PR has failing CI checks and you just need Copilot to fix them — no review suggestions to process, no suppressed comments to surface — use this prompt.

> **See also:**
> - [Customizing Copilot Apply Changes Comment](Customizing-Copilot-Apply-Changes-Comment) — for applying review suggestions with check-fixing built in
> - [Handling Suppressed Copilot Review Comments](Handling-Suppressed-Copilot-Review-Comments) — for surfacing low-confidence suggestions with check-fixing built in

---

## When to Use This

- One or more PR checks (build, lint, test, type-check, etc.) are failing
- You want Copilot to diagnose and fix them without manual log-reading
- There are no pending review suggestions to evaluate — you just need a green build

---

## How to Trigger It

Post the prompt below as a new comment on the PR. No quote-reply or thread link needed.

---

## The Prompt (ready to copy)

```
@copilot One or more CI/PR checks on this pull request are failing. Diagnose and fix ALL of them following the process below.

**CRITICAL: Fix EVERY failing check. It does not matter whether the failure was introduced by this PR, by a previous commit on main, or by anyone else. Failing checks block merge. All of them must be fixed. DO NOT skip a fix because you determined it is "pre-existing" or "not attributable to this PR." If it is red, fix it.**

---

## 1. Identify all failing checks
List every CI/PR check that is currently failing on this pull request. For each one, note the check name, the failure type (build error, lint violation, test failure, type error, etc.), and the relevant log output.

## 2. Diagnose root causes
For each failing check, trace the failure back to its root cause. Do not guess — read the actual error messages, stack traces, and log output.

- If multiple failures share the same root cause, group them together.
- If failures are independent, diagnose each one separately.
- Do NOT waste time determining whether the failure was introduced by this PR or not. That is irrelevant. Every red check must turn green.

## 3. Fix each failure
For each root cause, apply the correct fix:

- Do not apply superficial workarounds (e.g., disabling a lint rule, skipping a test, adding `# type: ignore`, catching and silencing exceptions). Fix the actual problem.
- If a fix requires changing test expectations, verify that the new expectations are correct — do not just make the test match the current (possibly broken) behavior.
- If a fix is ambiguous or involves an architectural decision, describe the options and your recommendation, then implement the least risky option. Note the decision in your reply so the author can review it.
- Keep fixes minimal and focused. Do not refactor or improve code beyond what is needed to make the check pass.
- If files that need fixing are not part of this PR's diff, fix them anyway. Failing checks must be resolved regardless of which files are involved.

## 4. Verify the fixes
After applying all fixes, confirm that:

- Each previously failing check should now pass based on your changes.
- Your fixes do not break any previously passing code.
- If the fix is non-trivial, add or update tests to cover the new behavior.

## 5. Iterate if necessary
If fixing one failure reveals or causes another, fix that too. Continue until all checks are addressed.

## 6. Summarize what was fixed
Provide a summary in this format:

### Fixes applied
| Check | Root cause | Fix | Files changed |
|-------|-----------|-----|---------------|
| (check name) | (brief root cause) | (what you did) | (list of files) |

### Decisions for author review
- Any ambiguous fixes where you chose between options — describe what you chose and why

### Notes
- Any flaky or intermittent failures that may need a re-run rather than a code fix
```

---

## Tips

- **Multiple failing checks with different root causes?** Copilot will group and address them. You don't need to run this prompt once per check.
- **Flaky tests?** If a failure is intermittent and not reproducible from the code, Copilot will flag it in the summary. You may just need to re-run the check.
- **Checks still failing after Copilot's fixes?** Post the prompt again — Copilot will see the updated failure logs from the new commit and iterate.
- **Failures in files not in this PR?** That's expected and handled. The prompt explicitly tells Copilot to fix files outside the PR diff if needed.

---

## Related

- [Customizing Copilot Apply Changes Comment](Customizing-Copilot-Apply-Changes-Comment) — for the standard review suggestion flow (includes check-fixing in Phase 1 and Phase 3)
- [Handling Suppressed Copilot Review Comments](Handling-Suppressed-Copilot-Review-Comments) — for surfacing suppressed suggestions (includes check-fixing in Phase 1 and Phase 3)