# Proxmox VE for MyBill

Proxmox VE server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords and report usage, automatically.

This is the official Proxmox VE server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Proxmox VE** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Proxmox VE credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| Virtualization | select | Yes |
| Node | text | Yes |
| Template | text | Yes |
| Storage | text | Yes |
| Network Bridge | text | No |
| CPU Cores | number | Yes |
| Memory (MB) | number | Yes |
| Disk (GB) | number | Yes |
| Swap (MB, LXC only) | number | No |
| IPv4 Prefix Length | number | No |
| IPv4 Gateway | text | No |
| DNS Servers | text | No |
| Network Speed Limit (MB/s) | number | No |

- **Template** — KVM: a VM template with cloud-init. LXC: a container template.
- **IPv4 Prefix Length** — For IPs taken from the server's Assigned IPs, e.g. 24. Leave Assigned IPs empty to use DHCP.
- **DNS Servers** — Space separated, e.g. 1.1.1.1 8.8.8.8
- **Network Speed Limit (MB/s)** — Optional.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-proxmox/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
