# Packaging and Release

## Pre-Release Verification

1. Update `"version"` in `manifest.json` following Semantic Versioning (currently `1.0.0`).
2. Run the manual verification checklist in [Testing Strategy](../knowledge/testing/strategy.md).
3. Validate the documentation bundle:

   ```bash
   python3 scripts/okf_validate.py docs/knowledge --repo-root .
   ```

4. Confirm `privacy-policy.html` and `terms.html` accurately match the permissions and storage APIs declared in `manifest.json` and used in runtime scripts.

## Create a Release Package

Chrome Web Store uploads require a ZIP archive containing only runtime extension files and assets — exclude repository documentation, local editor settings, and agent tooling.

From a clean checkout of the release tag:

```bash
zip -r xdebug-chrome-extension-<version>.zip \
  manifest.json \
  background.js \
  content.js \
  popup.html popup.js \
  options.html options.js \
  help.html help.js \
  privacy-policy.html privacy-policy.js \
  terms.html terms.js \
  LICENSE \
  images/xce-icon-016.png \
  images/xce-icon-032.png \
  images/xce-icon-048.png \
  images/xce-icon-128.png \
  images/xce-icon-off.png \
  images/xce-icon-session.png \
  images/xce-icon-profile.png \
  images/xce-icon-trace.png \
  images/xce-icon.svg \
  images/threeleaf-icon.svg
```

Keep generated `.zip` archives out of git history (attach them to the GitHub Release or upload directly to the Chrome Web Store Developer Dashboard).

## Chrome Web Store Checklist

- Upload the release ZIP created above.
- Store listing assets live in `images/`:
  - `images/promotional-tile.png` (generated from `promotional-tile.html`)
  - `images/screenshot-popup.png`
  - `images/screenshot-options.png`
  - `images/screenshot-help.png`
- Verify the store listing permission justifications match `manifest.json` (`activeTab`, `storage`, `cookies`, `<all_urls>`).
- Verify the store privacy disclosures accurately reflect that no data is transmitted to developer servers and note Chrome storage synchronization if `chrome.storage.sync` is used.
- Tag the release commit in git after publishing.
