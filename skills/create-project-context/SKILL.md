---
name: create-project-context
description: Audit a Next.js + React + TypeScript repo read-only, ask about gaps interactively, then create or refresh a single canonical AGENTS.md and low-token .ai/ maps, memory, rules, and feature docs.
---

# Create Project Context

Inspect this single-app Next.js + React + TypeScript repository read-only first, then create a vendor-neutral, ultra-low-token memory, lookup-map, rules, and living-documentation system that works identically across Codex, Claude Code, Gemini CLI, Google Antigravity, and plain browser chats.

## Security & privacy hard rule (read first)

- NEVER read, quote, summarize, or copy contents from `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.crt`, `secrets/`, service-account JSONs, auth/session cookies, local database dumps, or tenant/customer data exports.
- Never write API keys, tokens, connection strings, tenant IDs, emails, or real customer/staff records into `AGENTS.md` or `.ai/**`.

## Grounding & zero-assumption rule (mandatory)

- NEVER invent, assume, or fill in business rules, routes, permissions, feature flags, database columns, performance budgets, deployment targets, or architectural intent from thin air.
- If anything in the application is ambiguous, contradictory, partially implemented, or missing from the codebase, STOP after Step 1 and ask me interactively—**one question at a time** with concise selectable options (referencing the file path where the confusion came from).
- Wait for my answer to each question before asking the next, and wait until all questions are resolved before creating or modifying any files in Step 2. Always include a `Skip / unknown` option; if chosen, record that item explicitly as `[unconfirmed]` instead of guessing.

## Low-token surgical lookup rule (mandatory)

- Design every file so an agent can handle a tiny change (one button, CSS rule, filter, toggle, permission check, column, or callback) by reading at most 2–3 small files instead of scanning the repo.
- Use terse one-line bullets and compact, **unpadded** Markdown tables (`Key | Value` or `Target | File | Symbol / Line` — never pad cells with alignment spaces). No prose paragraphs, no pasted code blocks, no duplicated rules across files.
- Hard line caps:
  - `AGENTS.md`: <= 110 lines (always loaded)
  - `.ai/memory/current-state.md`: <= 70 lines (loaded at session start)
  - Each `.ai/maps/*.md` file: <= 80 lines (loaded only when relevant)
  - Each `.ai/rules/*.md` file: <= 60 lines (loaded only when relevant)
  - Each `.ai/features/*.md` file: <= 70 lines (loaded only when relevant)

### Step 1: Audit the codebase (read-only)

Inspect:

1. Router mode (App Router vs Pages Router), `src/` layout, `package.json` scripts, `tsconfig.json`, `next.config.*`, and exact dev, build, typecheck, lint, test, and DB migration commands.
2. Exact file paths and exported symbol names for small targeted edits (navigation/route config, feature flags, permission guards, toggle/form callbacks, global CSS/mobile overrides, hooks, and DB clients).
3. Auth/session verification, server vs. client component boundaries (`"use client"`), data-fetching/caching patterns (avoiding redundant auth/settings round-trips and client double-fetching), database schema/migrations, and environment variable key names referenced via `process.env.*` (names only, never values).
4. Existing `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.agents/`, `.claude/`, `.gemini/`, and `.gitignore`.

Tag every extracted fact with `[verified: <path>]`. Mark every gap or contradiction as `[needs-input]`.

**Checkpoint — ask interactively before writing:** First, print a concise summary of what you verified. Then resolve all questions **one at a time**—do **not** dump every question in a single message:

- **How to present choices (vendor-neutral):** If your tool supports a native interactive question/choice prompt (e.g., `ask_question` / `AskUserQuestion`), use it to display selectable options. Otherwise (CLI or plain browser chat), show one question with numbered options (`1.`, `2.`, `3.`, plus custom reply) and wait for the user's answer before moving on.
- **Question 1 — Sharing mode (mandatory):** Ask whether these context files are:
  1. `Personal / local only` — keep out of Git via `.git/info/exclude` (solo dev)
  2. `Team / committed to Git` — commit shared context for the whole team
- **Existing `CLAUDE.md` / `GEMINI.md` (only if found):** Ask whether to merge their existing rules into the single `AGENTS.md` file:
  1. `Merge into AGENTS.md` — combine unique non-secret rules into `AGENTS.md` (keep existing files untouched unless I ask to remove/replace them)
  2. `Leave separate` — leave existing `CLAUDE.md` / `GEMINI.md` untouched
  3. `Skip / unknown` — do not merge yet
- **Remaining questions:** Ask each `[needs-input]` item, doubt, or ambiguity **one by one**, citing the file path(s) and offering 2–4 concrete options grounded in the code, plus a `Skip / unknown` option (recorded as `[unconfirmed]`) and free-text override.

Do not create or modify any files until all questions are answered or skipped.

### Step 2: Create the canonical cross-tool files

Use plain Markdown (no vendor-only frontmatter), zero duplicated rules, and obey every line cap above:

