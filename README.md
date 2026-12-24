# Home Lab

**Hybrid infrastructure · Virtualization · Storage · Data protection · Monitoring**

A practical self-hosted infrastructure project combining Proxmox VE, Ceph, TrueNAS/ZFS, Proxmox Backup Server, Linux services, private networking, and centralized observability.

The objective is not to reproduce an enterprise datacenter at home. It is to apply sound infrastructure and data-protection principles **within realistic constraints**: reused hardware, limited budget, power consumption, operational simplicity, and maintainability.

> **Public portfolio edition.** Host labels and network boundaries are intentionally generic. Real hostnames, domains, IP addresses, credentials, keys, identifiers, exact routing rules, and sensitive configuration are not published. This repository describes design patterns and operational lessons rather than serving as a deployable copy of the private environment.

## At a glance

| Layer | Technologies | Main purpose |
|---|---|---|
| Compute | Proxmox VE, virtual machines, Linux containers | Workload isolation and lifecycle management |
| Cluster storage | Ceph | Shared storage for selected clustered workloads |
| Network storage | TrueNAS, ZFS, NFS; Synology, iSCSI | Data services, snapshots and selected shared storage |
| Backup | Proxmox Backup Server, ZFS snapshots/replication, [Salvanza](https://github.com/Salvanza/salvanza_client) for Windows PCs, scripted acquisition | Recovery points for services, infrastructure and personal endpoints |
| Network & remote access | OpenWrt, private VPN links, Caddy | Segmented access and controlled publication of services |
| Applications | Nextcloud, ONLYOFFICE, Plex, Home Assistant, Frigate | Collaboration, media and smart-home services |
| Security & operations | CrowdSec, centralized notifications, Zabbix | Defense-in-depth, health checks and operational visibility |

## Architecture

The environment uses a **two-node Proxmox cluster with an external quorum witness**, plus a separate utility virtualization host, dedicated NAS systems, a backup server, and external Linux VPS instances for controlled remote access. Selected VM workloads use Ceph; application data and backup storage use purpose-specific ZFS/NAS arrangements.

A high-level, sanitized system diagram, architectural trade-offs, data-protection approach, monitoring coverage, and known limitations are documented here:

**[Read the architecture overview](docs/architecture-overview.md)**

## Engineering principles

1. **Recovery before redundancy claims:** a backup is not proven until its restore path is tested.
2. **Separate compute, data, and protection:** use the storage and availability model appropriate to each workload.
3. **Least privilege and private management:** keep administrative interfaces off the public internet wherever practicable.
4. **Prefer deliberate simplicity:** adding resilience must not create disproportionate operational risk.
5. **Document trade-offs:** constraints and failure modes matter as much as feature lists.
6. **Observe the service, not just the host:** pair device checks with application endpoints and backup outcomes.

## Current state

The core infrastructure and primary self-hosted services are operational. Zabbix monitoring now covers **18 verified ICMP targets**, **six already configured application web scenarios**, and a **Ceph API template with 11 of 11 items collecting successfully** at the last validation. API/SNMP monitoring is in place for backup and storage systems. Backup workflows are in use. **Windows endpoint protection** now uses the independent community project [Salvanza for Proxmox Backup Server](https://github.com/Salvanza/salvanza_client) (formerly ProxmoxBackupClient_GO): one desktop's image was verified and booted successfully in an isolated Proxmox VM; a second laptop has selective system-partition protection configured, with the latest job result still pending. Credit for the client belongs to its maintainers and contributors. **Zabbix email delivery has now been validated with real operational alerts**, including host-down, host-up/recovery and degraded storage-pool events during disk maintenance (operator-confirmed 6 November 2026). A direct push-webhook test also succeeded, but automatic push routing still needs recipient/action configuration. Secondary local DNS is now **deployed and directly tested** on an existing NAS: two authoritative zones hold 33 static A mappings; the authenticated sync applied 32 updates and a subsequent dry-run showed zero pending changes. A daily systemd timer is enabled. Two IPv4 DHCP servers now have disjoint active pools, and a Windows client confirmed that the gateway advertises both resolvers. One domain-based PBR nftset matched an NAS-served result. An NAS-issued DHCP lease, first unattended timer run, cache/PBR restart test and outage validation remain pending. Full end-to-end restores, some replication validation and deeper hardware/storage alerting are also ongoing.

This is a living operational environment. The architecture document distinguishes deployed capabilities from validations that are still pending.

## Public documentation and reusable automation

- [HomeLab Script Sync](https://github.com/cristianovitali/homelab-script-sync) — MIT-licensed centralized NFS script distribution, deployed across eight hosts with native and container scheduling; public variant smoke-tested; v1.0.2 container published and pull verified; unattended distribution of a real script update validated on four consumers.

- [Windows PC/laptop protection with Salvanza — configuration, tested VM restore and credits](docs/windows-endpoint-backup-salvanza.md)
- [Project roadmap and priorities](docs/roadmap.md)
- [Monitoring coverage and alerting approach](docs/monitoring-and-alerting.md)
- [Hardware inventory and disk-replacement recovery case](docs/hardware-inventory.md) — anonymized per-host inventory, confirmed low-power backup host and observed, unfinished resilver
- [Local DNS resilience and DHCP trade-offs](docs/local-dns-resilience.md) — authenticated static DNS sync deployed; split-pool DHCP enabled; lease and failure tests outstanding
- [Validation status and evidence levels](docs/validation-status.md)
- [ADR: Layered monitoring](docs/adr/0001-layered-monitoring.md)
- [ADR: Recovery-first protection](docs/adr/0002-backup-and-restore.md)
- [Runbook: Backup failure triage](docs/runbooks/backup-failure-triage.md)
- [Runbook: Power-event recovery](docs/runbooks/power-event-recovery.md)
- [Runbook: Reverse proxy startup after Docker VPN namespace race](docs/runbooks/docker-shared-network-boot-order.md)
- [Runbook: Persistent operator-managed IP denylist](docs/runbooks/manual-nftables-bans.md) — independent nftables set beside Docker and CrowdSec, with boot-loading and manual add/remove procedures — failure analysis, recovery and retry unit with explicit validation limits
- [Ansible reference playbooks](automation/ansible/README.md) — six reviewed examples, sample inventory and reboot diagnostic task
- [Sanitized Python operational scripts](automation/scripts/README.md) — systemd failure and reboot-required reports

## Storage availability pilot — December 2026

An experimental event-driven storage readiness framework is being evaluated in the lab. Provider-side availability notifications trigger selective, non-destructive connection recovery on consumers. NFS recovery has been tested on Linux and Proxmox; selective iSCSI recovery from a missing session, standalone target support and automatic event processing have also been validated. Native Proxmox recovery may precede the worker; coexistence was observed without disruption to existing sessions. Workload startup integration and full cold-start validation remain pending. Native API integration is a separate research direction. The pilot does not control running workloads or replace native HA. Source publication and licensing are under review.

## Documentation roadmap

- [x] Sanitized architecture overview and design trade-offs
- [x] Public runbooks for selected safe operational workflows
- [x] Architecture decision records and initial reusable automation
- [x] Monitoring status and alert design (deployment of advanced alerts in progress)
- [ ] Backup/restore test reports with measured results and recovery times
- [ ] Sanitized monitoring dashboards and visual infrastructure diagrams

## Responsible publication

This portfolio intentionally excludes live endpoints, public IPs, internal addresses, user identities, API tokens, VPN configuration, secrets, backup paths, device serial numbers, and configuration exports. Diagrams are logical, not literal network maps.

The work uses AI-assisted research, drafting, and troubleshooting as engineering support. Requirements, design decisions, execution, and verification remain under the project maintainer's control.
## License

Original documentation and architecture diagrams in this repository are provided under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) license. Reuse and adaptation are welcome with appropriate attribution and indication of changes. Third-party names, trademarks and any independently licensed assets remain subject to their respective rights. Public automation and code examples are distributed under the [MIT License](automation/LICENSE), separately from the CC BY 4.0 documentation license.
