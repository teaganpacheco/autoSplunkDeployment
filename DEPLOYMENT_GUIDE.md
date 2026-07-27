# Deployment Guide

## Purpose and Status

This guide documents the deployment sequence represented by the `autoSplunkDeployment` repository.

The project is a **lab and portfolio implementation**. It is intended to demonstrate distributed Splunk architecture, GCP provisioning, Ansible automation, Linux administration, and implementation methodology. It should be reviewed and hardened before deployment in any production, customer, or Internet-accessible environment.

## Architecture Summary

The lab provisions:

- One Ansible control node
- One consolidated Splunk management node
- Three Splunk indexer cluster members
- Three Splunk search head cluster members
- Three Splunk Universal Forwarders

The management node combines several functions to reduce lab cost:

- Cluster Manager
- License Manager
- Deployment Server
- Search Head Deployer
- Monitoring Console

This consolidation is an educational compromise and should not be presented as a universal production best practice.

## 1. Security Preparation

Complete these actions before running a deployment.

### 1.1 Remove committed credentials

Do not use a repository-tracked `user-seed.conf`, plaintext operating-system password, GCP service-account file, Splunk license, private key, or authentication token.

Use a local or generated secret source instead:

```yaml
# Example variable names only
splunk_admin_username: "{{ vault_splunk_admin_username }}"
splunk_admin_password: "{{ vault_splunk_admin_password }}"
splunk_os_user: splunk
```

Create encrypted values with Ansible Vault:

```bash
ansible-vault encrypt_string --ask-vault-pass \
  'REPLACE_WITH_GENERATED_SECRET' \
  --name 'vault_splunk_admin_password'
```

### 1.2 Add repository exclusions

At minimum, add the following entries to `.gitignore`:

```gitignore
# Credentials and private deployment material
files/*.json
files/*.License
files/*.lic
files/user-seed.conf
*.pem
*.key
*.p12
*.pfx
vault-password*
.env
.env.*

# Generated inventory and temporary files
inventory/*tmp*
inventory/*new-*
scripts/**/test.conf

# Generated packages
splunkapps/*.tgz

# Ansible and Python
*.retry
__pycache__/
*.pyc
.venv/
venv/
```

Commit a sanitized template such as `files/user-seed.conf.example`, but never commit the generated credential file.

### 1.3 Restrict network exposure

Do not create broad Internet ingress rules for Splunk management or receiving ports.

Restrict access to approved administration and data-source networks for:

| Port | Typical purpose |
|---:|---|
| 8000 | Splunk Web |
| 8089 | Splunk management API |
| 9997 | Splunk-to-Splunk receiving |
| 9887 | Indexer replication |
| 8088 | HTTP Event Collector, when used |

Prefer private IP connectivity, VPN, IAP, or a bastion host. Enable TLS and certificate validation for production-oriented testing.

## 2. Prerequisites

### Workstation or Control Node

- Linux control host
- Git
- Python 3
- Ansible
- `google.cloud` Ansible collection
- `google-auth`
- `yamllint`
- Access to a GCP project
- A Splunk Enterprise download entitlement
- A valid Splunk license when required

Example installation on Ubuntu:

```bash
sudo apt update
sudo apt install -y git python3 python3-venv openssh-client yamllint

python3 -m venv ~/.venvs/autosplunk
source ~/.venvs/autosplunk/bin/activate

python -m pip install --upgrade pip
python -m pip install ansible google-auth
ansible-galaxy collection install google.cloud
```

Avoid using `sudo pip` for project dependencies.

### GCP

Create or select a GCP project and configure:

- Billing
- Compute Engine API
- A dedicated automation service account
- Least-privilege IAM permissions required by the playbooks
- A VPC and subnet
- Restricted firewall rules
- A secure method to provide the service-account credential

The legacy lab playbooks expect a service-account JSON file at:

```text
files/mygcpaccount.json
```

Keep that file local and ignored by Git. A modernization should replace the static file with workload identity or a controlled secret-delivery method.

## 3. Clone and Prepare the Repository

```bash
git clone https://github.com/teaganpacheco/autoSplunkDeployment.git
cd autoSplunkDeployment
```

Create a working branch before refactoring or deploying:

```bash
git switch -c portfolio-modernization
```

Confirm that no sensitive files are tracked:

```bash
git status
git ls-files | grep -Ei 'json|license|user-seed|pem|key|p12|pfx'
```

## 4. Configure Deployment Variables

The current playbooks contain static values. Review every file under:

```text
gcp/dev/
splunk/dev/
inventory/
scripts/
splunkapps/
```

At minimum, parameterize or replace:

