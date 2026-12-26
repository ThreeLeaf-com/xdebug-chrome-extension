---
type: Feature
title: Options and Storage
description: Configuration form fields, chrome.storage.sync keys, default values, and current message-relay behavior.
resource: options.js
tags: [feature, options, storage, ide-key]
timestamp: 2026-12-26T00:00:00Z
---

# Options and Storage

`options.html` and `options.js` provide a settings page where users enter their Xdebug IDE key and optional trigger values for profiling and tracing.

## Storage Schema

Preferences are read from and written to `chrome.storage.sync`:

| Storage Key | Form Field ID | Trim / Default Behavior |
| --- | --- | --- |
| `xdebugIdeKey` | `#ideKey` | Trimmed on save; empty input defaults to `"XDEBUG_ECLIPSE"`. |
| `xdebugProfileTrigger` | `#profileTrigger` | Trimmed on save; stored as empty string when omitted. |
| `xdebugTraceTrigger` | `#traceTrigger` | Trimmed on save; stored as empty string when omitted. |

On form submit, `options.js` prevents default navigation, writes all three keys with `chrome.storage.sync.set`, displays `#save-status` (`"Saved!"`, `aria-live="polite"`), and hides it again after `1500` ms.

## Observed Behavior Gap

At version `1.0.0`, `options.js` persists the three `chrome.storage.sync` keys, but neither `popup.js` nor `background.js` reads `chrome.storage.sync` when sending `getStatus`, `setStatus`, or `toggleStatus` messages to `content.js`.

Because `content.js` reads `request.ideKey`, `request.profileTrigger`, and `request.traceTrigger` from the incoming message, it currently falls back to `"XDEBUG_ECLIPSE"` for all three values during normal popup and tab-event interactions.

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Xdebug Modes and Cookies](/features/xdebug-modes.md)
- [Security](/security/index.md)

# Citations

- Verified 2026-12-26 against `options.html`, `options.js`, `popup.js`, `background.js`, and `content.js`.
