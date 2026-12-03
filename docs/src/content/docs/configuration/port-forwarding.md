---
title: Port Forwarding
description: Route a TCP connection through the proxy to a service on another machine.
---

Open the machine's **Services** tab and choose **Add service**. For example, to reach a media server on the target through a different port on the proxy, enter these values:

| Field | Example |
| --- | --- |
| **Service name** | Media server |
| **Local port** (on the proxy) | `18096` |
| **Target port** (on the media server) | `8096` |
| **Protocol** | HTTP |

Choose **Save service**. Open `http://<proxy-ip>:18096`. The proxy wakes the target if needed and forwards the connection to port `8096`. You can also use the same port number on both machines.

Each local port must be free on the proxy and unique across all forwards. Allow callers to reach that port and allow the proxy to reach the target port. If you cannot connect, [test direct access first](/docs/help/troubleshooting/#the-first-connection-fails).
