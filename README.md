Evertrust Stream
================

Requirements
------------
To use this role, provision **EL9** VMs (RHEL, Rocky Linux or AlmaLinux) meeting the requirements from the official Evertrust documentation.
A root access to these VMs is mandatory, as per a normal RPM install of Stream. You will have to configure your Ansible playbook to use these accounts while playing the role.

**IMPORTANT:** A running instance of MongoDB is also necessary. MongoDB should be accessible from all Stream nodes.

### Ansible Prerequisites

It is necessary to:

1. **Install the ansible.posix collection:**
   ```bash
   ansible-galaxy collection install ansible.posix
   ```

2. **Configure SSH access:** Set up SSH key-based authentication from your control machine to all target nodes:
   ```bash
   # Generate SSH key if needed
   ssh-keygen -t rsa -b 4096

   # Copy to each target node
   ssh-copy-id root@stream-node1-ip
   ssh-copy-id root@stream-node2-ip
   ```

3. **Dynamic Inventory:** The role includes a dynamic inventory script at `tests/inventory.py` that automatically generates the Ansible inventory from your `mandatory_vars.yml` configuration. The script sets appropriate connection parameters and maps hostnames to IP addresses, eliminating manual inventory management.

4. **Licence File Setup**
Before deployment, you must provide a valid Stream licence file. Create the required directories and place your licence file:
```bash
# For Molecule testing
mkdir -p molecule/default/files
cp /path/to/your/stream.lic molecule/default/files/stream.lic

# For VM deployment
mkdir -p tests/files
cp /path/to/your/stream.lic tests/files/stream.lic
```

Note: The files/ directories are not included in the repository and must be created before running the role.

### Firewall Configuration

**IMPORTANT:** This role automatically configures firewalld with the necessary ports. The following ports are opened:

| Port/Service | Purpose | When Opened |
|--------------|---------|-------------|
| **22 (SSH)** | Remote administration | Always |
| **80** | HTTP publication endpoints (CRL, KRL, AIA, OCSP, TSA) | Always |
| **443** | HTTPS web access | Always |
| **7626** | Akka Management (cluster discovery) | HA only; restricted to cluster IPs/CIDRs |
| **17355** | Akka Artery (cluster communication) | HA only; restricted to cluster IPs/CIDRs |

**Note:** Port 9000 (Stream application) is bound to `127.0.0.1` only and is NOT exposed externally. Nginx acts as a reverse proxy on port 443.

**Note on Akka/Pekko:** Stream internally uses Pekko (the successor to Akka), but configuration variables maintain the `AKKA_*` naming convention for backwards compatibility with older Stream versions. The functionality and port numbers remain the same.

**For MongoDB:** If managing the MongoDB VM separately, ensure port 27017 is open only to Stream node IPs for security.

## Role Variables

The following table regroups the data that you have to provide the Ansible role with for the deployment and configuration to work properly.

**IMPORTANT:** Mandatory secrets must be provided before deployment unless `stream_generate_missing_secrets: true` is explicitly set for an initial deployment. Other variables have working defaults and can be overridden in the inventory.

The supplied `stream.env.example` can be copied to an ignored `stream.env` file and exported before deployment. Secrets may instead be supplied through an Ansible Vault, inventory variables or extra-vars.

