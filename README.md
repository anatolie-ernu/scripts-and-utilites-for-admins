# Scripts and Utilities for Admins

A public collection of practical, documented utilities for Linux, networking,
security and systems administration.

Each utility is stored in a category based on its operational purpose. Every
script has its own directory containing:

- the executable source;
- a focused README;
- detailed documentation and guides;
- sanitized examples with no production credentials or internal addresses.

Brand: **ERNU.EU | IT & Security Solutions**  
Website: [https://www.ernu.eu](https://www.ernu.eu)

## Script catalog

### Monitoring and reporting

| Utility | Description | Documentation |
|---|---|---|
| [Proxy Disk Report](scripts/monitoring/proxy-disk-report/) | Generates daily Linux disk and inode reports, shows a colored HTML report in the email body, attaches the same HTML report and delivers through Postfix. | [README](scripts/monitoring/proxy-disk-report/README.md) · [PDF guide](scripts/monitoring/proxy-disk-report/docs/ERNU_EU_Ghid_Proxy_Disk_Report_RO.pdf) |

### Security

| Utility | Description | Documentation |
|---|---|---|
| [Fail2Ban Utilities](scripts/security/file2ban-utilites/) | Provides controlled unban operations plus styled email and optional Telegram alerts for Fail2Ban events. | [README](scripts/security/file2ban-utilites/README.md) · [PDF guide](scripts/security/file2ban-utilites/docs/ERNU_EU_Ghid_Fail2Ban_Utilities_RO.pdf) |
| [Drupal + nginx Anti-DDoS](scripts/security/drupal-nginx-antiddos/) | Layered Drupal 10/11 protection with nginx rate limiting, a Python security-event correlator, Fail2Ban and nftables or iptables/ipset. | [README](scripts/security/drupal-nginx-antiddos/README.md) · [RO guide](scripts/security/drupal-nginx-antiddos/docs/IMPLEMENTATION-GUIDE-RO.md) · [PDF](scripts/security/drupal-nginx-antiddos/docs/ERNU_EU_Ghid_Drupal_Nginx_AntiDDoS_RO.pdf) |
| [Falco Runtime IDS](scripts/security/falco-runtime-ids/) | Design-only runtime intrusion detection layer for Linux containers using Falco; deployment deferred until dedicated test-host validation. | [README](scripts/security/falco-runtime-ids/README.md) · [RO test plan](scripts/security/falco-runtime-ids/docs/TEST-AND-IMPLEMENTATION-PLAN-RO.md) |
| [Container Hardening](scripts/security/container-hardening/) | Reusable Docker hardening template with Trivy image scanning, Docker Bench Security, userns-remap verification, Compose hardening checks and controlled weekly image maintenance. | [README](scripts/security/container-hardening/README.md) · [A.4 guide](scripts/security/container-hardening/docs/A4-CONTAINER-HARDENING-RO.md) · [Test plan](scripts/security/container-hardening/docs/TEST-PLAN-RO.md) · [Project integration](scripts/security/container-hardening/docs/PROJECT-INTEGRATION-RO.md) |

### Virtualization and network infrastructure

| Utility | Description | Documentation |
|---|---|---|
| [Proxmox CORE/DMZ LACP](scripts/networking/proxmox-core-dmz-lacp/) | Linux Bridge and Open vSwitch alternatives, dual LACP uplinks, VLAN 13 management, ten named SDN VNets and Cisco Catalyst 3560G config. | [README](scripts/networking/proxmox-core-dmz-lacp/README.md) · [RO guide](scripts/networking/proxmox-core-dmz-lacp/docs/IMPLEMENTATION-RO.md) · [Cisco config](scripts/networking/proxmox-core-dmz-lacp/cisco-3560g-lacp.cfg) |

### Windows and patch management

| Utility | Description | Documentation |
|---|---|---|
| [WSUS + Office Update Management](scripts/system/wsus-office-update-management/) | Rebuilds WSUS on Windows Server with WID, relocates SUSDB and update content to a data volume, targets Windows 11, Windows Server 2022 and SQL Server 2017-2022, and provides a local Office 2019/2021/2024 Click-to-Run update repository workflow. | [README](scripts/system/wsus-office-update-management/README.md) · [RO guide](scripts/system/wsus-office-update-management/docs/INSTALLATION-GUIDE-RO.md) · [PDF](scripts/system/wsus-office-update-management/docs/ERNU_EU_Ghid_WSUS_Office_Update_Management_RO.pdf) |

### Backup and application maintenance

| Utility | Description | Documentation |
|---|---|---|
| [Drupal Site Backup](scripts/backup/drupal-site-backup/) | Creates verified MySQL/MariaDB and filesystem backup sets, checksums them and applies retention only to complete sets. | [README](scripts/backup/drupal-site-backup/README.md) |
| [Drupal Permissions](scripts/backup/drupal-permissions/) | Applies controlled ownership, file/directory modes and SELinux contexts to a Drupal document root. | [README](scripts/backup/drupal-permissions/README.md) |

## Guides

| Guide | Description |
|---|---|
| [IIS Path Traversal](docs/ERNU_EU_Ghid_IIS_Path_Traversal_RO.pdf) | Protecție împotriva path traversal în Microsoft IIS: echivalentul `.htaccess`, Request Filtering, URL Rewrite, validarea căilor în cod și permisiuni NTFS. |

## Repository structure

```text
scripts/
├── monitoring/
├── networking/
├── security/
├── backup/
├── mail/
└── system/
```

Categories are created as utilities are added. Each script remains isolated in
its own directory so installation instructions, rollback steps and supporting
documents stay versioned together.

## Public-data policy

All examples must be depersonalized before publication:

- use `*.ernu.sec` for technical hostnames;
- use `@ernu.eu` for example email identities;
- use RFC documentation networks such as `192.0.2.0/24`;
- never publish real passwords, API tokens, private keys, internal DNS names or
  production IP addresses.

## Copyright

Copyright © 2026 ERNU.EU. All rights reserved.

ERNU.EU | IT & Security Solutions | [www.ernu.eu](https://www.ernu.eu)
