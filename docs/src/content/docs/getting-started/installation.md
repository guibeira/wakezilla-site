---
title: Installation
description: Install Wakezilla on the always-on machine and check that the command runs.
---

Start on the machine that will run the proxy. You can install the target client later from the dashboard.

## Linux and macOS

The installer needs `curl`, `jq`, `tar`, and either `sha256sum` or `shasum`. On a minimal Ubuntu or Debian system, install missing tools first:

```sh
sudo apt-get update
sudo apt-get install curl jq tar coreutils ca-certificates
```

Run the installer as your desktop or login user:

```sh
curl -fsSL https://wakezilla.dev/install.sh | sh
```

The default is `$HOME/.local/bin`. If your shell cannot find the command, run `export PATH="$HOME/.local/bin:$PATH"` and add that line to your shell profile. On macOS, run the installer without `sudo` so it can set up the menu-bar app for your account.

## Windows

In PowerShell on x64 Windows, run:

```powershell
irm https://wakezilla.dev/install.ps1 | iex
```

The installer uses `tar.exe` and adds `%LOCALAPPDATA%\Programs\wakezilla\bin` to your user PATH. Open a new PowerShell window after installation. Service setup in the next step requires **Run as administrator**.

## Verify

```sh
wakezilla --version
```

Once the version prints, [connect your first machine](/docs/getting-started/quick-start/).

<details>
<summary>Other installation methods</summary>

With Homebrew:

```sh
brew tap guibeira/wakezilla https://github.com/guibeira/wakezilla
brew install wakezilla
```

With Rust, `cargo install wakezilla` builds the CLI. To build from a source checkout, use `cargo build --release --bin wakezilla`. The release installer includes the desktop tray.

To pin a Unix release, append the version to the installer command, for example `curl -fsSL https://wakezilla.dev/install.sh | sh -s -- 0.2.17`. Set `BIN_DIR` on the `sh` process to choose another directory. On Windows, set `$env:VERSION` or `$env:WAKEZILLA_INSTALL_DIR` before running the installer in that PowerShell session.

</details>
