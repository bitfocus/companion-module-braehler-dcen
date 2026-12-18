# Braehler DCen – Bitfocus Companion Module

[![Release](https://img.shields.io/github/v/release/bitfocus/companion-module-braehler-dcen)](https://github.com/bitfocus/companion-module-braehler-dcen/releases/latest)
[![License](https://img.shields.io/github/license/bitfocus/companion-module-braehler-dcen)](LICENSE)
[![Issues](https://img.shields.io/github/issues/bitfocus/companion-module-braehler-dcen)](https://github.com/bitfocus/companion-module-braehler-dcen/issues)
[![Module Checks](https://github.com/bitfocus/companion-module-braehler-dcen/actions/workflows/companion-module-checks.yaml/badge.svg)](https://github.com/bitfocus/companion-module-braehler-dcen/actions/workflows/companion-module-checks.yaml)
![Protocol](https://img.shields.io/badge/Protocol-MCD%20TCP-blue)
![Companion](https://img.shields.io/badge/Companion-5.1-orange)

Control and monitor Braehler DIGIMIC wired DCen conference systems directly from Bitfocus Companion.

The module provides TCP-based microphone control, real-time status feedback, configurable microphone groups and advanced conference management functions.

## Compatibility

| Component | Requirement |
|---|---|
| Manufacturer | Braehler |
| System | DIGIMIC wired DCen |
| Companion | 5.1 |
| Protocol | MCD TCP |
| Default port | 3225 |
| Runtime | Node.js 22+ |
| Seat numbers | 1–100 |

## Features

- Individual microphone control
- Real-time microphone status feedback
- 100 predefined seat presets
- Decimal seat addressing
- Configurable All On range
- Global All Off
- Four configurable Group Off ranges
- Discussion mode control
- Delegate and VIP limit control
- Priority and mute control
- Language and headphone controls
- Dynamic variables
- Connection status and protocol diagnostics

## Installation

Once approved, install Braehler DCen directly from the Companion Module Store. For manual installation:

1. Visit the [latest release](https://github.com/bitfocus/companion-module-braehler-dcen/releases/latest).
2. Download the importable `.tgz` module package if available, or build it using the instructions below.
3. Open Bitfocus Companion.
4. Navigate to Modules and select Import module package.
5. Import the package.
6. Add a Braehler DCen connection.

Note: GitHub's automatically generated source archives are not installable Companion module packages.

Official Module Store availability is subject to Bitfocus approval.

## Configuration

| Parameter | Description |
|---|---|
| Host | IP address or hostname of the DCen |
| Port | MCD TCP port, default 3225 |
| All On | Configurable seat range |
| Group Off 1–4 | Individual seat ranges, enabled in order |

The connection reports Ready after a successful MCD handshake.

If a seat remains unknown, briefly activate its microphone so the DCen reports its assignment.

## Microphone status

| Color | Status |
|---|---|
| 🔴 Red | Microphone ON |
| ⚫ Dark gray | Microphone OFF |
| 🟢 Green | Speaking request |
| 🟣 Purple | Temporarily muted |
| ⚪ Light gray | Unknown |

## Actions

| Category | Function |
|---|---|
| Microphone | On, off and toggle |
| Request | Set or clear speaking request |
| Global control | All On and All Off |
| Group control | Group Off 1–4 |
| Discussion | Set or cycle discussion mode |
| Delegates | Set or cycle delegate limit |
| VIP | Set VIP limit |
| Audio | Volume, mute and priority |
| Language | Channel assignment and language list |
| Advanced MCD | UNIT binding, voting and message acknowledgement |

Some advanced functions require DCen release 3.4MM and UNIT binding.

## Presets

The module includes 100 predefined microphone buttons for seats 1–100.

Additional presets include:

- All CMics On
- All CMics Off
- Group Off 1–4
- DCen connection status
- Next discussion mode
- Next delegate limit

Global and group microphone presets require a one-second button hold to prevent accidental activation.

All On targets detected seats within the configured range.

## Variables

Examples for a connection named `dcen`:

| Variable | Description |
|---|---|
| `$(dcen:seat_1_state)` | Seat 1 microphone state |
| `$(dcen:seat_100_state)` | Seat 100 microphone state |
| `$(dcen:link)` | Connection status |
| `$(dcen:active_count)` | Active microphones |
| `$(dcen:mic_mode)` | Current discussion mode |
| `$(dcen:max_delegates)` | Delegate limit |
| `$(dcen:max_vip)` | VIP limit |
| `$(dcen:volume)` | DCen volume |
| `$(dcen:heartbeat_count)` | Received heartbeats |

Additional diagnostic variables and JSON snapshots are available.

## Documentation

For detailed instructions, supported actions, configuration options and troubleshooting, see the [module help](companion/HELP.md).

## Development

Requirements:

- Node.js 22
- Yarn 4 (via Corepack)

Install dependencies and run tests:

```sh
corepack enable
yarn install --immutable
yarn test
```

The automated tests cover TCP framing, a simulated DCen handshake, MCD command formatting and Companion preset registration.

## Build an importable package

Use the official Bitfocus packaging tools:

```sh
yarn package
```

GitHub Actions also builds and attaches the importable package when a release is published. See [Module Checks](https://github.com/bitfocus/companion-module-braehler-dcen/actions/workflows/companion-module-checks.yaml).

## Releases

This project follows Semantic Versioning:

- MAJOR: Breaking changes
- MINOR: New features
- PATCH: Bug fixes

View the [release history](https://github.com/bitfocus/companion-module-braehler-dcen/releases).

## Contributing

Bug reports and feature requests are welcome.

Please use [GitHub Issues](https://github.com/bitfocus/companion-module-braehler-dcen/issues) and include your Companion version, DCen firmware version and relevant logs without confidential information.

## Developer and Maintainer

**Fabian Krämer**

GitHub: [@Fabian80645](https://github.com/Fabian80645)

## License

This project is released under the [MIT License](LICENSE).

This is an independent community integration and is not an official product of Braehler.
