> Maintained in [chirag127/bot-signal-spoofer-userscript](https://github.com/chirag127/bot-signal-spoofer-userscript). [Install](https://raw.githubusercontent.com/chirag127/bot-signal-spoofer-userscript/main/bot-signal-spoofer.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# bot-signal-spoofer

[⭐ Star this repo ⭐](https://github.com/chirag127/userscripts)

Hides the loudest automation tells so anti-bot scripts score you as a normal browser.

## Install

[Click here to install in ScriptCat](https://raw.githubusercontent.com/chirag127/bot-signal-spoofer-userscript/main/bot-signal-spoofer.user.js)

## What it patches

| Signal | Before (automated) | After |
|---|---|---|
| `navigator.webdriver` | `true` | `false` |
| `navigator.plugins` / `mimeTypes` | empty | 3 PDF viewers |
| `window.chrome` | missing in headless | runtime stub |
| `navigator.hardwareConcurrency` / `deviceMemory` | 2 / missing | 8 |
| `navigator.languages` | `[]` | `en-US, en` |
| `permissions.query('notifications')` | denied-by-automation | real permission |
| WebGL `UNMASKED_VENDOR/RENDERER` | `Google SwiftShader` | `Intel Inc.` |
| `document.__driver_evaluate` etc. | present | deleted |

## Run and configure

Runs on every site at document-start. In ScriptCat, the menu switch "Bot spoofing on <site>" turns it off per site and reloads the page. Default is on.

## Test

`node --check bot-signal-spoofer.user.js` must exit 0. Then check `navigator.webdriver` in DevTools on a target page.

## Project layout

- `bot-signal-spoofer.user.js`: the script.
- `okf/`: knowledge bundle ([index](okf/index.md)).
- `AGENTS.md`: agent rules.

## Limits

Cosmetic only. It does not change the TLS or JS fingerprint, does not patch `Function.prototype.toString` on the proxied natives, and does not fix a bad IP reputation. Sites that hash native functions can still spot it.

## License

MIT. See [LICENSE](../../LICENSE).
