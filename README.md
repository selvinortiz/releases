# Releases

Downloads and update feeds for Selvin Co apps. The source for each app lives in its own repository.

| App | Download | Update feed |
|---|---|---|
| Domains for Mac | [Releases tagged `domains-macos-*`](https://github.com/selvinortiz/releases/releases) | `domains-macos/appcast.xml` |

## Layout

- One folder per app and platform, such as `domains-macos`. The name is part of the feed's address, so it stays the same when a repository is renamed.
- Each folder holds `appcast.xml`, the feed the app reads to find updates. GitHub Pages serves it at `https://selvinortiz.github.io/releases/<folder>/appcast.xml`.
- The disk image and the update archive for each build are attached to a release tagged `<folder>-<version>-build<number>`, such as `domains-macos-2.0.1-build18`.
- No app files are committed to this repository.

Every update is signed by the developer and checked by the app before it installs.
