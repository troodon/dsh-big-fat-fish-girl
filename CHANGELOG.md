# Changelog


## [0.8.1]

Starts the desktop pet reliably with DeepSeek Harness 0.2.1 and later, which bind an
OS-assigned port.

- The plugin waits up to 5 seconds for Harness's bound address and passes it to the shell.
  Before, a shell started before the port was bound fell back to port 19387 and never
  connected. Tested with DeepSeek Harness 0.2.2-rc.5 on macOS arm64.
- The shell counts as active only once it connects, so a shell that never connects no
  longer hides the in-page pet.
- A missing shell binary is reported in diagnostics.
- An installed macOS app is preferred over a local debug build; the debug build in a linked
  checkout is the last fallback on macOS and Windows.
- Windows: the NSIS installer is removed. Build `big-fat-fish-girl-shell.exe` with
  `npm run build:tauri:binary`; the shell starts without a console window. Windows remains
  untested on a real machine and is not included in the release files.

## [0.8.0]

Initial public preview.

- DeepSeek Harness plugin with a separate transparent, always-on-top desktop pet that
  reflects activity across chats.
- Clicking the pet brings Harness to the foreground on its last-open chat.
- User-facing text is available in English, Russian, and Simplified Chinese.
- The tested macOS desktop build is arm64; Intel is untested. Windows is untested.
- Starts the shell with Harness's OS-assigned loopback port.
