# Calculator — Hub extension

Calculator for Hub (extension id `calculator`): add, subtract, multiply, divide, percent, sign flip and backspace. No permissions, works offline, follows the active Hub theme.

This repository publishes the signed release of the extension. The source lives in the Hub repository under `extensions/calculator` at tag `v1.5.0`. Pushing a version tag (for example `v1.0.1` after bumping `manifest.json`) runs GitHub Actions, builds `plugin.apk`, signs it with the repository's `EXT_SIGNING_KEY` and attaches `plugin.apk`, `manifest.json` and `extension.sig` to the release.

Install it from Hub's Store, or paste this repository URL in Hub's **Add extension** screen.
