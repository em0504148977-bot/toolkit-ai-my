---
name: feature-new
description: Carry a new feature from a fresh branch to a PR. Use whenever the user asks for a new feature, so each feature stays isolated and easy to test. Creates one branch from an up-to-date main, keeps exactly one commit (later changes are amended into it), pushes with --force-with-lease, and ends with a short PR title and description.
---

# feature-new

Why: every new feature lives on its own branch with exactly one commit, so it is isolated and easy to review and test.

Use classic git commands only. Run them with the Bash tool (POSIX shell syntax). Do not use `gh` or other tooling beyond `git` unless the user asks.

Repo rule (from CLAUDE.md): `main` syncs with Lovable. Never rewrite commits that are already on `main`. Amend and force-push are allowed **only on this feature branch**, and only before it is merged.

## 1. Start from an up-to-date main

```sh
git status
git checkout main
git pull --ff-only
```

- If `git status` shows uncommitted changes that are not part of this feature, stop and ask the user.
- If `git pull --ff-only` fails, stop and tell the user. Do not merge or reset.

## 2. Create the feature branch

```sh
git checkout -b feat/<short-description>
```

- Name: lowercase kebab-case, 2–5 words, at most 50 characters total. Example: `feat/scenario-export-csv`.
- Work only on this branch from now on.

## 3. First commit

1. Make the feature changes.
2. Review and stage by path. Do not use `git add .`, `git add -A` or `git commit -a`:
   ```sh
   git status
   git diff
   git add <path1> <path2>
   git diff --cached
   ```
3. Make sure nothing staged is a secret, `.env*`, credential, or build output (`dist/`, `.output/`, `.wrangler/`, `node_modules/`).
4. Commit with a heredoc:
   ```sh
   git commit -F - <<'EOF'
   feat(scope): short imperative subject

   Optional body: what changed and why.

   Co-Authored-By: Claude Haiku 5.5 <noreply@anthropic.com>
   EOF
   ```
   Subject: lowercase, imperative, no trailing period, at most 72 characters.

## 4. Further changes go into the same commit

The branch keeps exactly one commit. Do not create a second one.

```sh
git add <changed paths>
git commit --amend --no-edit
```

- Use `--amend --no-edit` to keep the message. Change the message with `git commit --amend -F - <<'EOF' ... EOF` only if the subject or body no longer matches the feature.
- Stage by path, as in step 3. Never use `-a`.
- If a pre-commit hook fails, fix the cause and amend. Do not use `--no-verify`.

## 5. Push

First push of the branch:

```sh
git push -u origin feat/<short-description>
```

After any amend, the remote branch has to be replaced. Use `--force-with-lease` (never `--force` or `-f`):

```sh
git push --force-with-lease origin feat/<short-description>
```

If the push is rejected because the remote changed, stop and ask the user. Do not force it.

## 6. Hand over the PR text

Do not open the PR yourself with `gh`. Give the user, in the final message:

- **PR title:** one line, `type(scope): short subject`.
- **PR description:** 2–4 short sentences: what the feature does and why, and how to test it. Put a `Co-Authored-By` line only in the commit, not in the description, unless the user asks.

The user opens the PR on GitHub from the pushed branch.

## Never

- Commit or push directly to `main`.
- Create a second commit on the feature branch. Amend instead.
- Amend, rebase or force-push anything that is already on `main`.
- Use `git push --force` or `-f`. Use only `--force-with-lease`.
- Use `git add .`, `git add -A` or `git commit -a`.
- Use `--no-verify` or skip hooks.
- Run interactive commands such as `git rebase -i` or `git add -i`.
