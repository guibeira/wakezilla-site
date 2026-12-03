---
title: Quick Start
description: Connect two machines and open your first service through the Wakezilla proxy.
---

Use two machines on a trusted LAN. The **proxy** stays on. The **target** runs a TCP service, such as Jellyfin on port `8096`. Enable Wake-on-LAN in the target's firmware and OS. Have its LAN IPv4 and Ethernet MAC addresses handy.

## 1. Start the proxy

[Install Wakezilla](/docs/getting-started/installation/) on the always-on machine. On Linux or macOS, run the setup wizard with the default installer path:

```sh
sudo "$HOME/.local/bin/wakezilla" setup
```

If you installed with Homebrew or in a system directory, use `sudo "$(command -v wakezilla)" setup`. On Windows, open PowerShell as administrator and run `wakezilla setup`.

Select **Proxy server**, accept port `3000`, and confirm. Open `http://localhost:3000` on the proxy, or `http://<proxy-ip>:3000` from another machine on your LAN. You should see **Set up my first machine**.

## 2. Connect the target

1. Choose **Set up my first machine** → **Add manually**. Enter the target's name, IPv4 address, and MAC address. Under **Client connection**, keep port `3001`.
2. Choose **Save and install client**. Select the target OS. Run the two commands shown **on the target**. The second command contains a private pairing key. On Windows, use an administrator PowerShell and open a fresh one after installation.
3. If the generated Unix command reports `sudo: wakezilla: command not found`, first check that `wakezilla --version` works in your shell. If needed, add the install directory to your PATH. Then replace `sudo wakezilla` with `sudo "$(command -v wakezilla)"` and keep all the generated arguments. Leave the browser open until it says the machine **is connected**. The proxy needs to reach TCP `3001` on the target.

<img src="/docs/images/dashboard-add-machine.webp" alt="First-machine form with the target name, IP and MAC address filled in" width="1200" height="800" loading="lazy" decoding="async" />

## 3. Forward a service and try it

Choose **Open machine dashboard** → **Add service**. For a media server already listening on HTTP port `8096`, enter a service name, set both **Local port** and **Target port** to `8096`, select **HTTP**, then choose **Save service**.

From another machine, open `http://<proxy-ip>:8096`. You should see the target's media server. Try it first with the target awake, then put the target to sleep and open the same URL. Allow up to 60 seconds for the service to start.

Automatic shutdown starts disabled. To enable it later, [set an inactivity timeout](/docs/configuration/inactivity-timeout/). If the connection fails, see [Troubleshooting](/docs/help/troubleshooting/).
