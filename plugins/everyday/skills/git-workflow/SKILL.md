---
name: git-workflow
description: Git and GitHub workflow rules for this repo. Use for any branching, committing, pushing, pull request, and branch-cleanup work — creating a branch, writing a commit, pushing, opening a PR with gh, or deleting branches after a PR is merged.
---

# Git workflow

Follow these steps exactly for all git work. The commands use POSIX shell syntax (run them with the Bash tool). `<default>` means the default branch. Find it with:

```sh
git symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@'
# fallback:
gh repo view --json defaultBranchRef -q .defaultBranchRef.name
```

> **This repo only:** `main` syncs both ways with Lovable. Never rewrite history that is already on `main`. Rebasing and `--force-with-lease` (below) are allowed **only on your own feature branch**.

---

## 1. Branches

1. Check the working tree first: `git status`. If you have uncommitted changes that aren't yours, stop and ask.
2. Update the default branch and create the new branch from it:
   ```sh
   git checkout <default>
   git pull --ff-only
   git checkout -b <type>/<ticket>-<short-description>
   ```
   If `pull --ff-only` fails, stop and tell the user. Don't merge or reset.
3. Name format: `<type>/<ticket>-<short-description>`
   - `type`: `feat` | `fix` | `hotfix` | `chore` | `refactor` | `docs` | `test` | `ci`
   - `ticket`: optional, e.g. `PROJ-123`. If there's no ticket, leave out both the ticket and its hyphen: `fix/import-pdf-headers`
   - `short-description`: 2–5 words in lowercase kebab-case
   - The whole name is at most 50 characters
   - Example: `feat/PROJ-123-user-login-page`
4. Never commit or push directly to `main`/`master`. If you're on the default branch and have changes, create a branch first (`git checkout -b ...` keeps the changes).

## 2. Commits

1. Review what changed:
   ```sh
   git status
   git diff
   ```
2. Stage files explicitly by path. Never use `git add .`, `git add -A` or `git commit -a`:
   ```sh
   git add src/lib/store.ts src/test/store.test.ts
   git diff --cached        # check exactly what will be committed
   ```
3. Make sure nothing staged is a secret, `.env*` file, key or credential, or build output (`dist/`, `.output/`, `.wrangler/`, `node_modules/`, coverage). If one is staged, unstage it with `git restore --staged <path>`, and add it to `.gitignore` if needed.
4. One logical change per commit. If the diff mixes unrelated changes, split it into separate commits.
5. Message format, [Conventional Commits](https://www.conventionalcommits.org):
   ```
   type(scope): subject

   Optional body: what changed and why, wrapped at ~72 columns.

   Closes #42
   ```
   - `type`: `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `ci`, `perf`, `style`, `build`
   - `scope`: optional, the area changed (e.g. `import`, `scenarios`, `store`)
   - Subject: imperative mood ("add", not "added"/"adds"), lowercase, no trailing period, header ≤ 72 chars
   - Footer: ticket refs (`Closes #42`, `Refs PROJ-123`) plus any attribution lines the session requires
6. Commit with a heredoc so the formatting is kept:
   ```sh
   git commit -F - <<'EOF'
   fix(import): drop running page headers from pdf text

   Headers repeated on every page were parsed as function titles.

   Closes #42
   EOF
   ```
7. If a pre-commit hook fails, fix the cause and make a **new** commit. Don't use `--no-verify` or `--amend` to get around it.

## 3. Push and PR

1. Rebase on the latest default branch:
   ```sh
   git fetch origin
   git rebase origin/<default>
   ```
   If there are conflicts, resolve them, `git add <paths>`, then `git rebase --continue`. If they're unclear, `git rebase --abort` and ask the user.
2. Run checks before pushing: `npm run lint`, `npx tsc --noEmit`, `npm test`.
3. Push:
   ```sh
   git push -u origin <branch>
   ```
   If the branch was already pushed and you rebased it, use `git push --force-with-lease origin <branch>`. Never use `--force` or `-f`.
4. Open the PR:
   ```sh
   gh pr create --base <default> --head <branch> \
     --title "type(scope): subject" \
     --body-file - <<'EOF'
   ## Summary
   One or two sentences on what this PR does and why.

   ## Changes
   - ...
   - ...

   ## Testing
   - [x] npm run lint
   - [x] npx tsc --noEmit
   - [x] npm test
   - Manual: ...

   ## Ticket
   Closes #42   (or "None")
   EOF
   ```
5. Give the user the PR URL that `gh pr create` prints. If you missed it, get it with `gh pr view --json url -q .url`.

## 4. Cleanup after the PR (mandatory, every time)

1. Check the PR state:
   ```sh
   gh pr view <branch-or-number> --json state,mergedAt,headRefName,url
   ```
   - `MERGED` → continue.
   - `CLOSED` (not merged) → **stop and ask the user** whether to delete the branch.
   - `OPEN` → **never delete**. Tell the user the PR is still open and stop.
2. Switch to the default branch and update it:
   ```sh
   git checkout <default>
   git pull --ff-only
   ```
3. Delete the local branch:
   ```sh
   git branch -d <branch>
   ```
   If `-d` refuses because the PR was squash- or rebase-merged, and step 1 confirmed `MERGED`, use `git branch -D <branch>`. Otherwise never use `-D`.
4. Delete the remote branch (skip if GitHub already deleted it on merge — the command will say "remote ref does not exist"):
   ```sh
   git push origin --delete <branch>
   ```
5. Prune and check that both branches are gone:
   ```sh
   git fetch --prune
   git branch --list <branch>                # should print nothing
   git branch -r --list "origin/<branch>"    # should print nothing
   git ls-remote --heads origin <branch>     # should print nothing
   ```
   Tell the user the cleanup is done, or say which check still shows the branch.

---

## Never

- Commit or push directly to `main`/`master`.
- Use `git push --force` or `-f`. Only use `--force-with-lease`, and only on your own feature branch.
- Rebase, amend, squash or reset commits that are already on the default branch.
- Branch from a stale default branch, i.e. without `pull --ff-only` first.
- Stage with `git add .`, `git add -A`, `git add *` or `git commit -a`.
- Commit secrets, credentials, `.env*` files, build output or `node_modules`.
- Skip hooks with `--no-verify`, or bypass commit signing.
- Mix unrelated changes in one commit, or write non-conventional commit messages.
- Push without first rebasing on `origin/<default>`.
- Delete a branch whose PR is open, or one closed without merging, unless the user confirms.
- Use `git branch -D` unless `gh pr view` confirmed `MERGED`.
- Leave a merged branch behind, locally or on the remote.
- Run interactive commands (`git rebase -i`, `git add -i`/`-p`) — they don't work in this environment.
