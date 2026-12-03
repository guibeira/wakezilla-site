---
title: CLI Reference
description: Commands and options exposed by the Wakezilla executable.
---

Wakezilla provides commands for direct Wake-on-LAN, proxy and client servers, terminal and desktop interfaces, system services, and self-updates.

```sh
wakezilla [--no-update-check] <command>
```

`--no-update-check` disables the startup request that checks whether a newer GitHub release is available. Service installations add this option automatically.

## Commands

| Command | Purpose |
| --- | --- |
| `send` | Send a Wake-on-LAN packet directly |
| `proxy-server` | Start the dashboard, API, TCP forwarders, and inactivity monitor |
| `client-server` | Start the target-side health and remote power endpoint |
| `tui` | Open the terminal interface against a running proxy |
| `tray` | Open the desktop tray or menu-bar controller |
| `setup` | Install a proxy or client as an operating-system service |
| `service` | Start, stop, restart, inspect, or read logs from an installed service |
| `uninstall` | Remove services installed by `setup` |
| `update` | Download and install a release |

## `send`

```sh
wakezilla send <MAC> [options]
```

| Option | Default | Effect |
| --- | ---: | --- |
| `-b, --broadcast <IP>` | `255.255.255.255` | Destination broadcast address |
| `-p, --port <PORT>` | `9` | Wake-on-LAN UDP port |
| `-n, --count <COUNT>` | `3` | Number of magic packets |
| `--check-ip <IP>` | none | Wait for a host after sending the packet |
| `--check-tcp-port <PORT>` | `22` | TCP port used by the optional reachability check |
| `--wait-secs <SECONDS>` | `90` | Maximum time for the optional check |
| `--interval-ms <MS>` | `1000` | Delay between checks |
| `--connect-timeout-ms <MS>` | `700` | Per-attempt TCP connection timeout |

Example:

```sh
wakezilla send AA:BB:CC:DD:EE:FF \
  --broadcast 192.168.1.255 \
  --check-ip 192.168.1.42 \
  --check-tcp-port 22
```

## Server commands

```sh
wakezilla proxy-server
wakezilla client-server
```

The default proxy and client ports are `3000` and `3001`. For a foreground proxy, use `wakezilla proxy-server --port 3100`. For a foreground client on Unix, use `WAKEZILLA__SERVER__CLIENT_PORT=3101 wakezilla client-server`. In v0.2.17, the client ignores its foreground `--port` argument. Both servers also accept a port from [config.toml](/docs/reference/configuration/).

## `tui`

```sh
wakezilla tui --api-url http://192.168.1.10:3000
```

`--api-url` defaults to `http://127.0.0.1:3000`. See [Terminal UI](/docs/guides/terminal-ui/).

## `setup`

```sh
wakezilla setup [--mode proxy|client] [--port <PORT>] [--key <KEY>] [-y|--yes]
```

| Option | Effect |
| --- | --- |
| `--mode proxy\|client` | Select the service role without the interactive selector |
| `--port <PORT>` | Set the listener used by the installed service |
| `--key <KEY>` | Configure the client shutdown key; valid only with `--mode client` |
| `-y, --yes` | Skip confirmation when Wakezilla detects an existing configuration or service |

Providing both `--mode` and `--port` skips the interactive selector. Elevated privileges are required.

For a paired client, run the setup command supplied by the dashboard on the target. It includes a private 32-byte key. See [Secure Shutdown](/docs/guides/secure-shutdown/).

## `service`

```sh
wakezilla service <action> [options]
```

| Option | Applies to | Effect |
| --- | --- | --- |
| `--mode proxy\|client` | every action | Select a service without the interactive picker |
| `-f, --follow` | `logs` | Continue streaming new log entries |
| `-n, --lines <COUNT>` | `logs` | Show a number of trailing lines; default `50` |

Actions are `start`, `stop`, `restart`, `enable-startup`, `disable-startup`, `status`, and `logs`. See [System Services](/docs/guides/system-services/) and [Logs](/docs/help/logs/).

## `update`

```sh
wakezilla update
wakezilla update --version <version>
```

Omit `--version` for the latest release. Version values do not include the leading `v`.

## Built-in help

Use command-specific help as the source of truth for the installed release:

```sh
wakezilla --help
wakezilla service --help
```
