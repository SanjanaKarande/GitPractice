# 05 — Stash, revert, cherry-pick

Three tools for everyday situations:

| Situation | Tool |
|---|---|
| "I'm in the middle of something, but I need to switch branch / pull right now" | **stash** |
| "A commit that's already on `staging` is wrong — take it back out" | **revert** |
| "I need just that one commit from another branch, not the whole branch" | **cherry-pick** |

---

## Part 1 — Stash

### The idea

You're halfway through a change on your branch. It isn't ready to commit. Then:
- a teammate asks you to check something on `staging`, or
- `git pull` refuses: *"Your local changes would be overwritten"*.

`git checkout` refuses too, if your changes touch files the other branch has different.
And if it *doesn't* refuse, your half-done changes come along to the other branch, which
is rarely what you want. You need your folder clean **without losing** the half-done work.

**`git stash`** lifts your uncommitted changes out of the folder and puts them on a pile:

```
 working folder (dirty)  ──git stash──▶  stash pile:  stash@{0}  "WIP on sk/docs/faq"
 working folder (clean)  ◀─git stash pop──
```

- The folder goes back to exactly the last commit.
- The pile is a stack: newest on top as `stash@{0}`, older ones `stash@{1}`, `stash@{2}`…
- `pop` = put the top one back **and** remove it from the pile.
  `apply` = put it back but **keep** it on the pile.
- The stash lives only on your computer. It's never pushed to GitHub.

By default stash takes changes to **tracked** files only. Brand-new files stay where they
are unless you add `-u` (*include untracked*).

### Try it

```bash
cd ~/Documents/GitPractice
git checkout staging
git pull
git checkout -b sk/docs/faq
echo "# FAQ" > FAQ.md
git add FAQ.md
git commit -m "docs: start the FAQ"

# start more work, don't commit it
echo "Q: What is a branch?" >> FAQ.md
echo "scratch notes" > todo.txt        # a new, untracked file
git status                             # FAQ.md modified, todo.txt untracked
```

Now pretend you must look at `staging` right away:

```bash
git stash -u -m "faq questions in progress"   # -u: take todo.txt too
git status                             # clean!
ls                                     # todo.txt is gone (it's in the stash)
git stash list                         # stash@{0}: On sk/docs/faq: faq questions in progress

git checkout staging                   # look around...
git checkout sk/docs/faq               # ...come back

git stash show -p stash@{0}            # what's inside
git stash pop                          # changes back, entry removed
git status                             # FAQ.md modified, todo.txt back
git stash list                         # empty
```

Finish up:

```bash
rm todo.txt
git commit -am "docs: add first FAQ question"
git push -u origin sk/docs/faq
```

Open a PR into `staging` and merge it — exercise 02 if you need a reminder.

**If `pop` conflicts** (the branch changed the same lines while the work was stashed): fix
the file like in exercise 03, `git add <file>`. Git keeps the entry in this case, so remove
it yourself with `git stash drop`.

---

## Part 2 — Revert

### The idea

A commit is already merged into `staging` and it turns out to be wrong. Everyone has it.
You can't delete it from history — that would break everyone's copy (remember the golden
rule from exercise 04).

**`git revert`** doesn't delete anything. It adds a **new** commit that is the exact
opposite of the bad one:

```
A ◀── B ◀── C ◀── D ◀── C̄          C = the bad commit
                         C̄ = "Revert C": removes what C added, adds back what C removed
```

The history still shows that `C` happened *and* that it was undone, which is honest and
safe for a shared branch. The revert goes through a normal branch and PR, like any change.

### Try it

Undo the web edit to `First_file` you made in exercise 04:

```bash
git checkout staging
git pull
git log --oneline -- First_file        # history of that one file; find the web-edit commit
git checkout -b sk/fix/revert-web-edit
git revert <hash> --no-edit            # paste the hash you found
git log --oneline -3                   # new commit: Revert "docs: edit first file from the web"
git show HEAD                          # red/green are the opposite of the original commit
cat First_file                         # back to the old text
git push -u origin sk/fix/revert-web-edit
```

`git log -- First_file`: the `--` means "what follows is a file name, not a branch", and
the log shows only commits that changed that file.

