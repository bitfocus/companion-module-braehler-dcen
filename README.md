# Braehler DCen – Bitfocus Companion module

[![Release](https://img.shields.io/github/v/release/bitfocus/companion-module-braehler-dcen)](https://github.com/bitfocus/companion-module-braehler-dcen/releases/latest)
[![Module Checks](https://github.com/bitfocus/companion-module-braehler-dcen/actions/workflows/companion-module-checks.yaml/badge.svg)](https://github.com/bitfocus/companion-module-braehler-dcen/actions/workflows/companion-module-checks.yaml)
[![License](https://img.shields.io/github/license/bitfocus/companion-module-braehler-dcen)](LICENSE)

Control and monitor Braehler DIGIMIC wired DCen conference systems via MCD TCP in Bitfocus Companion.

## Features

- Individual microphone control with decimal seat numbers (1–100).
- 100 seat presets and live microphone state feedback.
- Configurable All On range, global All Off and four Group Off ranges.
- Discussion mode, delegate and VIP limits, priority, mute and advanced MCD actions.
- Connection status and diagnostic variables.

## Installation and configuration

Once approved, install Braehler DCen from the Companion module store. Alternatively, import a built module package from GitHub Releases. Add a connection, enter the DCen address and MCD TCP port (default 3225), then enable it.

See [module help](companion/HELP.md) for all actions, presets, feedbacks, variables and firmware requirements.

## Development

Requires Node.js 22 and Yarn 4.

```sh
corepack enable
yarn install --immutable
yarn test
yarn package
```

This repository uses the official Bitfocus packaging workflow. See [releases](https://github.com/bitfocus/companion-module-braehler-dcen/releases) for version history.

## Maintainer

Fabian Krämer ([@Fabian80645](https://github.com/Fabian80645))

## License

[MIT](LICENSE). Independent community integration.
