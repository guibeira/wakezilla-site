---
title: How Wakezilla Works
description: What happens when you connect to a sleeping machine through the proxy.
---

```text
Your browser -> always-on proxy:8096 -> media server:8096
                          |
                          +-> Wake-on-LAN if the service is offline
```

The proxy listens on the **local port** and checks the **target port** on each new connection. If the target service is unavailable, the proxy sends a wake packet and waits up to 60 seconds. Once the service answers, the proxy carries the TCP stream in both directions. If the wait expires, reconnect after the target starts.

The **dashboard** listens on TCP `3000` by default. The optional **client** listens on the target on TCP `3001` for health checks and authenticated power requests. Wake-on-LAN and port forwarding work without a target client.

Automatic power control is off for machines added through the setup wizard. If you enable it, new connections to forwarded ports reset the machine's timer. An ongoing stream or a local job can still be running when the timer expires. See [Inactivity Timeout](/docs/configuration/inactivity-timeout/) and [Platform Behavior](/docs/reference/platform-behavior/) before enabling it.
