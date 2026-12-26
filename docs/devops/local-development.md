# Local Development

## Prerequisites

- Google Chrome (latest stable recommended)
- Python 3 (for running `scripts/okf_validate.py`)
- Git

No Node.js build step, package manager install, or container runtime is required to run the extension.

## Load and Inspect the Extension

1. Open `chrome://extensions/` and enable **Developer mode**.
2. Click **Load unpacked** and select the repository root.
3. Use the right DevTools surface for each extension context:
   - **Service worker (`background.js`):** Click **Inspect views: service worker** on the extension card at `chrome://extensions/`.
   - **Popup (`popup.html` / `popup.js`):** Right-click the popup window and choose **Inspect**.
   - **Content script (`content.js`):** Open DevTools on any matched HTTP/HTTPS page, switch the Console context dropdown to **Xdebug Chrome Extension**, and inspect `document.cookie` in **Application** → **Cookies**.
   - **Options page (`options.html` / `options.js`):** Open `options.html` and open DevTools normally.
4. After editing `manifest.json`, `background.js`, or `content.js`, click the reload button on the extension card and refresh any open tabs you are testing.

## Validate Documentation

Run the OKF validator from the repository root:

```bash
python3 scripts/okf_validate.py docs/knowledge --repo-root .
```

The expected result is exit code `0` with zero errors and zero warnings.

## Agent Configuration

- `agents/templates/agent-config.example.json` is the committed, sanitized schema v2 configuration template.
- For local tooling overrides, copy it to `agents/.agent-config.json`. That file is listed in `.gitignore` and must never be committed.
- `scripts/okf_validate.py` reads `agents/.agent-config.json` first and falls back to `agents/templates/agent-config.example.json` automatically.

## Public Repository Safety

Before committing or opening a pull request, confirm that staged files contain no:

- Personal email addresses, `@`-handles, or individual names in permanent docs
- Machine-specific absolute paths (`/Users/...`, `/home/...`)
- Credentials, tokens, API keys, or private repository/infrastructure references
- Local-only tracking artifacts (`work-items/`, `.env`, `.DS_Store`, `.notes/`) in new commits (note: `.gitignore` prevents adding new `.DS_Store` files; a legacy `.DS_Store` from the initial commit remains tracked until removed separately)
