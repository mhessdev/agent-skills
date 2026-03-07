---
name: scaffold-multi-agent
description: Scaffold a new project optimized for VS Code and multiple Claude Code agents running simultaneously. Creates CLAUDE.md, .vscode config, .claude config, .gitignore, and directory structure. Use when starting a new project that needs multi-agent support.
---

# Scaffold Multi-Agent Project

Set up the current directory as a project optimized for VS Code and multiple Claude Code agents working in parallel.

## What to Do

Use the current directory name as the project name (convert hyphens/underscores to title case for display). Then create ALL of the following files and directories:

### 1. Directory Structure

Create these empty directories (use .gitkeep files to track them):

- `src/agents/`
- `src/shared/`
- `src/config/`
- `tests/`
- `docs/`

### 2. CLAUDE.md

Create `CLAUDE.md` at the project root with the following content. Replace `{PROJECT_NAME}` with the display name derived from the directory name:

```markdown
# {PROJECT_NAME}

## Project Overview
{PROJECT_NAME} — managed by HessTradingCo.

## Multi-Agent Coordination Rules

### Git Worktree Protocol
When multiple Claude Code agents run simultaneously, each agent MUST use a separate git worktree to avoid file conflicts:
- Use `claude worktree` or the VS Code "Enter Worktree" command before starting work
- Never edit files directly on `main` when other agents may be active
- Each agent works on its own branch, then merges via PR

### File Locking Convention
- Before editing a shared config file, check git status first
- If you see uncommitted changes from another agent, do NOT overwrite — ask the user
- Prefer small, focused commits over large sweeping changes

### Branch Naming
- Format: `agent/<short-description>` (e.g., `agent/add-new-module`)
- Keep branch names lowercase with hyphens

### Commit Style
- Use conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- Keep commits small and atomic — one logical change per commit

## Code Conventions
- Prefer TypeScript over JavaScript when applicable
- Use ESM imports (`import/export`), not CommonJS (`require`)
- Use `const` by default, `let` only when reassignment is needed
- Naming: camelCase for variables/functions, PascalCase for classes/components, UPPER_SNAKE for constants

## Project Structure
```
/               - Project root
/src/           - Source code
/src/agents/    - Individual agent modules
/src/shared/    - Shared utilities and types
/src/config/    - Configuration files
/tests/         - Test files
/docs/          - Documentation
/.vscode/       - VS Code settings
```

## Testing
- Run tests before committing: verify your changes don't break existing functionality
- Write tests for new features when the project has a test framework set up

## Environment
- Do NOT commit `.env` files or secrets
- Use `.env.example` for documenting required environment variables
```

### 3. .vscode/settings.json

```json
{
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 500,
  "git.autofetch": true,
  "git.autofetchPeriod": 30,
  "git.enableSmartCommit": true,
  "git.confirmSync": false,
  "git.pruneOnFetch": true,
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.detectIndentation": false,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": true,
  "editor.minimap.enabled": false,
  "editor.wordWrap": "on",
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.tabs.enabled": true,
  "terminal.integrated.tabs.title": "${process}",
  "explorer.confirmDelete": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.sortOrder": "type",
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
    "**/build": true,
    "**/coverage": true,
    "**/.git": true
  },
  "files.exclude": {
    "**/.DS_Store": true,
    "**/Thumbs.db": true
  },
  "typescript.preferences.importModuleSpecifier": "relative",
  "typescript.suggest.autoImports": true,
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/dist/**": true,
    "**/.git/objects/**": true
  }
}
```

### 4. .vscode/extensions.json

```json
{
  "recommendations": [
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "eamodio.gitlens",
    "mhutchie.git-graph",
    "gruntfuggly.todo-tree",
    "usernamehw.errorlens",
    "bradlc.vscode-tailwindcss"
  ]
}
```

### 5. .claude/settings.json

```json
{
  "permissions": {
    "allow": [
      "Read",
      "Glob",
      "Grep",
      "TodoWrite"
    ]
  }
}
```

### 6. .gitignore

```
# Dependencies
node_modules/
.pnp.*
.yarn/

# Environment
.env
.env.local
.env.*.local

# Build output
dist/
build/
out/
.next/

# IDE & OS
.DS_Store
Thumbs.db
*.swp
*.swo
*~

# Logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Test coverage
coverage/
.nyc_output/

# Temp files
tmp/
temp/
*.tmp

# Claude Code worktrees (managed separately)
.claude-worktrees/
```

### 7. Initialize Git

After creating all files:

1. Run `git init` (if not already a git repo)
2. Stage all files: `git add CLAUDE.md .gitignore .vscode/ .claude/ src/ tests/ docs/`
3. Create initial commit: `git commit -m "chore: initialize project with multi-agent config"`

## Important Notes

- Do NOT overwrite existing files without asking the user first
- If the directory already has a `CLAUDE.md` or other config files, ask before replacing
- Always use the directory name to derive the project name
- After completion, summarize what was created
