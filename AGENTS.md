# AGENTS.md

OpenCode v2 plugin that rewrites shell commands through `rtk` so command
output reaches the model compressed. Global OpenCode rules apply in addition to
this file.

## Layout

- `index.js`: the whole plugin; registers one shell `create.before` hook that
  calls `rtk rewrite <command>` and replaces the command when output differs.
- `test/rewrite.test.mjs`: `node:test` suite.
- `.nvmrc`: pins Node 24, matching CI.

## Commands

The plugin runs on Node 18 or newer; dev tooling needs Node 22 or newer, and CI
uses Node 24. `rtk` 0.34.0 or newer must be on `PATH` for the plugin to rewrite
anything; the plugin targets the rewrite stdout protocol introduced in 0.34.0.

```bash
npm install
npm run lint
npm run lint:fix
npm test
npm run check
```

`npm test` runs `node --check index.js` and the test file. `npm run check` runs
lint (Biome plus markdownlint-cli2) and tests.

## Traps

- Rewrite rules live in `rtk rewrite`; the plugin is a thin adapter, so do not
  add command rules to it.
- If `rtk` is missing, times out, or returns empty or unchanged output, the
  original command runs unchanged; keep that fallback.
- There is no build step; `package.json` sets `main` and `exports` to
  `index.js`.
- CI publishes from `.github/workflows/ci.yml` with npm trusted publishing;
  that filename must stay.
