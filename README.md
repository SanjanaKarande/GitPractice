# GitPractice

A sandbox repo for learning Git and GitHub from zero to the workflow we use at work.
Break things here — that's what it's for.

## How this repo is set up

```
feature branch  ──PR──▶  staging  ──PR──▶  main
 (your work)            (testing)        (production)
```

| Branch | Purpose | Who pushes to it |
|---|---|---|
| `main` | "Production". Only gets changes from `staging`. | Nobody directly — PR from `staging` only |
| `staging` | Integration / testing. All feature PRs land here first. | Nobody directly — PRs from feature branches |
| `<initials>/<type>/<short-name>` | Your work, e.g. `sk/feat/login-page` | You |

This is the same flow our real repos use: work on a branch, open a PR into
`staging`, and when `staging` is good it goes to `main` through one more PR.

## Learning path

On Windows, run every command in **Git Bash**.

Do the exercises in order — each builds on the one before.

| # | Exercise | You learn |
|---|---|---|
| 1 | [Git basics and branches](exercises/01-basics-and-branches.md) | commit, hash, the three areas, branch, HEAD, clone, push |
| 2 | [Pull requests](exercises/02-pull-requests.md) | PR into `staging`, review, merge buttons |
| 3 | [Merging and conflicts](exercises/03-merging-and-conflicts.md) | fast-forward, merge commit, resolving conflicts |
| 4 | [Fetch, pull, rebase](exercises/04-fetch-pull-rebase.md) | staying up to date, rebase, `--force-with-lease` |
| 5 | [Stash, revert, cherry-pick](exercises/05-stash-revert-cherry-pick.md) | park work, undo a pushed commit, copy one commit |
| 6 | [Everything in one place](exercises/06-everything-reference.md) | every command and GitHub feature, explained — keep it open |

Exercises 1–5 have three parts: **The idea** (read), **Try it** (type), **Check yourself**
(answer without looking, then click to check).

Full reference: [exercise 6](exercises/06-everything-reference.md) · Rules for this repo: [CONTRIBUTING.md](CONTRIBUTING.md)
