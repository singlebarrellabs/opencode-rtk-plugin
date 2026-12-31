# opencode-rtk-plugin

OpenCode v2 plugin that rewrites shell commands through
[`rtk`](https://github.com/rtk-ai/rtk) to compress command output before the
model reads it.

`rtk rewrite` rewrites shell commands so command output reaches the model in a
compressed form. This plugin delegates command rewriting to `rtk` from an
OpenCode shell hook.

## Requirements

- OpenCode v2 (`opencode --version` reports 2.x). The OpenCode v1 plugin API is
  not supported.
- `rtk` 0.34.0 or newer on `PATH`; see [rtk-ai/rtk](https://github.com/rtk-ai/rtk)
  (`brew install rtk`). The plugin targets the `rtk rewrite` stdout protocol
  introduced in rtk 0.34.0 (`index.js`).
- Node 18 or newer to run the plugin (`engines` in `package.json`). Development
  tooling needs Node 22 or newer; `.nvmrc` pins 24, matching CI.

## Install

```sh
opencode plugin add opencode-rtk-plugin
```

From GitHub:

```sh
opencode plugin add github:singlebarrellabs/opencode-rtk-plugin
```

Or list it in `opencode.json` or `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-rtk-plugin"]
}
```

Manual install: copy this directory to `.opencode/plugins/opencode-rtk-plugin/`
(project) or `~/.config/opencode/plugins/opencode-rtk-plugin/` (global), then
reference it in `plugins`:

```jsonc
{
  "plugins": [{ "package": "./.opencode/plugins/opencode-rtk-plugin" }]
}
```

## Usage

Run shell commands in OpenCode as usual. The plugin calls
`rtk rewrite <command>` and replaces the command with rtk's output when it
differs, so the model receives compressed output without prompt changes.

If `rtk` is missing, times out, or returns empty or unchanged output, the
original command runs unchanged.

## Options

```jsonc
{
  "plugins": [
    {
      "package": "opencode-rtk-plugin",
      "options": {
        "binary": "rtk",
        "timeoutMs": 5000,
        "enabled": true
      }
    }
  ]
}
```

| Option      | Default | Description                                     |
| ----------- | ------- | ----------------------------------------------- |
| `binary`    | `"rtk"` | Path or name of the rtk executable.             |
| `timeoutMs` | `5000`  | Per-rewrite timeout in milliseconds (1-600000). |
| `enabled`   | `true`  | Set `false` to disable the plugin.              |

An invalid `timeoutMs` falls back to the default, and a blank `binary` falls
back to `"rtk"`. The plugin kills an rtk process that exceeds the timeout.

## Prereleases

Each non-draft, same-repo, non-dependabot pull request publishes a beta to the
npm `beta` dist-tag:

```sh
opencode plugin add opencode-rtk-plugin@beta
```

## Development

```sh
npm install
npm run check
```

`npm run check` runs Biome, `markdownlint-cli2`, `node --check index.js`, and the
`node:test` suite. Tests use a fake `rtk` executable, so they need no `rtk`
install. CI runs the same lint and test scripts with Node 24.

## Releases

Publishing runs in GitHub Actions through npm trusted publishing (OpenID
Connect, OIDC) from `.github/workflows/ci.yml`; do not publish from a local
shell. Shipping pushes to `main` publish the next release (a patch unless
`package.json` holds a higher version) to `latest` and push a `vX.Y.Z` tag and
GitHub release; `v*-beta*` tags publish `beta`, each
non-draft, same-repo, non-dependabot pull request publishes a beta prerelease,
and manual dispatch on `main` publishes the next staging beta. Full rules and
version derivation are in [RELEASING.md](RELEASING.md).

## License

Released under the MIT license; see [LICENSE](./LICENSE). `rtk` is not bundled
or vendored here.
