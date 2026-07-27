# Automated Distributed Splunk Enterprise Lab on Google Cloud

A portfolio implementation of a distributed Splunk Enterprise environment provisioned in Google Cloud Platform (GCP) and configured with Ansible and Bash.

> **Project purpose:** Demonstrate how infrastructure, Splunk platform configuration, clustering, application deployment, and implementation documentation can be translated into a repeatable Professional Services delivery workflow.

## Executive Summary

This project models the deployment of a multi-tier Splunk Enterprise environment in GCP. It provisions Linux virtual machines for Splunk platform roles, installs Splunk Enterprise or the Universal Forwarder, deploys configuration apps, initializes clustering, and connects forwarders to the deployment tier.

The repository is an **educational lab and portfolio project**, not a production-ready reference architecture. It intentionally exposes implementation decisions, technical debt, and modernization opportunities so the project can demonstrate both hands-on engineering and architectural judgment.

## What This Project Demonstrates

- **Splunk distributed architecture:** Search head clustering, indexer clustering, deployment server administration, licensing, monitoring, and forwarder management.
- **Infrastructure as Code:** Repeatable GCP provisioning with Ansible and the `google.cloud` collection.
- **Configuration management:** Automated installation, application packaging, file deployment, permissions, service initialization, and Splunk restarts.
- **Cluster orchestration:** Indexer cluster configuration, search head cluster initialization, captain bootstrap, and configuration-bundle deployment.
- **Linux administration:** User management, SSH access, filesystem permissions, package installation, and service configuration.
- **Security engineering:** Credential-management requirements, TLS enablement, network-port planning, least-privilege considerations, and production-hardening recommendations.
- **Consulting methodology:** Architecture assumptions, documented tradeoffs, deployment sequencing, validation criteria, operational handoff, and a modernization roadmap.

## Target Lab Architecture

```mermaid
flowchart TB
    A[Ansible Control Node] -->|Provision and configure| GCP[Google Cloud Platform]

    GCP --> M[Management Node]
    GCP --> I1[Indexer 1]
    GCP --> I2[Indexer 2]
    GCP --> I3[Indexer 3]
    GCP --> S1[Search Head 1]
    GCP --> S2[Search Head 2]
    GCP --> S3[Search Head 3]
    GCP --> U1[Universal Forwarder 1]
    GCP --> U2[Universal Forwarder 2]
    GCP --> U3[Universal Forwarder 3]

    M -->|Cluster management and bundles| I1
    M -->|Cluster management and bundles| I2
    M -->|Cluster management and bundles| I3

    M -->|Deployer configuration| S1
    M -->|Deployer configuration| S2
    M -->|Deployer configuration| S3

    U1 -->|TCP 9997| I1
    U2 -->|TCP 9997| I2
    U3 -->|TCP 9997| I3

    S1 -->|Distributed search| I1
    S2 -->|Distributed search| I2
    S3 -->|Distributed search| I3
```

### Lab Components

| Component | Quantity | Purpose |
|---|---:|---|
| Ansible control node | 1 | Runs infrastructure and Splunk configuration playbooks |
| Management node | 1 | Consolidates Cluster Manager, License Manager, Deployment Server, Search Head Deployer, and Monitoring Console functions |
| Indexer cluster members | 3 | Receive, index, replicate, and serve searchable data |
| Search head cluster members | 3 | Provide a clustered search and dashboard tier |
| Universal Forwarders | 3 | Generate and forward Linux operating-system data |

> The management functions are consolidated to control lab cost. A production design should evaluate dedicated management-tier systems, redundancy requirements, failure domains, workload isolation, and Splunk-supported sizing guidance.

## Implementation Lifecycle

1. **Define architecture assumptions** and required Splunk roles.
2. **Provision GCP infrastructure** with Ansible.
3. **Configure Linux hosts** and install Splunk software.
4. **Deploy Splunk configuration apps** to the correct management paths.
5. **Initialize the indexer and search head clusters.**
6. **Enroll Universal Forwarders** through the deployment server.
7. **Validate cluster health, data flow, licensing, and search availability.**
8. **Document limitations and production-hardening actions.**

## Repository Structure

```text
autoSplunkDeployment/
├── files/                  # Local-only deployment artifacts and templates
├── gcp/dev/                # GCP infrastructure provisioning playbooks
├── inventory/              # Static and dynamic Ansible inventory
├── scripts/                # Supporting shell automation
│   └── mgmt_scripts/       # Cluster and management-tier orchestration
├── splunk/dev/             # Splunk installation and configuration playbooks
├── splunkapps/             # Splunk configuration apps deployed by tier
├── ansible.cfg             # Ansible project configuration
└── docs/
    └── DEPLOYMENT_GUIDE.md # Guided lab deployment procedure
```

