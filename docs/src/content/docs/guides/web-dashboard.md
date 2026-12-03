---
title: Web Dashboard
description: Open a saved service, change machine settings, or inspect traffic through the proxy.
---

Open `http://<proxy-ip>:3000` on your trusted network. For an empty dashboard, follow the [Quick Start](/docs/getting-started/quick-start/).

## Open a service

**All services** lists saved services across machines. Filter by service name, machine, or IP address. Use the Wakezilla link to connect through the proxy and wake the target if necessary. The direct link connects to the target's own address.

<img src="/docs/images/dashboard-overview.webp" alt="All services showing a saved media service and its connection links" width="1200" height="800" loading="lazy" decoding="async" />

## Manage a machine

Choose **All machines**, then open the machine. Use its tabs:

| Tab | What you can do |
| --- | --- |
| **Services** | **Add service** manually, use **Find services** on a running machine, or edit a saved service. |
| **Activity** | See visits through the proxy by service and time. Direct connections bypass this history. |
| **Settings** | Edit addresses, client settings, or the inactivity timeout. Choose **Save changes**. |

<img src="/docs/images/machine-detail.webp" alt="Machine dashboard with its saved services and links to activity and settings" width="1200" height="800" loading="lazy" decoding="async" />

**Online** means the target's Wakezilla client answered a health check. A forwarded service can work even when the client is unavailable. For power controls, see [Secure Shutdown](/docs/guides/secure-shutdown/).

## Review activity

The machine's **Activity** tab shows stored connection history. The dashboard's recent events are local to the current browser session.

<img src="/docs/images/machine-history.webp" alt="Machine activity after connecting to the media service through the proxy" width="1200" height="800" loading="lazy" decoding="async" />
