---
title: Troubleshooting
description: Find the cause of installation, pairing, or forwarding failures.
---

## The installer stops

- **Missing `jq` or checksum tool** — Install the [prerequisites](/docs/getting-started/installation/) and run the installer again.
- **GitHub API rate limit exceeded (HTTP 403)** — Wait for GitHub's rate limit to reset, then retry.
- **Command not found** — On Unix, add the install directory to your PATH (the installer defaults to `$HOME/.local/bin`) and check `wakezilla --version`. If only `sudo wakezilla` fails, use `sudo "$(command -v wakezilla)"` with the same arguments. On Windows, open a new PowerShell window after installation.

## The first connection fails

1. With the target awake, connect from the proxy to the target IP and service port (for example, `http://192.168.1.42:8096`). If this fails, check the application and the target firewall.
2. From another machine, try the **proxy IP and local port**. If only this fails, check the forwarding rule, proxy firewall, and [proxy logs](/docs/help/logs/) for a port conflict.
3. If both tests pass but a sleeping target stays asleep, check its Ethernet MAC, firmware and OS Wake-on-LAN settings, and whether broadcasts reach its LAN. Wakezilla waits up to 60 seconds for the application. Retry if the machine takes longer.

## A powered-on machine appears offline

From the proxy, open `http://<target-ip>:3001/health` (use the configured client port). **Online** depends on the Wakezilla client answering this request. If the health check works but pairing fails, see [Secure Shutdown](/docs/guides/secure-shutdown/#troubleshooting).

## Automatic shutdown does not run

Open the machine's **Settings** → **Client settings**. Check that remote shutdown is enabled, the client is connected, and the inactivity period is greater than zero. Add at least one forward. A new connection on any forwarded port resets the timer. See [Inactivity Timeout](/docs/configuration/inactivity-timeout/).

## Network discovery finds nothing

Keep the target awake and select its LAN interface on the proxy. On Linux and macOS, the scanner needs raw-socket permissions. On Windows, choose **Add manually**. See [Network Scanner](/docs/guides/network-scanner/).

## A configured server port is ignored

For a foreground proxy, use `wakezilla proxy-server --port 3100`. For a foreground client, set `WAKEZILLA__SERVER__CLIENT_PORT` or `server.client_port` in [config.toml](/docs/reference/configuration/). For an installed service, rerun setup with its mode and port. If a reverse proxy serves the dashboard, forward `/api` on the same origin.
