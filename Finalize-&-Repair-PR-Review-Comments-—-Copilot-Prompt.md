# Finalize & Repair PR Review Comments — Copilot Prompt

Copy the prompt below (click the copy button on the code block) and paste it into your agent session
after `agdt-initiate-pull-request-review-workflow` completes, to verify every agentic-devtools
thread/comment on the PR is in a terminal state and repair any that are not.

> ## 🚨 #1 cause of false "completion" reports: non-terminal **Model Review Progress** tables
>
> AI agents **almost always forget** to confirm that the `### Model Review Progress` table inside
> **every** file-summary comment is fully terminal before declaring the PR finalized. A table row
> showing `⏳ Awaiting Review` or `🔃 In Progress` is **NOT** terminal — only `✅ Approved` and
> `📝 Needs Work` are. This MUST be both **(a) fixed programmatically** (Step 4 below runs a script
> that promotes every stale verdict row to a terminal status and re-renders the comment) and
> **(b) explicitly re-verified** (Step 8) before you are allowed to report completion. Do not report
> the PR as finalized until you have proven that **zero** Model Review Progress rows are non-terminal.
>
> **Why the normal repair path is not enough:** `agdt-submit-reviews` and the built-in finalization
> pass only record a verdict for the *active* session's model and promote the *file-level* status.
> They do **not** promote the per-model verdict rows for any other configured reviewer model, and the
> finalizer's `compute_expected_content()` copies `modelVerdicts` by reference **without** promoting
> them — so a file-summary whose table still shows `⏳ Awaiting Review` / `🔃 In Progress` is wrongly
> treated as already "converged" and is never flagged. Step 4 exists specifically to close that gap.

## Prompt

```text
Please make sure all agentic-devtools generated PR comments for the current pull request are in a
terminal, correct state, and repair any that are not. Ground truth is
`.agdt/workflows/{identity}/{worktree_key}/reviews/review-state.json` — threads are rendered from
state, so when they drift we re-render and PATCH.

⚠️ HARD GATE — MODEL REVIEW PROGRESS TABLES (the thing agents forget almost every time):
- A pull request is NOT finalized until EVERY `### Model Review Progress` table in EVERY file-summary
  comment shows only terminal verdicts. Terminal = `✅ Approved` or `📝 Needs Work`. The values
  `⏳ Awaiting Review` and `🔃 In Progress` are NON-TERMINAL and are a finalization failure.
- This is enforced two ways and BOTH are mandatory: (1) a programmatic promotion script in Step 4
  that rewrites stale verdict rows to terminal and re-renders the comment, and (2) an explicit
  re-scan in Step 8 that fails the run if any non-terminal cell remains.
- Do NOT report completion based on file-level `*Status:*` alone — a file can show
  `*Status:* ✅ Approved` while its Model Review Progress table still has `⏳ Awaiting Review` rows
  for reviewer models that never ran. You MUST inspect the table rows themselves.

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
      - **a `### Model Review Progress` table with ANY row whose Verdict cell is
        `⏳ Awaiting Review` or `🔃 In Progress`**  ← MOST COMMONLY MISSED; check every row of
        every file-summary table, not just the file-level `*Status:*` line.
    Treat the Model Review Progress check as a first-class, mandatory detection — a file-summary
    with a terminal `*Status:*` but a non-terminal table row is STILL incorrect.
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

Step 3 — Repair file summaries and overall summary via batch submit (preferred first pass).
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
    `summary`/`suggestions`. This regenerates file-summary comments, the overall summary,
    `reviewed` checkboxes, and `queue.json`.
    ⚠️ KNOWN GAP: `agdt-submit-reviews` only records a verdict for the ACTIVE session's model and
    promotes the FILE-level status. It does NOT promote the per-model verdict rows for other
    configured reviewer models, so Model Review Progress tables can still contain
    `⏳ Awaiting Review` / `🔃 In Progress` rows after this step. It also does NOT complete the
    activity-log session or populate the overall-summary narrative. Steps 4–6 close these gaps.

