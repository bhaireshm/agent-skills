# Usage: `create-project-context`

Bootstraps a low-token, vendor-neutral context setup (a single canonical `AGENTS.md` and `.ai/` lookup maps, memory, rules, and feature docs) for a single-app Next.js + React + TypeScript repository. It does not create `CLAUDE.md` or `GEMINI.md` by default; if they already exist, it asks permission before merging their rules into `AGENTS.md`.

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

## Step 2: Answer the checkpoint questions interactively

The skill stops before writing any files, prints a brief summary of verified facts, and then walks through questions **one at a time** with selectable options (using your tool's interactive prompt UI if supported, or numbered choices in plain chat):

```text
Question 1 — Sharing mode:
  1. Personal / local only (.git/info/exclude)
  2. Team / committed to Git
```

After you pick an option, it asks the next `[needs-input]` item with concrete options grounded in your repo (plus `Skip / unknown` to tag it `[unconfirmed]`, or a custom reply):

```text
Question 2 — src/lib/auth.ts: How are admin routes gated?
  1. Permission key checked on the server
  2. Role name checked in middleware
  3. Both role and permission key
  4. Skip / unknown (mark [unconfirmed])
```

It repeats until every ambiguity is resolved, and only writes files afterward.

## Step 3: Review generated output

After you reply, the skill writes plain Markdown files within the line caps (`AGENTS.md` <= 110 lines, `current-state.md` <= 70 lines, `.ai/maps/*.md` <= 80 lines, `.ai/rules/*.md` <= 60 lines, `.ai/features/*.md` <= 70 lines) and prints:

```text
AGENTS.md (84/110)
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
