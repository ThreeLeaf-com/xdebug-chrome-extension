---
okf_version: "0.1"
title: Xdebug Chrome Extension Technical Manual
description: Open Knowledge Format (OKF v0.1) documentation bundle for the Xdebug Chrome Extension (Manifest V3).
---

# Xdebug Chrome Extension — Technical Manual

This bundle documents the architecture, behavior, permissions, configuration, testing approach, and conventions of the Xdebug Chrome Extension. It is written for contributors and maintainers.

For end-user setup and troubleshooting, see the [User Guide](../user-guide/README.md). For local development and release packaging, see the [DevOps Guide](../devops/README.md).

## Architecture

- [System Overview](/architecture/system-overview.md) — Manifest V3 component layout, message relay flow, and current implementation notes.

## Features

- [Xdebug Modes and Cookies](/features/xdebug-modes.md) — State machine, cookie handling, toolbar icons, and popup UI states.
- [Options and Storage](/features/options-and-storage.md) — Options form fields, `chrome.storage.sync` keys, defaults, and current wiring gap.
- [Extension Pages and Assets](/features/extension-pages.md) — Help, privacy policy, terms, promotional tile, and shared footer behavior.

## Configuration

- [Extension Manifest](/configuration/extension-manifest.md) — Field-by-field reference for `manifest.json`.

## Security

- [Security](/security/index.md) — Permissions, content script injection scope, cookie attributes, and privacy properties.

## Testing

- [Testing Strategy](/testing/strategy.md) — Current manual verification checklist and documentation validation command.

## Style and Terminology

- [Conventions](/style/conventions.md) — JavaScript, HTML, CSS, permanent documentation, and OKF bundle rules for this repository.
- [Glossary](/style/glossary.md) — Definitions for Xdebug and Chrome Extension terms used across these docs.

## Validation

Run the bundle validator from the repository root:

```bash
python3 scripts/okf_validate.py docs/knowledge --repo-root .
```
