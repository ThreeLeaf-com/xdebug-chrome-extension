# Modes and Options

## Supported Modes

Only one Xdebug mode is active per page at a time. Selecting a new mode automatically clears the other two cookies.

| Mode | Cookie Name | Server `php.ini` Setting | Result |
| --- | --- | --- | --- |
| **Debug (Session)** | `XDEBUG_SESSION` | `xdebug.mode=debug` | Triggers step debugging and breakpoints in your IDE. |
| **Profile** | `XDEBUG_PROFILE` | `xdebug.mode=profile` | Writes `cachegrind.out.<pid>` files to `xdebug.output_dir`. |
| **Trace** | `XDEBUG_TRACE` | `xdebug.mode=trace` | Writes `trace.<c>` files to `xdebug.output_dir`. |
| **Off** | None | — | Clears all three Xdebug cookies. |

## Recommended PHP / Xdebug Settings

Configure Xdebug on your PHP server so the extension cookies trigger each mode on demand:

```ini
xdebug.mode = debug,profile,trace
xdebug.start_with_request = trigger
xdebug.output_dir = /tmp/xdebug
```

Ensure `xdebug.output_dir` is writable by your PHP process (including inside containers or VMs), then restart your web server or PHP-FPM after editing `php.ini`.

## Options Page

Click **Extension Options** at the bottom of the popup (or open the extension's options from `chrome://extensions/`) to view three configuration fields:

- **IDE Key** — defaults to `XDEBUG_ECLIPSE`.
- **Profile Trigger (optional)** — intended trigger value for `XDEBUG_PROFILE` (defaults to the IDE key when empty).
- **Trace Trigger (optional)** — intended trigger value for `XDEBUG_TRACE` (defaults to the IDE key when empty).

Click **Save** to store these values using Chrome's sync storage (`chrome.storage.sync`). A `"Saved!"` message appears briefly to confirm the save.

> **Current v1.0.0 note:** While the Options page saves custom values to `chrome.storage.sync`, the popup and background service worker do not yet read those stored values when setting cookies. In v1.0.0, cookies use the default value `XDEBUG_ECLIPSE`. Configure your IDE to accept `XDEBUG_ECLIPSE` (or leave the trigger unset in Xdebug) when using v1.0.0.
