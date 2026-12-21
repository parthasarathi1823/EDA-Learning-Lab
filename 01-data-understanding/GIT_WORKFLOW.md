# Git Workflow — Module 01

You are working on a feature branch for this module. Keep the module work separate from `main` until it is reviewed.

## 1. Confirm your starting point

```bash
git status
git branch --show-current
git log --oneline --decorate -5
```

Check that you are on your Module 01 branch and that the working tree is clean before adding files.

## 2. Inspect what you received/copied

After placing the module folder in the repository:

```bash
git status
git diff --stat
```

`git status` shows untracked and modified files. `git diff --stat` summarizes tracked-file changes; newly untracked files are not included in that diff until staged.

## 3. Stage one logical group at a time

For example:

```bash
git add 01-data-understanding/README.md 01-data-understanding/notes/
git diff --cached
git commit -m "docs: add module 01 learning notes"
```

Then stage the notebook and dataset separately:

```bash
git add 01-data-understanding/notebooks/ 01-data-understanding/data/
git diff --cached
git commit -m "feat: add module 01 data inspection notebook"
```

This is an example sequence, not a requirement to use exactly two commits. The important principle is that each commit should represent a coherent change.

`git diff --cached` lets you inspect the staged changes before committing.

## 4. Push the branch

```bash
git push -u origin YOUR-BRANCH-NAME
```

Replace the placeholder with your actual branch name. `-u` sets the upstream tracking branch so later pushes and pulls can usually omit the remote and branch names.

## 5. Open a Pull Request

On GitHub:

- Base repository: your repository.
- Base branch: `main`.
- Compare/head branch: your Module 01 feature branch.
- Give the PR a clear title, such as `feat: add module 01 data understanding`.
- Describe the notes, dataset, notebook, exercises, and any limitations.
- Review the **Files changed** tab before merging.

A Pull Request proposes integrating your branch into `main`. It is also a place to review the work and discuss changes.

## 6. Merge and synchronize

After reviewing the PR and confirming the changes:

- Merge the PR on GitHub.
- Return to the terminal.
- Switch to `main`.
- Pull the updated remote `main`.
- Verify the commit graph and working tree.

Example:

```bash
git switch main
git pull origin main
git log --oneline --graph --decorate --all
git status
```

## 7. Clean up branches

After the PR is merged, delete the feature branch on GitHub if appropriate. Then remove the local branch and prune stale remote-tracking references.

```bash
git branch -d YOUR-BRANCH-NAME
git fetch --prune
git branch -a
```

Do not use `-D` as a routine cleanup option. `-d` checks whether Git considers the branch merged; `-D` force-deletes the local branch reference.

## Review checklist

- [ ] Correct feature branch is checked out.
- [ ] No unrelated files are included.
- [ ] Staged diff has been reviewed.
- [ ] Commits have clear, meaningful messages.
- [ ] Branch has been pushed to GitHub.
- [ ] PR targets `main`.
- [ ] Files changed have been reviewed.
- [ ] PR has been merged.
- [ ] Local `main` has been updated.
- [ ] Branch cleanup has been completed.
