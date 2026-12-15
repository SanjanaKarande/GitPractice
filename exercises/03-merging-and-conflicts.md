# 03 — Merging and merge conflicts

## The idea

**Merging** takes the work from one branch and brings it into the branch you're on.
`git merge X` means "bring X **into** where I am now" — so always check out the receiving
branch first. There are two kinds of merge.

### Fast-forward: nothing to combine

If `main` hasn't moved since `feature` was made, Git just slides the `main` label forward:

```
Before:  A ◀── B  (main)                 After:  A ◀── B ◀── C ◀── D  (main, feature)
                └── C ◀── D  (feature)
```

No new commit is made. Nothing could go wrong, because only one side changed.

### Three-way merge: both sides changed

If both branches got new commits, Git compares three snapshots: the two branch tips and
the **merge base** (the last commit they share). It combines both sets of changes into a
new **merge commit** that has *two* parents.

Why the merge base? It tells Git *who* changed what. If a line says `milk` in the base,
`milk` on one side and `oat milk` on the other, only one side changed it — so Git takes
`oat milk`. Without the base, Git couldn't tell which side was the change.

```
A ◀── B ◀── E ◀──────── M   (main)     M = merge commit, parents E and D
       └── C ◀── D ◀───┘    (feature)
```

### A conflict is when Git can't decide

If both sides changed **the same lines** of the same file, Git can't know which is right.
It stops, marks the spot in the file, and asks you. Changes to *different* lines, or
different files, merge on their own.

A conflict isn't an error or anything broken. It's Git asking a question only you can answer.

## Try it

### Fast-forward and merge commit, on your practice branch

Uses the `playground/` branches from exercise 01 — local only.

```bash
cd ~/Documents/GitPractice
git checkout sk/docs/playground
git merge sk/feat/eggs           # "Fast-forward" — playground had nothing new
git log --oneline --graph -5

git checkout -b sk/feat/tea
echo "tea" >> playground/list.txt
git commit -am "feat: add tea"
git checkout sk/docs/playground
echo "# Weekly" > playground/title.txt
git add playground/title.txt
git commit -m "docs: add title"  # playground moved too, so now both sides changed
git merge sk/feat/tea --no-edit  # "Merge made by the 'ort' strategy" — a merge commit
git log --oneline --graph -6     # see the two lines join
```

(`--no-edit` accepts Git's ready-made message *"Merge branch 'sk/feat/tea' into …"*
instead of opening an editor. `-5` / `-6` means "show only the last 5 / 6 commits".)

Reading `--graph`: each `*` is a commit, the lines on the left show which commit follows
which, and a fork that joins again is a merge:

```
*   30a1b4d Merge branch 'sk/feat/tea' into sk/docs/playground   ← merge commit
|\
| * 725dbe4 feat: add tea                                         ← tea branch
* | 5440224 docs: add title                                       ← playground branch
|/
* 65e6bcc feat: add eggs                                          ← merge base
```

### A real conflict, in GitPractice

```bash
git checkout staging
git pull

git checkout -b sk/fix/greeting-a
echo "Hello from A" > Conflict.txt
git commit -am "fix: greeting from A"

git checkout staging
git checkout -b sk/fix/greeting-b
echo "Hello from B" > Conflict.txt
git commit -am "fix: greeting from B"

git merge sk/fix/greeting-a      # CONFLICT (content): Merge conflict in Conflict.txt
git status                       # "both modified: Conflict.txt"
```

Open `Conflict.txt` in VS Code:

```
<<<<<<< HEAD
Hello from B
=======
Hello from A
>>>>>>> sk/fix/greeting-a
```

- between `<<<<<<< HEAD` and `=======`: **your** side (the branch you're on)
- between `=======` and `>>>>>>>`: the side you're **merging in**

VS Code calls these **Current** (yours, HEAD) and **Incoming** (the other branch).
Git itself sometimes says **ours** and **theirs** — same thing.

VS Code shows **Accept Current / Accept Incoming / Accept Both** above it, or edit by hand.
The rule: make the file say what it *should* say and leave no marker lines behind. Then:

```bash
git status                       # "You have unmerged paths" — you're in the middle of a merge
git add Conflict.txt             # "add" here means "I resolved this file"
git status                       # "All conflicts fixed but you are still merging"
git commit --no-edit             # finishes the merge commit
git log --oneline --graph -5
```

Changed your mind halfway? `git merge --abort` puts everything back to before the merge.

On GitHub, a PR whose branch conflicts with `staging` shows *"This branch has conflicts"*.
You fix it the same way: merge (or rebase, exercise 04) `staging` into your branch locally,
resolve, push.

These two branches were practice. Delete them:

```bash
git checkout staging
git branch -D sk/fix/greeting-a sk/fix/greeting-b   # -D: delete even though not merged
```

## What just happened

- `sk/feat/eggs` → fast-forward: only one side had new commits, so the label just moved.
- `sk/feat/tea` → merge commit: both sides had new commits on different lines, Git combined them.
- greeting A vs B → conflict: both changed the same line, so you chose.

## Check yourself

<details><summary>1. Two people edit different functions in the same file. Conflict?</summary>
Usually no. Conflicts are about the same <i>lines</i>, not the same file.
</details>
<details><summary>2. How many parents does a merge commit have?</summary>
Two — the tips of the two branches that were joined.
</details>
<details><summary>3. When does a merge fast-forward?</summary>
When the branch you're on has no commits the other branch lacks, so Git can just move the label.
</details>
<details><summary>4. You're on <code>staging</code> and run <code>git merge sk/feat/x</code>. Which branch changes?</summary>
<code>staging</code> — the branch you're on. <code>sk/feat/x</code> doesn't move.
</details>