Open a PR into `staging` and merge it. (The CI accepts commit messages starting with
`Revert` as well as `type(scope):`.) Then tidy up as usual: `git checkout staging`,
`git pull`, `git branch -d sk/fix/revert-web-edit`.

Also look on GitHub: open any merged PR — there's a **Revert** button that does all of the
above for you and opens a PR.

**Reverting a merge commit** needs one more flag: `git revert -m 1 <hash>`. A merge has two
parents, and `-m 1` says "keep the branch it was merged *into*, undo what came *in*".

---

## Part 3 — Cherry-pick

### The idea

**`git cherry-pick <hash>`** copies the change made by one commit onto the branch you're on,
as a new commit:

```
            E ◀── F ◀── G        (other branch — you only want F)
           /
A ◀── B ◀── C                    (your branch)

after  git cherry-pick F:

A ◀── B ◀── C ◀── F'             F' = same change and message as F, new hash
```

When it's useful:
- A fix sits on a branch that isn't ready to merge, but you need the fix now.
- You committed on the wrong branch — copy the commit to the right one.
- A teammate's experiment branch has one good commit worth keeping.

Use it for one or two commits. The change now exists twice with different hashes, and
merging both branches later can conflict. Need most of a branch? Merge it instead.

### Try it

On your local practice branch from exercise 01, so nothing reaches GitHub:

```bash
git checkout sk/docs/playground
git checkout -b sk/feat/experiment
echo "coffee" >> playground/list.txt
git commit -am "feat: add coffee"
echo "# Recipes" > playground/recipes.txt
git add playground/recipes.txt
git commit -m "feat: start recipes"
echo "cake" >> playground/list.txt
git commit -am "feat: add cake"
git log --oneline -3                   # note the hash of "feat: start recipes"

git checkout sk/docs/playground
git cherry-pick <hash>                 # only the recipes commit
git log --oneline -3                   # "feat: start recipes" is here with a NEW hash
ls playground                          # recipes.txt is here
cat playground/list.txt                # no coffee, no cake — only that one commit came
```

Compare the two hashes: `git log --oneline --graph sk/docs/playground sk/feat/experiment`.
Same message, different hash — because the parent is different (exercise 01).

**If it conflicts:** fix the file, `git add <file>`, `git cherry-pick --continue`.
Or give up with `git cherry-pick --abort`.

---

## Clean up the practice branches

The practice branches were never pushed, so deleting them only removes them from your
computer. `-D` because they were never merged into `staging`:

```bash
git checkout staging
git branch -D sk/docs/playground sk/feat/eggs sk/feat/tea sk/feat/experiment
git branch                             # only real branches left
```

The `playground/` folder disappears with them — it only ever existed on those branches.

---

## What just happened

- **Stash** parked your unfinished FAQ work, let you visit `staging` with a clean folder,
  then put it back.
- **Revert** undid an already-merged commit with a new commit, through a normal PR —
  nothing in history was changed or lost.
- **Cherry-pick** copied one commit to another branch as a new commit, leaving the rest behind.

## Check yourself

<details><summary>1. You have uncommitted changes and need to pull. What do you do?</summary>
<code>git stash</code> (add <code>-u</code> if there are new files), <code>git pull</code>, <code>git stash pop</code>.
</details>
<details><summary>2. What's the difference between <code>stash pop</code> and <code>stash apply</code>?</summary>
Both bring the changes back. <code>pop</code> removes the entry from the pile; <code>apply</code> keeps it.
</details>
<details><summary>3. Can a teammate see your stash?</summary>
No. Stashes are local and never pushed.
</details>
<details><summary>4. A bad commit is on <code>staging</code>. Why revert instead of deleting it?</summary>
Others already have it. Deleting it rewrites shared history. A revert adds a new commit
on top, so everyone just pulls it like any other change.
</details>
<details><summary>5. After a revert, is the bad commit still in <code>git log</code>?</summary>
Yes. Both the original commit and the revert commit are there.
</details>
<details><summary>6. Does a cherry-picked commit keep its hash?</summary>
No. Same change and message, but a new parent, so a new hash.
</details>
<details><summary>7. You need 8 of the 10 commits on a branch. Cherry-pick?</summary>
No. Merge the branch (and revert what you don't want, if needed).
</details>
