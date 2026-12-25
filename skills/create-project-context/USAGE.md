# Usage: `create-project-context`

Bootstraps a low-token, vendor-neutral context setup (`AGENTS.md`, tool shims, and `.ai/` lookup maps, memory, rules, and feature docs) for a single-app Next.js + React + TypeScript repository.

## When to use

- First-time setup on a Next.js + React + TypeScript repo.
- After major structural shifts (new routes, auth/permission changes, or database schema updates).
- Skip it for small one-file fixes—use `surgical-edit` instead.

## Step 1: Start the read-only audit

Open a fresh chat at the repository root:

- **Codex:** `$create-project-context`
- **Claude Code / Copilot CLI:** `/create-project-context`
- **Antigravity / Gemini CLI / Copilot in VS Code:**

```text
Use create-project-context to audit this repo and set up AGENTS.md and .ai/.
```

- **Plain browser chat:** Upload `skills/create-project-context/SKILL.md` along with `package.json`, `tsconfig.json`, `next.config.*`, and your folder tree (never upload `.env*`, keys, certs, dumps, or tenant/customer data).

## Step 2: Answer the checkpoint questions

The skill stops before writing any files and lists verified facts alongside numbered questions:

```text
1. Sharing mode: personal-local (.git/info/exclude) or team-committed?
2. [needs-input] src/lib/auth.ts — Are admin routes gated by role name or permission key?
3. [needs-input] src/config/flags.ts — Is featureX still active or scheduled for removal?
```

Reply concisely (write `skip` or `unknown` for anything you want tagged `[unconfirmed]`):

```text
1. team-committed
2. Permission key checked on the server before rendering protected views.
3. skip
```

## Step 3: Review generated output

After you reply, the skill writes plain Markdown files within the line caps (`AGENTS.md` <= 110 lines, `current-state.md` <= 70 lines, `.ai/maps/*.md` <= 80 lines, `.ai/rules/*.md` <= 60 lines, `.ai/features/*.md` <= 70 lines) and prints:

```text
AGENTS.md (84/110)
CLAUDE.md (3 lines)
GEMINI.md (3 lines)
.gemini/settings.json (suggested snippet printed — not edited automatically)
.ai/maps/codebase-index.md (38/80)
.ai/maps/schema-and-migrations.md (32/80)
.ai/maps/routes-flags-and-permissions.md (26/80)
.ai/maps/contracts-and-callbacks.md (24/80)
.ai/maps/env-contract.md (16/80)
.ai/maps/known-gotchas.md (18/80)
.ai/memory/current-state.md (29/70)
.ai/memory/decisions.md (12 lines)
.ai/rules/*.md (4 files, <= 60 lines each)
.ai/features/_template.md + verified feature files (<= 70 lines each)
```

Verify zero app source files changed (`git status`), review any missing `.gitignore` entries it flags, and stage only safe files if you chose `team-committed`.
