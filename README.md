# Agent Skills

Reusable Claude Code skills by [HessTradingCo](https://github.com/HessTradingCo).

## Available Skills

### scaffold-multi-agent

Scaffold a new project optimized for VS Code and multiple Claude Code agents running simultaneously.

**What it creates:**
- `CLAUDE.md` with multi-agent coordination rules (worktree protocol, branch naming, commit style)
- `.vscode/settings.json` — auto-save, git autofetch, Prettier, TypeScript config
- `.vscode/extensions.json` — recommended extensions (Prettier, ESLint, GitLens, Git Graph, etc.)
- `.claude/settings.json` — default permissions for Claude Code
- `.gitignore` — Node.js, env files, build output, worktrees
- Directory structure: `src/agents/`, `src/shared/`, `src/config/`, `tests/`, `docs/`
- Git init + initial commit

**Install:**

```bash
npx skills add HessTradingCo/agent-skills@scaffold-multi-agent -g
```

**Usage:**

Run `/scaffold-multi-agent` in Claude Code from any new project directory.

## License

MIT
