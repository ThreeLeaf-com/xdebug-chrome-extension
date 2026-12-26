---
type: Security Control
title: Permissions and Privacy
description: Manifest V3 permissions, host scope, cookie security observations, storage behavior, and zero-telemetry design.
resource: manifest.json
tags: [security, privacy, permissions, cookies, manifest-v3]
timestamp: 2026-12-26T00:00:00Z
---

# Permissions and Privacy

The extension performs all work inside the browser with no analytics, telemetry, external API calls, or third-party scripts.

## Declared Permissions

| Permission | Declared Value | Observed Runtime Usage |
| --- | --- | --- |
| `activeTab` | `permissions` | Declared in `manifest.json`, though redundant while `<all_urls>` is present in `host_permissions` (`chrome.tabs.query` and `chrome.tabs.sendMessage` do not require `activeTab` under `<all_urls>`). |
| `storage` | `permissions` | Used by `options.js` via `chrome.storage.sync.get` / `chrome.storage.sync.set`. |
| `cookies` | `permissions` | Declared in `manifest.json`, though `content.js` currently uses `document.cookie` rather than the `chrome.cookies` API. |
| `<all_urls>` | `host_permissions` and `content_scripts.matches` | Matches `http://`, `https://`, `ws://`, `wss://`, and `file://` (when the user enables file URL access in Chrome); restricted browser pages such as `chrome://` remain excluded. |

## Network and Data Handling

- No `fetch`, `XMLHttpRequest`, WebSocket, or analytics SDK calls exist anywhere in the codebase.
- All extension scripts are loaded locally from the extension package; no remote code is referenced.
- User settings (`xdebugIdeKey`, `xdebugProfileTrigger`, `xdebugTraceTrigger`) are stored via `chrome.storage.sync`. If the user has Chrome Sync enabled, Chrome synchronizes those settings through the user's browser sync account.

## Observed Security and Hardening Notes

- **Cookie attributes:** `content.js` writes `document.cookie = "${name}=${value}; expires=${exp.toUTCString()}; path=/"` with a 365-day lifetime and without `SameSite` or `Secure` attributes. Because Xdebug cookies are intended for local and remote HTTP/HTTPS PHP environments, `Secure` cannot be unconditionally required on plain-HTTP local hosts, while adding `SameSite` and URI-encoding cookie values are potential hardening improvements.
- **Broad host scope:** Both `host_permissions` and `content_scripts.matches` specify `<all_urls>`, which means `content.js` loads on every eligible page even when the user only debugs specific local or staging domains.
- **Unused `cookies` permission:** Because `content.js` relies on `document.cookie`, the `cookies` permission in `manifest.json` is currently unused.
- **Public repository hygiene:** Never commit personal email addresses, machine-specific absolute paths, credentials, or private infrastructure references to documentation or configuration templates.

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Extension Manifest](/configuration/extension-manifest.md)
- [Xdebug Modes and Cookies](/features/xdebug-modes.md)
- [Options and Storage](/features/options-and-storage.md)

# Citations

- Verified 2026-12-26 against `manifest.json`, `background.js`, `content.js`, `popup.js`, `options.js`, and `privacy-policy.html`.
