---
type: Playbook
description: Checks for the userscript and their healthy output.
tags: [userscript, commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, test suite or build.

## Syntax check

```sh
node --check bot-signal-spoofer.user.js
```

Healthy output: nothing printed, exit code 0. Verified 2026-12-07.

## Manual test

Install the raw file in ScriptCat through the normal approval flow. Open a page with a bot check. In DevTools, `navigator.webdriver` should be `false` and `navigator.languages` should be `['en-US','en']`.
