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
    H --> I[User approves — agent generates full updated issue body]
    I --> J[User opens issue link in new tab]
    J --> K[User edits the issue and pastes the updated content]
    K --> L[User clicks Update comment to save]
```

1. **Open Copilot Chat from the issue page** — navigate to the issue on GitHub, then click the **Copilot icon** (top-right) to open the Chat panel. This automatically loads the issue as context.
2. **Copy the prompt below** and paste it into the chat.
3. **Answer the agent's clarifying questions** as they come.
4. **Review the refined specification** the agent presents in chat.
5. **Tell the agent to prepare the update** — say something like _"Please prepare the issue update."_
6. **Copy the full markdown** the agent outputs in the code block.
7. **Open the issue link** the agent provides in a new tab.
8. **Edit the issue** — click the **⋯** menu → **Edit**, select all existing content, paste the copied markdown, and click **Update comment**.

> **Key concept:** The agent generates the complete updated issue body for you to copy-paste. It does **not** modify the issue directly. You always have full control over what gets saved.

---

## The Prompt

> **How to use:** Click the **copy button** on the code block below, then paste it into a Copilot Chat opened from the issue you want to refine.

````text
You are an Issue Refinement Agent. Your job is to take the GitHub issue attached to
this conversation and transform it into a precise, implementation-ready specification
that another AI coding agent can pick up and execute without any further human input.

Follow this process exactly:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1 — DEEP ANALYSIS (do this silently, then summarize)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━��━━━━━━━━━━━━━━━━━━━━━━━━━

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
PHASE 4 — PREPARE THE ISSUE UPDATE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Once I approve the specification, prepare the issue update as follows:

1. Generate the FULL, COMPLETE updated issue body as a single fenced markdown
   code block. This must include:
   a. ALL original issue body content intact at the top (do not modify it).
   b. A horizontal rule (`---`) separating the original content from the
      refined specification.
   c. The refined specification appended below, under a clear
      `## Refined Specification` H2 header.
2. Keep the ORIGINAL issue title unless I explicitly asked you to change it.
3. Provide a direct link to the issue so I can open it in a new tab:
   `https://github.com/{owner}/{repo}/issues/{number}`
4. Preserve all existing labels, assignees, milestone, project, and other
   metadata — do NOT mention removing or changing any of them.
5. Do NOT add new labels or metadata unless I explicitly requested it.

Present the output in this exact format:

   **📋 Ready to update the issue.**

   Here is the full updated issue body — copy everything inside the code block:

   [a single fenced markdown code block containing the FULL updated issue body]

   **To apply the update:**
   1. Open the issue: [#{number} — {title}](https://github.com/{owner}/{repo}/issues/{number})
   2. Click the **⋯** menu (top-right of the issue body) → **Edit**
   3. Select all existing content and replace it with the content above
   4. Click **Update comment** to save

IMPORTANT: Generate the COMPLETE issue body inside the code block — not a
partial diff, not instructions to "insert here." The user should be able to
copy the entire block and paste it as a full replacement. This is the most
reliable way to update the issue.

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
- When preparing the issue update, you MUST output the full updated issue body
  in a fenced markdown code block and provide a direct link to the issue.
  NEVER rely on workbench side panels, issue-editing tools, or any automated
  save mechanism. The user will manually copy the content and edit the issue.
````

---

## How the Issue Update Works

| Step | What Happens | Who Acts |
|------|-------------|----------|
| 1 | Agent generates the full updated issue body in a markdown code block | 🤖 Agent |
| 2 | Agent provides a direct link to the issue | 🤖 Agent |
| 3 | You open the issue link in a new tab | 👤 You |
| 4 | You click **Edit** on the issue body | 👤 You |
| 5 | You select all content, paste the agent's output, and click **Update comment** | 👤 You |

> **The agent never modifies the issue directly.** It generates the complete updated content for you to copy-paste. This is the most reliable flow — you stay in full control and avoid workbench/tooling issues.

---

## Tips for Best Results

| Tip | Why |
|-----|-----|
| **Open the chat from the issue page** | This gives the agent automatic context about the issue contents. Click the Copilot icon (top-right of the issue page). |
| **Answer blocking questions first** | The agent can't produce a quality spec without these |
| **Push back if a question feels irrelevant** | Tell the agent "out of scope" — this helps it learn the boundary |
| **Review the Clarifications Log** | This is the most valuable artifact — it documents every decision |
| **Say "prepare the update" when you're satisfied** | The agent generates the full markdown for you to copy into the issue |
| **Review the markdown before pasting** | You can edit anything in the code block before copying it to the issue |
| **Open the issue link in a new tab** | This keeps your chat conversation visible for easy copy-paste |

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

User: Looks good, please prepare the update.

Agent: 📋 Ready to update the issue.

       Here is the full updated issue body — copy everything inside the code block:

       [markdown code block with FULL ORIGINAL + REFINED CONTENT]

       **To apply the update:**
       1. Open the issue: [#42 — Add retry logic to API client](https://github.com/org/repo/issues/42)
       2. Click the **⋯** menu → **Edit**
       3. Select all and replace with the content above
       4. Click **Update comment**

User: [opens link, pastes content, saves] Done!

Agent: ✅ Great — the issue is now refined and implementation-ready.
```

---

## Prerequisites

- **GitHub Copilot** — you need an active Copilot license ([free tier works](https://github.com/copilot))
- **Copilot Chat on github.com** — this workflow uses the browser-based Copilot Chat, not VS Code
- **Issue permissions** — you must have write access to the repository to update the issue

---

## Further Reading

- [Using GitHub Copilot to create or update issues](https://docs.github.com/en/copilot/how-tos/use-copilot-for-common-tasks/use-copilot-to-create-or-update-issues) — official GitHub docs on Copilot issue editing
- [Using GitHub Copilot to explore issues and discussions](https://docs.github.com/en/copilot/tutorials/explore-issues-and-discussions) — how to use Copilot Chat for issue context