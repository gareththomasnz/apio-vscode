# Cyclone V (DE10-Nano) build, experimental

This branch builds a version of the Apio extension that supports the Cyclone V
and the DE10-Nano board.

* `apio.patch`: the change to [apio](https://github.com/FPGAwars/apio), applied
  to commit `a7cdd62`. Its `toolchain/mistral/README.md` has the board setup
  and the limitations.
* `../remote-config/`: where apio gets its packages from. Same as upstream,
  plus the `mistral` package from this repository's releases.
* `../.github/workflows/build-cyclone-v.yaml`: builds everything.

## Release

The extension on this branch downloads the Apio CLI and the packages from the
[2026-12-16 release](https://github.com/gareththomasnz/apio-vscode/releases/tag/2026-12-16).

To publish a new one, use a new date as the tag in `package.json`
(`apioCliReleaseTag`) and in the `mistral` entry of
`remote-config/apio-1.7.x.jsonc`, push to `cyclone-v`, then create a release
with that tag targeting `cyclone-v`.

## Installing

1. Download the `.vsix` file from the release.
2. In VS Code: Extensions, `...` menu, "Install from VSIX".
3. Turn off auto update for the Apio extension, or the marketplace version
   replaces this one.

The extension then downloads the Apio CLI and the packages from the release.
