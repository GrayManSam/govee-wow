# Engineering instructions — govee-wow

Shared entry point for every coding agent (Claude Code, Antigravity/Gemini, Codex, Grok).
Agent-specific overlays (`CLAUDE.md`, `GEMINI.md`) only add deltas for that agent.

Before making changes, read this file and `README.md` (if present), and check `git status`.

## Scope & Stack
- **Purpose:** Local-network World of Warcraft light show controller for Govee LAN lights (no cloud).
- **Stack:** WoW `addon/`, CLI `bin/`, `systemd/` units, `install.sh`.

## Non-negotiables
- Smallest testable change; verify before handing back.
- Never commit secrets, `.env` files, credentials, or local machine state.
- Never weaken checks or force-push to `main`/`master`.

## Commands
- Shell check: `bash -n install.sh`
- Never commit real local IP/device configs; edit `config.example.json` instead.

## Before handing back
Summary; files changed; checks run with results; open questions or risks.