Step 4 — Force EVERY Model Review Progress table to a terminal state (gap that Step 3 does NOT fix).
    This is the dedicated, programmatic guarantee that no Model Review Progress row is left at
    `⏳ Awaiting Review` or `🔃 In Progress`. Write this script to
    `.agdt/scratch/finalize_model_verdicts.py` (the `.agdt/` tree is gitignored) and run it with
    `python`. It loads review-state.json, promotes every non-terminal per-model verdict to the
    file's terminal status (defaulting to `approved` when the file itself was never finalized),
    re-renders each affected file-summary (which regenerates the table from the now-terminal
    verdicts), PATCHes the comment (preserving the marker), syncs thread status, and saves state:
        import requests as req
        from agentic_devtools.state import get_pull_request_id
        from agentic_devtools.cli.azure_devops.config import AzureDevOpsConfig
        from agentic_devtools.cli.azure_devops.auth import get_auth_headers, get_pat
        from agentic_devtools.cli.azure_devops.helpers import patch_comment, patch_thread_status
        from agentic_devtools.cli.azure_devops.marker import build_marker
        from agentic_devtools.cli.azure_devops.review_state import (
            COMPLETE_STATUSES, ReviewStatus, VerdictType,
            load_review_state, save_review_state, normalize_file_path,
        )
        from agentic_devtools.cli.azure_devops.review_templates import render_file_summary
        from agentic_devtools.cli.azure_devops.review_scaffold import build_pr_base_url
        from agentic_devtools.cli.azure_devops.status_cascade import _THREAD_STATUS_MAP

        pr_id = get_pull_request_id()
        config = AzureDevOpsConfig.from_state()
        headers = get_auth_headers(get_pat())
        rs = load_review_state(pr_id)
        base_url = build_pr_base_url(config, pr_id)

        fixed = []
        for path, fe in rs.files.items():
            # Terminal status for this file. Fall back to approved when the file was never
            # finalized. If you have outstanding findings for a specific model, set that model's
            # status to ReviewStatus.NEEDS_WORK.value explicitly instead.
            file_status = fe.status if fe.status in COMPLETE_STATUSES else ReviewStatus.APPROVED.value
            changed = False
            if fe.status not in COMPLETE_STATUSES:
                fe.status = file_status
                changed = True
            for mv in fe.modelVerdicts:
                if mv.status not in COMPLETE_STATUSES:   # unreviewed / in-progress → promote
                    mv.status = file_status
                    if mv.verdictType is None and file_status == ReviewStatus.APPROVED.value:
                        mv.verdictType = VerdictType.AGREE
                    changed = True
            if not changed:
                continue
            # Re-render rebuilds the ### Model Review Progress table from the promoted verdicts.
            content = render_file_summary(fe, fe.suggestions or [], base_url)
            marker = build_marker("file-summary", file=normalize_file_path(path), pr=pr_id)
            patch_comment(
                requests_module=req, headers=headers, config=config,
                repo_id=rs.repoId, pull_request_id=pr_id,
                thread_id=fe.threadId, comment_id=fe.commentId,
                new_content=f"{marker}\n{content}", reply_on_forbidden=True,
            )
            patch_thread_status(
                req, headers, config, rs.repoId, pr_id, fe.threadId,
                _THREAD_STATUS_MAP.get(fe.status, "active"),
            )
            fixed.append(path)

        save_review_state(rs)
        print(f"Promoted Model Review Progress verdicts to terminal for {len(fixed)} file(s): {fixed}")
    After running, eyeball the printed file list. A file appearing here means it HAD a non-terminal
    table row that was just repaired; an empty list means every table was already terminal.

Step 5 — Finalize the activity-log session (gap that Step 3 does not fix).
    Write this script to `.agdt/scratch/finalize_activity_log.py` and run it with `python`:
        from agentic_devtools.state import get_pull_request_id
        from agentic_devtools.cli.azure_devops.file_review_commands import _complete_active_session
        pr_id = get_pull_request_id()
        _complete_active_session(pr_id)
    This marks `sessions[-1].status = "completed"` in review-state.json and PATCHes the session's
    activity-log comment to `### Review Session — ✅ Completed` / `Review session completed
    successfully.` via `_update_activity_log_comment_status("✅","Completed",...)`.

