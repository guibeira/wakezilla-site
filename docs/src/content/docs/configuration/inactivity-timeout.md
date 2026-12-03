---
title: Inactivity Timeout
description: Choose when the proxy asks an idle machine to suspend, hibernate, or shut down.
---

Machines added through the dashboard setup wizard start with automatic shutdown **off**. To enable it, open **All machines** → your machine → **Settings**. Expand **Client settings**, set **Inactivity (minutes)** to a positive number, and choose **Save changes**. Set it back to `0` for manual power control.

A timeout of `60` means the proxy can request the [platform power action](/docs/reference/platform-behavior/) after 60 minutes without a **new connection** on any of that machine's forwarded ports. It needs a reachable, [paired client](/docs/guides/secure-shutdown/), remote shutdown enabled and at least one port forward.

The timer starts when a forward starts, even before the first connection. Activity inside an existing stream, a local job, and direct connections to the target do not reset it. Take this into account for long media streams or model inference jobs.

The proxy makes one power request per inactivity window. A new connection resets the timer and permits another request.
