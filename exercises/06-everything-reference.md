# 06 — Everything in one place

The complete reference: every word, every command from the exercises, and every GitHub
feature, each explained. Read it once at the end, then keep it open while you work.

Commands are for **Git Bash** on Windows (the same on Mac and Linux).
Anything in `<angle brackets>` is a placeholder — replace it, brackets included.

**Contents**
1. [Words you'll hear](#1-words-youll-hear)
2. [Terminal basics](#2-terminal-basics)
3. [One-time setup](#3-one-time-setup)
4. [Starting a repo](#4-starting-a-repo)
5. [Saving work: status, add, commit](#5-saving-work-status-add-commit)
6. [Looking at history and changes](#6-looking-at-history-and-changes)
7. [Branches](#7-branches)
8. [Merging](#8-merging)
9. [Talking to GitHub: remote, push, fetch, pull](#9-talking-to-github-remote-push-fetch-pull)
10. [Rebase](#10-rebase)
11. [Stash, revert, cherry-pick](#11-stash-revert-cherry-pick)
12. [GitHub features](#12-github-features)
13. [Special files in this repo](#13-special-files-in-this-repo)
14. [The everyday workflow](#14-the-everyday-workflow)
15. [Golden rules](#15-golden-rules)

---

## 1. Words you'll hear

| Word | Meaning |
|---|---|
| **Git** | a program on your computer that records the history of a folder |
| **GitHub** | a website that hosts Git repos online and adds PRs, issues, Actions |
| **repository (repo)** | a folder whose history Git records, in its hidden `.git` folder |
| **commit** | a saved snapshot of all files, with a message, author, time and parent |
| **hash / SHA** | a commit's unique ID, e.g. `a1b2c3d` (short form of a 40-character code) |
| **parent** | the commit just before this one; a merge commit has two |
| **working folder** | the files you see and edit |
| **staging area / index** | what will go into the next commit — `git add` puts things there |
| **untracked** | a file Git sees but has never been told to record |
| **branch** | a label pointing at one commit; it moves forward when you commit |
| **HEAD** | where you are now — usually the branch you checked out |
| **remote** | a copy of the repo somewhere else; ours is on GitHub |
| **origin** | the default name of the remote you cloned from |
| **`origin/staging`** | your computer's last-known view of GitHub's `staging` (updated by fetch/pull) |
| **upstream** | the remote branch your local branch pushes to and pulls from (set with `-u`) |
| **clone** | download a full copy of a repo, with all its history |
| **push** | send your commits to the remote |
| **fetch** | download new commits from the remote, change nothing of yours |
| **pull** | fetch, then merge into your current branch |
| **merge** | bring another branch's work into the current branch |
| **merge base** | the last commit two branches have in common |
| **fast-forward** | a merge where Git only moves the label; no new commit |
| **merge commit** | a commit with two parents that joins two branches |
| **conflict** | both sides changed the same lines; Git asks you to choose |
| **rebase** | replay your commits on top of another branch (they get new hashes) |
| **stash** | a local pile where you park uncommitted changes for a while |
| **revert** | a new commit that undoes an earlier one, without changing history |
| **cherry-pick** | copy one commit's change onto your current branch as a new commit |
| **pull request (PR)** | GitHub's page to propose, review and merge a branch into another |
| **base / compare** | in a PR: the branch it goes into / the branch it comes from |
| **review** | a teammate reads a PR and comments, approves or requests changes |
| **issue** | a task or bug written down on GitHub |
| **CI** | automatic checks that run on every PR (GitHub Actions) |
| **fork** | your own copy of someone else's GitHub repo, under your account |

---

## 2. Terminal basics

These aren't Git — they're the terminal commands the exercises use.

| Command | What it does |
|---|---|
| `pwd` | **p**rint **w**orking **d**irectory — which folder you're in |
| `cd <folder>` | go into a folder. `cd ..` goes up one, `cd ~` goes home |
| `ls` / `ls -a` | list files / including hidden ones (names starting with `.`) |
| `mkdir <name>` | make a new folder |
| `cat <file>` | print a file's contents |
| `echo "text" > file` | write text to a file, **replacing** what was there |
| `echo "text" >> file` | **add** a line to the end of a file |
| `code .` | open the current folder in VS Code |
| `clear` | clear the screen |
| `q` | leave a scrolling screen (`git log`, `git diff`) |
| `Ctrl+C` | stop the running command |
| `↑` arrow | bring back the previous command |
| `Tab` | auto-complete a file, folder or branch name |

---

## 3. One-time setup

```bash
git config --global user.name "Your Name"
```
The name stamped on every commit you make. `--global` = for all repos on this computer.

```bash
git config --global user.email "you@example.com"
```
The email on every commit. Use the one on your GitHub account so GitHub links the commits
to your profile.

```bash
git config --global core.editor "code --wait"
```
Which editor Git opens when it needs a message (e.g. a merge). `--wait` makes Git wait
until you close the tab.

```bash
git config --global core.autocrlf true
```
Windows only. Converts line endings: LF in the repo, CRLF in your files. See section 13.

```bash
git config --global pull.rebase true
```
Optional. Makes `git pull` rebase instead of merge. See section 10.

```bash
git config --list --global
```
Shows all your global settings, to check them.

---

## 4. Starting a repo

```bash
git init -b main
```
Turns the current folder into a new repo: creates `.git` and names the first branch `main`.
Use for a brand-new project. Nothing is on GitHub yet.

```bash
git clone https://github.com/<owner>/<repo>.git
```
Downloads an existing GitHub repo into a new folder, with all history and branches. Sets up
`origin` to point at that URL. You only clone once; after that you `fetch` / `pull`.

---

## 5. Saving work: status, add, commit

```bash
git status
```
**Run this all the time.** Shows which branch you're on, which files are changed, which are
staged, which are untracked, and whether you're ahead of or behind GitHub.
Red = not staged. Green = staged.

```bash
git add <file>
git add <folder>/
git add .
```
Puts changes into the staging area — "include this in the next commit".
`git add .` stages everything changed in the current folder and below. Check `git status`
first so you don't stage something you didn't mean to.

```bash
git commit -m "feat(login): add remember-me checkbox"
```
Saves everything staged as one new commit, with that message. The branch label moves to it.
Message style for this repo: `type(scope): what changed` — see CONTRIBUTING.md.

```bash
git commit -am "fix: correct typo"
```
`-a` stages every **already-tracked** file that changed, then commits. Does **not** pick up
new files — those still need `git add`.

```bash
git commit --no-edit
```
Commit using the message Git already prepared (used to finish a merge) without opening an editor.

---

## 6. Looking at history and changes

```bash
git log
```
Full history of the current branch, newest first: hash, author, date, message. `q` to leave.

```bash
git log --oneline
```
One line per commit: short hash + message. The most useful view.

```bash
git log --oneline --graph --all
```
All branches as a drawn tree. Use it to *see* branches, merges and where labels point.

```bash
git log --oneline HEAD..origin/staging
```
Commits on `origin/staging` that your current branch doesn't have — "what am I missing?"
Swap the sides (`origin/staging..HEAD`) for "what do I have that staging doesn't?"

```bash
git show <hash>
git show HEAD
```
One commit's details and exactly what it changed.

```bash
git diff
```
Changes in your files that are **not staged yet**. `+` lines added, `-` lines removed.

```bash
git diff --staged
```
Changes that **are staged** — what the next commit will contain.

```bash
git diff staging..<your-branch>
```
Everything your branch changes compared to `staging` (what a PR would show).

---

## 7. Branches

```bash
git branch
```
Lists local branches. `*` marks the one you're on.

```bash
git branch -a
```
Lists local **and** remote-tracking branches (`remotes/origin/...`).

```bash
git checkout <branch>
```
Moves HEAD to that branch and rewrites your files to match its snapshot. Commit (or finish)
your changes first — Git refuses if switching would overwrite uncommitted work.

```bash
git checkout -b <new-branch>
```
Creates a new branch at your current commit **and** checks it out. Always do this from an
up-to-date `staging`:
```bash
git checkout staging
git pull
git checkout -b sk/feat/my-change
```

```bash
git branch -d <branch>
```
Deletes a local branch label. Only works if it's merged, so you can't lose work by accident.
After a **Squash and merge** it refuses ("not fully merged") because squash made a new
commit — check the PR is merged, then use `-D`.

```bash
git branch -D <branch>
```
Deletes it even if not merged. Its commits become unreachable — use only for practice
branches you really don't want.

```bash
git branch -vv
```
Lists local branches with the GitHub branch each is linked to (`[origin/...]`) and whether
it's ahead or behind.

```bash
git fetch --prune
```
Fetch, and also forget `origin/...` labels for branches that were deleted on GitHub.

```bash
git push origin --delete <branch>
```
Deletes the branch on GitHub (same as the **Delete branch** button after merging a PR).

---

## 8. Merging

```bash
git merge <branch>
```
Brings `<branch>`'s commits into the branch you're on.
- If your branch has nothing new → **fast-forward**: the label just moves.
- If both sides have new commits → **merge commit** with two parents.
- If both changed the same lines → **conflict**.

```bash
git merge <branch> --no-edit
```
Same, but accepts the default merge-commit message without opening an editor.

**Resolving a conflict:**
1. `git status` — lists files under *both modified*.
2. Open each one. Between `<<<<<<< HEAD` and `=======` is your side; between `=======` and
   `>>>>>>> <branch>` is theirs. In VS Code use **Accept Current / Incoming / Both**.
3. Make the file correct and remove every marker line.
4. `git add <file>` — "this one is resolved".
5. `git commit --no-edit` — finishes the merge.

```bash
git merge --abort
```
Stop a merge in the middle and put everything back as it was before it started.

---

## 9. Talking to GitHub: remote, push, fetch, pull

**When do you type `origin`?** Almost never. Once a branch has an **upstream** (the GitHub
branch it's linked to), plain `git push`, `git pull` and `git fetch` know where to go.

| Situation | Command | Why |
|---|---|---|
| Branch came from GitHub (`clone`, or `git checkout staging` when only `origin/staging` existed) | `git pull` / `git push` | upstream was set automatically |
| New branch you made with `checkout -b`, **first** push | `git push -u origin <branch>` | GitHub doesn't have it yet; `-u` sets the upstream |
| Same branch, every push after that | `git push` | upstream is remembered |
| Downloading updates | `git fetch` | `origin` is the only remote, so it's the default |
| Deleting a branch on GitHub | `git push origin --delete <branch>` | you name the remote and branch explicitly |

`git status` tells you: *"Your branch is up to date with 'origin/staging'"* means an upstream is set.
`git branch -vv` shows every branch's upstream in `[brackets]`.

`origin/staging` (with a slash) is different: it's the *name of a label*, not a command
argument, so you write it in full in `git rebase origin/staging` or `git log HEAD..origin/staging`.

```bash
git remote -v
```
Lists remotes and their URLs. After cloning you'll see `origin` twice (fetch and push).

```bash
git push -u origin <branch>
```
First push of a new branch: creates it on GitHub and sets the **upstream** (`-u`) so Git
remembers the link.

```bash
git push
```
Later pushes on the same branch. Sends commits GitHub doesn't have yet. Refused if GitHub has
commits you don't — pull first.

```bash
git fetch
```
Downloads new commits and branches from GitHub and updates `origin/...` labels. Changes
**none** of your branches or files, so it's always safe. Follow with `git status` or
`git log --oneline --graph --all` to see what came in.

```bash
git pull
```
`fetch` + `merge` of the upstream into your current branch. Can cause a conflict, like any merge.

```bash
git pull --rebase
```
`fetch` + `rebase` instead of merge — your commits go on top, no merge commit.

```bash
git push --force-with-lease
```
Overwrite your branch on GitHub — needed after a rebase, because your commits got new hashes.
Refuses if someone else pushed to the branch since you last fetched. **Only on your own branch.**
Never use plain `--force`.

---

## 10. Rebase

```bash
git rebase origin/staging
```
Takes your branch's commits off, moves the branch to the tip of `origin/staging`, and replays
your commits on top, one by one. Result: a straight-line history, as if you'd started today.
Your commits get **new hashes**, so push with `--force-with-lease`.

Run `git fetch` first so `origin/staging` is current.

```bash
git rebase --continue
```
After fixing a conflict mid-rebase (edit file → `git add <file>`), replay the next commit.

```bash
git rebase --abort
```
Give up and return the branch to exactly how it was before the rebase.

**Merge or rebase to catch up?**

| | `git merge origin/staging` | `git rebase origin/staging` |
|---|---|---|
| History | keeps the fork + merge commit | straight line |
| Changes existing commits? | no | yes — new hashes |
| Push after | `git push` | `git push --force-with-lease` |
| Use on shared branches? | yes | **never** — own branch only |

---

## 11. Stash, revert, cherry-pick

### Stash — put unfinished work aside

```bash
git stash
git stash push -m "half-done login form"
```
Takes your uncommitted changes (staged and unstaged) off the working folder and saves them
in a pile called the **stash**. Your folder goes back to the last commit, so you can
checkout another branch or pull. `-m` gives the entry a name so you can find it later.

```bash
git stash -u
```
Same, but also includes **untracked** (new) files. Plain `git stash` leaves them behind.

```bash
git stash list
```
Shows the pile: `stash@{0}` is the newest, `stash@{1}` the one before, and so on.

```bash
git stash show -p stash@{0}
```
What a stash entry contains, as a diff.

```bash
git stash pop
```
Puts the newest stash back into your folder **and** removes it from the pile.
If it conflicts with what's there now, resolve like a merge; the entry is then kept,
so run `git stash drop` once you're done.

```bash
git stash apply stash@{1}
```
Puts a stash back but **keeps** it in the pile (useful to apply it on several branches).

```bash
git stash drop stash@{0}
git stash clear
```
Delete one entry / delete them all. Gone for good — check `git stash list` first.

A stash is **local only** — it's never pushed. Don't keep work there for days; commit it on
a branch instead.

### Revert — undo a commit with a new commit

```bash
git revert <hash>
```
Makes a **new** commit that does the exact opposite of `<hash>` (lines it added are removed,
lines it removed come back). History is not changed — the old commit stays, and the revert
sits on top. That's why it's the safe way to undo something already on `staging` or `main`.
Opens the editor for the message; add `--no-edit` to accept `Revert "<original message>"`.

```bash
git revert -m 1 <merge-hash>
```
Reverting a **merge commit** needs `-m 1`: "keep parent 1 (the branch it was merged into),
undo what came from the other side".

```bash
git revert --continue
git revert --abort
```
After fixing a conflict (`git add <file>`) / give up and go back.

On GitHub, a merged PR has a **Revert** button: it makes a branch with the revert commit and
opens a PR for it.

### Cherry-pick — copy one commit to another branch

```bash
git cherry-pick <hash>
```
Takes the change made by one commit (from any branch) and applies it to your current branch
as a **new** commit (new hash, same message and change). Use it when you need *one* fix from a
branch without merging the whole branch.

```bash
git cherry-pick <hash1> <hash2>
```
Several commits, applied in that order.

```bash
git cherry-pick --continue
git cherry-pick --abort
```
After fixing a conflict (`git add <file>`) / give up and go back.

Don't overuse it: the same change now exists twice with different hashes, and merging those
branches later can conflict. If you need most of a branch, merge it.

| | Stash | Revert | Cherry-pick |
|---|---|---|---|
| Works on | uncommitted changes | a commit | a commit |
| Makes a commit? | no | yes, the opposite change | yes, a copy |
| Changes history? | no | no | no |
| Shared with GitHub? | never | when you push | when you push |

---

## 12. GitHub features

### The repo page
- **Code** tab — files of the selected branch. The branch dropdown switches branch.
  The README is shown below the file list.
- **Commits** link (clock icon) — history of the branch, same as `git log`.
- **Branches** — every branch, how far ahead/behind the default branch it is.

### Pull requests
- **New pull request** → choose **base** (where it goes: `staging`) and **compare** (your branch).
- **Conversation** tab — description, comments, review status, merge button.
- **Commits** tab — the commits in the PR.
- **Checks** tab — results of GitHub Actions.
- **Files changed** tab — the diff. Click `+` on a line to comment on it.
- **Review changes** — reviewer chooses *Comment*, *Approve* or *Request changes*.
- A PR follows its branch: push more commits and the PR updates.
- **Edit** (next to the title) changes the title or the base branch.
- **Draft PR** — "not ready for review yet". Mark *Ready for review* later.
- Merge buttons:
  - **Create a merge commit** — your commits + a merge commit.
  - **Squash and merge** — all your commits become one.
  - **Rebase and merge** — your commits copied on top, no merge commit.
- **Delete branch** after merging keeps the branch list clean.
- *"This branch has conflicts"* — fix locally (merge or rebase `origin/staging` into your
  branch, resolve, push), or use **Resolve conflicts** in the browser for simple cases.

### Editing in the browser
Open a file → ✏️ → edit → **Commit changes**. Choose *Create a new branch* to get a PR
instead of committing straight to the branch. Handy for small text fixes.

### Issues
A to-do or bug report. Has a number (`#12`), labels, assignees and comments.
Write `Closes #12` in a PR description and the issue closes when the PR merges into the
default branch. Mention `#12` anywhere to link to it.

### GitHub Actions (CI)
YAML files in `.github/workflows/` describe jobs GitHub runs on its own machines when
something happens (a push, a PR). Ours, `pr-checks.yml`, runs on every PR into `staging` or
`main` and checks:
- only `staging` may go into `main`
- the branch name looks like `sk/feat/name`
- every commit message looks like `type(scope): message`

A ✅ or ❌ shows on the PR. Click **Details** to read the log. The **Actions** tab lists
every run. Free and unlimited for public repos.

### Branch protection (rulesets)
Settings → Branches → **Add branch ruleset**, target `main` and `staging`:
- **Require a pull request before merging** — no direct pushes.
- **Require status checks to pass** → `rules` — a red ❌ blocks the merge button.
- **Block force pushes** — nobody can rewrite these branches.
- **Required approvals** — only if someone else can review; you can't approve your own PR.

### Default branch
Settings → General → Default branch. The branch PRs target by default and that
`git clone` checks out. Set it to `staging` — our work repos do the same.

### Collaborators
Settings → Collaborators → **Add people**. They can then push branches and review PRs.

### Forks
**Fork** copies someone's repo to your account. You push to your fork and open a PR back
to the original. Used for repos you can't push to (e.g. open source). Inside a team,
collaborators push branches to the same repo instead.

### Profile and notifications
Your green contribution graph counts commits made with your GitHub email.
The 🔔 bell shows review requests and mentions (`@username`).

---

## 13. Special files in this repo

| File | Purpose |
|---|---|
| `README.md` | the front page — shown on GitHub under the file list |
| `CONTRIBUTING.md` | our rules: branch names, commit messages, PRs |
| `.gitignore` | files Git must never track: secrets (`.env`), logs, `node_modules/`, `Thumbs.db` |
| `.gitattributes` | `* text=auto` — line endings stored as LF, each computer gets its own style |
| `.github/pull_request_template.md` | pre-fills every new PR's description |
| `.github/workflows/pr-checks.yml` | the CI checks described above |

⚠️ `.gitignore` only stops *new* files being tracked. If a password or key was ever
committed, it stays in the history even after you delete the file. Treat it as leaked and
change it.

---

## 14. The everyday workflow

```bash
# 1. start from the latest staging
git checkout staging
git pull

# 2. make your branch
git checkout -b sk/feat/short-name

# 3. work in small steps
git status
git add <files>
git commit -m "feat(scope): what changed"

# 4. share it
git push -u origin sk/feat/short-name
#    → GitHub: open PR, base = staging, fill the template, ask for review

# 5. staging moved while you worked? catch up
git fetch
git rebase origin/staging
git push --force-with-lease

# 6. after the PR is merged
git checkout staging
git pull
git branch -d sk/feat/short-name
```

---

## 15. Golden rules

1. **`git status` before and after everything.**
2. Never commit straight to `main` or `staging` — always a branch and a PR.
3. Start every branch from an up-to-date `staging`.
4. Small commits that each do one thing, with clear messages.
5. Fetch often; catch up with `staging` before opening a PR.
6. Rebase and force-push only your own branch — never `main`, `staging`, or a shared branch.
   Always `--force-with-lease`, never `--force`.
7. To undo something already on `staging` or `main`, `git revert` it through a PR.
8. Never commit secrets.
9. Read your own diff (`git diff --staged`, or *Files changed* on the PR) before asking for review.
