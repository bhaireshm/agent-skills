---
name: surgical-edit
description: Apply a minimal single-file bugfix or UI tweak in a Next.js + React + TypeScript repo by reading only AGENTS.md, .ai/maps/codebase-index.md, and the single target file.
---

# Surgical edit

Apply one small bugfix or UI tweak with minimal token usage across Codex, Claude Code, Gemini CLI, Google Antigravity, and plain browser chats.

## Security hard rule

- Never read, quote, or copy `.env`, `.env.*` (except `.env.example` key names with blank values), `*.pem`, `*.key`, `*.p12`, `*.crt`, `secrets/`, service-account JSONs, cookies, DB dumps, or tenant/PII exports.
- Never write secrets, tokens, connection strings, tenant IDs, or emails into code or `.ai/**`.

## Steps

1. Read only `AGENTS.md` and `.ai/maps/codebase-index.md` first; do not scan or grep the repo.
2. Locate the single target file and exported symbol from `codebase-index.md`, then read only that file.
3. If the target is missing from `codebase-index.md`, spans multiple files, or has any ambiguity, stop and ask before editing.
4. Make the smallest edit in that single target file without unrelated refactors or guessed types.
5. Preserve strict TypeScript callback signatures (no unverified `any`) and desktop/mobile sizing (guard compact controls against global touch-target CSS).
6. Run the typecheck command listed in `AGENTS.md` (`tsc --noEmit`) and capture the exact result.
7. Overwrite `.ai/memory/current-state.md` (<= 70 lines); update `.ai/maps/codebase-index.md` or `.ai/maps/known-gotchas.md` only if a symbol, path, or gotcha changed.
8. Reply with only: changed file path, updated `.ai/` file path(s), and exact typecheck output.
