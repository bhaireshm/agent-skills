# agent-skills

Low-token, vendor-neutral agent skills for single-app Next.js + React + TypeScript repositories, published by `bhaireshm`.

## Included skills

- **`create-project-context`** ([usage guide](skills/create-project-context/USAGE.md)): Audits a repo read-only, asks about any gaps and sharing mode (`personal-local` vs. `team-committed`), then creates canonical `AGENTS.md`, thin `CLAUDE.md` / `GEMINI.md` shims, `.gemini/settings.json`, lazy-loaded `.ai/maps/` lookup tables, `.ai/memory/`, `.ai/rules/`, and `.ai/features/`.
- **`surgical-edit`** ([usage guide](skills/surgical-edit/USAGE.md)): Applies a minimal single-file bugfix or UI tweak by reading only `AGENTS.md`, `.ai/maps/codebase-index.md`, and the single target file.

## Install globally

Requires Node.js 22.20+ when using `npx skills`.

### All tools at once (recommended)

```bash
npx skills add bhaireshm/agent-skills --skill '*' -g -y
```

Replace `'*'` with `create-project-context` or `surgical-edit` to install a single skill.

### By tool

- **Google Antigravity:**

```bash
npx skills add bhaireshm/agent-skills --skill '*' -a antigravity -g -y
# or via Antigravity CLI plugin:
agy plugin install https://github.com
```

- **Gemini CLI:**

```bash
npx skills add bhaireshm/agent-skills --skill '*' -a gemini-cli -g -y
# or natively:
gemini skills install https://github.com --path skills --consent
```

- **OpenAI Codex:**

```bash
npx skills add bhaireshm/agent-skills --skill '*' -a codex -g -y
```

- **GitHub Copilot:**

```bash
npx skills add bhaireshm/agent-skills --skill '*' -a github-copilot -g -y
```

- **Claude Code:**

```text
/plugin marketplace add bhaireshm/agent-skills
/plugin install context-kit@bhaireshm
```

To install one skill only, use `create-project-context@bhaireshm` or `surgical-edit@bhaireshm`. Pick either `context-kit@bhaireshm` or the individual entries—not both—to avoid duplicate slash commands.

## Usage

- **Codex:** `$create-project-context` or `$surgical-edit <1-sentence tweak>`
- **Claude Code / Copilot CLI:** `/create-project-context` or `/surgical-edit <1-sentence tweak>`
- **Antigravity / Gemini CLI / Copilot in VS Code:** Ask naturally and mention `create-project-context` or `surgical-edit`

See full walkthroughs in [`skills/create-project-context/USAGE.md`](skills/create-project-context/USAGE.md) and [`skills/surgical-edit/USAGE.md`](skills/surgical-edit/USAGE.md).

## Update & uninstall

- **Cross-tool (`npx skills`):**

```bash
npx skills update
npx skills remove create-project-context surgical-edit -g -y
```

- **Claude Code:**

```text
/plugin marketplace update bhaireshm
/plugin uninstall context-kit@bhaireshm
```

## Security & privacy

Both skills block reading or recording `.env*` (except `.env.example` key names with blank values), keys, certificates, `secrets/`, service-account JSONs, cookies, local DB dumps, and tenant/customer data.

## License

MIT
