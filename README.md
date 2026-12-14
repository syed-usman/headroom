<div align="center">

<img src="docs/assets/icon.png" width="112" alt="Headroom icon" />

# Headroom

**Find out what the "System Data" on your Mac really is, and get the space back safely.**

A native macOS app and CLI for APFS disk forensics. It shows what each gigabyte is, what it would cost to rebuild, and lets you undo every cleanup for 7 days.

[![Latest release](https://img.shields.io/github/v/release/syed-usman/headroom?style=flat-square&color=22d3ee)](https://github.com/syed-usman/headroom/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/syed-usman/headroom/ci.yml?branch=main&style=flat-square&label=build)](https://github.com/syed-usman/headroom/actions/workflows/ci.yml)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-111?style=flat-square&logo=apple)](#install)
[![Swift 6](https://img.shields.io/badge/Swift-6-F05138?style=flat-square&logo=swift&logoColor=white)](Package.swift)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-ffdd00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/syedusman)

[**Website**](https://syed-usman.github.io/headroom/) · [**Download**](https://github.com/syed-usman/headroom/releases/latest) · [**CLI**](#command-line) · [**How it works**](#how-it-works)

<br/>

<a href="https://syed-usman.github.io/headroom/"><img src="docs/assets/screenshots/site.png" alt="The Headroom website" width="860" /></a>

</div>

---

## Why Headroom

macOS Storage Settings often puts tens of gigabytes into a grey **"System Data"** bar and doesn't break it down. Most cleaners either show you one big "junk found" number or run `rm -rf` on folders you still need.

Headroom works differently:

- **It explains before it deletes.** It reads the APFS container directly, so you see the sealed system volume, the Cryptex boot volumes, swap and your own data as separate entries.
- **It tells you what a cleanup costs.** Every target shows how long it takes to rebuild and how much has to be downloaded again. Clearing a 20 GB build cache is only "free" if you don't need it tomorrow.
- **You can undo it.** Files go to a local quarantine first, not straight to deletion, and you can restore them with one click for 7 days.
- **It stays on your Mac.** No account, no telemetry, and it works offline.

<p align="center">
  <img src="docs/assets/screenshots/ledger.png" alt="Audit ledger: the APFS container broken down into sealed OS, Cryptexes, swap, user data, reclaimable caches and free space" width="780" />
  <br/><sub>The audit ledger, as shown on the project website</sub>
</p>

## Features

| | |
|---|---|
| 🔬 **APFS container forensics** | Parses `diskutil apfs` to break the container down into the sealed system volume, Preboot/Cryptexes, VM swap, user data and free space |
| 💸 **Rebuild-cost safety engine** | Puts each target in one of three tiers (**T1 Safe**, **T2 Redownloadable**, **T3 Stale/System**) with estimated CPU time and download size |
| ♻️ **7-day quarantine vault** | Moves files to `~/.headroom/quarantine/` with an audit record, so `headroom undo` puts them back |
| 🧑‍💻 **Developer caches** | Xcode DerivedData, simulator runtimes, Docker images, Homebrew downloads, package-manager caches and more ([rules](Sources/HeadroomCore/RulesRepository.swift)) |
| 🖥️ **App and CLI** | A native SwiftUI app for browsing, and a `headroom` binary for scripts, cron and CI runners |
| 🔓 **Open rules** | Every rule is a small, reviewed piece of Swift. Anyone can read or add one |

## Install

**One-line install** (recommended; it avoids the Gatekeeper prompt for downloaded apps):

```bash
curl -fsSL https://syed-usman.github.io/headroom/install.sh | bash
```

**Homebrew:**

```bash
brew install --cask syed-usman/headroom/headroom
```

**Download:** get the [latest `.dmg`](https://github.com/syed-usman/headroom/releases/latest). Requires macOS 14 Sonoma or later, on Apple silicon or Intel.

> [!NOTE]
> Headroom isn't notarized by Apple yet, so a DMG downloaded in a browser triggers Gatekeeper the first time you open it. Click **Open Anyway** in **System Settings → Privacy & Security**, or run `xattr -cr /Applications/Headroom.app`.

## Command line

<p align="center"><img src="docs/assets/screenshots/cli.png" alt="headroom scan output listing cleanable targets with safety tiers and rebuild cost" width="780" /></p>

```bash
headroom scan               # find cleanable system and developer caches
headroom ledger             # show how the APFS container is allocated
headroom clean --dry-run    # preview a cleanup plan
headroom clean --tier-1     # only touch T1 (safe) targets
headroom clean              # move targets into the quarantine vault
headroom undo               # list quarantine records
headroom undo <record-id>   # restore one
headroom purge              # permanently delete expired quarantine items
```

## How it works

```mermaid
flowchart LR
    A[APFSService<br/>diskutil apfs] --> L[Ledger]
    R[RulesRepository] --> S[ScannerEngine]
    S --> E[SafetyEngine<br/>tier + rebuild cost]
    E --> C[CleanExecutor]
    C --> Q[(Quarantine vault<br/>~/.headroom/quarantine)]
    Q -->|undo| U[Restore]
    Q -->|after 7 days| P[Purge]
```

| Module | Role |
|---|---|
| [`HeadroomCore`](Sources/HeadroomCore) | APFS parsing, scanning, the safety engine, cleanup and quarantine. Has no UI code |
| [`HeadroomApp`](Sources/HeadroomApp) | SwiftUI desktop app |
| [`HeadroomCLI`](Sources/HeadroomCLI) | The `headroom` command |

The product thinking behind it is in [SPEC.md](SPEC.md), and the market and macOS-internals research is in [research/](research/).

## Build from source

Requires macOS 14+, Swift 5.10+ (Swift 6 toolchain recommended) and the Xcode Command Line Tools.

```bash
git clone https://github.com/syed-usman/headroom.git
cd headroom
./build.sh                 # builds the core library, the CLI and Headroom.app
./.build/headroom scan     # run the CLI
open Headroom.app          # run the app
swift test                 # run the tests
```

## Contributing

New cleanup rules are the most useful contribution. Each rule in [`RulesRepository.swift`](Sources/HeadroomCore/RulesRepository.swift) defines a path pattern, a safety tier, its rebuild cost (CPU seconds and bytes to download) and a description. Send a pull request with the rule and a test in [`Tests/HeadroomCoreTests`](Tests/HeadroomCoreTests). See [CONTRIBUTING.md](CONTRIBUTING.md) for the details.

Found a bug, or a folder that Headroom should explain? [Open an issue](https://github.com/syed-usman/headroom/issues/new/choose).

## Support

Headroom is free and open source. If it got some space back for you, a coffee helps keep it going:

<a href="https://buymeacoffee.com/syedusman"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy me a coffee" /></a>

## License

[MIT](LICENSE) © Syed Usman
