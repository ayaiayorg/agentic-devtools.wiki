# Analyzing Completed Parent Issues

## Purpose

This wiki page describes how to use GitHub Copilot to verify that all sub-issues of a parent issue have been fully implemented in code, and to generate new sub-issues for any remaining gaps.

## Prerequisites

- The parent issue must have a list of sub-issues in its body (e.g., a table or checklist)
- You should open the Copilot chat **from the parent issue page** so Copilot has the issue context automatically

## How to Start

1. Navigate to the **parent issue** on GitHub (e.g., `#695`)
2. Open **Copilot Chat** from the issue page (this gives Copilot the issue context)
3. Copy and paste the prompt below into the chat

## Prompt

```text
All of the sub-issues from this issue have been completed. Can you review the issue and verify that everything is truly done by analyzing the relevant code in the repository?

For each sub-issue listed in the parent issue body:
1. Search the codebase for the implementation described by that sub-issue
2. Verify the code exists, is complete, and matches the acceptance criteria
3. Check that documentation and tests are in place where required

If anything isn't yet complete or has gaps, draft new sub-issues for me in the workbench sidebar so I can review the content and click the create button.

If the workbench sidebar drafts aren't working, generate pre-filled GitHub issue creation links as a fallback so I can click them to open the "New Issue" form with the title and body pre-populated. Each link should include a "Parent issue: #<this issue number>" reference in the body.

For each sub-issue (whether complete or not), provide:
- Sub-issue number and title
- Status: ✅ Complete, ⚠️ Partially Complete, or ❌ Not Implemented
- Evidence: which files/modules prove completion (or what's missing)

Summarize your findings in a table at the end.
```

## What to Expect

### Step 1: Code Analysis

Copilot will search the repository for implementations matching each sub-issue's description. It will check for:

- Source files and modules described in the sub-issue
- Test coverage for new functionality
- Documentation updates (README, instructions, glossary, etc.)
- CLI entry points and command registrations
- Schema definitions and data models

### Step 2: Gap Identification

For each sub-issue, Copilot will report one of:

| Status | Meaning |
|--------|---------|
| ✅ Complete | Code, tests, and docs all match the sub-issue acceptance criteria |
| ⚠️ Partially Complete | Some parts implemented but gaps remain |
| ❌ Not Implemented | No matching implementation found in the codebase |

### Step 3: New Sub-Issue Generation

If gaps are found, Copilot will attempt to create draft issues using the **workbench sidebar** (preferred). You'll see them appear in the sidebar panel where you can review the title and description, then click **Create** to submit them.

> **⚠️ Fallback:** If the workbench sidebar drafts don't render (this can happen depending on your environment), ask Copilot to generate **pre-filled GitHub issue creation links** instead. These are standard `https://github.com/<owner>/<repo>/issues/new?title=...&body=...` URLs that open the "New Issue" form with everything pre-populated. Example follow-up prompt:
>
> ```text
> The sidebar drafts aren't showing up. Can you generate clickable links
> to create the sub-issues instead?
> ```

## Tips

- **Be specific about what "done" means.** If your parent issue has acceptance criteria, Copilot will use them. If not, it will infer completeness from the sub-issue titles and descriptions.
- **Large parent issues may need multiple passes.** If there are 10+ sub-issues, Copilot may need to analyze them in batches. You can ask it to focus on a specific phase (e.g., "Just check Phase D and E sub-issues").
- **Ask for code references.** If you want the new sub-issues to include specific file paths and line numbers for context, mention it in your prompt:
  ```text
  Please include relevant code references (file paths and line numbers)
  in each new sub-issue.
  ```
- **Link back to the parent.** The generated sub-issues (whether via sidebar or links) should include a `Parent issue: #NNN` reference. If they don't, ask Copilot to add it.

## Example Workflow

```text
1. Open parent issue #695 on GitHub
2. Open Copilot Chat from the issue
3. Paste the prompt above
4. Copilot analyzes code → reports 10/12 sub-issues complete
5. Copilot drafts 4 new sub-issues in sidebar (or generates links)
6. You review and click "Create" on each
7. New sub-issues are linked to the parent issue
8. Assign and prioritize the new sub-issues
```