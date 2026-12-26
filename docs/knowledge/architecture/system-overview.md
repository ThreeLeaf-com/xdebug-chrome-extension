---
type: Architecture
title: System Overview
description: Manifest V3 component architecture, message relay flow, and runtime boundaries of the Xdebug Chrome Extension.
resource: manifest.json
tags: [architecture, manifest-v3, messaging, service-worker]
timestamp: 2026-12-26T00:00:00Z
---

# System Overview

Xdebug Chrome Extension is a zero-dependency, buildless Google Chrome extension targeting **Manifest V3**. It lets PHP developers toggle Xdebug cookies (`XDEBUG_SESSION`, `XDEBUG_PROFILE`, `XDEBUG_TRACE`) on the active browser tab.

There is no bundler, transpiler, backend server, or external network integration. Chrome loads all HTML, CSS, JavaScript, and image files directly from the repository root.

## Component Map

| File | Role | Execution Context |
| --- | --- | --- |
| `manifest.json` | Declares permissions, icons, service worker, popup, options page, and content scripts. | Chrome extension metadata |
| `popup.html`, `popup.js` | Toolbar popup with status readout and buttons for Debug, Profile, Trace, Off, and Toggle Mode. | Extension popup window |
| `background.js` | Service worker that relays popup commands to the active tab and updates toolbar icon/title state. | Manifest V3 service worker |
| `content.js` | Reads, sets, and deletes Xdebug cookies through `document.cookie` on matched pages. | Web page isolated world (`<all_urls>`) |
| `options.html`, `options.js` | Form for saving `IDE Key`, `Profile Trigger`, and `Trace Trigger` preferences to `chrome.storage.sync`. | Extension options page |
| `help.html`, `help.js` | Built-in quick-start, mode table, and troubleshooting page. | Extension page |
| `privacy-policy.html`, `privacy-policy.js` | Built-in privacy statement. | Extension page |
| `terms.html`, `terms.js` | Built-in terms of use page. | Extension page |
| `promotional-tile.html` | Static HTML mockup used to render store listing imagery. | Standalone HTML file (not referenced in `manifest.json`) |

## Message Relay Flow

When a user opens the popup or clicks a mode button, messages pass through the service worker to the content script in the active tab:

```mermaid
sequenceDiagram
    participant Popup as popup.js
    participant SW as background.js
    participant CS as content.js
    participant DOM as document.cookie

    Popup->>SW: chrome.runtime.sendMessage({cmd, status?})
    SW->>CS: chrome.tabs.sendMessage(activeTab.id, request)
    CS->>DOM: Read / write / expire XDEBUG_* cookies
    DOM-->>CS: Cookie string
    CS-->>SW: sendResponse({status})
    SW->>SW: updateIcon(status, tabId)
    SW-->>Popup: sendResponse(response)
```

Supported commands:

- `getStatus` — Returns `{status: 0|1|2|3}` without changing cookies.
- `setStatus` — Applies `request.status` (`0`, `1`, `2`, or `3`) and returns the resulting status.
- `toggleStatus` — Advances `(current + 1) % 4` and returns the resulting status.

The service worker also queries `content.js` with `{cmd: "getStatus"}` on two browser events:

- `chrome.tabs.onActivated` — Refreshes the toolbar icon when the user switches tabs.
- `chrome.tabs.onUpdated` — Refreshes the toolbar icon when `changeInfo.status === "complete"` and `tab.url` starts with `"http"`.

## Observed Implementation Notes

- **Options storage not read in relay path:** `options.js` writes preferences to `chrome.storage.sync`, but neither `popup.js` nor `background.js` reads them before forwarding commands. Consequently, `content.js` falls back to `"XDEBUG_ECLIPSE"` unless a caller includes `ideKey`, `profileTrigger`, or `traceTrigger` on the message. See [Options and Storage](/features/options-and-storage.md).
- **`onMessage` fallback timing and `lastError`:** In `background.js`, when `sender.tab` is undefined (as happens for popup messages), `sendResponse(response)` executes outside the asynchronous `chrome.tabs.query` fallback callback while the callback updates the active tab's icon. In addition, the fallback branch checks `chrome.runtime.lastError` inside the nested `chrome.tabs.query` callback instead of directly in the `chrome.tabs.sendMessage` callback, so the `sendMessage` error is not cleared on that path (the icon still resets to `0` because `response` is `undefined`).
- **Tab activation URL check:** `chrome.tabs.onActivated` calls `chrome.tabs.sendMessage` without checking `chrome.runtime.lastError` from `chrome.tabs.get` or guarding against non-HTTP URLs; errors from the message call itself are caught via `chrome.runtime.lastError` and reset the icon to `0`.

## Related Concepts

- [Xdebug Modes and Cookies](/features/xdebug-modes.md)
- [Options and Storage](/features/options-and-storage.md)
- [Extension Pages and Assets](/features/extension-pages.md)
- [Extension Manifest](/configuration/extension-manifest.md)
- [Security](/security/index.md)

# Citations

- Verified 2026-12-26 against `manifest.json`, `background.js`, `content.js`, `popup.js`, `options.js`, `popup.html`, `options.html`, `help.html`, `privacy-policy.html`, `terms.html`, and `promotional-tile.html`.
