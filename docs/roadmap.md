# EPOS evolutionary roadmap

Status: planned unless supported by explicit evidence. CORE identifiers retain their original business meaning; learning tracks are separate, recurring engineering capabilities rather than a renumbering of operational modules.

| CORE | Business capability | Engineering spiral |
|---|---|---|
| 00 | Foundation | Linux fundamentals, Git, identity, networking, reproducible execution |
| 01 | Patch Management | Ansible, Semaphore, Windows/Linux lifecycle, canary groups, approvals and reporting |
| 02 | Observability | Metrics, logs, traces, alerts, service health |
| 03 | Protection and RPO assurance | Backup APIs, restore drills, RPO/RTO, off-site copies |
| 04 | Discovery and Tags | Inventory, API integration, tag taxonomy, data modelling, IaC |
| 05 | VM Configuration Compliance | Policy, golden images, Terraform/Packer |
| 06 | Farm Orchestration | Dependency-aware maintenance, HA and tag-driven DRS placement |
| 07 | Resource Optimization | Capacity, performance and cost |
| 08 | Storage Intelligence | CSI, distributed storage, Ceph evaluation |
| 09 | AI-assisted Operations | Human-reviewed assistance; no autonomous destructive actions |
| 10 | Governance | RBAC, audit, policy and approval; baseline controls apply from CORE 00 |

## Learning tracks (revisited throughout)
1. Linux, networking, TLS/PKI, storage and troubleshooting.
2. Ansible, Git, Python/PowerShell and controlled automation.
3. Terraform/OpenTofu, Packer, golden images and provisioning.
4. Kubernetes lifecycle, networking, GitOps and workload delivery.
5. Reliability, observability, security, distributed systems and recovery.
6. Self-service APIs and platform product engineering.

Keep one primary learning focus and one small deliverable. Explore emerging technologies in a parking lot; do not switch the primary focus for every job advertisement. Dates are flexible; completion is evidence-based.

## Next milestone: v0.1.0
Preserve CORE 00 + CORE 01 Windows patch MVP. Begin with read-only inventory, then disposable lab targets, scan, approval, install without automatic reboot, re-scan, explicitly approved reboot and post-change health checks. Record failure handling, recovery and sanitized evidence.

## Parallel infrastructure lifecycle track
The independently operated Kubernetes platform is a separate engineering scope. See [platform lifecycle plan](kubernetes-platform.md). Urgent platform maintenance may occur before a learning track is complete.

## Tag-driven placement
CORE 04/05/06 will evolve from discovery and drift reporting to approved, idempotent affinity/anti-affinity reconciliation. See [ADR-005](adr/005-tag-driven-placement.md). This is planned and does not expand the v0.1.0 patch MVP.

## Definition of done
Versioned code/configuration, ADR, repeatable tests, runbook, recovery procedure, sanitized evidence and changelog. Distinguish Planned, In Progress, Lab Verified and Production Validated. Production validation requires authorized evidence; lab results are never presented as production experience.
