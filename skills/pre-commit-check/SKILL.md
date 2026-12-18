---
name: pre-commit-check
description: Review staged (or unstaged) changes before committing and report blocking problems, such as leftover debug code, possible secrets, unrelated files, failing lint, types, or tests. Use when the user says they are about to commit, asks for a pre-commit check, or asks "is this ready to commit".
---

# Pre-commit check

Catch the things that are embarrassing to find in review. Report only; do not commit, and do not fix anything unless the user asks.

## 1. Decide what is being checked

```bash
git status --short
git diff --cached --stat
```

- If something is staged, check the staged changes (`git diff --cached`).
- If nothing is staged, check the working tree (`git diff`) plus untracked files, and say that this is what you did.

## 2. Read every changed hunk

Look for the following, and record each hit as `path:line` with a one-line reason.

**Blockers**
- Possible credentials: API keys, tokens, passwords, private keys, connection strings with embedded passwords, or files such as `.env`, `*.pem`, `id_rsa`. Report the file and line only. Never print the value itself.
- Merge conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
- Focused or skipped tests left in by accident: `.only`, `fdescribe`, `fit`, `@pytest.mark.skip` without a reason, `t.Skip()` without a reason.
- Code that cannot work: references to names that do not exist, an import of a file that was not added, a half-finished function.

**Warnings**
- Debug leftovers: `console.log`, `print(`, `fmt.Println`, `debugger`, `breakpoint()`, `dbg!`, when the surrounding file does not otherwise log that way.
- Commented-out code blocks and new `TODO`/`FIXME` without an owner or issue link.
- Files that do not belong to this change: editor config, OS files, build output, large binaries, unrelated formatting churn.
- Lockfile changed without a manifest change, or the reverse.
- Changed behavior with no test change anywhere in the diff.

## 3. Run the project's checks

Find the commands in this order: `CLAUDE.md`, then `package.json` scripts / `Makefile` / `pyproject.toml` / `justfile`, then CI config. Run whichever exist, scoped to changed files when the tool supports it:

1. Formatter in check mode
2. Linter
3. Type checker or compiler
4. Tests related to the changed files; the full suite only if it is fast or the user asks

If you cannot find a command, say which check was skipped and why. Do not invent one.

## 4. Report

```
Checked: staged changes, 6 files, +120 / -34

BLOCKERS (1)
- src/api/client.ts:42  hardcoded value assigned to `apiKey`; move it to an environment variable

WARNINGS (2)
- src/api/client.ts:88  console.log left in
- src/utils/date.ts     behavior changed, no test touched

CHECKS
- lint       pass
- typecheck  pass
- tests      FAIL  2 failing in tests/date.test.ts (output below)

Verdict: not ready. Fix the blocker and the failing tests.
```

Rules for the report:
- Verdict is exactly one of `ready`, `ready with warnings`, `not ready`. Any blocker or any failing check means `not ready`.
- Include the relevant failure output, trimmed to the lines that matter.
- If there is nothing to report, say `ready` in one line. Do not invent findings to look thorough.
- When ready, offer a commit message that follows the style of `git log --oneline -10`.