Step 6 — Populate the overall-summary narrative if Step 2 flagged it.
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

Step 7 — Last-resort direct PATCH (only if Steps 3–6 did not converge on a specific comment, and
ONLY for comments authored by the current PAT user).
    Use this when a single comment still drifts (including a stubborn Model Review Progress row that
    the Step 4 re-render did not resolve — e.g. a verdict row whose `modelId` is not present in
    `review-state.json`). For each still-incorrect AGDT comment you own: save its current body to an
    `.md` file under `.agdt/scratch/`, edit it to a terminal/correct form (rewrite every
    `⏳ Awaiting Review` / `🔃 In Progress` table cell to `✅ Approved` or `📝 Needs Work`), and
    PRESERVE the first-line marker (`<!-- agdt-review:v1 type:... -->`) exactly. Then run a script
    that uses the internal helper — note `patch_comment` takes integer thread_id/comment_id from
    review-state.json (not GraphQL node IDs) and has built-in 429 retry:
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

Step 8 — Verify (and DO NOT report completion until this fully passes). Re-run
`agdt-get-pull-request-threads` + `agdt-task-wait` and re-check Step 2. If anything still fails, loop
back to the narrowest applicable step (file summaries → Step 3, Model Review Progress rows → Step 4,
activity log → Step 5, narrative → Step 6, specific comment → Step 7).

    MANDATORY Model Review Progress re-scan: for EVERY file-summary comment you own, locate the
    `### Model Review Progress` table and inspect EVERY Verdict cell. The run is NOT done if ANY cell
    contains `⏳ Awaiting Review` or `🔃 In Progress`. Confirm the same against review-state.json:
    `all(mv.status in {"approved","needs-work"} for fe in rs.files.values() for mv in fe.modelVerdicts)`
    must be True. Re-run the Step 4 script until that expression is True and no rendered table cell is
    non-terminal.

    Stop ONLY when ALL of:
      - every `file-summary` you own shows `*Status:* ✅ Approved` or `📝 Needs Work`, AND its
        `### Model Review Progress` table has NO `⏳ Awaiting Review` / `🔃 In Progress` rows (this is
        the check agents forget — verify it explicitly, row by row)
      - the `overall-summary` shows `✅ Approved` or `📝 Needs Work`, has no `### ⏳ Unreviewed` /
        `### 🔃 In Progress` sections, lists only in-scope files, and its `### Review Narrative` is not
        `Awaiting review...`
      - the newest `activity-log-entry` you own has header `### Review Session — ✅ Completed` and
        detail `Review session completed successfully.`
      - review-state.json: every `files[*].status` ∈ {approved, needs-work};
        every `files[*].modelVerdicts[*].status` ∈ {approved, needs-work};
        `overallSummary.status` ∈ {approved, needs-work}; `sessions[-1].status == "completed"`

At the end, report: (a) what you repaired, INCLUDING an explicit line stating how many Model Review
Progress rows/files were promoted to terminal in Step 4 and confirming zero non-terminal rows remain,
(b) any AGDT comments that were non-terminal but NOT authored by the current PAT user and therefore
skipped as "not editable by current user".

Key literal strings to match exactly:
  File summary statuses:   ⏳ Unreviewed · 🔃 In Progress · ✅ Approved · 📝 Needs Work
  Model Review verdicts:   ⏳ Awaiting Review · 🔃 In Progress · ✅ Approved · 📝 Needs Work
  Model Review table head: ### Model Review Progress
  Terminal session header: ### Review Session — ✅ Completed
  Terminal session detail: Review session completed successfully.
  Bad narrative default:   Awaiting review...
  Marker prefix:           <!-- agdt-review:v1

Things that do NOT exist (do not invent them):
  - no bot author — classification is marker-only, editability is PAT-author-based
  - no `agdt-list-review-comments` / `agdt-finalize-review` / `agdt-repair-review` CLI
  - no CLI flag that promotes Model Review Progress verdict rows — that is only done by the Step 4
    script (`agdt-submit-reviews` does NOT do it for non-active reviewer models)
  - no completion detail of the form `Review completed. All N files reviewed (...)`.
```