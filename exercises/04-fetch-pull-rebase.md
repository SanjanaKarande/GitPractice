# 04 — Staying up to date: fetch, pull, rebase

## The idea

While you work on your branch, teammates merge their PRs into `staging`. Your branch was
made from an older `staging` and falls **behind**:

```
A ◀── B ◀── X ◀── Y          (origin/staging — others merged X and Y)
       └── C ◀── D           (your branch)
```

### fetch vs pull

- **`git fetch`** downloads new commits and updates `origin/...` labels. It changes **none**
  of your branches or files. Always safe — run it whenever you like.
- **`git pull`** = `git fetch` + `git merge` into the branch you're on.

On `staging` a pull is always a simple fast-forward, because you never commit to `staging`
yourself — your copy has nothing GitHub doesn't. That's why "start from `git pull` on
`staging`" never conflicts.

### Two ways to catch up: merge or rebase

**Merge** `origin/staging` into your branch → adds a merge commit, history keeps its shape:

```
A ◀── B ◀── X ◀── Y ◀────── M      M = merge commit, parents D and Y
       └── C ◀── D ◀────────┘
```

**Rebase** your branch onto `origin/staging` → Git takes your commits off, moves to the
new tip, and replays them one by one on top:

```
A ◀── B ◀── X ◀── Y ◀── C' ◀── D'
```

The result is a straight line, as if you'd started your work today. Note `C'` and `D'`:
they are **new commits** with new hashes (remember exercise 01 — a different parent means
a different hash). The old `C` and `D` are left behind.

### The golden rule of rebase

Because rebase *replaces* commits, only rebase **your own branch that nobody else works on**.
Never rebase `staging` or `main`. If others have the old `C` and `D`, rebasing pulls the
floor out from under them.

### Why `--force-with-lease`

After a rebase, GitHub still has the old `C ◀── D`. A normal `git push` is refused, because
it would *drop* commits from GitHub's branch. You must force it:

- `git push --force` — overwrite, no questions. Dangerous.
- `git push --force-with-lease` — overwrite **only if** GitHub's branch is still what you
  last saw. If someone pushed to it in the meantime, it refuses, so you can't wipe out
  their work. Always use this one.

| | Merge | Rebase |
|---|---|---|
| History | keeps the fork, adds a merge commit | straight line |
| Changes existing commits? | no | yes (new hashes) |
| Push afterwards | `git push` | `git push --force-with-lease` |
| Safe on shared branches? | yes | no — own branch only |

## Try it

1. Make your branch and a commit:

```bash
cd ~/Documents/GitPractice
git checkout staging
git pull
git checkout -b sk/docs/hobbies
echo "Hobbies: ..." >> notes/sanjana.md
git commit -am "docs: add my hobbies"
git push -u origin sk/docs/hobbies
```

2. Pretend to be a teammate: make `staging` move on GitHub. In the browser open
   `First_file` on `staging` → ✏️ edit → change the text → **Commit changes** → choose
   *Create a new branch* named `sk/docs/web-edit`, message `docs: edit first file from the web`
   → open the PR into `staging` → merge it.

3. Back in Git Bash, see that you're behind:

```bash
git fetch
git log --oneline --graph --all          # origin/staging has a commit you don't
git log --oneline HEAD..origin/staging   # exactly what you're missing
```

4. Rebase onto it, then push:

```bash
git log --oneline -1                     # note your commit's hash
git rebase origin/staging                # "Successfully rebased and updated refs/heads/sk/docs/hobbies"
git log --oneline -3                     # straight line: your commit on top of the web edit
                                         # — same message, NEW hash
git status                               # "Your branch and 'origin/sk/docs/hobbies' have diverged"
git push --force-with-lease
```

*"have diverged"* is expected after a rebase: GitHub still has the old commit, you have the
new one. That's exactly why the push needs `--force-with-lease`. Don't run `git pull`
here — it would merge the old commit back in.

5. Open a PR from `sk/docs/hobbies` into `staging`. GitHub shows it's up to date with
   `staging` and has just your one commit. Merge it, then tidy up as in exercise 02:

```bash
git checkout staging
git pull
git branch -d sk/docs/hobbies
```

The other way to catch up, merging instead of rebasing, would be `git merge origin/staging`
in step 4, then a plain `git push`. Both work; rebase gives the cleaner history.

### If the rebase hits a conflict

Rebase replays commits one at a time, so a conflict stops it mid-way:

```bash
# fix the file like in exercise 03, then:
git add <file>
git rebase --continue      # replay the next commit
# or give up and go back to how it was:
git rebase --abort
```

Tip — make `git pull` rebase instead of merge on your own branches:
`git config --global pull.rebase true`

## What just happened

`git fetch` showed that `staging` had moved on. `git rebase` replayed your commit on the new
tip of `staging`, giving it a new hash, and `--force-with-lease` replaced the old version on
GitHub. Your PR then contained only your change, already up to date.

## Check yourself

<details><summary>1. Can <code>git fetch</code> ever cause a conflict?</summary>
No. It only downloads and updates <code>origin/...</code>; your branches and files are untouched.
</details>
<details><summary>2. After a rebase, why does a plain <code>git push</code> get rejected?</summary>
Your commits have new hashes, so GitHub's branch would lose its old commits. Git refuses
unless you force — use <code>--force-with-lease</code>.
</details>
<details><summary>3. Can you rebase <code>staging</code>?</summary>
No. It's shared. Rebase only your own branch.
</details>
<details><summary>4. After a rebase, <code>git status</code> says your branch has diverged. Pull?</summary>
No — that would merge the old commits back. Push with <code>--force-with-lease</code>.
</details>
