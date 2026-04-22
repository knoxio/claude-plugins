---
description: Commit working-tree changes, push, and open a GitHub pull request
---

# pr

Commit the current working-tree changes as logical atomic commits, push the branch, and open a GitHub pull request.

The full user argument is: `$ARGUMENTS`

## Step 1: Parse `$ARGUMENTS`

The argument is free-form. Extract:

- **`BASE`** — the target base branch for the PR. Look for a `to <branch>` fragment anywhere in the argument (case-insensitive), e.g. `to dev`, `to staging`, `to release/2026-04`. Strip that fragment out once matched. If no `to <branch>` is present, `BASE` defaults to the repo's default branch (`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`).
- **`TITLE`** — whatever remains after removing the `to <branch>` fragment, trimmed of surrounding quotes and whitespace. If it's empty, `TITLE` is unset and will be inferred from the diff later.
- If `$ARGUMENTS` is empty, both `BASE` (default branch) and `TITLE` (inferred) are derived automatically.

Examples:
- `/pr` → `BASE` = default branch, `TITLE` = inferred
- `/pr "Amazing PR name"` → `BASE` = default branch, `TITLE` = `Amazing PR name`
- `/pr to dev` → `BASE` = `dev`, `TITLE` = inferred
- `/pr to dev "Fix ingest race"` → `BASE` = `dev`, `TITLE` = `Fix ingest race`

## Step 2: Determine the working branch

Run `git branch --show-current` to get the current branch.

- If the current branch is `main`, `master`, or `develop` (i.e. a base branch): **create a new branch first.**
  1. Inspect `git status` and `git diff` to understand the intent of the changes.
  2. Infer a short, kebab-case branch name in the form `<type>/<slug>` where `<type>` is a conventional-commit type (`feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`) and `<slug>` summarizes the change in 2–5 words. If `TITLE` was provided, derive the slug from it; otherwise derive it from the diff.
  3. Run `git checkout -b <branch-name>`.
- Otherwise: use the current branch as-is. Do not rename it.

## Step 3: Commit the changes

Follow the same logic as `/commit`:

1. Use `git status`, `git diff`, and `git log` to understand the current state.
2. Split the working-tree changes into logical, atomic commits. Group related changes (e.g. `package.json` + lockfile, related source edits, docs updates).
3. For each group:
   - Stage the relevant files explicitly (no blanket `git add -A` / `git add .`).
   - Create a commit with a conventional-commit-style message.
   - **Do not** include Claude attribution, `Co-Authored-By`, or similar trailers.
4. If there are no changes to commit (clean tree), skip to Step 4 — the branch may already have unpushed commits that warrant a PR.

## Step 4: Push the branch

- If the branch has no upstream: `git push -u origin <branch>`.
- Otherwise: `git push`.

If the push fails (non-fast-forward, rejected hook, auth failure, etc.), stop and report the error to the user — do not try to rewrite history or force-push.

## Step 5: Open the pull request

Run `gh pr create --base <BASE> --title <TITLE> --body <BODY>`.

- **`TITLE`**: if the user supplied one, use it verbatim. Otherwise infer from the commits on this branch relative to `BASE`:
  - If there's a single commit, use its subject.
  - If there are multiple commits, synthesize a concise title (under 70 chars) that captures the overall change — do not just concatenate subjects.
- **`BODY`**: pass via a heredoc to preserve formatting. Structure:

  ```
  ## Summary
  <1–3 bullets describing what changed and why>

  ## Test plan
  - [ ] <checklist item>
  - [ ] <checklist item>
  ```

  Derive the summary from the commits and the diff. Derive the test plan from what the change touches (tests to run, flows to exercise, regressions to check). **Do not** include Claude attribution or "Generated with Claude Code" lines in the body.
- Do **not** pass `--draft`.

## Step 6: Report

After `gh pr create` succeeds, print the returned PR URL to the user, along with:

- The branch name (and whether it was newly created)
- The base branch
- A one-line summary of what was committed

If any step fails, stop and report the failure — do not attempt recovery beyond what is described above.
