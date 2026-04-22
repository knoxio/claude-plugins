# commit

Analyze changes, create logical commits, and push to remote

## Usage

Look at all current changes in the repository. Analyze them and split them into logical, atomic commits with clear commit messages. For each logical group of changes:

1. Stage the relevant files for that specific change
2. Create a commit with a descriptive message following conventional commit format (DO NOT include Claude attribution or co-authored-by lines)
3. Continue until all changes are committed

After all commits are created, push to the remote repository. If there are any issues (merge conflicts, push failures, etc.), report them to the user without attempting to fix them - just describe what happened and what the user needs to do.

Use git status, git diff, and git log to understand the current state. Group related changes together (e.g., package.json + lock file updates, related source file changes, documentation updates, etc.).
