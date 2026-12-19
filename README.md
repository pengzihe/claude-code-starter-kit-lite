# Claude Code Starter Kit (Lite)

Three ready-to-use [Claude Code](https://docs.claude.com/en/docs/claude-code) skills. They are plain Markdown files: copy them in and edit them to fit your project.

| Skill | What it does |
| --- | --- |
| [`pr-description`](skills/pr-description/SKILL.md) | Writes a PR title and body from your branch's actual diff. It fills in your repo's PR template if there is one, and never claims tests passed unless they ran. |
| [`pre-commit-check`](skills/pre-commit-check/SKILL.md) | Scans staged changes for possible credentials, conflict markers, leftover debug code and focused tests. It then runs lint, type checks and tests, and says whether the commit is ready. |
| [`debug-issue`](skills/debug-issue/SKILL.md) | Finds and proves the root cause of a bug before changing any code: pin down the symptom, reproduce it, narrow it down, then fix and verify. |

Each skill ends with a verification step and lists what it must not do. The point is that Claude checks its own work instead of just declaring it done.

## Install

As a Claude Code plugin (easiest), run these in Claude Code:

```
/plugin marketplace add pengzihe/claude-code-starter-kit-lite
/plugin install starter-kit-lite@neo-kits
```

Or copy the skills by hand. For all your projects:

```sh
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

For one project only, copy them into that project's `.claude/skills/` folder instead.

Claude Code picks up the skills automatically. You can also run one directly, for example `/pr-description`.

## Full kit

These three skills come from the [Claude Code Starter Kit](https://neopeng.gumroad.com/l/claude-code-starter-kit). The full kit is paid and adds:

- 5 more skills: write tests, refactor, write a README, upgrade dependencies, release notes
- 4 subagents: code reviewer, researcher, test fixer, docs writer
- 3 CLAUDE.md templates: TypeScript, Python, Go
- A full usage guide

## License

MIT
