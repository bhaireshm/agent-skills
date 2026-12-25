# agent-skills

Low-token, vendor-neutral agent skills for single-app Next.js + React + TypeScript repos.

## Skills

- **`create-project-context`** ([usage guide](skills/create-project-context/USAGE.md)): Audits a repo read-only, confirms gaps and sharing mode (`personal-local` vs. `team-committed`), then creates `AGENTS.md`, thin `CLAUDE.md` / `GEMINI.md` shims, lazy-loaded `.ai/maps/` lookup tables, `.ai/memory/`, `.ai/rules/`, and `.ai/features/` (and prints an optional `.gemini/settings.json` snippet).
- **`surgical-edit`** ([usage guide](skills/surgical-edit/USAGE.md)): Applies a minimal single-file bugfix or UI tweak by reading only `AGENTS.md`, `.ai/maps/codebase-index.md`, and the target file.

## Install

Requires Node.js 22.20+ for `npx skills`.

### Antigravity, Gemini CLI, Codex & GitHub Copilot

```bash
npx skills add bhaireshm/agent-skills --skill '*' -g -y
```

```cmd
npx skills add bhaireshm/agent-skills --all -g
```

Replace `'*'` with `create-project-context` or `surgical-edit` to install just one skill, or add `-a <tool>` (`antigravity`, `gemini-cli`, `codex`, `github-copilot`) to target a single tool.

### Claude Code

```text
/plugin marketplace add bhaireshm/agent-skills
/plugin install context-kit@bhaireshm
```

Use `create-project-context@bhaireshm` or `surgical-edit@bhaireshm` instead if you only want one (don't mix with `context-kit@bhaireshm`).

## Usage

- **Codex:** `$create-project-context` or `$surgical-edit <1-sentence tweak>`
- **Claude Code / Copilot CLI:** `/create-project-context` or `/surgical-edit <1-sentence tweak>`
- **Antigravity / Gemini CLI / VS Code Copilot:** Ask naturally and name `create-project-context` or `surgical-edit`

## Update & remove

```bash
npx skills update
npx skills remove create-project-context surgical-edit -g -y
```

In Claude Code: `/plugin marketplace update bhaireshm` and `/plugin uninstall context-kit@bhaireshm`.

## License

MIT
