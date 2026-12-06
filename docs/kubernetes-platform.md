# Independent enterprise Kubernetes platform — lifecycle plan

Status: proposed. This document defines an independent platform workstream; it is not evidence of a deployed HA cluster. A separate repository may be created later.

## Target
Evolve an existing kubeadm lab from one control plane and two workers toward three control planes and seven workers (ten nodes total, subject to sizing). Use a stable redundant API endpoint, stacked etcd quorum where appropriate, independent physical failure domains, supported networking and persistent storage. Verify existing OS, versions, CNI, CSI, endpoint, capacity and workloads before selecting changes. Existing single-control-plane clusters without a suitable controlPlaneEndpoint may require a supported rebuild/migration rather than an in-place HA conversion.

## Phases
| Phase | Deliverable / exit gate |
|---|---|
| K00 | Read-only inventory, AS-IS topology, health and dependency report |
| K01 | Encrypted etcd and application backups outside cluster; tested isolated recovery |
| K02 | Separate change records for patch and each sequential minor upgrade; no skipped minors |
| K03 | Redundant API endpoint, three control planes, quorum and failover verification |
| K04 | Supported CNI, Gateway API evaluation, DNS/network policy and connectivity tests |
| K05 | Worker scaling, resource sizing, labels, taints and topology spread |
| K06 | CSI persistent storage; evaluate Rook/Ceph with dedicated disks and failure-domain tests |
| K07 | Metrics, logs, alerts and external availability monitoring |
| K08 | RBAC, PKI, secrets, audit and policy controls |
| K09 | Remote/off-site backups, application-consistent restore and measured RPO/RTO |
| K10 | Independent reproducible bootstrap with Git, Ansible, IaC and image pipeline |
| K11 | Controlled failure exercises and incident runbooks |

Security, monitoring and backup baseline controls begin at K00, not only in later phases.

## Upgrade policy
Use upstream supported releases and current compatible patches. Recheck the upstream release schedule, version skew, kubeadm instructions, OS/runtime/CNI/CSI and workload compatibility at change time. Perform sequential minor upgrades; patching an old minor first may be useful when required or recommended. Do not assume in-place downgrade is supported.

For each change: AS-IS evidence, impact/risk, backup and tested recovery, maintenance window, stop criteria, control-plane and worker sequence, smoke tests, monitoring, closure and version inventory. Never force drains that would unexpectedly destroy local data. Test recovery in an isolated environment.

References: [Kubernetes releases](https://kubernetes.io/releases/), [kubeadm upgrade](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/), [HA topology](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/).

## Recovery independence
Maintain installation artifacts, source, inventory, PKI and recovery credentials, etcd snapshots, workload data, backup access and runbooks outside the managed cluster. Replication and snapshots alone are not off-site backup. Validate restoration when EPOS, Kubernetes and in-cluster GitOps are unavailable.

## Change record template
- ID, scope, current/target versions, owner, window, approval
- Risks, impact, dependencies, preflight and go/no-go criteria
- Backup/recovery evidence and recovery plan
- Implementation steps and stop conditions
- Acceptance tests, observed downtime, evidence and closure

Next action: K00 discovery only. No operational changes are authorized by this document.
