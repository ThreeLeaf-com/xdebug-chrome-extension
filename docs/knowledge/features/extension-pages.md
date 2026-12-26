---
type: Feature
title: Extension Pages and Assets
description: Built-in HTML pages, shared footer script pattern, promotional tile mockup, and image asset inventory.
resource: help.html
tags: [feature, pages, assets, ui]
timestamp: 2026-12-26T00:00:00Z
---

# Extension Pages and Assets

In addition to the popup and options page, the repository includes static HTML pages linked from the shared navigation header and a standalone promotional tile mockup.

## Pages

| Page | Script | Purpose |
| --- | --- | --- |
| `help.html` | `help.js` | Quick-start steps, mode reference table, `php.ini` tips, troubleshooting checklist, and external Xdebug/GitHub links. |
| `privacy-policy.html` | `privacy-policy.js` | States zero data collection, zero analytics/tracking, minimal permissions, and zero third-party services. |
| `terms.html` | `terms.js` | Intended use, no warranty, limitation of liability, changes notice, and contact link. |
| `promotional-tile.html` | None | Standalone 440×280 promotional layout for generating `images/promotional-tile.png`. Not loaded by `manifest.json`. |

All four primary extension pages (`options.html`, `help.html`, `privacy-policy.html`, `terms.html`) share a header navigation bar (`Options`, `Help`, `Privacy`, `Terms`) and populate `#footer-copyright` dynamically with the current year.

## Observed Discrepancies

- **Unpopulated effective date:** `privacy-policy.html` and `terms.html` include `<span id="effective-date"></span>`, which neither `privacy-policy.js` nor `terms.js` populates.
- **Storage description wording:** `privacy-policy.html` states that settings are "stored locally in your browser using Chrome's storage API", whereas `options.js` uses `chrome.storage.sync` (which Chrome may synchronize across devices when the user has browser sync enabled).

## Image Assets

All icon and store-listing assets live under `images/`:

- **Manifest icons:** `xce-icon-016.png`, `xce-icon-032.png`, `xce-icon-048.png`, `xce-icon-128.png`
- **Toolbar state icons:** `xce-icon-off.png`, `xce-icon-session.png`, `xce-icon-profile.png`, `xce-icon-trace.png`
- **Vector marks:** `xce-icon.svg`, `threeleaf-icon.svg`
- **Listing and docs screenshots:** `promotional-tile.png`, `screenshot-popup.png`, `screenshot-options.png`, `screenshot-help.png`, `xce-icon.png`

## Related Concepts

- [System Overview](/architecture/system-overview.md)
- [Extension Manifest](/configuration/extension-manifest.md)
- [Options and Storage](/features/options-and-storage.md)

# Citations

- Verified 2026-12-26 against `help.html`, `help.js`, `privacy-policy.html`, `privacy-policy.js`, `terms.html`, `terms.js`, `promotional-tile.html`, `options.html`, `options.js`, and `images/`.
