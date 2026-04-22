---
allowed-tools: Bash(git fetch:*), Bash(git rebase:*), Bash(git log:*), Bash(git branch:*), Bash(git merge-base:*), Bash(git rev-parse:*), Bash(git for-each-ref:*), Bash(git rev-list:*), Bash(git status:*), Bash(git add:*), Bash(git diff:*)
description: Smart rebase onto parent branch, handles squash-merged parents
---

## Context

- Current branch: !`git branch --show-current`
- All local branches: !`git for-each-ref --format='%(refname:short)' refs/heads/`
- Remote tracking refs: !`git branch -r`
- Recent commit graph: !`git log --oneline --graph --decorate -25`

## Your task

Perform a smart rebase of the current branch onto the latest version of its parent branch.
Work through every step sequentially. Do not skip steps.

---

### Step 1: Identify current branch

Read `CURRENT` from context. If it is `main`, `master`, or `develop`, stop and tell the user there is nothing to rebase.

---

### Step 2: Find the parent branch (PARENT)

For every local branch except `CURRENT`:
1. Run `git merge-base CURRENT <candidate>` to get their common ancestor commit
2. Run `git rev-list --count <merge-base>..<CURRENT>` — this is the "distance": how many commits on CURRENT sit above the merge-base with this candidate
3. The candidate with the **smallest distance** (but distance > 0 so it is not the same branch tip) is PARENT

If two candidates tie, prefer the one that is NOT `main`/`master`/`develop` (a more specific feature/topic branch is a better parent candidate).

If the only candidates are `main`/`master`/`develop`, that is fine — use it as PARENT.

Record PARENT.

---

### Step 3: Fetch PARENT from origin

Run: `git fetch origin <PARENT>`

**If fetch succeeds → go to Step 4a.**
**If fetch fails (remote ref not found) → go to Step 4b.**

---

### Step 4a: Normal rebase

PARENT still exists on origin.

Run: `git rebase origin/<PARENT>`

If conflicts arise, go to **Step 5**. Otherwise go to **Step 6**.

---

### Step 4b: Parent is gone from origin (likely squash-merged)

PARENT no longer exists on origin. It was probably squash-merged into its own parent.

1. **Find the grandparent (GRANDPARENT):** repeat the merge-base proximity algorithm from Step 2, but this time operating from PARENT's local tip (run `git rev-parse <PARENT>` to get it), comparing against every other branch except CURRENT and PARENT.

2. **Fetch grandparent:** `git fetch origin <GRANDPARENT>`
   - If this also fails, stop and tell the user both PARENT and GRANDPARENT are gone from origin and they need to manually identify a rebase target.

3. **Rebase onto grandparent, skipping PARENT's commits:**
   Use the `--onto` form which replays only the commits above PARENT:
   ```
   git rebase --onto origin/<GRANDPARENT> <PARENT> <CURRENT>
   ```
   This takes commits in the range `PARENT..CURRENT` and replays them onto `origin/<GRANDPARENT>`, effectively skipping anything that was part of PARENT (already squash-merged).

4. If conflicts arise, go to **Step 5**. Otherwise go to **Step 6**.

---

### Step 5: Conflict resolution

For each conflict cycle during rebase:
1. Run `git status` to identify conflicted files
2. Run `git diff` on each conflicted file to inspect the conflict markers
3. Resolve each conflict by editing the file to the correct merged content — do not leave conflict markers
4. `git add <resolved-file>` for each resolved file
5. `git rebase --continue`
6. Repeat until rebase completes or a conflict is too ambiguous to resolve safely

If a conflict cannot be confidently resolved:
- Run `git rebase --abort` to restore the original state
- Tell the user exactly which file and which section is conflicted and what the two sides contain, so they can resolve it themselves

---

### Step 6: Report results

Show the user:
- `git log --oneline -10` of the final rebased branch
- Which branch was used as the rebase target and whether it was PARENT or GRANDPARENT
- If PARENT was gone from origin: explicitly say **"Branch `<PARENT>` no longer exists on origin (likely squash-merged into `<GRANDPARENT>`). You may want to delete it locally once you're satisfied: `git branch -d <PARENT>`"**
- If any conflicts were resolved, list which files were touched

Do not push. Do not create any commits. Do not modify anything beyond what the rebase itself changes.