- GCP project ID
- Region and zone
- Network and subnet
- Machine types
- Disk sizes
- Instance names
- SSH public key
- Splunk version
- Splunk build hash and package URL
- Splunk administrator username
- Splunk administrator password
- Cluster secret
- Search head cluster secret
- License Manager URI
- Cluster Manager URI
- Deployment Server URI
- Search factor
- Replication factor
- Forwarding destinations

A preferred structure is:

```text
group_vars/
├── all/
│   ├── vars.yml
│   └── vault.yml
├── management.yml
├── indexers.yml
├── search_heads.yml
└── forwarders.yml
```

## 5. Validate Ansible Configuration

```bash
ansible --version
ansible-galaxy collection list
ansible-config dump --only-changed
yamllint .
```

Run syntax checks before provisioning:

```bash
ansible-playbook --syntax-check gcp/dev/splk-mgmt.yml
ansible-playbook --syntax-check gcp/dev/splk-idxcluster.yml
ansible-playbook --syntax-check gcp/dev/splk-shcluster.yml
ansible-playbook --syntax-check gcp/dev/splk-ufwdr.yml
```

## 6. Provision the Management Node

```bash
ansible-playbook gcp/dev/splk-mgmt.yml
```

Refresh the GCP dynamic inventory:

```bash
ansible-inventory -i inventory/mygcp.gcp.yml --graph
```

Add or map the management host to the inventory group expected by the configuration playbooks.

Validate connectivity:

```bash
ansible management_combo -m ping
ansible management_combo -m setup -a 'filter=ansible_distribution*'
```

## 7. Package Splunk Configuration Apps

The legacy implementation deploys compressed Splunk apps.

From the repository root:

```bash
cd splunkapps

for directory in */; do
  app="${directory%/}"
  tar -czf "${app}.tgz" "${app}"
done

cd ..
```

A future refactor should deploy application directories directly with Ansible modules or build versioned release artifacts through CI.

## 8. Configure the Management Tier

```bash
ansible-playbook splunk/dev/base-mgmt.yml
```

The management playbook installs Splunk Enterprise and stages apps for the management node, deployment server, indexer cluster, and search head cluster.

Run the supporting management preparation scripts only after reviewing them for environment-specific substitutions:

```bash
chmod -R u+x scripts/
scripts/mgmt_scripts/clusteringSetup.sh
```

Copy and execute the management update script as required by the current implementation:

```bash
ansible management_combo -m copy -a \
  "src=scripts/mgmt_scripts/mgmtSplkAppUpdate.sh \
   dest=/opt/splunk/etc/mgmtSplkAppUpdate.sh \
   mode=0750"

ansible management_combo -b -m shell -a \
  "/opt/splunk/etc/mgmtSplkAppUpdate.sh"
```

Restart Splunk through an idempotent handler in the modernized implementation. The legacy workflow uses direct CLI restarts.

## 9. Provision and Configure the Indexer Cluster

Provision the indexers:

```bash
ansible-playbook gcp/dev/splk-idxcluster.yml
```

Refresh inventory and validate access:

```bash
ansible-inventory -i inventory/mygcp.gcp.yml --graph
ansible idx_cluster_members -m ping
```

Install and configure Splunk Enterprise:

```bash
ansible-playbook splunk/dev/base-idx-cluster.yml
```

Apply the cluster bundle from the management node using securely supplied credentials:

```bash
/opt/splunk/bin/splunk apply cluster-bundle \
  --answer-yes \
  -auth "${SPLUNK_ADMIN_USER}:${SPLUNK_ADMIN_PASSWORD}"
```

Do not place the password directly in shell history or in a committed script.

## 10. Provision and Configure the Search Head Cluster

Provision the search heads:

```bash
ansible-playbook gcp/dev/splk-shcluster.yml
```

Refresh inventory and validate access:

```bash
ansible-inventory -i inventory/mygcp.gcp.yml --graph
ansible sh_cluster_members -m ping
```

Prepare the search head host list with the repository's supporting script after reviewing its assumptions:

```bash
scripts/mgmt_scripts/shCaptianList.sh
```

The filename is retained from the legacy implementation. Rename it to `shCaptainList.sh` during modernization.

Install and configure Splunk Enterprise:

```bash
ansible-playbook splunk/dev/base-sh-cluster.yml
```

Run the search head cluster initialization script:

```bash
ansible sh_cluster_members -m copy -a \
  "src=scripts/mgmt_scripts/shClusterInit.sh \
   dest=/opt/splunk/etc/shClusterInit.sh \
   mode=0750"

ansible sh_cluster_members -b -m shell -a \
  "/opt/splunk/etc/shClusterInit.sh"
```

Bootstrap the captain:

```bash
ansible-playbook splunk/dev/sh-cluster-captain.yml
```

Deploy the search head cluster bundle from the Deployer:

