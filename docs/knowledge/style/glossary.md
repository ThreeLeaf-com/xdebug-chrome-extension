---
type: Style Guide
title: Glossary
description: Definitions of Xdebug and Chrome Extension terms used in this repository's documentation.
resource: docs/knowledge/style/conventions.md
tags: [style, glossary, terminology]
timestamp: 2026-12-26T00:00:00Z
---

# Glossary

| Term | Definition |
| --- | --- |
| `chrome.storage.sync` | Chrome Extension storage API that persists key-value settings and optionally synchronizes them across devices when browser sync is enabled. |
| Content script | JavaScript (`content.js`) injected into matching web pages in an isolated world with access to the page's DOM and `document.cookie`. |
| IDE key | Value placed in the `XDEBUG_SESSION` cookie so Xdebug and the developer's IDE match incoming debug connections (default: `XDEBUG_ECLIPSE`). |
| Manifest V3 | Current Google Chrome extension platform generation using ephemeral service workers instead of persistent background pages. |
| OKF (Open Knowledge Format) | Markdown documentation bundle format (`docs/knowledge/`) using YAML frontmatter, `index.md`, `# Citations`, and `scripts/okf_validate.py`. |
| Service worker | Event-driven background script (`background.js`) that relays popup messages to active tabs and updates toolbar icons and tooltips. |
| Trigger value | Cookie value for `XDEBUG_PROFILE` or `XDEBUG_TRACE` checked by Xdebug when `xdebug.start_with_request=trigger` is configured on the server. |
| `XDEBUG_PROFILE` | Cookie set by the extension in Profile mode (status `2`) to request Xdebug cachegrind profiling output on PHP requests. |
| `XDEBUG_SESSION` | Cookie set by the extension in Debug mode (status `1`) to initiate an interactive Xdebug session with an IDE. |
| `XDEBUG_TRACE` | Cookie set by the extension in Trace mode (status `3`) to record a function-call execution trace on PHP requests. |

## Related Concepts

- [Repository Conventions](/style/conventions.md)
- [Xdebug Modes and Cookies](/features/xdebug-modes.md)
- [Options and Storage](/features/options-and-storage.md)

# Citations

- Verified 2026-12-26 against `manifest.json`, `background.js`, `content.js`, `options.js`, and `help.html`.
