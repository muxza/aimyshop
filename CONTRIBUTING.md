# Contributing

Thanks for looking. This repo is an agent skill: prose **is** code here, so the bar is
"does the agent do the right thing on a real store?" not "does it look nice".

## Good first PRs

- **Host adapters** — a new `SKILL.md` host (session-id injection, capability detection).
- **Doc translations** — `docs/` is large and Chinese-first; English feature routers are welcome.
- **GEO scoring** — sharper signals for "is this text quotable by an answer engine?".
- **Bug reports with a trace** — the exact command, the JSON output, and the store type (B2C/B2B).

## Rules

1. Never commit tokens, API keys, customer data, or `temp/` artifacts.
2. Any new API call must be reachable through `scripts/proxy/api-doc.js` and documented in `docs/`.
3. Destructive operations must go through the confirmation gate — no direct writes.
4. Run before opening a PR:

```bash
npm run check     # self-check: schema, links, ports, packaging boundary
npm test          # offline behaviour regressions
```

5. Keep PRs single-purpose. A doc fix and a workflow change belong in two PRs.

## Reporting a security issue

Do not open a public issue. Email the maintainer listed on the GitHub profile.
