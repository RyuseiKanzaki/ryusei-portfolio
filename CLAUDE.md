# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

**ryusei-portfolio** is a personal portfolio website with web apps.

## Repository Structure

```
ryusei-portfolio/
├── CLAUDE.md              # This file
├── README.md              # Project readme
└── .claude/
    ├── settings.json      # Claude Code settings and hooks
    └── hooks/
        └── session-start.sh  # Session startup hook
```

> As the project grows, update this section to reflect the actual structure.

## Development Setup

No build tooling is configured yet. Update this section when a tech stack is chosen.

### Common stacks to consider

- **Next.js / React** — `npx create-next-app@latest`
- **Vite + React** — `npm create vite@latest`
- **Astro** — `npm create astro@latest`

Once a stack is chosen, add the relevant commands below.

## Common Commands

> Update these as the project is built out.

| Command | Description |
|---------|-------------|
| _(none yet)_ | _(add commands here)_ |

## Claude Code Session Hook

A `SessionStart` hook is registered at `.claude/hooks/session-start.sh`. It:

- Runs only in remote Claude Code on the web environments (`CLAUDE_CODE_REMOTE=true`)
- Automatically installs Node.js dependencies (`npm install`) if `package.json` exists
- Automatically installs Python dependencies if `requirements.txt` or `pyproject.toml` exists

Update `.claude/hooks/session-start.sh` when new dependency types are added.

## Notes for Claude

- This is a portfolio project — prioritize clean, readable code over heavy abstractions
- Keep web apps self-contained where possible
- Update this CLAUDE.md as the project evolves with new commands, structure, or conventions
