# Finalize & Repair PR Review Comments — Copilot Prompt

Copy the prompt below (click the copy button on the code block) and paste it into your agent session
after `agdt-initiate-pull-request-review-workflow` completes, to verify every agentic-devtools
thread/comment on the PR is in a terminal state and repair any that are not.

## Prompt

```text
Please make sure all agentic-devtools generated PR comments for the current pull request are in a
terminal, correct state, and repair any that are not. Ground truth is
`.agdt/workflows/{identity}/{worktree_key}/reviews/review-state.json` — threads are rendered from
state, so when they drift we re-render and PATCH.

IMPORTANT — authorship / PAT scope:
- agentic-devtools has no bot identity. Every AGDT thread/comment is identified by an HTML marker
  on the first line: `<!-- agdt-review:v1 type:<TYPE> ... -->`.
- Azure DevOps only allows a user to edit comments they authored. Comments are authored by whichever
  user's PAT created them. Therefore: before attempting to PATCH any comment, confirm it was
  authored by the current PAT user. For each thread, compare `comments[0].author.uniqueName` (or
  `author.id`) to the current user (resolve via Azure DevOps `/_apis/connectionData` or the identity
  stored in agentic-devtools state). If it was authored by a different user, DO NOT try to patch it
  — skip it and report it at the end as "not editable by current user: <thread_id>". Only attempt
  repair on AGDT comments authored by the current PAT user.

Step 1 — Fetch and classify all PR threads.
    Run:
        agdt-get-pull-request-threads
        agdt-task-wait
    Read the threads JSON from the background-task output file. For each thread whose
    `comments[0].content` starts with `<!-- agdt-review:v1`, extract the `type:` value and group:
      - `file-summary`       → per-file review threads (one per reviewed file)
      - `overall-summary`    → single overall PR summary thread
      - `activity-log-entry` → individual review-session replies under the activity-log thread
      - anything else        → ignore for this workflow
    Then filter each group to comments authored by the current PAT user (see authorship note above).

Step 2 — Detect non-terminal comments. Terminal statuses are ONLY `approved` and `needs-work`.
    Flag a `file-summary` as incorrect if its body contains any of:
      - `*Status:* ⏳ Unreviewed`
      - `*Status:* 🔃 In Progress`
      - a `### Model Review Progress` table row with `⏳ Awaiting Review` or `🔃 In Progress`
    Flag the `overall-summary` as incorrect if any of:
      - `*Status:*` shows anything other than `✅ Approved` or `📝 Needs Work`
      - a `### ⏳ Unreviewed` or `### 🔃 In Progress` section exists with files under it
      - the `### Review Narrative` body is literally `Awaiting review...` (default placeholder)
      - it lists files that were not part of the current review session (scope check; confirm with
        me before deleting any `FileEntry` from `review-state.json`)
    Flag the newest `activity-log-entry` (the session for the commit just reviewed) as incorrect if
    its header is any of:
      - `### Review Session — 🆕 New Review`
      - `### Review Session — 🔀 New Commit`
      - `### Review Session — 🔄 Resuming`
      - `### Review Session — 🤝 Additional Reviewer`
    The terminal form is `### Review Session — ✅ Completed` with detail text exactly
    `Review session completed successfully.` Do NOT emit any variant like
    `Review completed. All N files reviewed (X approved, Y needs work).` — that string does not
    exist in the codebase.

Step 3 — Repair file summaries and overall summary via batch submit (preferred path).
    Batch is more stable than sequential single-file approvals because Phase 2 PATCHes files in
    parallel and Phase 3 runs a single overall-summary cascade at the end (vs N cascades).
    From `review-state.json`, build a `--reviews` list of every file whose `status` is `unreviewed`
    or `in-progress`. Prefer existing per-file `summary`/`suggestions` from state when present.
    Example:
        agdt-submit-reviews \
          --reviews '[{"file_path":"/src/app/component.ts"},{"file_path":"/src/utils/helper.ts"}]' \
          --outcome approve \
          --summary "LGTM"
        agdt-task-wait
    For needs-work files include explicit entries with `"outcome":"request-changes"` and
    `summary`/`suggestions`. This automatically regenerates file-summary comments, the overall
    summary, `reviewed` checkboxes, and `queue.json`. It does NOT complete the activity-log session
    or populate the overall-summary narrative.

Step 4 — Finalize the activity-log session (gap that `agdt-submit-reviews` does not fix).
    Write this script to `.agdt/scratch/finalize_activity_log.py` (the `.agdt/` tree is gitignored)
    and run it with `python`:
        from agentic_devtools.state import get_pull_request_id
        from agentic_devtools.cli.azure_devops.file_review_commands import _complete_active_session
        pr_id = get_pull_request_id()
        _complete_active_session(pr_id)
    This marks `sessions[-1].status = "completed"` in review-state.json and PATCHes the session's
    activity-log comment to `### Review Session — ✅ Completed` / `Review session completed
    successfully.` via `_update_activity_log_comment_status("✅","Completed",...)`.