| Key | Value Type |
|-----|------------|
| `stream_play_http_secret_key` | Required unless generation is explicitly enabled. Recommended: 128 random hexadecimal characters. |
| `stream_default_ssv_key` | Required unless generation is explicitly enabled. Recommended: 128 random hexadecimal characters. |
| `stream_event_seal_secret` | Required unless generation is explicitly enabled. Recommended: 128 random hexadecimal characters. |
| `stream_generate_missing_secrets` | Generate missing application secrets once (default: `false`); persist them root-only and reuse them on later runs. |
| `stream_version` | Stream version (default `2.1.10`, override via the `STREAM_VERSION` environment variable) |
| `stream_pkg_uri` / `stream_pkg_checksum` | Stream RPM URL and SHA-256. Override the version, URI and checksum together. |
| `stream_repository_username` | Username to authenticate to the Evertrust repository |
| `stream_repository_password` | Password to authenticate to the Evertrust repository |
| `stream_tinkey_version` | Tinkey version (e.g., `1.12.0.1`) |
| `stream_tinkey_pkg_uri` / `stream_tinkey_pkg_checksum` | Tinkey RPM URL and SHA-256. Override them together with its version. |
| `stream_licence_src_path` | Path to your Stream license on your control machine |
| `stream_mongodb_username` | MongoDB user pre-created on your MongoDB instance |
| `stream_mongodb_password` | Password of the MongoDB user |
| `stream_mongodb_uri` | MongoDB connection string (auto-built from username/password/hostname) |
| `stream_mongodb_shell_package_uri` | URL where you store the Mongosh RPM (check architecture: x86_64 or aarch64) |
| `stream_mongodb_hostname` | Hostname of your MongoDB instance |
| `stream_mongodb_ip` | IP address of your MongoDB instance |
| `stream_nodes` | List of Stream nodes with hostname and IP (see below) |
| `stream_akka_discovery_port` | Port for Akka cluster discovery (default: 7626) |
| `stream_akka_artery_port` | Port for Akka cluster communication (default: 17355) |
| `stream_internal_api_port` | Port for internal API (default: 9000) |
| `stream_configure_firewall` | Set to `false` to skip firewall configuration (default: `true`) |
| `stream_firewall_cluster_sources` | Explicit HA node IPs/CIDRs; facts are used when empty. Required if facts cannot provide routable addresses. |
| `stream_extra_allowed_hosts` | Additional hosts allowed in Play filter, e.g. load balancer hostname (default: `[]`) |

### Tinkey / KMS Variables

| Key | Value Type |
|-----|------------|
| `stream_tink_master_key_uri` | KMS key URI (e.g. `gcp-kms://...` or `aws-kms://...`). Leave empty for soft mode (plaintext keyset). |
| `stream_tink_credentials_src_path` | Path to the KMS credentials file on the Ansible controller. Leave empty for soft mode or HSM. |
| `stream_tink_credentials_path` | Destination path of the KMS credentials file on the VM (default: `/opt/stream/etc/tink-credentials.json`) |

**Stream Nodes Configuration:**

For **standalone deployment** (single node):
```yaml
stream_nodes:
  - hostname: stream-node1-vm
    ip: 10.10.22.1
```

For **High Availability** (2+ nodes):
```yaml
stream_nodes:
  - hostname: stream-node1-vm
    ip: 10.10.22.1
  - hostname: stream-node2-vm
    ip: 10.10.22.2
  - hostname: stream-node3-vm
    ip: 10.10.22.3
```

**IMPORTANT - Architecture Note:** Ensure the `stream_mongodb_shell_package_uri` matches your system architecture:
- For **x86_64** (most common): Use the x86_64 RPM URL
- For **aarch64** (ARM): Use the aarch64 RPM URL

The default configuration uses the architecture detected at runtime (`ansible_facts['architecture']`). The Stream and Tinkey RPMs default to `noarch` and work on both architectures.

## Overview

The previous table is not exhaustive but the excluded variables can be left as they are for a deployment with default values (valid in most cases). Note that the more variables you customize for your environment and needs, the less configuration will be necessary afterwards.

| Initial variables localisation |
|--------------------------------|
| `defaults/main/default_values.yml` : variables that can optionally be changed |
| `defaults/main/mandatory_vars.yml` : list of variables that must be set before using the role |

This role is composed of the following steps played in order:

### 1. Package Installation

The download and install of the necessary packages to run Stream, including:
- System dependencies (wget, nginx, postfix, firewalld, epel-release)
- Java 17 runtime (`java-17-openjdk-headless`): the Stream RPM does not declare a Java dependency, but Stream and Tinkey both run on the system JVM
- Stream RPM package
- Tinkey RPM package (used for AES256 keyset encryption)
- MongoDB shell (mongosh)
- SELinux configuration if enforcing mode is detected