## Deployment Overview

The current implementation separates infrastructure provisioning from Splunk configuration:

```text
Provision management node
        ↓
Configure management services and deployment apps
        ↓
Provision and configure indexer cluster
        ↓
Provision and configure search head cluster
        ↓
Bootstrap search head cluster captain
        ↓
Provision and configure Universal Forwarders
        ↓
Validate clustering, forwarding, licensing, and search
```

See [`docs/DEPLOYMENT_GUIDE.md`](docs/DEPLOYMENT_GUIDE.md) for prerequisites, configuration inputs, deployment sequencing, validation checks, and security requirements.

## Security Notice

Do not store real credentials, private keys, GCP service-account JSON files, Splunk license files, tokens, or deployment secrets in this repository.

A hardened implementation should:

- Store sensitive Ansible variables in **Ansible Vault** or an external secrets manager.
- Generate or inject the Splunk administrator credential during deployment.
- Use SSH keys instead of reusable operating-system passwords.
- Restrict GCP firewall rules to trusted source CIDRs.
- Prefer private IP connectivity, Identity-Aware Proxy, VPN, or a controlled bastion host.
- Use TLS for Splunk Web, management traffic, and data forwarding where appropriate.
- Apply least-privilege IAM roles to the automation service account.
- Rotate any credential that has ever been committed to Git history.

## Current Lab Constraints

The repository began as a hands-on learning implementation and currently contains several deliberate or legacy constraints:

- Multiple Splunk management roles are consolidated onto one VM.
- Splunk and Ubuntu versions are pinned in individual playbooks.
- Several hostnames, paths, project values, and instance counts are static.
- Some orchestration is performed by Bash scripts rather than idempotent Ansible roles.
- Infrastructure is assigned external addresses for lab accessibility.
- Deployment validation and teardown are not yet fully automated.

These limitations are documented rather than hidden because identifying and remediating them is part of the engineering and consulting value of the project.

## Modernization Roadmap

- [ ] Preserve the original implementation in a `legacy-v1` branch.
- [ ] Parameterize Splunk version, build hash, package URL, region, zone, machine type, disk size, and cluster size.
- [ ] Refactor playbooks into reusable Ansible roles with `group_vars` and environment-specific inventories.
- [ ] Remove all plaintext credentials and integrate Ansible Vault or GCP Secret Manager.
- [ ] Replace public administration paths with private networking and controlled administrative access.
- [ ] Update the Linux baseline and validate against a supported Splunk Enterprise release.
- [ ] Replace legacy terminology and paths where required by the selected Splunk version.
- [ ] Add `ansible-lint`, `yamllint`, secret scanning, and syntax checks through GitHub Actions.
- [ ] Add automated acceptance tests for indexer clustering, search head clustering, deployment-client enrollment, licensing, and data ingestion.
- [ ] Add an idempotent teardown workflow for GCP resources.
- [ ] Add screenshots or sanitized validation output from the Monitoring Console and cluster-status commands.
- [ ] Document sizing assumptions, recovery objectives, security controls, and production alternatives.

## Suggested Acceptance Criteria

A successful lab deployment should meet the following conditions:

- All expected GCP instances are running and reachable through the approved administration path.
- All indexer peers are registered and the indexer cluster reports a healthy state.
- Search factor and replication factor requirements are met.
- All search head members are registered and a captain is elected.
- Search heads can execute distributed searches against the indexer cluster.
- Universal Forwarders are visible to the deployment server.
- Forwarded Linux events are searchable in the expected index.
- License configuration is valid for the lab.
- Splunk Web and the management API are accessible only through approved network paths.
- No credentials or private deployment artifacts are tracked by Git.

## Professional Relevance

This project is designed to demonstrate the delivery activities expected of a Splunk-focused cybersecurity consultant:

- Translate requirements into a deployable architecture.
- Explain architectural tradeoffs to technical and nontechnical stakeholders.
- Implement distributed Splunk Enterprise components.
- Automate repeatable platform tasks.
- Validate platform health and data flow.
- Identify security and operational risks.
- Produce implementation and knowledge-transfer documentation.
- Recommend a practical path from proof of concept to production.

## About the Author

**Teagan Pacheco** is a cybersecurity engineer specializing in Splunk Enterprise administration, distributed architecture, data onboarding, platform troubleshooting, security monitoring, and automation. He is currently preparing for the **Splunk Core Certified Consultant** certification and pursuing Professional Services Consultant opportunities focused on Splunk and cybersecurity engineering.

## Disclaimer

This repository is an independent educational project and is not an official Splunk, Cisco, or Google product. Splunk, Splunk Enterprise, and related marks are the property of their respective owners. Review current vendor documentation, licensing terms, and support requirements before adapting this project for another environment.
