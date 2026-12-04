# Changelog

Generated from merged PR titles preserved in squash commits.

## Unreleased

### Features
- **authentik:** set the session lifetime of proxy applications ([#93](https://github.com/CafofoLabs/milkyway/pull/93))
## v0.22.1

### Fixes
- **hermes-agent:** move an accepted checkout forward to a new pin ([#91](https://github.com/CafofoLabs/milkyway/pull/91))
## v0.22.0

### Features
- **native-vms:** grow root disk online and ignore creation-only SSH keys ([#89](https://github.com/CafofoLabs/milkyway/pull/89))
## v0.21.0

### Features
- **hermes-agent:** declare per-profile configuration and release pin ([#86](https://github.com/CafofoLabs/milkyway/pull/86))
## v0.20.0

### Features
- **hermes-agent:** bump pinned Hermes release to v0.23.0 ([#83](https://github.com/CafofoLabs/milkyway/pull/83))
## v0.19.1

### Fixes
- **hermes:** guard active work inside the restart handler ([#81](https://github.com/CafofoLabs/milkyway/pull/81))
## v0.19.0

### Features
- **hermes:** manage authenticated browser workspaces on v0.22.7 ([#79](https://github.com/CafofoLabs/milkyway/pull/79))
## v0.18.2

### Fixes
- **hermes:** start installed Bot Desktop screen ([#76](https://github.com/CafofoLabs/milkyway/pull/76))
## v0.18.1

### Fixes
- **hermes:** pin installed v0.22.5 source ([#74](https://github.com/CafofoLabs/milkyway/pull/74))
## v0.18.0

### Features
- **hermes:** manage private Bot Desktop on native VMs ([#72](https://github.com/CafofoLabs/milkyway/pull/72))
## v0.17.0

### Features
- **hermes:** allow Anthropic OAuth without provider key
## v0.16.0

### Features
- **authentik:** support per-app offline scopes ([#67](https://github.com/CafofoLabs/milkyway/pull/67))
## v0.15.0

### Features
- **native-vms:** support host CPU models ([#65](https://github.com/CafofoLabs/milkyway/pull/65))
## v0.14.0

### Features
- support scoped service references in mapped identities ([#62](https://github.com/CafofoLabs/milkyway/pull/62))
## v0.13.0

### Features
- **mcp:** add scoped remote proxy template ([#60](https://github.com/CafofoLabs/milkyway/pull/60))
## v0.12.0

### Features
- **vms:** declare Authentik application settings in native maps ([#58](https://github.com/CafofoLabs/milkyway/pull/58))
## v0.11.1

### Fixes
- **oidc:** carry application dependencies through endpoint outputs ([#56](https://github.com/CafofoLabs/milkyway/pull/56))
## v0.11.0

### Features
- **hermes:** add a native OIDC dashboard service ([#54](https://github.com/CafofoLabs/milkyway/pull/54))
## v0.10.0

### Features
- **vms:** add native Linux and Hermes Agent recipes ([#52](https://github.com/CafofoLabs/milkyway/pull/52))
## v0.9.0

### Features
- **apps:** add reusable PostgreSQL 18 templates ([#50](https://github.com/CafofoLabs/milkyway/pull/50))
## v0.8.0

### Features
- **identity:** add declarative application service accounts ([#48](https://github.com/CafofoLabs/milkyway/pull/48))
## v0.7.1

### Fixes
- **proxmox:** allow repeat updates after Tailscale enrollment ([#46](https://github.com/CafofoLabs/milkyway/pull/46))
## v0.7.0

### Features
- **proxmox:** prepare protected per-VM placement ([#44](https://github.com/CafofoLabs/milkyway/pull/44))
## v0.6.6

### Documentation
- **platform:** clarify module status and telemetry access ([#42](https://github.com/CafofoLabs/milkyway/pull/42))
## v0.6.5

### Fixes
- **security:** preserve tailnet-only firewall reconciliation ([#40](https://github.com/CafofoLabs/milkyway/pull/40))
## v0.6.4

### Fixes
- **bootstrap:** hand guest runtime configuration to Ansible ([#38](https://github.com/CafofoLabs/milkyway/pull/38))
## v0.6.3

### Fixes
- **platform:** reconcile guest hostnames from inventory ([#36](https://github.com/CafofoLabs/milkyway/pull/36))
## v0.6.2

### Fixes
- **tls:** classify terminal ACME errors without exposing diagnostics ([#34](https://github.com/CafofoLabs/milkyway/pull/34))
## v0.6.1

### Fixes
- **bootstrap:** correct ACME resolvers and vault seed identity ([#32](https://github.com/CafofoLabs/milkyway/pull/32))
## v0.6.0

### Features
- **platform:** enable trusted native Proxmox TLS and first boot ([#30](https://github.com/CafofoLabs/milkyway/pull/30))
## v0.5.0

### Features
- **platform:** reuse Jarvis services with Proxmox provisioning ([#24](https://github.com/CafofoLabs/milkyway/pull/24))

### Fixes
- **release:** install native tooling before publication checks ([#27](https://github.com/CafofoLabs/milkyway/pull/27))
- **proxmox:** scope guest audit and bridge permissions ([#28](https://github.com/CafofoLabs/milkyway/pull/28))
## v0.4.0

### Features
- **proxmox:** configure laptop lid behavior idempotently ([#21](https://github.com/CafofoLabs/milkyway/pull/21))
## v0.3.2

### Fixes
- **proxmox:** allow slow updates to finish within a safe window ([#18](https://github.com/CafofoLabs/milkyway/pull/18))
## v0.3.1

### Fixes
- **proxmox:** preserve native refresh task output ([#15](https://github.com/CafofoLabs/milkyway/pull/15))
## v0.3.0

### Features
- **proxmox:** manage repositories and bootstrap updates through native tools ([#12](https://github.com/CafofoLabs/milkyway/pull/12))
## v0.2.1

### Fixes
- **proxmox:** reconcile installer hostnames on empty standalone nodes ([#9](https://github.com/CafofoLabs/milkyway/pull/9))
## v0.2.0

### Features
- **proxmox:** collect installation facts over trusted SSH ([#6](https://github.com/CafofoLabs/milkyway/pull/6))
## v0.1.0

### Documentation
- **project:** adopt orbital identity and foundation plan
- **plan:** sequence Nebula adoption and Mercury bootstrap ([#2](https://github.com/CafofoLabs/milkyway/pull/2))

### Features
- **foundation:** adopt Nebula v0.1.0 repository lifecycle ([#3](https://github.com/CafofoLabs/milkyway/pull/3))
