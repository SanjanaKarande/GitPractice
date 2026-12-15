# 02 — Pull requests

## The idea

A **pull request (PR)** is a GitHub feature, not a Git one. It says:
*"Please merge my branch into that branch"*, and gives the team a page to review the
change before it lands.

Every PR has two sides:
- **base** — the branch the change goes **into** (for us: `staging`)
- **compare** — the branch the change comes **from** (your branch)

### Why not just push to `staging`?

- Someone else reads the change before it lands, and catches mistakes.
- Automatic checks (CI) run on it — see `.github/workflows/pr-checks.yml`.
- The PR page is a record of *why* the change was made, linked from the history.

### Why `staging` and then `main`?

```
your branch ──PR──▶ staging ──PR──▶ main
                   (we test       (what real
                    here)          users get)
```

`staging` collects finished work so it can be tested together. Only when `staging` is
known to be good does it get merged into `main`. Your PRs always go to `staging`.

## Try it

1. GitHub → **Pull requests → New pull request** (or the yellow **Compare & pull request**
   banner that appears after a push).
2. Set **base: `staging`**, **compare: `sk/docs/intro-note`**.
3. Title in commit style: `docs: add my intro note`. Fill in the template.
4. Scroll down — the **Files changed** tab shows the diff, green = added, red = removed.
5. Wait for **Checks**. **CI** (continuous integration) means GitHub runs automatic checks
   on every PR. Ours tests the target branch, the branch name and the commit messages —
   real projects also run tests and builds. ✅ = passed, ❌ = click **Details** to read why.
6. Ask a colleague to review (**Reviewers** on the right). They can comment on a single
   line, *request changes*, or *approve*. You can't approve your own PR.
   Not ready for review yet? Open it as a **Draft** and click *Ready for review* later.
7. To answer a comment: change the file locally, commit, `git push`. The PR updates itself —
   a PR follows the branch, not a fixed set of commits.
8. **Merge pull request**, then **Delete branch**.

### What merging did

GitHub merged your branch into `staging` **on GitHub**. Your computer doesn't know yet:
your local `staging` still points at the old commit until you pull. Tidy up locally:

```bash
git checkout staging
git pull                         # now your local staging has the note too
git branch -d sk/docs/intro-note # delete the local label (the commits are safe in staging)
git fetch --prune                # forget origin/... labels for branches deleted on GitHub
```

`-d` only deletes a branch whose commits are already in the branch you're on, so you can't
lose work. If it says *"not fully merged"* after a **Squash and merge**, that's expected:
squash made a *new* commit on `staging`, so Git doesn't recognise your old commits there.
Check the PR says *Merged*, then use `git branch -D` (force delete).

### The three merge buttons

| Button | Result on `staging` |
|---|---|
| Create a merge commit | all your commits + one merge commit tying them in |
| Squash and merge | all your commits squashed into **one** new commit |
| Rebase and merge | your commits copied on top, no merge commit |

Use **Create a merge commit** for now. Exercise 03 explains what a merge commit is.

## Check yourself

<details><summary>1. You opened a PR with base <code>main</code> by mistake. What happens?</summary>
The <code>PR checks</code> job fails: only <code>staging</code> may go into <code>main</code>.
Click <b>Edit</b> next to the PR title and change the base to <code>staging</code>.
</details>
<details><summary>2. A reviewer asks for a change. Do you open a new PR?</summary>
No. Push another commit to the same branch; the PR updates.
</details>
<details><summary>3. You merged the PR on GitHub. Does your local <code>staging</code> have the change?</summary>
Not until you <code>git checkout staging</code> and <code>git pull</code>.
</details>
<details><summary>4. Is your note in <code>main</code> now?</summary>
No, only in <code>staging</code>. It reaches <code>main</code> when <code>staging</code> is merged into <code>main</code>.
</details>
