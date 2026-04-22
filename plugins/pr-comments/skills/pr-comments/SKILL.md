---
name: pr-comments
description: Review and address PR review comments (CodeRabbitAI, human reviewers, or all) on a pull request
user_invocable: true
arguments:
  - name: pr
    description: "Optional: PR number (e.g. 123), PR URL (e.g. https://github.com/org/repo/pull/123), or omit to use the current branch's PR"
    required: false
---

# Review PR Comments

Fetch and address review comments on a pull request — from CodeRabbitAI, human reviewers, or both.

## Step 1: Resolve the PR

Determine the PR number and repository using the argument `$ARGUMENTS.pr`:

- **If no argument provided**: Use the current branch's PR:
  ```bash
  gh pr view --json number,url --jq '{number: .number, url: .url}'
  ```
- **If a number** (e.g. `123`): Use it directly:
  ```bash
  gh pr view 123 --json number,url --jq '{number: .number, url: .url}'
  ```
- **If a URL** (e.g. `https://github.com/org/repo/pull/123`): Parse and use:
  ```bash
  gh pr view <URL> --json number,url --jq '{number: .number, url: .url}'
  ```

Extract `{owner}/{repo}` via `gh repo view --json nameWithOwner --jq '.nameWithOwner'` or from the URL.

## Step 2: Fetch all review comments

Fetch comments from **all reviewers** (bots and humans):

1. Fetch all inline review comments:
   ```bash
   gh api repos/{owner}/{repo}/pulls/{pr_number}/comments --jq '.[] | {path: .path, line: .line, body: .body, id: .id, author: .user.login}'
   ```
2. Fetch PR review summaries:
   ```bash
   gh api repos/{owner}/{repo}/pulls/{pr_number}/reviews --jq '.[] | {state: .state, body: .body, author: .user.login}'
   ```

Group comments by reviewer so the user can see who said what.

## Step 3: Present feedback for review

Present comments grouped by reviewer (e.g. "coderabbitai[bot]", "alice", "bob"). For each actionable comment:

1. Show the comment details:
   - **Reviewer**: who left the comment
   - **File**: path and line number
   - **Comment**: the comment body (formatted for readability)
   - **Your assessment**: whether you think the feedback is valid, and what you'd change
   - **Recommendation**: "Fix", "Skip", or "Needs discussion"

2. Ask the user what to do:
   - **Fix** — apply the suggested change
   - **Skip** — ignore this comment (optionally note the reason)
   - **Modify** — apply a modified version of the suggestion (user provides guidance)
   - **Fix all** — apply all remaining recommendations without further prompts

3. Only make changes the user has approved.

## Step 4: Summarize

Report what was addressed and what was skipped with reasoning. Include:
- Count of comments by reviewer
- Count by action taken (fixed, skipped, modified)
