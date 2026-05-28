## Customized PR Merge Manager for `.md` Heavy PRs

```
/agdt.pr-merge-manager https://github.com/ayaiayorg/agentic-devtools/pull/{{prId}}

max iterations 49

use rebase merge strategy

and instruct #file:agdt.address-copilot-review.agent.md subagents to skip running tests and instead ensure that the markdown lint pr review check will still pass after their changes have been pushed by running:

markdownlint-cli2 --no-globs "File-1.md" "File-2.md" "docs/File-3.md"

but for all of the md files included in the last commit + any additional md files in their local changes.

This should be done before running agdt-git-save-work or amending the commit, or pushing any changes.
```

## Customized PR Merge Manager for python Heavy PRs

add this file to `~\.agdt-temp\subagent.md`:

````
# Subagent Testing & Coverage Plan

## Steps

### Step 1: Get the list of changed source files in this PR

Run this command to list all Python source files changed in the PR (excluding tests, configs, docs):

```bash
git diff --name-only origin/main -- 'agentic_devtools/**/*.py' | grep -v __pycache__
```

Save this list — these are the **source files under test**.

### Step 2: For each changed source file, run targeted tests with coverage

For each file from Step 1 (e.g., `agentic_devtools/cli/git/core.py`):

1. **Determine the test path.** Check both layouts:
   - **1:1:1 layout (preferred):** `tests/unit/<mirror-of-source-path>/` — e.g., `agentic_devtools/cli/git/core.py` → `tests/unit/cli/git/core/`
   - **Legacy flat layout:** `tests/test_<module>.py` — e.g., `agentic_devtools/state.py` → `tests/test_state.py`

2. **Run tests with per-file coverage using `agdt-test-pattern`** (synchronous, so you see results immediately):

   ```bash
   # Convert source path to module: agentic_devtools/cli/git/core.py → agentic_devtools.cli.git.core
   SOURCE_MODULE="agentic_devtools.cli.git.core"
   TEST_PATH="tests/unit/cli/git/core/"

   python -m pytest "$TEST_PATH" -v --tb=short \
     -o addopts= \
     --cov="$SOURCE_MODULE" \
     --cov-branch \
     --cov-report=term-missing \
     --cov-fail-under=100
   ```

   Repeat for each changed source file, substituting the correct `SOURCE_MODULE` and `TEST_PATH`.

3. **If `agdt-test-file` works for the file** (i.e., a legacy `tests/test_<module>.py` exists), you may use it instead:

   ```bash
   agdt-test-file --source-file agentic_devtools/state.py
   agdt-task-wait
   ```

### Step 3: Interpret results and fix coverage gaps

- If any file shows **< 100% coverage**, the `term-missing` report will print the exact **line numbers missing coverage** (e.g., `Missing: 42-45, 78`).
- Write tests to cover those specific lines **before** proceeding.
- Re-run the coverage command from Step 2 for that file to confirm 100%.

### Step 4: Only after ALL changed files show 100% coverage

Run `agdt-git-save-work` to commit/amend and push.

### Summary of the rule

**No push until every `agentic_devtools/**/*.py` file in the PR diff has 100% branch coverage with `--cov-fail-under=100` passing.**

````

and then send this message into the copilot chat:

````
/agdt.pr-merge-manager https://github.com/ayaiayorg/agentic-devtools/pull/{{prId}}

max iterations 49

use rebase merge strategy

## Subagent Testing & Coverage Plan

Instruct each #file:agdt.address-copilot-review.agent.md  subagent to follow this **exact procedure** before running `agdt-git-save-work` or amending/pushing any changes. Do NOT skip or abbreviate these steps:

#file:subagent.md
````

## Customized Copilot Review Addresser for `.md` Heavy PRs

```
/agdt.address-copilot-review {{prReviewCommentLink}}

but instead of running tests just ensure that the markdown lint pr review check will still pass after your changes have been pushed by running:

markdownlint-cli2 --no-globs "File-1.md" "File-2.md" "docs/File-3.md"

but for all of the md files included in the last commit + any additional md files in your local changes.

This should be done before running agdt-git-save-work or amending the commit, or pushing any changes.
```

