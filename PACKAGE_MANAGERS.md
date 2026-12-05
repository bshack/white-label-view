# Package manager support

`white-label-view` supports npm, Yarn, and pnpm consumers.

## Install

```sh
npm install white-label-view
yarn add white-label-view
pnpm add white-label-view
```

CI packs the real distributable artifact and installs that same artifact with all three package managers before exercising the browser, server, and tagged-HTML entrypoints.

## Repository development

The committed `package-lock.json` remains the repository's canonical dependency lockfile and npm remains the maintenance/audit path used by the primary CI job. Yarn and pnpm compatibility does not require committing `yarn.lock` or `pnpm-lock.yaml`.

Nested project scripts use Node's `--run` support so `npm test`, `yarn test`, and `pnpm test` do not depend on another package manager to invoke child scripts.

### Repository-only overrides

`package.json` overrides `glob` to 14.0.7 and `minimatch` to 11.0.10 for this repository's own coverage tool. `c8` 12.0.0 depends, through `test-exclude` 8.0.0, on `glob` ^13.0.6 ([GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), [GHSA-qxr8-q827-836c](https://github.com/advisories/GHSA-qxr8-q827-836c), [GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g)) and `minimatch` ^10.2.6 ([GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w)). npm applies `overrides` only to the root project, so installing this package is unaffected. Remove both once a `c8` release depends on fixed versions, then confirm `npm run coverage` and `npm run audit` still pass.
