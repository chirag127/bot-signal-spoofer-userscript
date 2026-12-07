---
type: Architecture
description: Structure and patch order of bot-signal-spoofer.user.js.
tags: [userscript, architecture, anti-bot]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `bot-signal-spoofer.user.js`, wrapped in an IIFE. No build and no dependencies.

## Runtime

- Runs at `document-start` on `*://*/*`.
- Uses `unsafeWindow` when present, else `window`, as the patch target `W`.
- Reads `GM_getValue("on:<hostname>", true)`. If false, it exits.
- Exits in iframes (`window.top !== window`).

## Patches, in order

1. `Navigator.prototype.webdriver` getter returns `false`.
2. If `navigator.plugins` is empty: fake `PluginArray` with 3 PDF viewers; empty `mimeTypes`.
3. If `window.chrome` is missing: stub with `runtime`, `app`, `csi`, `loadTimes`.
4. `hardwareConcurrency` set to 8 if missing or below 4. `deviceMemory` set to 8 if missing.
5. `languages` = `['en-US','en']`, `language` = `en-US` (always).
6. `Permissions.prototype.query` proxied: `notifications` returns `Notification.permission` or `default`.
7. WebGL 1 and 2 `getParameter` proxied: 37445 returns `Intel Inc.`, 37446 returns `Intel Iris OpenGL Engine`.
8. Deletes `__driver_evaluate`, `__webdriver_evaluate`, `__selenium_evaluate`, `__fxdriver_evaluate` from `document`.

Getters are set via a `define` helper using `Object.defineProperty` with `configurable: true`. Errors are logged with `GM_log` prefixed `[botspoof]`.

## Menu

`CAT_registerMenuInput` (ScriptCat only) adds a boolean switch "Bot spoofing on <site>". Changing it saves `on:<site>` and reloads the page. Other managers get no menu.
