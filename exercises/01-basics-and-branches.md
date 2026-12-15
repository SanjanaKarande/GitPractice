# 01 — Git basics and branches

Part 1 is about commits — how Git saves history. Part 2 is about branches and GitHub —
how you work in parallel and share it.

Everything happens in this repo. Practice files go in a `playground/` folder on your own
practice branch, `sk/docs/playground`. It stays on your computer, so you can experiment
freely without anything reaching `staging` or GitHub.

> Branch names start with your initials — `sk` here. Use your own if they're different.

## Part 1 — Commits

### The idea

**Git** is a program on your computer that records the history of a folder.
**GitHub** is a website that stores a copy of that history online so a team can share it.
Git works fine without GitHub. GitHub is useless without Git.

A folder that Git is watching is a **repository** (repo). The history lives in a hidden
`.git` folder inside it. Delete `.git` and the folder is just a normal folder again.

#### A commit is a snapshot

A **commit** is a saved snapshot of *all* your files at one moment, plus:
- a message (why you made it)
- the author and the time
- a pointer to the commit before it (its **parent**)
- an ID called a **hash** or **SHA**, like `a1b2c3d`, calculated from all of the above

Because each commit points to its parent, history is a chain:

```
A ◀── B ◀── C          (C is the newest; each one points back)
```

Change one letter in an old commit and its hash changes, and so does every hash after it.
That is why Git history is trustworthy, and why "rewriting history" is a big deal (exercise 04).

#### The three areas

A change moves through three places before it's a commit:

```
 Working folder  ──git add──▶  Staging area  ──git commit──▶  Repository (.git)
 (files you edit)              (what goes in                  (saved history)
                                the next commit)
```

The **staging area** (also called the *index*) lets you choose *what* goes into a commit.
You edited 5 files but only 2 belong together? Add those 2, commit, then add the rest.

> ⚠️ Name clash: the *staging area* is a Git concept. The `staging` *branch* in this repo
> is something else — just a branch we chose to name "staging". Don't mix them up.

### Try it

In **Git Bash**, get the repo onto your computer (once) — **clone** downloads a full copy:

```bash
cd ~/Documents
git clone https://github.com/SanjanaKarande/GitPractice.git
cd GitPractice
ls -a                       # see the hidden .git folder — that's the history
git log --oneline           # the commits already in the repo
```

