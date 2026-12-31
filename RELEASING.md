# Releasing

Publishing runs in GitHub Actions through npm trusted publishing (OpenID
Connect, OIDC), which generates provenance. Do not publish from a local shell.

`.github/workflows/ci.yml` is the single workflow file, and its filename is the
configured npm trusted publisher for this package; keep that name.

## Jobs and triggers

- `test`: runs `npm ci`, `npm run lint`, and `npm test` on Node 24 for pushes to
  `main`, beta tag pushes, pull requests, merge groups, and manual dispatch.
- `publish`: runs on pushes to `main`, `v*-beta*` tags, and manual dispatch on
  `main`.
  - Shipping push to `main`: publishes the next patch to `latest` unless every
    path changed since the newest stable `vX.Y.Z` tag is non-shipping.
    Non-shipping paths are `package-lock.json`, `.github/*`, and `test/*`;
    `package.json`
    changes are non-shipping when they only touch `version` or inert
    devDependencies (`@biomejs/biome`, `markdownlint-cli2`), or when `overrides`
    changes while there are no runtime dependencies. Everything else ships,
    including `README.md`, `LICENSE`, and shipping `package.json` fields.
    The published version is the higher of the newest stable `vX.Y.Z` tag and
    the registry `latest`, plus a patch. An intentional minor or major version
    in `package.json` is published as-is. A publish that hits a version conflict
    on `latest` bumps a patch and retries (up to two bumps); the workflow makes
    up to five publish attempts for transient failures. After publishing, CI
    pushes a `vX.Y.Z` tag and creates a GitHub release.
  - `v*-beta*` tag: requires a `vX.Y.Z-beta.N` tag; publishes that version to
    `beta` and creates a prerelease GitHub release.
  - Manual dispatch on `main`: publishes the next `-beta.X` staging version
    without a git change.
- `prerelease`: runs on non-draft, same-repo, non-dependabot pull requests after
  `test`, publishes `<package.json version>-beta.<run_number>` to `beta`, and
  comments the version on the pull request. Re-runs that hit a version conflict
  are treated as already published.

## Version rules

The stable baseline is the newest reachable plain `vX.Y.Z` tag and the registry
`latest` version, whichever is higher. Only plain `vX.Y.Z` tags count as release
baselines; pre-release and non-numeric tags are ignored. Force pushes skip
publishing until the next ordinary push, and stale runs whose commit is no
longer `main` skip publishing.

## Maintainer steps

1. Merge the pull request to `main` for a stable release, or push a
   `vX.Y.Z-beta.N` tag for an exact beta.
2. For an intentional minor or major version, set that version in
   `package.json` before merging; a lone version bump does not trigger a release
   without a shipping change.
3. Never run `npm publish` locally.
