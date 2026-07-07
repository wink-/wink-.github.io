# wink-.github.io Agent Instructions

## Overview

This repository is a plain static GitHub Pages profile/index site.

## Commands

- Preview locally with `python3 -m http.server 8000` from the repo root.
- Run lightweight checks with `git diff --check`.
- There is no package manager, test runner, lint command, or build step configured.

## Guardrails

- Preserve the zero-build static HTML workflow unless explicitly changed.
- Keep `index.html` self-contained unless assets are intentionally split out.
- Update `docs/` when site structure, link data, or deployment assumptions change.
- Keep README edits within the marked `PROJECT-DOCS` block unless explicitly asked otherwise.
- Do not install dependencies unless explicitly requested.

## Docs Pointers

- Start with `docs/index.md` for progressive disclosure.
- Runtime shape is documented in `docs/architecture.md`.
- Preview and validation commands are documented in `docs/setup.md`.
- Current phase and maintenance tasks are tracked in `docs/status.md`.
