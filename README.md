# IONIS downloads

Download host for **IONIS**, the four-layer dynamic synthesizer by [The Indie Scientist](https://theindiescientist.com/products/ionis/).

The current test build is always on one page, with a Windows installer and a macOS package:

**https://github.com/ubailey7947/ionis-downloads/releases/tag/ionis**

Each new build replaces the files on that page. For install instructions, system requirements and the Logic Pro guide, see the [IONIS page](https://theindiescientist.com/products/ionis/#download).

The latest build is always at:

- Windows and macOS: https://github.com/ubailey7947/ionis-downloads/releases/latest

Test builds are provided as-is for evaluation. See the [Terms of Service](https://theindiescientist.com/legal/terms/).

## Publishing a build

Push a branch named `release/<version>` (for example `release/1.0.40`) containing the build zips and a `NOTES.md`. The
workflow puts them on the release page `ionis` (replacing the previous build's files) and deletes the branch, so the zips
never stay in the repository's history.
