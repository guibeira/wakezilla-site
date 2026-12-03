---
title: Network Scanner
description: Find a machine's IPv4 and MAC addresses on the local network.
---

On a Linux or macOS proxy, open **All machines** → **Add machine**, or **Set up my first machine** on an empty dashboard.

1. In **Network interface**, choose the interface connected to the target LAN. Use **Automatic selection** if there is only one suitable interface.
2. Choose **Find machines**. Keep the target awake during discovery.
3. Choose **Choose machine** beside the result. Verify its IP and Wake-on-LAN MAC before saving.

<img src="/docs/images/network-scanner.webp" alt="First-machine discovery screen with a local network interface selected" width="1200" height="800" loading="lazy" decoding="async" />

The scanner uses ARP and requires raw-socket permissions. It covers up to 1,024 IPv4 addresses. On a larger subnet it scans the `/22` block containing the proxy interface. The dashboard allows up to three minutes for the request.

If the target is asleep, on another VLAN, or outside the scanned range, use **Add manually**. Use manual registration on Windows proxies as well. To discover applications on a registered machine, open its **Services** tab and select **Find services**.
