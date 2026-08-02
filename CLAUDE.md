# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

GitHub's special `.github` repository for the `GlossGenius` org — org-level defaults, not a codebase. There is no application code here and none should be added; this repo exists purely for GitHub-consumed org metadata.

## Repository Layout

| Path | Purpose |
|------|---------|
| `profile/README.md` | Renders as the GlossGenius org profile page on github.com/GlossGenius. |
| `CODEOWNERS` | Org-wide default code owners, applied to any repo in the org that doesn't define its own `CODEOWNERS`. |

## Conventions

- Changes here are org-wide defaults — a `CODEOWNERS` edit changes review routing for every repo that doesn't override it, and a `profile/README.md` edit changes the public-facing org page. Treat both as low-frequency, high-visibility changes.
- No build, test, or lint tooling applies — there is no code to run.
- Keep `profile/README.md` accurate to the current stack/mission; it's public-facing (visible to anyone viewing the GlossGenius GitHub org, including candidates and partners).