## PR Comment correcter step (after agdt-initiate-pull-request-review-workflow has completed) when some comments didn't get updated correctly
```
Please make sure that all agentic-devtools generated comments look correct and fix them if they don't.  First, retrieve all agentic-devtools generated threads/comments and evaluate which ones do not look correct.  In particular look for the following:
 
- File Review Summary threads/comments which have a status or Model Review Progress verdict of In Progress, Unreviewed, or Awaiting Review, this should never be the case at the end of a PR review, File Review Summary threads/comments should all have statuses and Model Review Progress verdicts of either Approved or Needs Work.
- For the Overall PR Review Summary please ensure the same thing, no files should be left in one of the following categories: In Progress, Unreviewed, or Awaiting Review, all should be in either Approved or Needs Work.  Also for the Overall PR Review Summary ensure that it has a valid Review Narrative, it should never be: 

Awaiting review... 

at the end of a PR Review.

Also ensure that the Overall PR Review Summary only contains files that were actually reviewed as a part of this review session. Other files should not be contained within the Overall PR Review Summary.

- Finally, please ensure that the Review Session comment for the reviewed commit within the Review Activity Log starts with something like: 

### Review Session — ✅ Completed

and not something like: 

Review Session — 🔀 New Commit

and also ensure that the Review Session comment for the reviewed commit within the Review Activity Log ends with something like:

Review completed. All 12 files reviewed (11 approved, 1 needs work).

and not something like:

Initial scaffolding and review started.

or:

New commit detected. Incremental re-scaffolding: 3 new, 0 modified, 1 deleted, 0 unchanged files.

After retreiving all of the PR threads/comments and filtering them to the agentic-devtools generated comments which do not look correct, do the following:
1. Resubmit all file reviews as a batch which is the most stable and efficient method (often single file approvals submitted in parallel do not work correctly and submitting them sequentially is unecessarily slow)
2. When that has completed, re-retreive all of the PR threads/comments and filter them to the agentic-devtools generated comments which do not look correct
3. If there are none left, good, you are done! If there are some remaining, then use the following approach: Save the current content of each incorrect agentic-devtools thread/comment to an .md file in a .gitignored location and then adjust the content of each agentic-devtools thread/comment .md file so it is correct. Then write a script that imports the patch comment function which agentic-devtools uses internally to update pr comments and use that with the content in the corrected agentic-devtools thread/comment .md files to correct any comments that still did not look correct upon the last retrieval. 
4. If any comments needed to be patched go back to step 2 (re-retreiving and filtering all of the PR threads/comments)
```

## Additional prompt for speckit.implement Agent to ensure it gets off on the right track

```
use the specs within the ~/specs/{{specFolder}} folder ({{specFolderUrl}}) to guide your implementation
```

## Fix linting issues

```
1. run the following command:

markdownlint-cli2 --no-globs "File-1.md" "File-2.md" "docs/File-3.md"

but for all of the files included in the last commit

2. fix any issues (if there are any)
3. if any issues were fixed in step 2, rerun the markdownlint-cli2 --no-globs... command for all of the files included in the last commit
4. repeat steps 1-3 until step 3 shows no issues
5. amend the changes (if there are any) into the last commit without changing the message
6. run push --force-with-lease
```

## Install markdown linter globally so it can be used locally on specific files like is shown below (VPN has to be turned off)

```
npm install -g markdownlint-cli2
``` 

## Run markdown linter locally on specific files after installing globally via command above

```
markdownlint-cli2 --no-globs "README.md" "CHANGELOG.md" "docs/README.md"
``` 

## Create worktree for PR Merge Manager

```
create me a worktree at the location C:\repos\PRXXXX-GHXXXX with a new local branch created from the origin/xxxxx branch (give it the same name locally, but obviously without the origin/ part) and open a new vs code window in that worktree
```

## Create worktree for Autonomous Issue Refinement

```
create me a worktree at the location C:\repos\GHXXXX with a new local branch based on origin/main with the name copilot/gh-xxxx-autonomous-refinement and open a new vs code window in that worktree
```

## Coverage failure only:

```
please add tests to get the coverage back up to 100%. verify your work by running ONLY the tests you add.  The defined PR checks will handle ensuring that the entire test suite runs (and is green) after you push.  Once you have made your changes, amend and push the changes by using agdt-save-work using the --commit-message paramter (this overwrites the commit message, so make sure to use a message that encompass the entirety of the changes on the commit - post amend - use the current message as a starting point and add to it if necessary). The coverage failure message is below:
```

***

## Test failures only:

