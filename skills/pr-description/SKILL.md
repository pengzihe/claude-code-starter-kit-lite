---
name: pr-description
description: Write a pull request title and description from the current branch's commits and diff. Use when the user asks to draft, write, or improve a PR description, or is about to open a pull request.
argument-hint: "[base-branch]"
---

# PR description

Write a PR title and body that a reviewer can act on without opening the diff first.

## 1. Find the base

- If the user passed a base branch (`$ARGUMENTS`), use it.
- Otherwise run `git symbolic-ref --short refs/remotes/origin/HEAD` and strip the `origin/` prefix. If that fails, try `main`, then `master`.
- If the current branch *is* the base branch, stop and say so.

## 2. Read the change

Run these and read the output fully before writing anything:

```bash
git log --oneline <base>..HEAD
git diff --stat <base>...HEAD
git diff <base>...HEAD
```

For a diff longer than roughly 1,500 lines, read the `--stat` first, then read the diff file by file, skipping lockfiles, snapshots, and generated code.

If the repository has a PR template (`.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/`, or `docs/pull_request_template.md`), fill in that template instead of the default structure below.

## 3. Write it

**Title**: under 70 characters, imperative mood, names the behavior that changed, not the files. Follow the repo's commit convention if the log shows one (for example `fix(auth): ...`).

**Body**, default structure:

```markdown
## Why
One to three sentences: the problem or goal. Link the issue if the branch name or commits reference one.

## What changed
- Behavior-level bullets, grouped by concern, not a file listing.
- Call out anything a reviewer would not guess from the title: new dependency, schema change, config change, removed code path.

## How to test
Exact commands or click path, and what the reviewer should see.

## Risk and rollout
Only if relevant: migrations, feature flags, backward compatibility, what to watch after deploy.
```

## Rules

- Describe what the diff actually does. If the commits say one thing and the diff says another, trust the diff and mention the mismatch to the user.
- Never claim tests pass unless you ran them in this session. Say "not run" otherwise.
- Do not pad. Drop any section that would be empty; a two-line PR gets a two-line description.
- Flag, in a separate note to the user and not in the PR body, anything that looks unintended: debug output, commented-out code, unrelated files, files that look like they hold credentials.
- Output the title and body in one fenced markdown block so it can be copied. Do not run `gh pr create` or push unless the user asks.
