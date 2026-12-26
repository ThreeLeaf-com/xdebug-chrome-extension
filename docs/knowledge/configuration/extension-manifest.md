---
type: Configuration
title: Extension Manifest
description: Field-by-field reference for manifest.json in Xdebug Chrome Extension (Manifest V3).
resource: manifest.json
tags: [configuration, manifest-v3, chrome-extension]
timestamp: 2026-12-26T00:00:00Z
---

# Extension Manifest

`manifest.json` defines the extension metadata, permissions, runtime entry points, and icon assets for Google Chrome's Manifest V3 platform.

## Key Fields

| Field | Value | Notes |
| --- | --- | --- |
| `manifest_version` | `3` | Uses a service worker instead of a persistent background page. |
| `name` | `"Xdebug Chrome Extension"` | Display name in Chrome and the extensions list. |
| `version` | `"1.0.0"` | Extension package version. |
| `homepage_url` | `https://github.com/ThreeLeaf-com/xdebug-chrome-extension` | Public repository URL. |
| `permissions` | `["activeTab", "storage", "cookies"]` | See [Permissions and Privacy](/security/permissions-and-privacy.md) for usage notes. |
| `host_permissions` | `["<all_urls>"]` | Matches `http://`, `https://`, `ws://`, `wss://`, and `file://` (with user opt-in); excludes restricted pages such as `chrome://`. |
| `background.service_worker` | `"background.js"` | Handles popup message relay and toolbar icon updates. |
| `action.default_popup` | `"popup.html"` | Opens the toolbar mode switcher popup. |
| `action.default_icon` | `images/xce-icon-{016,032,048,128}.png` | Toolbar icons at 16, 32, 48, and 128 px. |
| `content_scripts` | `matches: ["<all_urls>"]`, `js: ["content.js"]` | Injects cookie management script into matched pages. |
| `icons` | `images/xce-icon-{016,032,048,128}.png` | Extension icons used in Chrome management UI. |
| `options_page` | `"options.html"` | Opens the full-tab options page. |

`manifest.json` does not define `commands` (keyboard shortcuts), `web_accessible_resources`, or a custom `content_security_policy` (so Chrome's default Manifest V3 extension CSP applies).

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Permissions and Privacy](/security/permissions-and-privacy.md)

# Citations

- Verified 2026-12-26 against `manifest.json`.