1. `AGENTS.md` (<= 110 lines — single source of truth, read every session)
   - Compact header: app summary, Next.js/React/TypeScript stack, deployment/tenant model, and sharing mode chosen in the checkpoint (`personal-local` vs `team-committed`).
   - Exact commands for dev, build, typecheck (`tsc --noEmit`), lint, test, and DB migrations.
   - Non-negotiable guardrails:
     - Sensitive-file exclusion list (never read into memory or commit).
     - Never assume unverified app behavior—ask the user when intent, permissions, or schema details are unclear.
     - Surgical read order: check `.ai/maps/codebase-index.md` before grepping or opening multiple source files for a minute change.
     - TypeScript strictness (explicit callback signatures, no unverified `any` casts).
     - Auth, tenant scoping, server-first data loading, and preventing duplicate client fetches.
     - Responsive desktop/mobile UI rules and compact control sizing under global touch CSS.
   - Compact index pointing to `.ai/maps/`, `.ai/memory/`, `.ai/rules/`, and `.ai/features/` (1 line per file describing when to open it).
   - **Mandatory Session Lifecycle Protocol**:
     - *Start of session / task:* Read `AGENTS.md` and `.ai/memory/current-state.md`, then open only the 1–2 matching `.ai/maps/`, `.ai/rules/`, or `.ai/features/` files for the exact item being edited. Ask before coding if anything is ambiguous.
     - *End of session, feature, bugfix, or refactor (automatic — do not wait to be asked):*
       1. Overwrite `.ai/memory/current-state.md` (<= 70 lines; date, git SHA or working-tree status, completed work, open issues, next step).
       2. Update the affected `.ai/maps/*.md` entry only if a file path, symbol, route, table/column, permission key, feature flag, env key name, callback signature, or gotcha changed.
       3. Update the affected `.ai/features/<feature>.md`, or create one from `.ai/features/_template.md` for a new feature.
       4. Append durable architectural, routing, permission, or schema decisions to `.ai/memory/decisions.md`.
       5. Update or add `.ai/rules/<topic>.md` when a recurring rule appears; promote to `AGENTS.md` only if needed on every task (trimming stale lines to stay <= 110 lines).
       6. Confirm no secrets or sensitive files are staged or referenced, respect the chosen sharing mode (`personal-local` vs `team-committed`), and list every modified/created context file in the final response.

2. Existing instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`):
   - **Do NOT create `CLAUDE.md`, `GEMINI.md`, or `.gemini/settings.json` by default**—use a single canonical `AGENTS.md` across tools.
   - If `CLAUDE.md` or `GEMINI.md` already exists, **ask for the user's permission first** before merging: extract their unique, non-secret rules into `AGENTS.md` (staying <= 110 lines), and do not delete or overwrite the old file(s) without explicit approval.

3. `.ai/maps/` (<= 80 lines each — lazy-loaded surgical lookup tables for minute changes)
   - `codebase-index.md`: `Minute change / UI element / logic | Exact file path | Exported symbol / selector | What to edit` (covers nav, filters, toggles, modals, forms, hooks, CSS overrides, auth, DB).
   - `schema-and-migrations.md`: `Table | PK / FK / Tenant column | Key columns & constraints | RLS / migration rule`.
   - `routes-flags-and-permissions.md`: `Route / Action | Entry file | Access (public/protected) | Permission key | Feature flag | Nav visibility rule`.
   - `contracts-and-callbacks.md`: `Component / API / Hook | Symbol | Exact TypeScript signature / payload shape | File path`.
   - `env-contract.md`: `Env var name (blank — zero values) | Scope (server / NEXT_PUBLIC_) | Reader file | Effect if unset`.
   - `known-gotchas.md`: `Symptom | Root cause | Exact fix | File path`.

4. `.ai/memory/`
   - `current-state.md` (<= 70 lines — hot working state: active milestone, completed items, open bugs/bottlenecks, out-of-scope list, next step).
   - `decisions.md` (append-only log: `YYYY-MM-DD — Decision | Why | Trade-off | Source file(s)`, seeded with 3–5 verified decisions).

5. `.ai/rules/` (<= 60 lines each — concrete rules supported by the repo)
   - `auth-data-and-perf.md` (server/client boundaries, session & settings lookups, avoiding fetch waterfalls)
   - `routing-permissions-and-flags.md` (route config, role/permission checks, feature-flag gating)
   - `ui-typescript-and-mobile.md` (responsive layout rules, global touch-target pitfalls, strict component props)
   - `security-and-secrets.md` (blocked file patterns, safe env usage, zero PII/tenant dumps in docs or commits)

6. `.ai/features/` (<= 70 lines each)
   - `_template.md` plus one file per verified route/feature module with sections: `Purpose`, `Routes & entry points`, `Data model & API`, `Permissions / feature flags`, `Edge cases & invariants`, `Verification checks`, and `Last updated`.

### Step 3: Verify without modifying app code

- Do not edit application source code or overwrite existing instruction files without showing a diff first.
- Apply the sharing choice from the checkpoint:
  - If **team-committed**: list the exact context files safe to commit (excluding local secrets/caches).
  - If **personal-only**: show the exact lines to add to `.git/info/exclude` (preferred so shared `.gitignore` stays untouched) without editing files until approved.
- Check `.gitignore` and report any missing sensitive-file entries (without modifying `.gitignore` until approved).
- Print the created file tree, line count vs. cap per file, and any `[unconfirmed]` items.
