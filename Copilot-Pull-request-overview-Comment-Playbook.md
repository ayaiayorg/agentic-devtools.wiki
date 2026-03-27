# PR Review Comment Playbook

How to address PR review comments end-to-end using the GitHub CLI (`gh`).

## Input

A single PR review URL of the form:

```
https://github.com/{owner}/{repo}/pull/{pr_number}#pullrequestreview-{review_id}
```

Example: `https://github.com/ayaiayorg/agentic-devtools/pull/1009#pullrequestreview-4019856282`

Parse out:
- `owner` = `ayaiayorg`
- `repo` = `agentic-devtools`
- `pr_number` = `1009`
- `review_id` = `4019856282`

## Step 1 — Retrieve all comments from the review

Use the REST API to get every comment belonging to this specific review:

```powershell
$comments = gh api "repos/{owner}/{repo}/pulls/{pr_number}/reviews/{review_id}/comments?per_page=100" |
  ConvertFrom-Json
```

Each comment object contains:
| Field | Use |
|-------|-----|
| `id` | Database ID — needed for replying and for mapping to GraphQL thread IDs |
| `path` | File path the comment is on |
| `line` | Line number (may be `null` for file-level comments) |
| `body` | Full comment text (the reviewer's feedback) |
| `diff_hunk` | The diff context the comment was placed on |

## Step 2 — Read, understand, and triage each comment

For each comment, read the `body` and `diff_hunk` to understand what the reviewer is asking.
Read the referenced file(s) to understand the current state.

Classify each comment into one of two categories:

| Category | Action |
|----------|--------|
| **Addressable** | The feedback is valid and you will make a code/doc change to fix it |
| **Not addressable** | The feedback is a false positive, already correct, out of scope, or otherwise should not result in a change |

## Step 3 — Make changes for addressable comments

Edit the files to address each valid comment. After all edits are complete, commit and push
once (not per-comment). Use `agdt-git-save-work` per repository conventions.

Get the resulting commit hash:

```powershell
$commitFull = git log -1 --format="%H"
$commitShort = git log -1 --format="%h"
```

## Step 4 — Reply to every comment

### For comments that WERE addressed in the commit:

```
addressed in [{commitShort}](https://github.com/{owner}/{repo}/pull/{pr_number}/commits/{commitFull})
```

### For comments that were NOT addressed:

Reply with a clear explanation of **why** the feedback was not applied. Examples:

- "The tables already use standard single-pipe format (`| ... |`). The double-pipe rendering may be a GitHub diff display artifact — the raw markdown is correct."
- "This is already handled by the existing `validate()` call on line 45 — no change needed."
- "This would be a breaking change outside the scope of this PR. Filed as #123 to track separately."

### Sending replies via the REST API:

```powershell
$body = "addressed in [$commitShort](https://github.com/{owner}/{repo}/pull/{pr_number}/commits/$commitFull)"

foreach ($comment in $comments) {
    # Use the appropriate reply text per comment (addressed vs explanation)
    gh api "repos/{owner}/{repo}/pulls/{pr_number}/comments/$($comment.id)/replies" `
      -f body="$body" --silent
}
```

## Step 5 — Resolve all discussion threads

Review comment threads use GraphQL node IDs that differ from REST database IDs.
Map the REST comment IDs to GraphQL thread IDs, then resolve them.

### 5a — Get thread-to-comment mapping

```powershell
$commentIds = $comments | ForEach-Object { $_.id }

$allThreads = (gh api graphql -f query='query {
  repository(owner: "{owner}", name: "{repo}") {
    pullRequest(number: {pr_number}) {
      reviewThreads(first: 100) {
        nodes {
          id
          isResolved
          comments(first: 1) {
            nodes { databaseId }
          }
        }
      }
    }
  }
}' | ConvertFrom-Json).data.repository.pullRequest.reviewThreads.nodes

$threadsToResolve = $allThreads |
  Where-Object { $_.comments.nodes[0].databaseId -in $commentIds -and -not $_.isResolved }
