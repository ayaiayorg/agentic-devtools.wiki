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
please resubmit all file reviews as a batch (including files that weren't reviewed as a part of the review of the latest commit hash - in that case just use the review from the most recent commit hash (latest pr iteration) where the file was reviewed), many of the file level comments weren't updated successfully, the overall pr summary shows unreviewed files and status in progress, and the review session comment still shows new review (should show completed).  Please try to fix this by resubmitting all of the file reviews as a batch first, and then verify by retrieving all of the agentic-devtools pr comments after it is complete and verifying they look correct.  If any comments still don't look correct, then write a script that imports the patch comment function which agentic-devtools uses internally to update pr comments and use that to correct any comments that still do not look correct. 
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
please transition from reviewer to contributor and do the following: 1. make the changes you requested (even minor/non blocking ones if you think they improve the quality of the code changes in the pr) 2. amend them into the commit, updating the message if necessary 3. push --force-with-lease the changes 4. give me a recap of what was done
```

***

## Use `agdt-save-work` properly after making changes:

```
Once you have made you changes, amend and push the changes by using agdt-save-work using the --commit-message paramter (this overwrites the commit message, so make sure to use a message that encompass the entirety of the changes on the commit - post amend - use the current message as a starting point and add to it if necessary). 
```