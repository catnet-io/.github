# CatNet

**Fast, open source network discovery and port scanning: one Go engine, three interfaces.**

Find the live hosts on a network, see their open ports, hostnames, and MAC addresses, and
export the results. Use CatNet from a script, a terminal UI, or a desktop app.

**[Website](https://catnet-io.github.io/)** · **[Install](https://catnet-io.github.io/install/)** · **[Documentation](https://catnet-io.github.io/docs/)**

## Choose your interface

| Project | Best for | Status |
|---|---|---|
| [**catnet**](https://github.com/catnet-io/catnet) | Command line: everyday use, scripts, and pipelines | Active |
| [**tui**](https://github.com/catnet-io/tui) | Interactive, keyboard-first terminal UI (Bubble Tea) | Alpha, maintenance only |
| [**app**](https://github.com/catnet-io/app) | Desktop app for Windows and Linux (Wails + React) | Maintenance only |
| [**engine**](https://github.com/catnet-io/engine) | Go library behind all three, using only the standard library | Active |

## Install

**Homebrew**

```bash
brew install catnet-io/tap/catnet       # CLI
brew install catnet-io/tap/catnet-tui   # Terminal UI
```

**Scoop (Windows)**

```powershell
scoop bucket add catnet https://github.com/catnet-io/scoop-bucket
scoop install catnet       # CLI
scoop install catnet-tui   # Terminal UI
```

**Go 1.26 or later**

```bash
go install github.com/catnet-io/catnet/cmd/catnet@latest
go install github.com/catnet-io/tui/cmd/catnet-tui@latest
```

**Desktop app:** download it from [GitHub Releases](https://github.com/catnet-io/app/releases).

Then run your first scan:

```bash
catnet scan                  # the networks you are connected to
catnet scan 192.168.1.0/24   # a specific network
```

CatNet is not at 1.0 yet. See the [known limitations](https://catnet-io.github.io/docs/limitations/).

## How it fits together

All scanning logic lives in `engine`. The CLI, terminal UI, and desktop app are thin
frontends that consume its events, so scanning behavior is never reimplemented in each interface.

## Contributing and security

- Read the [contributing guide](https://github.com/catnet-io/.github/blob/develop/CONTRIBUTING.md)
  before opening a pull request.
- Report vulnerabilities privately, as described in the
  [security policy](https://github.com/catnet-io/.github/blob/develop/SECURITY.md).

> [!IMPORTANT]
> Scan only the hosts and networks you are explicitly authorized to test.
