# Getting Started

This guide explains how to install and use the Xdebug Chrome Extension in Google Chrome.

## Install in Developer Mode

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the root directory of this repository (the folder containing `manifest.json`).
5. Pin the **Xdebug Chrome Extension** icon in the Chrome toolbar for quick access.

## Switch Xdebug Modes

1. Navigate to the HTTP or HTTPS website you want to debug.
2. Click the extension icon in the toolbar to open the popup.
3. Choose one of the controls:
   - **Debug (Session)** — sets the `XDEBUG_SESSION` cookie.
   - **Profile** — sets the `XDEBUG_PROFILE` cookie.
   - **Trace** — sets the `XDEBUG_TRACE` cookie.
   - **Off** — removes all three Xdebug cookies.
   - **Toggle Mode** — cycles through Off → Debug → Profile → Trace → Off.
4. Refresh the page in Chrome to send the updated cookie to your PHP server.

The toolbar icon and tooltip update to reflect the active tab's current mode.

## Update or Remove

- **Reload after updates:** Open `chrome://extensions/` and click the reload button on the extension card after pulling changes.
- **Remove:** Click **Remove** on the extension card at `chrome://extensions/`.
