# Troubleshooting

## Popup Shows "Unavailable on this page"

Chrome prevents extensions from injecting content scripts into restricted pages such as `chrome://`, `chrome-extension://`, or the Chrome Web Store.

1. Switch to a regular `http://` or `https://` tab.
2. Reopen the popup.
3. If you just installed or reloaded the extension, refresh the open web page so the content script attaches to it.

## Breakpoints Are Not Hit

1. Confirm the extension popup shows **Debugging (Session)** and the `XDEBUG_SESSION` cookie is present in DevTools → **Application** → **Cookies**.
2. Confirm your IDE is listening for Xdebug connections.
3. Confirm your IDE accepts the active `XDEBUG_SESSION` value (`XDEBUG_ECLIPSE` by default in v1.0.0 — see [Modes and Options](modes-and-options.md)).
4. Check `phpinfo()` to verify `xdebug.mode` includes `debug` and `xdebug.start_with_request` is set to `trigger`.
5. Check `xdebug.log` (optionally setting `xdebug.log_level = 10`) for connection errors.

## Profile or Trace Files Do Not Appear

1. Confirm the popup shows **Profiling** or **Tracing** and the matching cookie is set.
2. Verify `xdebug.mode` includes `profile` or `trace` and `xdebug.start_with_request = trigger`.
3. Verify `xdebug.output_dir` exists and is writable by the PHP user.
4. When using Docker or a virtual machine, inspect `xdebug.output_dir` inside the container or VM rather than on the host machine.

## Reporting Bugs

Open an issue on the [GitHub Issues page](https://github.com/ThreeLeaf-com/xdebug-chrome-extension/issues) with your Chrome version, PHP/Xdebug version, and reproduction steps.
