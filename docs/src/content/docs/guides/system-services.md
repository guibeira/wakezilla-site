---
title: System Services
description: Install a service, control it, and choose whether it starts at boot.
---

Follow the [Quick Start](/docs/getting-started/quick-start/) to install a proxy or paired client. Setup starts the service and enables it at boot.

| Platform | Service manager | Proxy and client names |
| --- | --- | --- |
| Linux | systemd | `wakezilla-proxy`, `wakezilla-client` |
| macOS | launchd | `dev.wakezilla.proxy`, `dev.wakezilla.client` |
| Windows | Windows Service Manager | `wakezilla-proxy`, `wakezilla-client` |

On Windows, setup also creates an inbound TCP firewall rule for the service port.

## Install without prompts

On Unix, after `wakezilla --version` works in your shell, run:

```sh
sudo "$(command -v wakezilla)" setup --mode proxy --port 3000 --yes
```

On Windows, run `wakezilla setup --mode proxy --port 3000 --yes` in an administrator PowerShell. For a client, copy its setup command from the dashboard so it receives the correct machine key. Use `--yes` to confirm replacement of an existing setup.

## Control a service

On Linux or macOS, use the installed path:

```sh
sudo "$(command -v wakezilla)" service status --mode proxy
```

On Windows, run `wakezilla service status --mode proxy` as administrator. Replace `proxy` with `client` to manage the target. Replace `status` with the action you need:

| Action | Effect |
| --- | --- |
| `start`, `stop`, `restart` | Change the running service |
| `enable-startup`, `disable-startup` | Choose whether it starts at boot |
| `logs` | Read service logs. Add `--follow --lines 100` to watch new entries. |

To check the listener, open `http://localhost:3000/api/machines` on the proxy or `http://localhost:3001/health` on the target. Use your configured port if different.

See [Updates and Uninstall](/docs/help/updates-uninstall/) to refresh or remove installed services.
