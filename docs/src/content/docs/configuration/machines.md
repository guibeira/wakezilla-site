---
title: Machines
description: Choose the network addresses for a target and edit its settings.
---

Open **All machines** → **Add machine**. Choose **Find machines** to discover a target on the selected LAN interface, or **Add manually**. If this is your first target, follow the [Quick Start](/docs/getting-started/quick-start/).

| Field | What to enter |
| --- | --- |
| **Machine name** | A name you will recognize in the dashboard. |
| **IP address** | The target's LAN IPv4 address. Use a DHCP reservation if possible. |
| **MAC address** | The Ethernet interface configured for Wake-on-LAN. Each machine needs a unique MAC. |
| **Client port** | Under **Client connection**, keep `3001` unless the target uses another port. |

After saving, follow the on-screen [client pairing steps](/docs/guides/secure-shutdown/). To change a saved machine, open it under **All machines**, select **Settings**, edit the fields and choose **Save changes**.

Add [services to forward](/docs/configuration/port-forwarding/) from the machine's **Services** tab. Set [automatic shutdown](/docs/configuration/inactivity-timeout/) separately in **Settings**.
