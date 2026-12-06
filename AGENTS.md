# bot-signal-spoofer

Single-file userscript. `bot-signal-spoofer.user.js` at repo root is the product. No build, no dependencies.

## Rules

- Keep the ScriptCat switch on by default and the menu entry working.
- No solver API, paid service or API key.
- Update `@version` on every behavior change. Keep `@updateURL` and `@downloadURL` pointing at this repo's `main`.
- Documentation lives in `okf/index.md` and `README.md`. This is the only instruction file.

## Check

`node --check bot-signal-spoofer.user.js` must exit 0. Then install through the normal approval flow and test on a page with the challenge.
