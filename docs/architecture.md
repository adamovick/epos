# EPOS architecture — evolutionary target

EPOS is an operations control plane, not a dependency of the systems it manages. Managed systems must remain operational if EPOS is unavailable. Kubernetes is an independently managed runtime, not an EPOS-owned bootstrap dependency.

```mermaid
flowchart TD
  B[Independent bootstrap and recovery] --> K[Enterprise Kubernetes platform]
  K --> E[EPOS runtime and automation control plane]
  E --> M[Managed Windows Linux cloud and virtualization systems]
  B --> O[Independent backup and recovery storage]
  K --> O
  E --> O
```

## Boundaries
- Independent infrastructure: hypervisor/cloud, OS images, network/DNS, API endpoint, installation tooling, Git copies, recovery credentials and backups.
- Kubernetes: HA control plane, worker lifecycle, CNI, CSI, policy, monitoring, GitOps and recovery.
- EPOS: scoped inventory, approved execution, patch, compliance, protection reporting and self-service.
- Managed estate: existing systems and workloads; no unnecessary runtime dependence on EPOS.

Bootstrap tooling, required artifacts, credentials and recovery instructions must remain available outside the cluster. Restore drills must prove recovery without EPOS or a functioning GitOps controller. Avoid storing the only backup of a cluster on that same cluster or its storage failure domain.

Linux distribution selection is workload-driven, not certification-driven. RHEL-compatible distributions, Ubuntu/Debian and immutable Kubernetes OS candidates may be evaluated.

All architecture is target state, not a deployment claim. See [decision records](adr/README.md).