Step 5 — Populate the overall-summary narrative if step 2 flagged it (gap #2).
    `state.overallSummary.narrativeSummary` is never set programmatically; it defaults to None and
    renders as `Awaiting review...`. Write a real narrative (scope, key findings, risk, outcome),
    save it, and re-cascade. Script to `.agdt/scratch/fix_narrative.py`:
        import requests
        from agentic_devtools.state import get_pull_request_id
        from agentic_devtools.cli.azure_devops.config import AzureDevOpsConfig
        from agentic_devtools.cli.azure_devops.auth import get_auth_headers, get_pat
        from agentic_devtools.cli.azure_devops.review_state import load_review_state, save_review_state
        from agentic_devtools.cli.azure_devops.review_scaffold import _build_pr_base_url
        from agentic_devtools.cli.azure_devops.status_cascade import (
            cascade_overall_summary_update, execute_cascade,
        )
        pr_id = get_pull_request_id()
        config = AzureDevOpsConfig.from_state()
        rs = load_review_state(pr_id)
        rs.overallSummary.narrativeSummary = "<write a real narrative here>"
        ops = cascade_overall_summary_update(rs, _build_pr_base_url(config, pr_id))
        execute_cascade(ops, requests, get_auth_headers(get_pat()), config, rs.repoId, pr_id)
        save_review_state(rs)

Step 6 — Last-resort direct PATCH (only if steps 3–5 did not converge on a specific comment, and
ONLY for comments authored by the current PAT user).
    For each still-incorrect AGDT comment you own: save its current body to an `.md` file under
    `.agdt/scratch/`, edit it to a terminal/correct form, and PRESERVE the first-line marker
    (`<!-- agdt-review:v1 type:... -->`) exactly. Then run a script that uses the internal helper
    — note `patch_comment` takes integer thread_id/comment_id from review-state.json (not GraphQL
    node IDs) and has built-in 429 retry:
        from pathlib import Path
        import requests as req
        from agentic_devtools.state import get_pull_request_id
        from agentic_devtools.cli.azure_devops.auth import get_auth_headers, get_pat
        from agentic_devtools.cli.azure_devops.config import AzureDevOpsConfig
        from agentic_devtools.cli.azure_devops.helpers import patch_comment
        from agentic_devtools.cli.azure_devops.review_state import load_review_state
        pr_id = get_pull_request_id()
        config = AzureDevOpsConfig.from_state()
        headers = get_auth_headers(get_pat())
        rs = load_review_state(pr_id)
        patch_comment(
            requests_module=req, headers=headers, config=config,
            repo_id=rs.repoId, pull_request_id=pr_id,
            thread_id=<int>, comment_id=<int>,
            new_content=Path(".agdt/scratch/<file>.md").read_text(encoding="utf-8"),
            dry_run=False,
        )
    IDs to use:
      - file summary: `rs.files[<path>].threadId` / `.commentId`
      - overall summary: `rs.overallSummary.threadId` / `.commentId`
      - activity-log entry: `rs.activityLogThreadId` + `rs.sessions[-1].activityLogCommentId`

Step 7 — Verify. Re-run `agdt-get-pull-request-threads` + `agdt-task-wait` and re-check step 2. If
anything still fails, loop back to the narrowest applicable step (summaries → step 3, activity log
→ step 4, narrative → step 5, specific comment → step 6). Stop when ALL of:
  - every `file-summary` you own shows `*Status:* ✅ Approved` or `📝 Needs Work`, and its Model
    Review Progress table has no `⏳ Awaiting Review` / `🔃 In Progress` rows
  - the `overall-summary` shows `✅ Approved` or `📝 Needs Work`, has no `### ⏳ Unreviewed` /
    `### 🔃 In Progress` sections, lists only in-scope files, and its `### Review Narrative` is not
    `Awaiting review...`
  - the newest `activity-log-entry` you own has header `### Review Session — ✅ Completed` and
    detail `Review session completed successfully.`
  - review-state.json: every `files[*].status` ∈ {approved, needs-work};
    `overallSummary.status` ∈ {approved, needs-work}; `sessions[-1].status == "completed"`

At the end, report: (a) what you repaired, (b) any AGDT comments that were non-terminal but NOT
authored by the current PAT user and therefore skipped as "not editable by current user".

Key literal strings to match exactly:
  File summary statuses:   ⏳ Unreviewed · 🔃 In Progress · ✅ Approved · 📝 Needs Work
  Model Review verdicts:   ⏳ Awaiting Review · 🔃 In Progress · ✅ Approved · 📝 Needs Work
  Terminal session header: ### Review Session — ✅ Completed
  Terminal session detail: Review session completed successfully.
  Bad narrative default:   Awaiting review...
  Marker prefix:           <!-- agdt-review:v1

Things that do NOT exist (do not invent them):
  - no bot author — classification is marker-only, editability is PAT-author-based
  - no `agdt-list-review-comments` / `agdt-finalize-review` / `agdt-repair-review` CLI
  - no completion detail of the form `Review completed. All N files reviewed (...)`.
```