### 2. Certificate Generation

Nginx generates a self-signed certificate by default. To supply an existing certificate, set `stream_generate_default_cert: false` and provide the **PEM content** of `stream_key`, `stream_pem`, and `stream_chain_pem`; these are contents, not controller file paths. `stream_csr` is optional and retained only as an operator reference.

By default (`stream_generate_default_cert: true`), the role automatically generates self-signed SSL/TLS certificates for Nginx with the following specifications:

- **Key type**: RSA 4096-bit
- **Hashing algorithm**: SHA-256
- **Certificate location**: `/etc/nginx/ssl/`
- **Validity**: 365 days
- **Subject fields**: Configurable via variables in `default_values.yml` (country, organization, OU, CN)
- **SANs**: all node hostnames plus `stream_extra_allowed_hosts` (override with `stream_cert_san_hosts`)

The generated files include:
- `stream.key` - Private key
- `stream.csr` - Certificate Signing Request
- `stream.pem` - Self-signed certificate
- `stream-chain.pem` - Certificate chain

All certificate files are automatically set with proper permissions (root:nginx, 0640).

**If you want to add your own certificate for Stream after deployment:**

1. Copy your certificates to the Stream nodes:
   - Certificate: `/etc/nginx/ssl/stream.pem`
   - Private key: `/etc/nginx/ssl/stream.key`
   - Certificate chain: `/etc/nginx/ssl/stream-chain.pem`
   - CSR (optional): `/etc/nginx/ssl/stream.csr`

2. Set proper permissions:
```bash
   sudo chown root:nginx /etc/nginx/ssl/stream.*
   sudo chmod 640 /etc/nginx/ssl/stream.*
```
3. Test and Reload Nginx:
```bash
   sudo nginx -t
   sudo systemctl reload nginx
```

### 3. Tinkey Keyset Management

Generation and distribution of the AES256-GCM encryption keyset used by Stream:
- On HA deployments: generated on node 1 and distributed to all other nodes
- On standalone deployments: generated directly on the single node
- Keyset stored at `/opt/stream/etc/stream.keyset` (permissions: `stream:stream 0640`)

### 4. Configuration Provisioning

The provisioning of your Stream licence and the different configuration files needed for Stream to run properly, based on their respective templates:
- Deployment of license file to `/opt/stream/etc/stream.lic`
- Updates to `/etc/hosts` with cluster node entries
- Generation of `/etc/default/stream` with JVM, Play, MongoDB, and Akka cluster settings
- Configuration of hosts.allowed whitelist
- Nginx symlink creation

### 5. Firewall Configuration

Automatic configuration of firewalld to open necessary ports:
- SSH (22) to prevent lockout
- HTTP (80) for CRL, KRL, AIA, OCSP and TSA publication endpoints
- HTTPS (443) for web access
- Akka cluster ports (7626, 17355) for HA deployments only
- Can be disabled by setting `stream_configure_firewall: false`

### 6. Service Management

The start of adequate services:
- Postfix service
- Nginx service (with configuration test)
- Stream service

### 7. Health Checks

After the services start, the role verifies that the deployment is actually healthy (disable with `stream_healthcheck_enabled: false`):
- Stream answers HTTP requests on the internal API port (`127.0.0.1:9000`)
- In HA mode, the Pekko management readiness endpoint (`http://<node>:7626/ready`) reports the node as ready (MongoDB connectivity + cluster membership)
- The full chain answers through nginx in HTTPS (`https://<node>/`)
- The HTTP publication vhost answers directly on port 80 (`http://<node>/crls`; a fresh instance can validly return `404`)

Retries and timeouts are tunable via `stream_healthcheck_retries`, `stream_healthcheck_delay` and `stream_healthcheck_timeout` in `default_values.yml`.

### Akka Cluster Split-Brain Resolver

**IMPORTANT:** For High Availability deployments (2+ nodes), the role automatically configures Akka's split-brain resolver using a MongoDB-based lease-majority strategy:

```hocon
pekko.cluster.split-brain-resolver {
    active-strategy = "lease-majority"
    lease-majority {
      lease-implementation = "lease.mongo"
    }
}
```

This configuration ensures proper cluster behavior during network partitions and prevents data inconsistency. It is automatically included in the `hosts_allowed.j2` template.

### Hosts Allowed Configuration

Additionally, a touchy and key element of the Stream configuration is the Play variable "hosts allowed" in the stream-extra.conf file. It configures the whitelist allowed to access Stream.

The role automatically configures this whitelist to include:
- localhost
- All Stream cluster node hostnames
- Any additional hosts defined in `stream_extra_allowed_hosts` (e.g. load balancer hostname, `127.0.0.1` for local testing)

This prevents "Host not allowed" errors when accessing Stream through different hostnames.

## Deployment Types

### Standalone Deployment

For a single Stream instance (no High Availability), configure only one node in `stream_nodes`. The role will:
- Only open HTTPS and SSH ports
- Not open Akka cluster ports
- Configure Stream without cluster formation
- Generate keyset locally

### High Availability Deployment

For a clustered Stream deployment (2+ nodes), configure multiple nodes in `stream_nodes`. The role will:
- Open all required ports including Akka cluster ports
- Configure nodes to automatically discover each other
- Enable split-brain resolver for cluster stability
- Generate and distribute shared keyset from first node
- Provide redundancy and load distribution

## Example Playbook

Here is a basic way of using this role:

```yaml
- name: Deploy Stream
  hosts: stream_nodes
  become: true
  gather_facts: true
  roles:
    - role: stream
```

### Using the Provided Test Playbook

```bash
# 1. Configure your variables in defaults/main/mandatory_vars.yml

# 2. Syntax check
ansible-playbook -i tests/inventory.py tests/deploy.yml --syntax-check

# 3. Test connectivity
ansible -i tests/inventory.py all -m ping

# 4. Dry run (check mode)
ansible-playbook -i tests/inventory.py tests/deploy.yml --check

# 5. Deploy
ansible-playbook -i tests/inventory.py tests/deploy.yml

# 6. With verbose output
ansible-playbook -i tests/inventory.py tests/deploy.yml -vvv
```

## Check the Installation

If your Ansible role didn't fail during the play, your Stream instance should be deployed.

To test it, run:

```bash
# Check Stream service status
sudo systemctl status stream

# Verify Tinkey installation
ls -la /opt/evertrust/tinkey/bin/tinkey

# Check keyset exists
ls -la /opt/stream/etc/stream.keyset

# Verify firewall configuration
sudo firewall-cmd --list-all

# For HA: Check Akka cluster configuration
grep "AKKA_DISCOVERY_ENDPOINTS" /etc/default/stream

# Check Stream logs
sudo journalctl -u stream -f
```

### Additional Verification Steps

```bash
# Verify nginx configuration
sudo nginx -t

# Check nginx service status
sudo systemctl status nginx

# Check postfix service status
sudo systemctl status postfix
```

## Pre-Deployment Checklist

Before running the playbook, verify:

- [ ] All VMs are provisioned and accessible via SSH
- [ ] SSH keys are copied to all target nodes
- [ ] MongoDB is running and accessible
- [ ] MongoDB user is created with appropriate roles on the `stream` database
- [ ] `mandatory_vars.yml` is configured with real values (no placeholders)
- [ ] MongoDB shell package URI matches your architecture (x86_64 vs aarch64)
- [ ] Stream license file path is correct
- [ ] Ansible and ansible.posix collection are installed
- [ ] For RHEL 9: System is registered with subscription manager
- [ ] Repository credentials are valid for both Stream and Tinkey RPMs (same `EVERTRUST_REPO_USERNAME`/`EVERTRUST_REPO_PASSWORD` as the horizon role)

## Author Information

If you have difficulties to use this role or modifications recommendations, please contact Evertrust.
