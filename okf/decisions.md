---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no build, no dependencies.
- On by default per site; ScriptCat switch stored as `on:<hostname>`.
- No solver API, paid service or API key (AGENTS.md rule).
- Top frame only, to avoid iframe side effects. [GUESS] on the reason.
- Patches only fill gaps (plugins, chrome, low hardware) where possible, so real browsers keep real values. Language is always forced.
- Cosmetic only: no `Function.prototype.toString` masking, no TLS or IP changes.
- Bump `@version` on every behavior change; update URLs point at this repo's `main`.
