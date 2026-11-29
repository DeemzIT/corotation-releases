# Corotation downloads

Builds of [Corotation](https://corotation.ai), version control for code, big binaries and agents. This repository holds only the release files. The source is developed privately.

## Install

The `coro` command line on macOS or Linux:

```sh
curl -fsSL https://corotation.ai/install.sh | sh
```

The Mac app, Windows and every other file are on the [latest release](https://github.com/DeemzIT/corotation-releases/releases/latest) and at [corotation.ai/download](https://corotation.ai/download).

| System | File |
|---|---|
| macOS, Apple silicon | `coro-macos-arm64.tar.gz` |
| macOS, Intel | `coro-macos-x64.tar.gz` |
| Linux, x64 | `coro-linux-x64.tar.gz` |
| Linux, arm64 | `coro-linux-arm64.tar.gz` |
| Windows, x64 | `coro-windows-x64.zip` |
| Mac app (universal) | `Corotation.dmg` |

`SHA256SUMS` in each release lists the checksum of every file.

The Mac app isn't notarized yet. The first time you open it, macOS stops it: open System Settings → Privacy & Security and choose Open Anyway.
