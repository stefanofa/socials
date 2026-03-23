# Socials

This repository manages everything related to Stefano's social media presence: strategy, content creation, drafts, publishing history, and assets.

## Language

- All internal files (code, configs, documentation) are written in **English**.
- Content destined for publication may be in other languages (e.g. Italian) when appropriate.

## Repository organization

This repo uses **progressive disclosure**:

- **`.claude/CLAUDE.md`** (this file) — always-on rules and high-level structure. Keep it concise.
- **`.claude/context/`** — detailed reference files that CLAUDE.md points to. Read these when relevant to the task at hand.
  - `author-profile.md` — who Stefano is, his background, values, and target audience.
  - `strategy.md` — overall social media strategy, goals, and platform choices.
- **`.claude/skills/`** — Claude Code skills for specific workflows (e.g. creating posts for a given platform). Each skill may reference its own sub-files for format-specific guidance.
- **`content/`** — all content lives here. Each piece of content is a self-contained folder (e.g. `content/2026-03-22-topic/`) containing source material and a metadata file that tracks which platforms it was published on and any per-platform adaptations.

## Principles

- **Start simple, evolve incrementally.** Don't over-structure upfront. Add complexity only when needed.
- **One source of truth per content.** A piece of content lives in one folder. Cross-platform publishing is tracked via metadata, not duplication.
- **Strategy before execution.** Define goals and voice before producing content.
