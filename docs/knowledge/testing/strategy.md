---
type: Testing Strategy
title: Testing Strategy
description: Manual browser verification checklist and documentation validation checks for this buildless Chrome extension.
resource: manifest.json
tags: [testing, verification, chrome-extension, documentation]
timestamp: 2026-12-26T00:00:00Z
---

# Testing Strategy

This repository currently has no automated JavaScript test framework, linter package, or CI workflow. Verification relies on documentation validation and manual testing in Google Chrome Developer Mode.

## Automated Checks

Run the OKF bundle validator from the repository root after changing documentation:

```bash
python3 scripts/okf_validate.py docs/knowledge --repo-root .
```

The commit bar is **zero errors and zero warnings**.

## Manual Chrome Verification Checklist

After modifying extension code or assets, reload the unpacked extension at `chrome://extensions/` and verify:

1. **Restricted pages:** Open `chrome://extensions/` and click the toolbar icon. Confirm the popup displays `"Unavailable on this page"` with no active mode highlighted and the toolbar icon resets to the off state.
2. **Mode selection:** Open an HTTP/HTTPS page, open the popup, and click `Debug (Session)`, `Profile`, `Trace`, and `Off`. Confirm the active highlight, status label, toolbar tooltip, toolbar icon, and `document.cookie` entries match [Xdebug Modes and Cookies](/features/xdebug-modes.md).
3. **Mutual exclusivity:** Switching from Debug to Profile removes `XDEBUG_SESSION` and sets `XDEBUG_PROFILE`. Switching to Trace removes `XDEBUG_PROFILE` and sets `XDEBUG_TRACE`. Clicking `Off` removes all three.
4. **Toggle cycle:** Clicking `Toggle Mode` advances Off → Debug → Profile → Trace → Off.
5. **Tab switching:** Set a mode on one tab, switch to a second tab with a different state, and confirm the toolbar icon and tooltip update to match the newly focused tab.
6. **Options page:** Open `options.html`, save values for `IDE Key`, `Profile Trigger`, and `Trace Trigger`, confirm `"Saved!"` appears and fades after 1.5 seconds, reload the page, and confirm saved values persist.
7. **Navigation and footers:** Visit `options.html`, `help.html`, `privacy-policy.html`, and `terms.html`. Confirm header navigation links resolve and footer copyright years render.

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Xdebug Modes and Cookies](/features/xdebug-modes.md)
- [Options and Storage](/features/options-and-storage.md)
- [Extension Pages and Assets](/features/extension-pages.md)

# Citations

- Verified 2026-12-26 against `manifest.json`, `popup.js`, `background.js`, `content.js`, `options.js`, `help.js`, `privacy-policy.js`, `terms.js`, and repository file listing.
