# Contributing (the rules we follow)

## 1. Never commit straight to `main` or `staging`

Always start from an up-to-date `staging`:

```bash
git checkout staging
git pull
git checkout -b sk/feat/my-change
```

## 2. Branch names

`<your-initials>/<type>/<short-description>` — lowercase, words joined by `-`.

| type | use for |
|---|---|
| `feat` | something new |
| `fix` | a bug fix |
| `docs` | only documentation |
| `refac` | restructure without changing behaviour |
| `chore` | housekeeping (configs, versions) |

Examples: `sk/feat/signup-form`, `sk/fix/login-typo`, `sk/docs/readme-steps`

## 3. Commit messages (Conventional Commits)

```
<type>(<optional scope>): <what changed, in plain words>
```

- `feat(login): add a remember-me checkbox`
- `fix(signup): stop accepting empty emails`
- `docs: explain how to open a pull request`

Rules: present tense, lowercase type, no full stop at the end, under ~70 characters.
Small commits that each do one thing beat one giant commit.

## 4. Pull requests

1. Push your branch: `git push -u origin <branch>` the first time, plain `git push` after that
2. Open a PR with **base = `staging`** (not `main`!)
3. Fill in the PR template
4. Get one review, fix comments by pushing more commits to the same branch
5. Merge, then delete the branch

