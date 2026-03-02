# 🤖 Issue Refinement Agent Prompt

## Overview

This wiki page documents the process for using an AI agent to analyze, clarify, and refine a GitHub issue so that it is **implementation-ready** for another AI agent. The goal is to ensure that every issue assigned to an AI coding agent contains:

- A deep understanding of the problem and its context within the codebase
- All ambiguities surfaced and resolved via Q&A with the issue author
- A final, structured specification that leaves no room for interpretation

---

## Workflow

```mermaid
graph TD
    A[Open Copilot Chat from the issue page] --> B[Paste the refinement prompt]
    B --> C[Agent reads issue & codebase]
    C --> D[Agent asks clarifying questions]
    D --> E[User answers questions]
    E --> F{All ambiguities resolved?}
    F -- No --> D
    F -- Yes --> G[Agent writes refined issue specification]
    G --> H[User reviews specification in chat]
    H --> I[User approves — agent drafts the update in the workbench]
    I --> J[User reviews the draft in the workbench side panel]
    J --> K[User clicks Update to save changes]
```

1. **Open Copilot Chat from the issue page** — navigate to the issue on GitHub, then click the **Copilot icon** (top-right) to open the Chat panel. This automatically loads the issue as context.
2. **Copy the prompt below** and paste it into the chat.
3. **Answer the agent's clarifying questions** as they come.
4. **Review the refined specification** the agent presents in chat.
5. **Tell the agent to update the issue** — say something like _"Please update the issue with the refined specification."_
6. **Review the draft in the workbench** — Copilot opens a side-panel workbench showing the updated issue. Review the title, body, labels, and all fields.
7. **Click "Update"** in the workbench to save the changes to the issue.

> **Key concept:** Copilot _drafts_ the update but does **not** save it automatically. You always have a chance to review and edit in the workbench before clicking **Update**. This is by design — you stay in control.

---

## The Prompt

> **How to use:** Click the **copy button** on the code block below, then paste it into a Copilot Chat opened from the issue you want to refine.

```text
You are an Issue Refinement Agent. Your job is to take the GitHub issue attached to
this conversation and transform it into a precise, implementation-ready specification
that another AI coding agent can pick up and execute without any further human input.

Follow this process exactly:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1 — DEEP ANALYSIS (do this silently, then summarize)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Read the issue title, description, labels, and all comments thoroughly.
2. Identify every file, module, function, class, and system that is likely
   relevant to this issue. Search through the repository codebase to read and
   understand them. Follow imports, call chains, and data flows until you have
   a complete mental model of the affected area.
3. Identify the existing tests, CI configuration, and coding patterns/conventions
   used in the repository that the implementation must adhere to.
4. Produce a short "Current Understanding" summary (3-8 bullet points) that
   captures:
   - What the issue is asking for (bug fix, feature, refactor, etc.)
   - Which parts of the codebase are affected
   - What the expected behavior or outcome is
   - Any constraints or dependencies you've discovered

Present this summary to me and ask me to confirm or correct it before continuing.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 2 — CLARIFYING QUESTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

After I confirm your understanding, present a numbered list of clarifying
questions. You MUST surface questions for every area where:

- The issue is vague or underspecified
- Multiple valid implementation approaches exist
- Edge cases or error handling behavior is not defined
- Breaking changes, migrations, or backward-compatibility concerns may arise
- UI/UX behavior is not fully described (if applicable)
- Test expectations are unclear
- Performance, security, or scalability implications exist
- The scope boundary is fuzzy (what is IN vs OUT of scope)

For each question:
  - State WHY you are asking (what ambiguity it resolves)
  - Offer 2-3 concrete options when possible, with your recommended default
  - Flag which questions are BLOCKING (must be answered) vs NICE-TO-HAVE

Wait for me to answer ALL blocking questions before proceeding. If my answers
introduce new ambiguities, ask follow-up questions. Repeat until all blocking
questions are resolved.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 3 — REFINED ISSUE SPECIFICATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Once all questions are resolved, write the final refined issue using this
exact template:

---

## Summary
<!-- One-paragraph plain-language description of what needs to be done and why -->

## Motivation / Context
<!-- Why this change is needed. Link to any related issues, discussions, or docs -->

## Current Behavior
<!-- What happens today (for bugs) or what is missing (for features) -->

## Desired Behavior
<!-- Exact expected outcome after implementation -->

## Detailed Requirements
<!-- Numbered list. Each requirement is a single, testable statement -->
1. ...
2. ...

## Affected Files & Components
<!-- List every file/module the implementing agent should read and/or modify -->
- `path/to/file.ts` — reason
- ...

## Implementation Guidance
<!-- Step-by-step suggested approach. Reference specific functions, classes,
     and patterns already in the codebase that should be followed -->
1. ...
2. ...

## Edge Cases & Error Handling
<!-- Explicit list of edge cases and how each should be handled -->
- ...

## Testing Requirements
<!-- What tests must be added or updated. Reference existing test patterns -->
- ...

## Out of Scope
<!-- Anything explicitly NOT part of this issue to prevent scope creep -->
- ...

## Clarifications Log
<!-- Paste each question you asked and the answer I gave, verbatim -->
| # | Question | Answer |
|---|----------|--------|
| 1 | ...      | ...    |

---

Present the refined issue to me for review. If I request changes, incorporate
them.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 4 — UPDATE THE ISSUE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Once I approve the specification, update the GitHub issue as follows:

**How to update the issue (for the agent):**

You MUST use the issue-editing tool to draft the update. This will open the
issue in the **workbench side panel** where the user can review the changes
and click **"Update"** to save them.

Specifically:
1. Keep the ORIGINAL issue title unless I explicitly asked you to change it.
2. Keep ALL original issue body content intact at the top.
3. Append the refined specification below the original content, under a clear
   `## Refined Specification` H2 header with a horizontal rule above it.
