---
type: Style Guide
title: Repository Conventions
description: Code, documentation, privacy, and OKF bundle conventions for the Xdebug Chrome Extension repository.
resource: docs/knowledge/index.md
tags: [style, conventions, documentation, javascript]
timestamp: 2026-12-26T00:00:00Z
---

# Repository Conventions

These conventions apply to the Xdebug Chrome Extension repository — a public, zero-dependency, vanilla JavaScript Manifest V3 Chrome extension.

## Code Conventions

- **No build step:** Keep JavaScript, HTML, and CSS loadable directly by Chrome without a bundler or transpiler.
- **Manifest V3 compliance:** Do not introduce Manifest V2 APIs, persistent background pages, or inline scripts inside HTML pages.
- **JSDoc comments:** Document functions and parameters with concise JSDoc blocks matching the existing `.js` files.
- **Minimal dependencies:** Do not introduce runtime packages or external network scripts without explicit maintainer review.

## Permanent Documentation Rules

This is a **public repository**. Permanent docs (`docs/knowledge/`, `docs/user-guide/`, `docs/devops/`, and root `README.md`) must stand on their own:

- **No personal PII:** Do not commit personal email addresses, phone numbers, `@`-handles, or individual names in prose (use role terms such as "a maintainer" or "the reviewer"). Attribution in root `README.md` and `LICENSE` is exempt.
- **No machine-specific paths or secrets:** Never commit `/Users/...`, `/home/...`, tokens, API keys, or private service identifiers.
- **Explain invariants directly:** Do not use bare issue numbers, pull request numbers, or commit hashes as substitutes for an explanation.
- **No ephemeral paths:** Do not link to `work-items/` or temporary local files.
- **Verification timestamps:** In OKF concepts, `timestamp` records the UTC date the concept's claims were last verified against source (`YYYY-MM-DDTHH:MM:SSZ`). Keep it at least as recent as the newest dated entry in `# Citations`.

## OKF Bundle Rules

- **Reserved file:** `index.md` is the only reserved file at the bundle root. Do **not** create `docs/knowledge/log.md` — concept `# Citations` and git history serve as the changelog.
- **Intra-bundle links:** Use bundle-root-relative paths such as `/architecture/system-overview.md`.
- **Out-of-bundle links:** Use repo-relative paths from the file's location (for example `../../README.md`).
- **Validation:** Run `python3 scripts/okf_validate.py docs/knowledge --repo-root .` and resolve every error and warning before committing. `scripts/okf_validate.py` is kept as a verbatim vendored copy of the shared OKF validator (whose own tests live upstream), so update it by re-syncing rather than editing it locally.
- **Keep guides separated:** End-user prose belongs in `docs/user-guide/`; maintainer packaging and setup procedures belong in `docs/devops/`; technical architecture and behavior references belong in `docs/knowledge/`.

## Agent Configuration

- `agents/templates/agent-config.example.json` is the committed, sanitized schema v2 template.
- `agents/.agent-config.json` is gitignored for per-machine overrides and must not be committed.

## Related Concepts

- [Glossary](/style/glossary.md)
- [System Overview](/architecture/system-overview.md)

# Citations

- Verified 2026-12-26 against `manifest.json`, `background.js`, `content.js`, `popup.js`, `options.js`, `.gitignore`, `agents/templates/agent-config.example.json`, and `scripts/okf_validate.py`.
