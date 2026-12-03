---
title: Secure Shutdown
description: Pair a target with the proxy, verify the connection, and replace a client key.
---

Pair the client to allow authenticated power requests. Keep the dashboard on a trusted network. Anyone with access to it can request a shutdown.

## Pair a new client

1. Register the target in the [Quick Start](/docs/getting-started/quick-start/). After **Save and install client**, choose the target OS.
2. On the target, run **1. Install Wakezilla** if needed, then the command under **2. Set up the client**. The command includes a key unique to this machine. Keep it private.
3. Leave the page open for automatic verification or choose **Check connection**. The first-machine wizard confirms that the machine **is connected**. If you leave early, choose **Continue setup** to resume.

<img src="/docs/images/secure-shutdown-setup.webp" alt="Confirmation that the target client has authenticated and the machine is connected" width="1200" height="800" loading="lazy" decoding="async" />

On a reachable, paired machine, **Shut down** → **Shut down machine** sends the [platform power action](/docs/reference/platform-behavior/). Verification itself does not put the target to sleep.

## Secure a legacy client or rotate a key

In the machine's **Settings**, open **Set up client**. Choose **Set up client again** → **Generate new key**, then run the new command on the target. Rotation replaces the old key immediately. Use this for a legacy installation that accepts unsigned requests, or if a key has been exposed.

## Troubleshooting

- **Client unreachable** — Check the target IP, service status, and firewall. The proxy must reach the client port (default `3001`).
- **Key mismatch** — Run the current setup command on the correct target. If authentication still fails, synchronize the proxy and target clocks.
- **Health succeeds but pairing fails** — `/health` checks reachability. **Check connection** also verifies the key.

See the [HTTP API](/docs/reference/http-api/#client-endpoints) for signing headers and [System Services](/docs/guides/system-services/) for service commands.
