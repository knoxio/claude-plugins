# knoxio Claude Plugins

Claude Code plugins by knoxio — agentic git flows, code review, and workflow automation.

## Install

Add the marketplace:

```
/plugin marketplace add knoxio/claude-plugins
```

Then install any plugin:

```
/plugin install meeting-minutes@knoxio-claude-plugins
```

## Available Plugins

### meeting-minutes

Transcribe meeting recordings and generate detailed minutes with timestamps, cross-referenced against your project's PRDs and user stories.

**What it does:**

1. **Transcribes** the recording using `mlx-whisper` on Apple Silicon, splitting into 10-minute chunks to avoid hallucination on long audio
2. **Studies** your PRDs and user stories to understand the project context
3. **Generates** detailed meeting minutes with timestamps, discussion summaries, decisions, action items, and PRD cross-references

**Prerequisites:**

- Apple Silicon Mac (for `mlx-whisper` GPU acceleration)
- `ffmpeg` and `ffprobe` installed (`brew install ffmpeg`)
- Python 3

**Usage:**

```
/meeting-minutes "<path-to-recording>" "<docs-directories>"
```

**Example:**

```
/meeting-minutes "recordings/2026-04-09-billing-meeting.mp4" "billing/docs billing-webapp/docs"
```

| Argument | Required | Description |
|----------|----------|-------------|
| `video_file` | Yes | Path to the video/audio file (.mp4, .webm, .m4a, etc.) |
| `docs_dirs` | Yes | Space-separated list of directories containing `prds/` and `user-stories/` subdirectories |

**Notes:**

- Transcription of a 60-minute recording takes roughly 8-10 minutes on Apple Silicon
- Short hallucination blocks (1-3 minutes of repeated filler) may still occur and are flagged in the output
- Generated minutes include `HH:MM:SS` timestamps for jumping to specific moments in the recording

### pr-comments

Review and address PR review comments — from CodeRabbitAI, human reviewers, or both — with human-in-the-loop approval before making changes.

**What it does:**

1. **Fetches** all review comments (bots and humans) from a PR
2. **Groups** comments by reviewer and presents each with an assessment and recommendation
3. **Waits** for your approval before making any changes (fix, skip, or modify)
4. **Summarizes** what was fixed, skipped, or modified by reviewer

**Prerequisites:**

- `gh` CLI installed and authenticated

**Usage:**

```
/pr-comments                                         # uses current branch's PR
/pr-comments 123                                     # PR number
/pr-comments https://github.com/org/repo/pull/123    # PR URL
```

| Argument | Required | Description |
|----------|----------|-------------|
| `pr` | No | PR number, PR URL, or omit to use the current branch's PR |

### code

Open a file or directory in VS Code so you can read it in full or hand-edit it. Claude will also invoke this proactively whenever it wants you to look at something in your editor.

**Prerequisites:**

- VS Code installed with the `code` CLI on your `PATH` (run `Shell Command: Install 'code' command in PATH` from VS Code's command palette if needed)

**Usage:**

```
/code                    # opens the current working directory
/code path/to/file.ts    # opens a specific file
/code src/utils          # opens a directory
/code the config         # natural-language — Claude resolves it from context
```

| Argument | Required | Description |
|----------|----------|-------------|
| `target` | No | File path, directory, or natural-language reference. Omit to open the current working directory. |

### commit

Analyze the current working-tree changes, split them into logical atomic commits with conventional-commit messages, and push to the remote. No Claude attribution or co-authored-by lines in messages.

**Prerequisites:**

- `git` and a configured remote

**Usage:**

```
/commit
```

Takes no arguments — operates on whatever is currently staged/unstaged. If it hits a merge conflict or push failure it stops and reports the state back to you rather than improvising a fix.

### rebase

Smart rebase of the current branch onto the freshest version of its parent. Detects the parent by merge-base proximity across local branches, fetches it from origin, and — if the parent has been deleted from origin (typical after a squash-merge) — replays your commits onto the grandparent using `git rebase --onto`.

**Prerequisites:**

- `git` with an `origin` remote

**Usage:**

```
/rebase
```

Takes no arguments. Does not push and does not create commits — only rewrites the current branch. If a conflict is too ambiguous to resolve safely it aborts the rebase and hands back to you.

### pr

`/commit` + `gh pr create`. Splits working-tree changes into atomic commits, pushes the branch, and opens a pull request against a base branch.

Behavior:

- On a feature branch: commits are added to the current branch.
- On `main`/`master`/`develop`: a new branch is created first, with a `<type>/<slug>` name inferred from the diff (or from the title if you passed one).
- PR is opened against the repo's default branch unless you specify otherwise with `to <branch>`.
- Not a draft.
- No Claude attribution in commits or PR body.

**Prerequisites:**

- `gh` CLI installed and authenticated
- Clean or logically-committable working tree

**Usage:**

```
/pr                               # infer title from diff, base = default branch
/pr "Amazing PR name"             # explicit title, base = default branch
/pr to dev                        # base = dev, infer title
/pr to dev "Fix ingest race"      # base = dev, explicit title
```

| Argument | Required | Description |
|----------|----------|-------------|
| `title` / `to <branch>` | No | Free-form. A quoted or bare string becomes the PR title; a `to <branch>` fragment sets the base branch. Both can be combined in either order. |

### oxidise

Migrate ESLint + Prettier to [oxlint](https://oxc.rs) + oxfmt in a repo or a specific package. Fetches the current oxc docs at runtime (so stale training data doesn't cause bad conversions) and, before reporting any rule as unsupported, web-verifies the gap — often what looks like missing coverage is just something the model missed.

What it does:

1. Pulls the latest oxlint/oxfmt docs from `oxc.rs`.
2. Inventories existing ESLint/Prettier config, deps, scripts, hooks, `lint-staged`, CI, and editor settings in scope.
3. Translates rules and formatter options into oxlint/oxfmt config.
4. Removes `eslint`, `prettier`, and their plugins/configs; installs `oxlint` and `oxfmt`.
5. Rewrites scripts, husky hooks, lint-staged entries, and GitHub Actions steps.
6. Runs the package manager install and smoke-tests that `oxlint` parses the new config.
7. Web-verifies every tentative gap before reporting it, then produces a report with what was converted, removed, installed, changed, and any gaps that survived verification.

It does **not** commit or push — the working tree is left ready for you to review.

**Prerequisites:**

- An existing ESLint and/or Prettier setup in the target scope
- Network access for docs fetches and gap verification
- A supported package manager (`npm`, `pnpm`, `yarn`, or `bun`)

**Usage:**

```
/oxidise                    # oxidise the whole repo
/oxidise apps/web           # oxidise a single package/app in a monorepo
/oxidise packages/core
```

| Argument | Required | Description |
|----------|----------|-------------|
| `scope` | No | Path to a package/app within a monorepo. Omit to operate on the repo root. |
