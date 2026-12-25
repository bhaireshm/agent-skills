# Usage: `surgical-edit`

Applies one small bugfix or UI tweak in a Next.js + React + TypeScript repo while reading only `AGENTS.md`, `.ai/maps/codebase-index.md`, and the single target file.

## Prerequisite

Run `create-project-context` once first so `AGENTS.md` and `.ai/maps/codebase-index.md` exist.

## When to use (and skip)

- **Use** for a single-file tweak: status filter pill, compact toggle sizing on mobile, callback signature fix, or responsive grid alignment.
- **Skip** when a task spans multiple layers (route + API handler + SQL migration + UI component); let the standard `AGENTS.md` lifecycle load the matching `.ai/features/` and `.ai/maps/` files instead.

## How to invoke

Start a fresh chat at the repo root and describe the symptom and expected result in one sentence:

- **Codex:**

```text
$surgical-edit Keep the card status toggle at a compact width and height on mobile so global touch-target CSS does not inflate it.
```

- **Claude Code / Copilot CLI:**

```text
/surgical-edit Fix the callback argument mismatch passed to onToggleStatus in the item list component.
```

- **Antigravity / Gemini CLI / Copilot in VS Code:**

```text
Use surgical-edit to align the user list and permissions panel side by side on desktop (lg) and stack them on mobile.
```

- **Plain browser chat:** Paste `AGENTS.md`, `.ai/maps/codebase-index.md`, and the single target file right below your one-sentence task.

## What to expect back

The skill reads only those three files, edits the single target file, runs the typecheck command from `AGENTS.md`, refreshes `.ai/memory/current-state.md`, and replies concisely:

```text
Changed: src/components/item-card.tsx
Updated context: .ai/memory/current-state.md, .ai/maps/known-gotchas.md
Typecheck (`tsc --noEmit`): exit 0 (no errors)
```

If the target is missing from `.ai/maps/codebase-index.md` or requires editing more than one file, it stops and asks before making changes.
