---
title: Wakezilla Documentation
description: Install a proxy, connect your first machine, and wake it when you open a service.
template: splash
hero:
  tagline: Keep a PC asleep until someone connects to one of its services.
  actions:
    - text: Install Wakezilla
      link: ./getting-started/installation/
      icon: right-arrow
      variant: primary
    - text: Connect your first machine
      link: ./getting-started/quick-start/
      icon: right-arrow
---

Run the **proxy** on a machine that stays on. When you connect through it, the proxy wakes the target and forwards traffic to its service. Install the **client** on the target for status checks and remote power controls.

Use a trusted LAN or VPN. The dashboard can control your machines, and it has no login. [Network security](/docs/reference/security/)

Already running Wakezilla? [Add a service](/docs/configuration/port-forwarding/), [set an idle timeout](/docs/configuration/inactivity-timeout/), or [troubleshoot a connection](/docs/help/troubleshooting/).
