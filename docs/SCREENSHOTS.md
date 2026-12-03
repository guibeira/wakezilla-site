# Documentation screenshots

The six dashboard captures in `docs/public/images/` show Wakezilla v0.2.17 running on two Ubuntu 24.04 VMs. The proxy and target used the private test network `192.0.2.0/24`. Each screenshot is 1200 × 800.

| Image | State |
| --- | --- |
| `network-scanner` | First-machine discovery with the target LAN interface selected |
| `dashboard-add-machine` | Manual entry of the target's name, IPv4 address, and Ethernet MAC |
| `secure-shutdown-setup` | Confirmation after the target passed the key check |
| `machine-detail` | Machine with one saved HTTP service on port 8096 |
| `dashboard-overview` | All services after setup |
| `machine-history` | Recent connections after visiting the service through the proxy |

Capture the connected state after pairing to keep the setup key out of images. Save the PNG originals, run `npm run images` to generate WebP copies, then `npm run build:docs` to check image sizes, labels, and links.
