---
title: Known Limitations
description: Deployment details for forwarding, remote power, and network discovery.
---

## Client listener port

In v0.2.17, `client-server --port` accepts an argument but uses the configured port. For a foreground client on Unix, run `WAKEZILLA__SERVER__CLIENT_PORT=3101 wakezilla client-server`. For a service, use `setup --mode client --port 3101` with the pairing key supplied by the dashboard.

## Dashboard and API must share an origin

The dashboard uses relative `/api` URLs. If you serve it through a reverse proxy, route the dashboard and API through the same host, scheme, and port.

## One remote power attempt per activity window

The inactivity timer starts when the first forward starts. After the timeout, the proxy makes one power request. A new accepted connection allows another attempt. See [Inactivity Timeout](/docs/configuration/inactivity-timeout/) before enabling it on long-running services.

## Wake wait is fixed

After sending a wake packet, the forwarder checks the target service every two seconds for up to 60 seconds. Reconnect if the service takes longer. The related [configuration keys](/docs/reference/configuration/#declared-but-not-currently-applied) do not change this wait.

## Secure shutdown onboarding is web-only

Pair and verify new clients in the web dashboard. The TUI can request a shutdown while pairing is pending. A legacy client without a key can accept this request. [Pair legacy clients](/docs/guides/secure-shutdown/) before using the TUI power action.

## Windows network scanning

Windows proxies support manual machine registration. Built-in ARP discovery is available on Linux and macOS.