```

### 5b — Resolve each thread

```powershell
foreach ($thread in $threadsToResolve) {
    gh api graphql -f query="mutation {
      resolveReviewThread(input: {threadId: `"$($thread.id)`"}) {
        thread { id isResolved }
      }
    }" --silent
}
```

## Complete Example

Given review URL: `https://github.com/ayaiayorg/agentic-devtools/pull/1009#pullrequestreview-4019856282`

```powershell
$owner = "ayaiayorg"
$repo = "agentic-devtools"
$pr = 1009
$reviewId = 4019856282

# 1. Get all review comments
$comments = gh api "repos/$owner/$repo/pulls/$pr/reviews/$reviewId/comments?per_page=100" |
  ConvertFrom-Json

# 2. Show what needs addressing
$comments | ForEach-Object {
    Write-Host "[$($_.id)] $($_.path):$($_.line)"
    Write-Host "  $($_.body.Substring(0, [Math]::Min(120, $_.body.Length)))..."
    Write-Host ""
}

# 3. (Make edits to files, then commit)
# agdt-git-save-work --commit-message "..."
# agdt-task-wait

# 4. Get commit hash and reply
$commitFull = git log -1 --format="%H"
$commitShort = git log -1 --format="%h"
$addressedReply = "addressed in [$commitShort](https://github.com/$owner/$repo/pull/$pr/commits/$commitFull)"

foreach ($comment in $comments) {
    # Choose reply text: $addressedReply for fixed comments,
    # or a custom explanation string for comments not addressed
    $reply = $addressedReply  # or a custom explanation per comment
    gh api "repos/$owner/$repo/pulls/$pr/comments/$($comment.id)/replies" `
      -f body="$reply" --silent
}

# 5. Resolve all threads
$commentIds = $comments | ForEach-Object { $_.id }
$allThreads = (gh api graphql -f query="query {
  repository(owner: \`"$owner\`", name: \`"$repo\`") {
    pullRequest(number: $pr) {
      reviewThreads(first: 100) {
        nodes {
          id
          isResolved
          comments(first: 1) { nodes { databaseId } }
        }
      }
    }
  }
}" | ConvertFrom-Json).data.repository.pullRequest.reviewThreads.nodes

$threadsToResolve = $allThreads |
  Where-Object { $_.comments.nodes[0].databaseId -in $commentIds -and -not $_.isResolved }

foreach ($thread in $threadsToResolve) {
    gh api graphql -f query="mutation {
      resolveReviewThread(input: {threadId: \`"$($thread.id)\`"}) {
        thread { id isResolved }
      }
    }" --silent
}

# 6. Re-request Copilot review
gh api "repos/$owner/$repo/pulls/$pr/requested_reviewers" `
  -X POST -f 'reviewers[]=copilot-pull-request-reviewer[bot]'
```

## Step 6 — Re-request Copilot review

After all comments are addressed and resolved, re-request a review from GitHub Copilot
so it can validate the changes. This is equivalent to clicking the "Re-request review"
button next to Copilot in the PR sidebar.

```powershell
gh api "repos/{owner}/{repo}/pulls/{pr_number}/requested_reviewers" `
  -X POST -f 'reviewers[]=copilot-pull-request-reviewer[bot]'
```

The Copilot reviewer's login is always `copilot-pull-request-reviewer[bot]`.

## Summary Checklist

- [ ] Parse `owner`, `repo`, `pr_number`, `review_id` from the review URL
- [ ] Fetch all comments from the review via REST API
- [ ] Read each comment's `body` and `diff_hunk`; read the referenced files
- [ ] Triage: classify each comment as addressable or not-addressable
- [ ] Edit files to fix all addressable comments
- [ ] Commit and push once (use `agdt-git-save-work` + `agdt-task-wait`)
- [ ] Reply to each comment:
  - Addressed: `addressed in [hash](commit-url)`
  - Not addressed: explain why (false positive, already correct, out of scope, etc.)
- [ ] Resolve all discussion threads via GraphQL `resolveReviewThread` mutation
- [ ] Re-request Copilot review via REST API
