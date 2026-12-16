# Cyclone V (DE10-Nano) build, experimental

This branch builds a version of the Apio extension that supports the Cyclone V
and the DE10-Nano board.

* `apio.patch`: the change to [apio](https://github.com/FPGAwars/apio), applied
  to commit `a7cdd62`. Its `toolchain/mistral/README.md` has the board setup
  and the limitations.
* `../remote-config/`: where apio gets its packages from. Same as upstream,
  plus the `mistral` package from this repository's releases.
* `../.github/workflows/build-cyclone-v.yaml`: builds everything.

## Publishing

The extension on this branch **does not work until the release exists**.

1. Enable GitHub Actions for this repository (Actions tab).
2. Check that the `build-cyclone-v` run on the `cyclone-v` branch passes. If
   there's no run, push a commit to the branch.
3. On the Releases page, draft a new release with the new tag `2026-12-16`,
   target `cyclone-v`, and publish it.
4. The workflow runs again, adds the files to the release and then installs
   them on Windows and builds the example (`verify-windows`).

## Installing

1. Download the `.vsix` file from the release.
2. In VS Code: Extensions, `...` menu, "Install from VSIX".
3. Turn off auto update for the Apio extension, or the marketplace version
   replaces this one.

The extension then downloads the Apio CLI and the packages from the release.