```bash
/opt/splunk/bin/splunk apply shcluster-bundle \
  --answer-yes \
  -target "https://${SEARCH_HEAD_MEMBER}:8089" \
  -auth "${SPLUNK_ADMIN_USER}:${SPLUNK_ADMIN_PASSWORD}"
```

## 11. Provision and Configure Universal Forwarders

Provision the Linux forwarder hosts:

```bash
ansible-playbook gcp/dev/splk-ufwdr.yml
```

Refresh inventory and validate access:

```bash
ansible-inventory -i inventory/mygcp.gcp.yml --graph
ansible uforwarders -m ping
```

Update the deployment-client app for the current management hostname:

```bash
scripts/mgmt_scripts/deploymentClientUpdate.sh
```

Install and configure the Universal Forwarders:

```bash
ansible-playbook splunk/dev/base-ufwdr.yml
```

## 12. Validation

### Management Node

Confirm that Splunk is running:

```bash
sudo -u splunk /opt/splunk/bin/splunk status
```

Confirm the expected management applications are present:

```bash
find /opt/splunk/etc/apps -maxdepth 2 -type f \
  \( -name server.conf -o -name outputs.conf -o -name serverclass.conf \) \
  -print
```

### Indexer Cluster

From the Cluster Manager:

```bash
/opt/splunk/bin/splunk show cluster-status \
  -auth "${SPLUNK_ADMIN_USER}:${SPLUNK_ADMIN_PASSWORD}"
```

Validate:

- Three peers are registered.
- All peers are up.
- Replication and search factors are met.
- No fix-up activity remains after stabilization.
- Bundle status is current.

### Search Head Cluster

From a search head or the Deployer, as appropriate:

```bash
/opt/splunk/bin/splunk show shcluster-status \
  -auth "${SPLUNK_ADMIN_USER}:${SPLUNK_ADMIN_PASSWORD}"
```

Validate:

- Three members are registered.
- A captain is elected.
- Members report an up state.
- Configuration generation is consistent.
- Distributed search is functional.

### Deployment Server and Forwarders

From the Deployment Server:

```bash
/opt/splunk/bin/splunk list deploy-clients \
  -auth "${SPLUNK_ADMIN_USER}:${SPLUNK_ADMIN_PASSWORD}"
```

Validate that all forwarders are connected and have received the expected applications.

### Data Flow

Run a search from a search head:

```spl
index=* earliest=-15m
| stats count latest(_time) AS latest_event BY host source sourcetype
| convert ctime(latest_event)
| sort host source
```

Confirm that the expected Linux hosts are reporting recent data.

## 13. Troubleshooting

### Ansible cannot reach a host

```bash
ansible-inventory --graph
ansible <group_name> -m ping -vvv
```

Check:

- Inventory group names
- SSH username
- SSH key path and permissions
- GCP firewall rules
- Host routing and external/private address selection

### Splunk will not start

```bash
sudo -u splunk /opt/splunk/bin/splunk status
tail -n 100 /opt/splunk/var/log/splunk/splunkd.log
```

Check:

- File ownership under `/opt/splunk`
- Unsupported operating-system or Splunk combination
- Invalid configuration syntax
- Port conflicts
- License configuration
- Disk space

### Cluster members do not join

Check:

- Cluster Manager URI
- Management port 8089
- Cluster secret consistency
- TLS configuration
- DNS and hostname resolution
- Search factor and replication factor relative to peer count

### Search head cluster bootstrap fails

Check:

- Search head cluster secret consistency
- Deployer URI
- Replication port
- Member hostnames
- Time synchronization
- Existing or partially initialized cluster state

## 14. Teardown

The legacy repository does not provide a complete automated destroy workflow.

Delete lab resources intentionally and verify that the following are removed:

- Compute Engine instances
- Persistent disks
- Static external IP addresses
- Firewall rules created for the lab
- Service-account keys no longer required
- Temporary license and credential files
- Local inventory artifacts

A production-quality modernization should add idempotent `state: absent` playbooks or a Terraform-based infrastructure lifecycle.

## 15. Production-Hardening Checklist

Before adapting the project for a customer environment:

- [ ] Complete formal requirements discovery and sizing.
- [ ] Use supported Splunk and operating-system versions.
- [ ] Separate management roles based on scale and availability requirements.
- [ ] Define search factor, replication factor, and site topology.
- [ ] Establish backup, disaster recovery, and recovery objectives.
- [ ] Use private networking and controlled administrative access.
- [ ] Implement enterprise certificates and certificate validation.
- [ ] Store secrets in an approved vault or secret manager.
- [ ] Use least-privilege service accounts and role separation.
- [ ] Replace direct shell commands with idempotent Ansible modules or handlers.
- [ ] Add automated configuration validation and acceptance testing.
- [ ] Add monitoring, alerting, capacity management, and operational runbooks.
- [ ] Complete security review, implementation review, and customer knowledge transfer.
