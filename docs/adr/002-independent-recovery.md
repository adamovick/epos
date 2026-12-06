# ADR-002 — Independent bootstrap and recovery
Status: proposed.

Decision: EPOS is not required to bootstrap, upgrade, troubleshoot or restore its Kubernetes runtime. Managed workloads must not depend unnecessarily on EPOS availability. Store recovery materials and backup copies outside the relevant failure domain; maintain independently accessible tooling and credentials.
Alternatives: self-host all tooling and recovery data in the managed cluster (rejected due to circular dependency).
Acceptance: demonstrate isolated recovery with EPOS and the original cluster unavailable; measure RPO/RTO and document evidence.
