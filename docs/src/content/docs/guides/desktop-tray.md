---
title: Desktop Tray
description: Open the proxy dashboard or manage a local Wakezilla client from the tray.
---

On a desktop installation, use the Wakezilla icon in the system tray or macOS menu bar. If needed, start it with `wakezilla tray`. Headless servers can use the [service commands](/docs/guides/system-services/) instead.

## On the target PC

On Windows and macOS, choose **View this PC** on a client-only installation. The window shows the local IP address, configured client port, service status, and whether a key is configured. You can copy the IP, start or stop the service, restart it, and change whether it starts at boot.

Open the logs in the window to search messages or filter by date. These logs belong to the local client. For proxy activity, see [Logs](/docs/help/logs/).

## On the proxy

Choose **Open dashboard** or **Copy dashboard URL**. Use the service menus for status, controls, and logs. **Configure startup** configures tray startup at desktop login and opens the service setup wizard. Quitting the tray leaves the services running.

## Linux desktops

Packaged Linux builds provide the tray menu. The native client window is available in a source build with `--features client-window`. The tray requires GTK 3 and AppIndicator runtime libraries. The server can run headless.
