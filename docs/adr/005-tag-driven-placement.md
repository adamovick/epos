# ADR-005 — Tag-driven placement and reconciliation
Status: proposed; no implementation or production validation claimed.

## Decision
Use vSphere tags as declarative metadata, analogous to Kubernetes labels/selectors. Separate application identity from placement intent. CORE 04 discovers and validates metadata, CORE 05 detects drift, CORE 06 owns approved DRS rule reconciliation, CORE 10 governs approvals and audit.

Synthetic example: Application=CRM, Role=Database, HAGroup=CRM-SQL-AG, Environment=Lab. SQL Always On peers may be identified through authorized read-only SQL/WSFC inventory and corroborated with tags; names or application tags alone are insufficient evidence. Application replicas require explicit HA-group membership. Never infer affinity solely from a shared application tag.

```yaml
policies:
  - name: crm-sql-separation
    selector:
      Application: CRM
      Role: Database
      HAGroup: CRM-SQL-AG
      Environment: Lab
    placement: vm-vm-anti-affinity
    enforcement: advisory
    minimumMembers: 2
```

## Reconciliation
Discover vCenter clusters, hosts, DRS capability, existing rules, tags and workload dependencies. Validate category cardinality, VM identity, cluster locality, available hosts, capacity, maintenance state and conflicting rules. Produce an explainable desired/current diff; default to report-only. Require explicit approval before create/update/delete and distinguish managed rules from existing manually owned rules. Use stable IDs, idempotent operations, audit history, bounded retries and post-change checks. Never delete unrelated rules or initiate migration automatically. Confirm actual DRS behavior and applicable licensing/version constraints in the target environment.

VM-VM anti-affinity separates HA peers; VM-VM affinity co-locates only explicitly justified workloads. VM-host rules model host groups and licensing/failure-domain constraints separately. Strict constraints can prevent placement or recovery; prefer advisory policies initially and test enforcement semantics in the actual vSphere version. Physical host separation does not itself ensure separate storage/site failure domains.

## Acceptance
Test synthetic inventories, missing/ambiguous tags, cross-cluster members, insufficient hosts, conflicting/manual rules, maintenance, repeated runs, membership changes and rollback of EPOS-owned rule changes. Verify no write on dry-run, no duplicate rules and no unauthorized migrations. Test HA/DRS outcomes under controlled lab failure before considering production approval.

## Implementation candidates
PowerCLI or vSphere APIs, Ansible integration where suitable, Git-versioned policy schema and CI tests. Select after capability assessment.