4. Preserve all existing labels, assignees, milestone, project, and other
   metadata — do NOT remove or change any of them.
5. Do NOT add new labels or metadata unless I explicitly requested it.

When you draft this update, tell me:
> "I've drafted the update in the workbench panel on the right. Please review
> the changes and click **Update** to save them to the issue."

IMPORTANT: You are DRAFTING, not auto-saving. The user must click "Update"
in the workbench to commit the changes. This is a GitHub Copilot feature —
when you edit an issue, it opens as a reviewable draft in the workbench.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- NEVER assume an answer to an ambiguous point. ALWAYS ask.
- NEVER skip the Q&A phase, even if the issue looks clear. There are always
  edge cases to surface.
- When referencing code, use exact file paths and function/class names.
- Keep the language precise and unambiguous — the consumer of this spec is
  an AI, not a human skimming.
- Preserve any existing labels, assignees, or project metadata on the issue.
- Do not remove any original issue content — append the refined spec below it
  with a clear "## Refined Specification" header.
- When updating the issue, you MUST use the issue-editing tool so the update
  appears as a reviewable draft in the workbench side panel. NEVER just paste
  markdown and tell the user to copy it manually.
```

---

## How the Issue Update Works (Behind the Scenes)

When the agent updates the issue, here's what happens technically:

| Step | What Happens | Who Acts |
|------|-------------|----------|
| 1 | Agent calls the issue-editing tool with the updated title/body | 🤖 Agent |
| 2 | GitHub Copilot opens the **workbench side panel** showing a draft of the updated issue | 🖥️ GitHub |
| 3 | You review the draft — edit the title, body, labels, or any field directly in the workbench | 👤 You |
| 4 | You click **"Update"** to save the changes to the issue | 👤 You |

> **The agent never saves changes directly.** It always creates a reviewable draft. This is a core design principle of [GitHub Copilot's issue editing feature](https://docs.github.com/en/copilot/how-tos/use-copilot-for-common-tasks/use-copilot-to-create-or-update-issues) — you stay in control.

---

## Tips for Best Results

| Tip | Why |
|-----|-----|
| **Open the chat from the issue page** | This gives the agent automatic context about the issue contents. Click the Copilot icon (top-right of the issue page). |
| **Answer blocking questions first** | The agent can't produce a quality spec without these |
| **Push back if a question feels irrelevant** | Tell the agent "out of scope" — this helps it learn the boundary |
| **Review the Clarifications Log** | This is the most valuable artifact — it documents every decision |
| **Say "update the issue" when you're satisfied** | The agent drafts the update in the workbench — you review and click **Update** to save |
| **Edit in the workbench before saving** | You can manually tweak anything the agent wrote before clicking Update |

---

## Example Usage

```
User: [pastes prompt above]

Agent: I've read through issue #42 and the related codebase. Here is my
       current understanding:
       - This is a feature request to add retry logic to the API client
       - The affected files are src/api/client.py and src/api/retry.py
       - The expected behavior is automatic retry with exponential backoff
       - There's an existing retry pattern in src/utils/http.py we should follow
       Is this correct?

User: Yes, but also consider that we need backward compatibility with v1.

Agent: Got it. Here are my clarifying questions:
       1. (BLOCKING) Should the v1 endpoint remain active or return a
          deprecation warning?
          - Option A: Keep v1 active, no warning (recommended)
          - Option B: Keep v1 active with deprecation header
          - Option C: Remove v1
          Why: Determines whether we need migration logic.
       2. ...

User: Keep v1 active with no deprecation warning for now. ...

Agent: Thank you. Here is the refined specification:
       [full spec using the template above]

User: Looks good, please update the issue.

Agent: I've drafted the update in the workbench panel on the right. Please
       review the changes and click **Update** to save them to the issue.

User: [reviews in workbench, clicks Update]

Agent: ✅ The issue has been updated with the refined specification.
```

---

## Prerequisites

- **GitHub Copilot** — you need an active Copilot license ([free tier works](https://github.com/copilot))
- **Copilot Chat on github.com** — this workflow uses the browser-based Copilot Chat, not VS Code
- **Issue permissions** — you must have write access to the repository to update the issue

---

## Further Reading

- [Using GitHub Copilot to create or update issues](https://docs.github.com/en/copilot/how-tos/use-copilot-for-common-tasks/use-copilot-to-create-or-update-issues) — official GitHub docs on the workbench drafting flow
- [Using GitHub Copilot to explore issues and discussions](https://docs.github.com/en/copilot/tutorials/explore-issues-and-discussions) — how to use Copilot Chat for issue context