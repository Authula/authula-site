# Project Guidelines

## General Principles

- Respect existing patterns in the codebase.
- Prioritise readability and maintainability above all else.
- Avoid comments as they become outdated and need to be maintained alongside the code too. Make ALL code self-explanatory as much as possible. If comments are needed, only comment what cannot be explained by code.

## Agent Skills

Skills live in `.agents/skills/` and contain the playbooks to follow for each domain.

- Always follow the **functional-solid-typescript** skill when coding in typescript.
- When in plan mode → follow the **productivity** skills.
- Always invoke and use the **don't waffle** skill by default when planning, summarising or writing documents.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
