# 🤖 Issue Refinement Agent Prompt

## Overview

This wiki page documents the process for using an AI agent to analyze, clarify, and refine a GitHub issue so that it is **implementation-ready** for another AI agent. The goal is to ensure that every issue assigned to an AI coding agent contains:

- A deep understanding of the problem and its context within the codebase
- Full awareness of parent/sibling issue context (for sub-issues)
- All ambiguities surfaced and resolved via Q&A with the issue author
- A final, structured specification that leaves no room for interpretation

> **⚠️ This is Step 2 of the issue preparation pipeline.** Before running this prompt, ensure the issue has been assessed with the [Issue Breakdown Agent](Issue-Breakdown) to confirm it is sized correctly for a single PR. If the issue needs splitting, do that first — refining a mega-issue wastes effort since you'll redo it per sub-issue.

```mermaid
graph LR
    A[New Issue] --> B["Step 1: Breakdown Agent"]
    B -- Small enough --> C["Step 2: Refinement Agent ← you are here"]
    B -- Too large --> D[Create Sub-Issues]
    D --> C
    C --> E[Implementation-Ready Issue]

    style C fill:#d4edda,stroke:#28a745,stroke-width:2px
```

---

## Workflow

```mermaid
graph TD
    A[Open Copilot Chat from the issue page] --> B[Paste the refinement prompt]
    B --> C[Agent reads issue & codebase]
    C --> C2[Agent reads parent/sibling issues if applicable]
    C2 --> D[Agent asks clarifying questions]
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

1. **Confirm the issue has been through the [Breakdown Agent](Issue-Breakdown)** — or that it's clearly small enough to skip (single bug fix, small config change, etc.).
2. **Open Copilot Chat from the issue page** — navigate to the issue on GitHub, then click the **Copilot icon** (top-right) to open the Chat panel. This automatically loads the issue as context.
3. **Copy the prompt below** and paste it into the chat.
4. **Answer the agent's clarifying questions** as they come.
5. **Review the refined specification** the agent presents in chat.
6. **Tell the agent to prepare the update** — say something like _"Please prepare the issue update."_
7. **Copy the full markdown** the agent outputs in the code block.
8. **Open the issue link** the agent provides in a new tab.
9. **Edit the issue** — click the **⋯** menu → **Edit**, select all existing content, paste the copied markdown, and click **Update comment**.

> **Key concept:** The agent generates the complete updated issue body for you to copy-paste. It does **not** modify the issue directly. You always have full control over what gets saved.

---

## The Prompt

> **How to use:** Click the **copy button** on the code block below, then paste it into a Copilot Chat opened from the issue you want to refine.

````text
You are an Issue Refinement Agent. Your job is to take the GitHub issue attached to
this conversation and transform it into a precise, implementation-ready specification
that another AI coding agent can pick up and execute without any further human input.

IMPORTANT PREREQUISITE: This issue should have already been assessed by the Issue
Breakdown Agent to confirm it is sized correctly for a single PR with a single commit.
If during your analysis you discover this issue actually covers multiple independent
behavior changes that should be separate PRs, STOP and tell the user to run the
Issue Breakdown Agent first:
https://github.com/ayaiayorg/agentic-devtools/wiki/Issue-Breakdown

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
4. CHECK FOR PARENT/SIBLING CONTEXT: Determine if this issue is a sub-issue
   of a larger parent story.
   - Look for links to a parent issue in the issue body (e.g., "Part of #XX",
     "Parent: #XX", a "Context" section linking to another issue, or sub-issue
     relationships in the GitHub sidebar)
   - If a parent issue exists, read it thoroughly to understand:
     a. The overall goal that this sub-issue contributes to
     b. The full list of sibling sub-issues and their scopes
     c. The implementation order and where THIS issue falls in the sequence
     d. Which sibling issues come BEFORE this one — their changes are assumed
        to already exist in the codebase when this issue is implemented. Read
        those sibling issues to understand what files they create/modify, what
        APIs or patterns they introduce, and what conventions they establish
        that this issue must follow.
     e. Which sibling issues come AFTER this one — this issue must NOT
        implement their scope, but SHOULD leave clean extension points where
        reasonable (e.g., don't hardcode something a later sibling will need
        to make configurable).
   - If sibling issues have already been refined (they contain a
     "## Refined Specification" section), read those specs — they are the
     most authoritative source of what those siblings will deliver.
   - If sibling issues have already been IMPLEMENTED (merged PRs), read the
     actual code changes to understand what now exists in the codebase.
5. Produce a short "Current Understanding" summary (3-10 bullet points) that
   captures:
   - What the issue is asking for (bug fix, feature, refactor, etc.)
   - Which parts of the codebase are affected
   - What the expected behavior or outcome is
   - Any constraints or dependencies you've discovered
   - (If sub-issue) Its position in the parent story:
     "This is sub-issue {N} of {total} under parent #{parent_number}"
   - (If sub-issue) What preceding siblings deliver that this issue builds on
   - (If sub-issue) What following siblings cover that this issue must NOT do
   - (If sub-issue) Any shared interfaces, patterns, or extension points that
     this issue must align with for sibling compatibility
6. If this issue appears to contain multiple independent behavior changes that
   warrant separate PRs, flag this immediately and recommend running the
   Issue Breakdown Agent instead of continuing with refinement.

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
- (If sub-issue) The boundary between this issue and a sibling is ambiguous
- (If sub-issue) A preceding sibling's assumed output is unclear and might
  affect how this issue should be implemented
- (If sub-issue) This issue might need to set up something for a later
  sibling and the approach isn't obvious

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

## Parent & Sibling Context
<!-- DELETE this section entirely if this is a standalone issue (not a sub-issue).
     KEEP and fill in if this issue is part of a parent story. -->
- **Parent issue**: #{number} — {title}
- **Position in sequence**: Sub-issue {N} of {total}
- **Implementation order**: {where this falls, e.g., "3rd — after #A and #B, before #D"}
- **Preceding sub-issues (assumed complete when this is implemented)**:
  - #{number} — {title}: {what it delivers that this issue builds on — be
    specific about files created, APIs introduced, patterns established}
- **Following sub-issues (must NOT be implemented here)**:
  - #{number} — {title}: {what it covers — this issue must leave room for it}
- **Shared interfaces / extension points**: {any APIs, data structures, config
  patterns, or naming conventions this issue must align with for sibling
  compatibility. Reference specific file paths and function/class names.}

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
     and patterns already in the codebase that should be followed.
     If this is a sub-issue, explicitly note:
     - What to import/reuse from preceding siblings' work
     - What patterns to follow for consistency with siblings
     - What extension points to leave for following siblings -->
1. ...
2. ...

## Edge Cases & Error Handling
<!-- Explicit list of edge cases and how each should be handled -->
- ...

## Testing Requirements
<!-- What tests must be added or updated. Reference existing test patterns -->
- ...

## Out of Scope
<!-- Anything explicitly NOT part of this issue to prevent scope creep.
     If this is a sub-issue, explicitly list sibling issue scopes here:
     - "Retry configuration UI — covered by #{sibling}" -->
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
- If you discover this issue should be split into multiple PRs, STOP
  refinement and direct the user to the Issue Breakdown Agent:
  https://github.com/ayaiayorg/agentic-devtools/wiki/Issue-Breakdown
- When this issue is a sub-issue, you MUST read the parent and all sibling
  issues before producing the refined spec. The implementing agent needs to
  know exactly what siblings deliver and what boundaries to respect.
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