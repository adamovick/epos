# Technology radar

This is a project decision framework, not a market-share ranking or a claim that all products are deployed.

Score each candidate 1–5 with dated evidence for:
1. Enterprise adoption and relevance.
2. Career value.
3. Community and ecosystem maturity.
4. Future potential (explicitly uncertain).
5. Transferable engineering knowledge.

Equal weighting is the initial convention. Mandatory gates override any score: supported versions, security, compatibility, license, operating cost, recovery, team skills, maintainability and actual need. Compare alternatives and document the decision in an ADR. Reassess at implementation time.

| Area | Initial candidate | Explore later |
|---|---|---|
| Linux | RHEL-compatible, Ubuntu LTS, Debian | Talos, bootc, Fedora CoreOS |
| Automation | Ansible, Semaphore, Git | AWX, event-driven automation |
| IaC / images | Terraform or OpenTofu, Packer, cloud-init | Cluster API, Crossplane |
| Kubernetes | kubeadm, containerd, Helm, Argo CD | Talos, managed Kubernetes, OpenShift |
| Network | Existing supported CNI; evaluate Cilium, Gateway API, MetalLB | Hubble, BGP, eBPF |
| Storage | Existing storage; evaluate supported CSI and Rook/Ceph | External Ceph, alternative CSI |
| Data | PostgreSQL | CloudNativePG, MongoDB, Kafka |
| Observability | Prometheus, Grafana, Alertmanager | Loki, OpenTelemetry, Tempo |
| Recovery | etcd snapshots, Velero, application-native backups, independent object storage | Additional enterprise backup integrations |
| Security | RBAC, cert-manager, least privilege | Kyverno, OpenBao/Vault, Trivy, Cosign |
| Portal | Existing automation UI and APIs | Backstage, FastAPI |

Do not install competing products merely to collect technologies. Validate a minimal stack before expansion. A popular product is not automatically a suitable product.
