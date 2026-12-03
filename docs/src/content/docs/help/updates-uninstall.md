---
title: Updates and Uninstall
description: Update Wakezilla and its system services, or remove them while keeping your data.
---

## Update Wakezilla

If you used the [release installer](/docs/getting-started/installation/), run it again as the same user to refresh the CLI and desktop app. For Homebrew, run `brew upgrade wakezilla`. For Cargo, run `cargo install wakezilla`.

The CLI also supports `wakezilla update` and `wakezilla update --version <version>` (omit the leading `v`). It verifies the release checksum and updates the running executable and any packaged tray helper beside it.

## Refresh installed services

Services run protected copies. After updating, rerun setup **for each installed mode**, using its existing port. On Unix, for a proxy using the default port:

```sh
sudo "$(command -v wakezilla)" setup --mode proxy --port 3000 --yes
```

For a client, use `--mode client --port 3001` (or its configured port). Rerunning setup without `--key` preserves an existing client key. On Windows, use the same arguments with `wakezilla setup` in an administrator PowerShell.

## Remove Wakezilla

1. Remove installed services. On Unix, run `sudo "$(command -v wakezilla)" uninstall`. On Windows, run `wakezilla uninstall` as administrator. This removes both service roles if present and their setup-managed Windows firewall rules.
2. Remove the user installation using the method below.
3. Configuration, machine data and logs stay on disk. See [Storage and Backups](/docs/reference/storage/) before deleting them.

| Installation | Remove the user installation |
| --- | --- |
| Linux release script | Remove `wakezilla` and, if present, `wakezilla-tray` from your install directory (default `~/.local/bin`). For a desktop install, also remove its Wakezilla launcher and tray startup entry. |
| macOS release script | Quit the tray and remove its login agent `~/Library/LaunchAgents/dev.wakezilla.tray.plist`, `~/Applications/Wakezilla.app`, and the `wakezilla` link in your install directory. |
| Windows installer | Right-click the Wakezilla icon in the system tray and choose **Quit tray**. Then open **Settings** → **Apps** → **Installed apps** and uninstall Wakezilla. |
| Homebrew or Cargo | Run `brew uninstall wakezilla` or `cargo uninstall wakezilla`. |
