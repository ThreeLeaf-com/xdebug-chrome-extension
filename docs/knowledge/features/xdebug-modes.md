---
type: Feature
title: Xdebug Modes and Cookies
description: State codes, cookie names, expiration rules, mutual exclusivity, toolbar icon mapping, and popup UI behavior.
resource: content.js
tags: [feature, cookies, xdebug, popup, icons]
timestamp: 2026-12-26T00:00:00Z
---

# Xdebug Modes and Cookies

The extension manages four mutually exclusive numeric states for the active page. State is stored directly in browser cookies via `document.cookie` inside `content.js` rather than in extension storage.

## State and Cookie Mapping

| Code | Mode | Cookie Set | Popup Label | Toolbar Tooltip | Toolbar Icon |
| --- | --- | --- | --- | --- | --- |
| `0` | Off | None (all three deleted) | `Off` | `Xdebug: Off` | `images/xce-icon-off.png` |
| `1` | Session (Debug) | `XDEBUG_SESSION` | `Debugging (Session)` | `Xdebug: Debugging Enabled` | `images/xce-icon-session.png` |
| `2` | Profile | `XDEBUG_PROFILE` | `Profiling` | `Xdebug: Profiling Enabled` | `images/xce-icon-profile.png` |
| `3` | Trace | `XDEBUG_TRACE` | `Tracing` | `Xdebug: Tracing Enabled` | `images/xce-icon-trace.png` |

## Cookie Behavior

- **Mutual exclusivity:** `setXdebugStatus` writes the cookie for the requested mode and expires the other two cookies. Setting status `0` (or any unrecognized value) expires all three cookies.
- **Expiration and path:** `setCookie` writes `${name}=${value}; expires=${exp.toUTCString()}; path=/` with a 365-day expiration window. Deletion sets `days = -1` and an empty value.
- **Status precedence:** `getXdebugStatus` checks `XDEBUG_SESSION`, then `XDEBUG_PROFILE`, then `XDEBUG_TRACE`, and returns `0` if none match the expected trigger value.
- **Toggle order:** `toggleXdebugStatus` cycles `(currentStatus + 1) % 4`: Off → Debug → Profile → Trace → Off.
- **Value encoding:** `getCookie` calls `decodeURIComponent`, while `setCookie` writes the raw value without `encodeURIComponent`.
- **Fallback trigger values:** When message payloads omit trigger fields, `content.js` defaults `ideKey` to `"XDEBUG_ECLIPSE"`, and defaults both `traceTrigger` and `profileTrigger` to `ideKey`.

## Popup UI States

When `popup.html` opens, `popup.js` sends `{cmd: "getStatus"}` on `DOMContentLoaded`.

- When the response includes a numeric `status`, `popup.js` updates `#xdebug-status` (inside an `aria-live="polite"` status container) and adds the `.active` class to the matching mode button.
- When `chrome.runtime.lastError` occurs or the response lacks a numeric `status` (for example on restricted `chrome://` pages where content scripts cannot run), `#xdebug-status` displays `"Unavailable on this page"`, receives the `.unavailable` class, and all `.active` highlights are cleared.

Clicking `Toggle Mode` sends `{cmd: "toggleStatus"}`; clicking `Debug (Session)`, `Profile`, `Trace`, or `Off` sends `{cmd: "setStatus", status}`.

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Options and Storage](/features/options-and-storage.md)
- [Security](/security/index.md)

# Citations

- Verified 2026-12-26 against `content.js`, `background.js`, `popup.html`, and `popup.js`.
