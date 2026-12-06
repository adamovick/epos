<p align="center">
  <img src="assets/branding/epos-banner.svg"
       alt="EPOS - Enterprise Platform Operations System"
       width="100%">
</p>

# EPOS — Enterprise Platform Operations System

> Discover. Automate. Protect. Optimize.

**Status:** Early development | **Target milestone:** v0.1.0

EPOS is a modular infrastructure operations platform designed to unify controlled automation, lifecycle management, compliance and operational governance across heterogeneous enterprise environments.

## Motivation
Enterprise infrastructure often spans disconnected operating systems, virtualization platforms, backup systems and monitoring tools. EPOS aims to provide a consistent, auditable execution model without replacing those systems.

## Architecture (target state)
```mermaid
flowchart TD
    G[Git: versioned policies and playbooks] --> C[CI: validation and review]
    C --> S[Semaphore / Ansible execution]
    I[Inventory and approved scope] --> S
    A[Approval and maintenance policy] --> S
    S --> W[Windows / WinRM]
    S --> L[Linux / SSH]
    S --> V[Infrastructure API adapters]
    S --> R[Run records and evidence]
    R --> P[Reporting and audit]
```
The proposed foundation uses Kubernetes-hosted Semaphore, Ansible, PostgreSQL and a separate artifact store. Git, approval gates, secret management and reporting integrations are target capabilities, not claims of completed implementation.

## Engineering principles
- Safety first: explicit scope, approvals and maintenance windows.
- Least privilege, secure credentials and environment separation.
- Versioned desired state and reproducible execution.
- Read-only discovery before remediation.
- Evidence-driven changes and independent post-change validation.
- Modular adapters and incremental delivery.
- No automatic reboot without an explicitly approved reboot workflow.

## Evolutionary engineering

EPOS preserves its operational COREs while recurring learning tracks deepen Linux, automation, IaC, Kubernetes, reliability and security. Technology choices are workload-driven and distribution-agnostic.

The Kubernetes platform must be independently bootstrappable, maintainable and recoverable without EPOS. Managed systems must continue operating when EPOS is unavailable.

See the [evolutionary roadmap](docs/roadmap.md), [technology radar](docs/technology-radar.md), [independent Kubernetes lifecycle plan](docs/kubernetes-platform.md), [architecture](docs/architecture.md) and [ADRs](docs/adr/README.md).

## CORE roadmap

| CORE | Scope | Status |
|---|---|---|
| 00 | Foundation | Design |
| 01 | Patch Management | External pilot experience; public implementation pending |
| 02 | Observability | Planned |
| 03 | Protection and RPO assurance | Planned |
| 04 | Discovery and Tags | Planned |
| 05 | VM Configuration Compliance | Planned |
| 06 | Farm Orchestration | Planned |
| 07 | Resource Optimization | Planned |
| 08 | Storage Intelligence | Planned |
| 09 | AI-assisted Operations | Planned |
| 10 | Governance | Planned; foundational controls start in CORE 00 |

## First milestone: v0.1.0
CORE 00 + CORE 01: Windows patch management MVP.

Target workflow: inventory validation → scan → approved update selection → approval → installation without automatic reboot → re-scan → controlled reboot workflow → health validation → evidence.

Initial tests must use disposable lab systems. Critical databases, Exchange, HA clusters and vendor appliances are excluded from the initial scope. Backup evidence and recovery readiness must be checked before any approved production execution.

## Getting started
This repository is a design scaffold, not a deployable platform yet. See [roadmap](docs/roadmap.md), [architecture](docs/architecture.md) and [development workflow](CONTRIBUTING.md).

## Security and data handling
Only synthetic lab data and independently developed or explicitly authorized code belong in this repository. Never publish employer credentials, internal addresses, inventory, policies or operational logs. See [SECURITY.md](SECURITY.md).

## License
License selection is pending. No open-source license is granted at this stage.
