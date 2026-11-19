# Windows endpoint protection with Salvanza and Proxmox Backup Server

**Scope:** personal desktops and laptops in a self-hosted Home Lab  
**Status:** first Windows endpoint backed up, integrity-checked and successfully booted in an isolated virtual-machine restore; another endpoint configured with selective partition protection, with its latest run not yet verified.  
**Last reviewed:** November 2026

## Project attribution

This Home Lab uses **[Salvanza for Proxmox Backup Server](https://github.com/Salvanza/salvanza_client)**, an **independent, community-maintained, GPL-3.0 Windows/Linux backup client** (formerly *Proxmox Backup Client / ProxmoxBackupClient_GO*). Credit for the backup client, restore tooling and the Windows integration belongs to the [Salvanza contributors](https://github.com/Salvanza/salvanza_client/graphs/contributors); this Home Lab does **not** claim authorship of Salvanza or affiliation with the project or Proxmox.

The upstream project provides [documentation](https://github.com/Salvanza/salvanza_client/tree/master/docs/manual), [releases](https://github.com/Salvanza/salvanza_client/releases), machine and folder backup support, Windows VSS integration, schedules and recovery tools. Refer to the upstream repository for current compatibility and release details.

## Motivation and architecture

Rather than operate a separate consumer-PC backup server, reuse the existing PBS instance and storage protection already used for virtual machines and infrastructure.

```mermaid
flowchart LR
  A[Windows desktop or laptop] -->|Salvanza machine backup| B[Proxmox Backup Server]
  B --> C[(NAS-backed backup storage)]
  B -->|Verify and test restore| D[Isolated Proxmox VM]
  A -->|Selected personal files| E[Nextcloud synchronization]
```

Salvanza is not part of Proxmox's official Windows client offering: it is an independent third-party dependency. Treat client upgrades, backup compatibility, token permissions, snapshot behavior and restores as separately validated operations.

### Policy

- **Operating system and applications:** image backup of the Windows boot/system/recovery partitions to PBS, preserving disk layout where supported.
- **Personal data:** a separate data volume and Nextcloud synchronization for selected folders; synchronization by itself is not equivalent to an independent historical backup.
- **Scheduling:** infrequently used household PCs should run a missed scheduled backup when powered on, subject to validating the chosen client's actual schedule behavior; do not claim offline hosts ran jobs.
- **Protection boundary:** when using a selective machine Backup Set, omit the dedicated data partition only after confirming it is protected elsewhere. Salvanza 2.0's documented behavior is to restore an excluded partition in place **empty and unformatted**, not to restore its contents.
- **Recovery evidence:** job OK, PBS verify OK and successful boot of a restored OS are distinct milestones. A VM restore does not prove bare-metal recovery to replacement hardware.

## Observed validation

| Scenario | Evidence level | Outcome |
|---|---|---|
| Windows desktop machine backup via the pre-rename community client into PBS | Executed | Backup job completed successfully |
| PBS integrity verification for the desktop snapshot | Operator confirmed | Successful verification |
| Restore of the desktop's disk image into an isolated Proxmox VM | Executed and operator confirmed | Windows reached desktop and accepted the original login; **virtualized recovery validated** |
| Bare-metal restore on physical replacement hardware | Not performed | Remains a separate test |
| Windows laptop system/data split | Executed and operator confirmed | OS partition resized to about **256 GiB**, separate NTFS data partition created, Windows reboot successful |
| Salvanza 2.0 laptop Backup Set | Configured and operator confirmed | EFI, MSR, Windows C: and recovery selected; data partition excluded |
| First manual run of the updated laptop Backup Set | Started/planned at handoff | **Final job result and PBS verification not yet captured** |
| Rollout to remaining household PCs | Planned | Not asserted as deployed |

The first recovery exercise tested a virtualized restoration, not a fully documented hardware-independent bare-metal process. The Home Lab continues to use the broader principle: **a configured job is not a recovery guarantee**.

## Operational lessons

1. A 512 GB-class physical drive remains the same size even after its Windows partition is shrunk; a machine backup interface may show the **physical-disk** size rather than the C: size.
2. Windows may refuse to shrink NTFS past certain metadata placements (for example the MFT). Offline partition manipulation requires backups, filesystem checks, power precautions and a post-change boot test.
3. **Machine backup** and **directory backup** are not substitutes: directory-only selection does not reproduce the complete bootable system.
4. In Salvanza 2.0, partition selection was observed in the **scheduled Backup Set editor**, not in the One-off workflow used during this test.
5. Excluding a data partition improves the separation of operating-system recovery from personal files, but requires a second, tested data-recovery procedure.
6. Public documentation excludes real user names, endpoint IDs, private addresses, credentials, backup tokens, internal server paths and household data.

## Related documentation

- [Architecture overview](architecture-overview.md)
- [Recovery-first data protection ADR](adr/0002-backup-and-restore.md)
- [Backup failure triage runbook](runbooks/backup-failure-triage.md)
- [Upstream Salvanza source and acknowledgments](https://github.com/Salvanza/salvanza_client)