Make your practice branch (Part 2 explains branches — for now, it's your own space):

```bash
git checkout staging
git checkout -b sk/docs/playground
mkdir playground
```

`git checkout staging` prints *"branch 'staging' set up to track 'origin/staging'"*. The clone
only gave you GitHub's `staging` as `origin/staging`; this made your own local `staging`
from it and linked the two (Part 2 explains the link).

Make a file and follow it through the three areas:

```bash
echo "Shopping list" > playground/list.txt
git status                  # playground/ is UNTRACKED (red) — Git sees it but isn't recording it
git add playground/list.txt
git status                  # now STAGED (green) — "Changes to be committed"
git commit -m "docs: start shopping list"
git status                  # "nothing to commit, working tree clean"
```

Make two more commits:

```bash
echo "milk" >> playground/list.txt     # >> adds a line, > would replace the file
git diff                               # shows exactly what changed, not yet staged
git add playground/list.txt
git diff --staged                      # shows what's staged
git commit -m "feat: add milk"

echo "bread" >> playground/list.txt
git commit -am "feat: add bread"       # -a = add every already-tracked file, then commit
```

Now look at the history:

```bash
git log                     # full details (press q to leave)
git log --oneline           # one line per commit: short hash + message
git show HEAD               # what the newest commit changed (HEAD = "where I am", Part 2)
```

#### Reading the output

`git status`:
```
On branch sk/docs/playground                      ← where you are
Changes not staged for commit:                    ← edited, not added (red)
        modified:   playground/list.txt
Untracked files:                                  ← new, Git never recorded it (red)
        playground/notes.txt
```
Staged files show under *Changes to be committed* (green). *"working tree clean"* means
every change is committed.

`git log`:
```
commit 4f9e2a1c8b...  (HEAD -> sk/docs/playground)   ← full hash; which labels point here
Author: Sanjana <...>
Date:   Mon Dec 15 10:20:00 2026

    feat: add bread                                    ← the message
```

`git diff`:
```
@@ -1,2 +1,3 @@          ← "from line 1, 2 lines → from line 1, 3 lines"
 Shopping list           ← unchanged line (starts with a space)
 milk
+bread                   ← added line (starts with +); removed lines start with -
```

#### Why `feat:` and `docs:` in messages?

It's our convention (*Conventional Commits*, see CONTRIBUTING.md): the first word says what
kind of change it is, so anyone scanning `git log --oneline` understands it at a glance.
The PR checks reject messages that don't follow it.

### What just happened

You added three commits to the chain, on top of the commits the repo already had. Every
commit has its own hash, and `git log` walks the chain backwards from the newest one.
Nothing went to GitHub — commits are local until you push.

### Check yourself

<details><summary>1. You edited a file but didn't <code>git add</code> it. Is it in the next commit?</summary>
No. Only what's in the staging area goes into a commit.
</details>
<details><summary>2. What does <code>git commit -am</code> not pick up?</summary>
Brand-new (untracked) files. <code>-a</code> only stages files Git already tracks.
</details>
<details><summary>3. Did <code>git commit</code> send anything to GitHub?</summary>
No. Commits are local. Sending them is <code>git push</code> (Part 2).
</details>

---

## Part 2 — Branches and GitHub

### The idea

#### A branch is just a label

A **branch** is a name that points at one commit. That's all — it is not a copy of your
files. When you commit on a branch, the label moves forward to the new commit.

```
                main
                 ▼
A ◀── B ◀── C
```

Create a branch `feature` and make two commits on it:

```
                main
                 ▼
A ◀── B ◀── C ◀── D ◀── E
                         ▲
                      feature
```

`main` didn't move. Making a branch costs nothing, so make one for every piece of work.

#### HEAD is "where you are"

**HEAD** points at the branch you're on, and the branch points at a commit:

```
                         HEAD
                          ▼
                       feature
                          ▼
A ◀── B ◀── C ◀── D ◀── E
```

`git checkout <branch>` moves HEAD to that branch and changes the files in your folder to
match that branch's snapshot. When you commit, the branch HEAD points at moves forward.

What about uncommitted changes when you checkout? If they don't clash with the other
branch, Git carries them along to it. If they would be overwritten, Git refuses —
commit them first, or stash them (exercise 05).

> If you ever `git checkout <hash>` instead of a branch name, Git says **"detached HEAD"**:
> you're looking at an old commit, not on any branch. Fine for looking around; to get back,
> `git checkout <a branch name>`. Don't commit there.

#### Remotes: your copy and GitHub's copy

When you **clone**, you get a full copy of the repo, history and all. The copy on GitHub is
called a **remote**, and its default name is **`origin`**.

There are now *two* of each branch:

| Name | Where | Moves when |
|---|---|---|
| `staging` | your computer | you commit or pull |
| `origin/staging` | your computer's *memory* of GitHub's `staging` | you `fetch` / `pull` |

They are not synced automatically. **`git push`** sends your commits up;
**`git fetch`** / **`git pull`** bring other people's commits down (exercise 04).

### Try it

First see branches with the shopping list from Part 1:

```bash
git branch                       # * sk/docs/playground (and staging)
git checkout -b sk/feat/eggs     # create a branch and move HEAD to it
echo "eggs" >> playground/list.txt
git commit -am "feat: add eggs"
git log --oneline --graph sk/docs/playground sk/feat/eggs   # eggs is one ahead

git checkout sk/docs/playground
cat playground/list.txt          # no eggs! the file matches this branch's snapshot
git checkout sk/feat/eggs
cat playground/list.txt          # eggs are back
```

Now look at the GitHub side:

```bash
git remote -v                    # origin = the GitHub URL
git branch -a                    # local branches, and remotes/origin/... ones
```

Make your work branch from `staging` (our rule: work always starts from `staging`):

```bash
git checkout staging
git pull                         # make sure it's up to date
git checkout -b sk/docs/intro-note
mkdir notes
echo "Hi, I am Sanjana" > notes/sanjana.md
git add notes/sanjana.md
git commit -m "docs: add my intro note"
git push -u origin sk/docs/intro-note
```

`-u` (*upstream*) links your local branch to `origin/sk/docs/intro-note`, so from now on
a plain `git push` or `git pull` on this branch knows where to go.

#### When do you type `origin`?

Only when GitHub doesn't know the branch yet:

| Command | Needs `origin`? |
|---|---|
| `git pull` on `staging` | no — `staging` came from GitHub, so it's already linked |
| first push of a branch you made: `git push -u origin <branch>` | **yes** — once, to create it on GitHub and link it |
| every push after that: `git push` | no |
| `git fetch` | no — `origin` is the default |

Check the link anytime with `git branch -vv` — the upstream shows in `[brackets]`.

Open the repo on GitHub → branch dropdown → your branch is there. GitHub may also show a
yellow **Compare & pull request** banner — that's the next exercise.

Now `git status` on this branch says *"Your branch is up to date with 'origin/sk/docs/intro-note'"*.
Commit again without pushing and it says *"ahead of … by 1 commit"* — you have something GitHub doesn't.
*"behind"* is the opposite: GitHub has commits you haven't pulled.

### Check yourself

<details><summary>1. Does creating a branch copy all the files?</summary>
No. It creates a label pointing at a commit. Files are only rewritten when you check it out.
</details>
<details><summary>2. Someone pushed to <code>staging</code> on GitHub. Does your <code>origin/staging</code> change by itself?</summary>
No, only when you run <code>git fetch</code> or <code>git pull</code>.
</details>
<details><summary>3. Your <code>sk/docs/playground</code> branch — is it on GitHub?</summary>
No. You never pushed it. It exists only on your computer, which is why it's safe to experiment on.
</details>
<details><summary>4. Why branch names like <code>sk/docs/intro-note</code>?</summary>
Who (initials), what kind of change (type), what about (name). In a repo with 100 branches
you can tell at a glance whose each one is and what it does. See CONTRIBUTING.md.
</details>