```
please fix the test errors. verify your work by running ONLY the tests you modify.  The defined PR checks will handle ensuring that the entire tests suite runs after you push.  Once you have made you changes, amend and push the changes by using agdt-save-work using the --commit-message paramter (this overwrites the commit message, so make sure to use a message that encompass the entirety of the changes on the commit - post amend - use the current message as a starting point and add to it if necessary). The test failure message is below:
```

***

## Test failures and coverage failure:

```
please fix the test errors and add tests to get the coverage back up to 100%. verify your work by running ONLY the tests you add or modify.  The defined PR checks will handle ensuring that the entire tests suite runs after you push.  Once you have made you changes, amend and push the changes by using agdt-save-work using the --commit-message paramter (this overwrites the commit message, so make sure to use a message that encompass the entirety of the changes on the commit - post amend - use the current message as a starting point and add to it if necessary). The test failure message is below:
```

***


## Rate limit session failure:

```
@copilot - please continue working on the issue (# ) that this pr was opened for, the previous session working on this was cut short due to a rate limit error here: 
```

* _**add issue number after `#`**_
* _**add link to job from session that failed at the end, after `:`**_

***

## Transitioning from PR reviewer to contibutor to apply own suggestions:

```
please transition from reviewer to contributor and do the following: 1. make the changes you requested (even minor/non blocking ones if you think they improve the quality of the code changes in the pr), update any documentation that might help similar code to: A. get implemented correctly the 1st time around (by agent triggered with agdt-initiate-work-on-jira-issue-workflow), this will take some deep thought because we don't have a standardized place/strategy to document such things for implementing agents, but good places to consider are: `docs/development/codebase-conventions.md`, `docs/development/code-change-guidance.md` or an appropriate copilot-instructions.md file B. be taken into account by a reviewing AI agent (by agent triggered with agdt-initiate-pull-request-review-workflow), here we have the ~/.agdt/pull-request-review/focus-areas.md (~ here is used as shorthand for the repo root) file intended for this exact purpose, but documentation can be added elsewhere in the repo as well to help with/reinforce certain concepts if appropriate 2. amend the changes into the last commit, updating the message if appropriate 3. rebase onto origin/main 4. run push --force-with-lease 5. reply to all unresolved theads/comments explaining how they were addressed 6. resolve all unresolved threads/comments 7. give me a recap of what was done
```

***

## Giving PR Review comments to original implementer:

```
please see the pr review comments here:  . And do the following: 1. evaluate the comments and determine whether they are valid or not 2. for all valid comments determine if the suggested solution is the best solution, don't just blindly accept the suggested solution for valid comments, do some deep thinking along with an evaluation of the relevant codebase to determine what the best possible solution is 3. make the code changes for all valid comments using the best possible solutions from step 2 4. amend the changes into the last commit, updating the message if appropriate 5. rebase onto origin/main 6. run push --force-with-lease 7. reply to all unresolved theads/comments explaining how they were addressed 8. resolve all unresolved threads/comments 9. give me a recap of what was done
```

* _**add screenshot of each comment plus link to each commen after: `please see the pr review comments here:`**_
* _**final result should look something like this: `please see the pr review comments here: 1. [📷 copilot-image-b02d05.png] (https://dev.azure.com/swica/DragonflyMgmt/_git/dfly-platform-management/pullRequest/28033?discussionId=185845#1779264545) 2. [📷copilot-image-0fd968.png] (https://dev.azure.com/swica/DragonflyMgmt/_git/dfly-platform-management/pullRequest/28033?discussionId=185851#1779265072). And do the following: 1. evaluate the comments and determine whether they are valid or not 2. for all valid comments determine if the suggested solution is the best solution, don't just blindly accept the suggested solution for valid comments, do some deep thinking along with an evaluation of the relevant codebase to determine what the best possible solution is 3. make the code changes for all valid comments using the best possible solutions from step 2 4. amend the changes into the last commit, updating the message if appropriate 5. rebase onto origin/main 6. run push --force-with-lease 7. reply to all unresolved theads/comments explaining how they were addressed 8. resolve all unresolved threads/comments 9. give me a recap of what was done`**_

<img width="1092" height="427" alt="image" src="https://github.com/user-attachments/assets/faa164a2-1bea-4763-ac34-04963eb3b8d1" />

***

## Use `agdt-save-work` properly after making changes:

```
Once you have made you changes, amend and push the changes by using agdt-save-work using the --commit-message paramter (this overwrites the commit message, so make sure to use a message that encompass the entirety of the changes on the commit - post amend - use the current message as a starting point and add to it if necessary). 
```