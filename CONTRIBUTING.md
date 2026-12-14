# Contributing to Headroom

Thanks for helping. Bug reports, new cleanup rules and pull requests are all welcome.

## Reporting a problem

Open an [issue](https://github.com/syed-usman/headroom/issues/new/choose) and pick the closest template. Include your macOS version, your Mac (Apple silicon or Intel), and the output of `headroom ledger` and `headroom scan` if it's relevant.

## Working on the code

You need macOS 14+, a Swift 6 toolchain and the Xcode Command Line Tools.

```bash
./build.sh                 # core library, CLI and Headroom.app
./.build/headroom scan     # try the CLI
swift test                 # run the tests
```

- `Sources/HeadroomCore`: APFS parsing, scanning, the safety engine, cleanup and quarantine. Keep UI code out of it.
- `Sources/HeadroomApp`: the SwiftUI app.
- `Sources/HeadroomCLI`: the `headroom` command.
- `docs/`: the website at <https://syed-usman.github.io/headroom/>, deployed by `.github/workflows/pages.yml`.

## Adding a cleanup rule

Rules live in [`Sources/HeadroomCore/RulesRepository.swift`](Sources/HeadroomCore/RulesRepository.swift). A good rule:

1. Matches one well-known cache or artifact folder and nothing else.
2. Picks the right safety tier: **T1 Safe** (rebuilt automatically, no download), **T2 Redownloadable** (comes back but costs bandwidth) or **T3 Stale/System** (needs a judgement call).
3. Gives honest rebuild costs (CPU seconds and bytes to download) and a short description a user can act on.
4. Comes with a test in `Tests/HeadroomCoreTests/`.

## Pull requests

- Keep each one to one change, and say how you tested it.
- Never make a code path that deletes without going through the quarantine.
- Run `./build.sh` and `swift test` before pushing.

By contributing you agree that your work is released under the [MIT license](LICENSE) and that you follow the [code of conduct](CODE_OF_CONDUCT.md).
