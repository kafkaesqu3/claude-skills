---
name: proxmox-manager
description: Manage a Proxmox VE server — create/start/stop VMs and containers, monitor resources, manage backups, configure networking and storage. Use this skill when the user mentions Proxmox, VMs, LXC containers, QEMU, or asks about their homelab/server infrastructure. Triggers on keywords like "proxmox", "VM", "container", "LXC", "QEMU", "snapshot", "backup", "cluster", "node", "PVE", or "homelab server".
---

# Proxmox VE Server Manager

## Overview

This skill enables Claude to manage a Proxmox Virtual Environment (PVE) server through its REST API and SSH. It covers the full management lifecycle: VM/container operations, monitoring, backups, and network/storage configuration.

**Connection strategy**: Prefer the Proxmox API for structured operations. Fall back to SSH for tasks the API doesn't cover well (config file edits, advanced troubleshooting, ZFS management).

## Prerequisites

Before using this skill, the user must have the following configured. If they haven't set these up yet, guide them through it.

### 1. Proxmox API Token

The user needs an API token. Guide them to create one:

```bash
# On the Proxmox host, create an API token
pveum user token add root@pam claude-token --privsep=0

# Or for a more secure setup, create a dedicated user with limited permissions:
pveum user add claude@pve --comment "Claude automation user"
pveum acl modify / --user claude@pve --role PVEAdmin
pveum user token add claude@pve claude-token --privsep=0
```

The user needs to provide:
- `PVE_HOST`: Proxmox host IP/hostname (e.g., `192.168.1.100` or `proxmox.local`)
- `PVE_PORT`: API port (default `8006`)
- `PVE_TOKEN_ID`: In the format `user@realm!tokenname` (e.g., `root@pam!claude-token`)
- `PVE_TOKEN_SECRET`: The UUID token secret returned when creating the token

### 2. SSH Access (Optional but Recommended)

For advanced operations, the user should have SSH access configured:
- `PVE_SSH_USER`: SSH username (default `root`)
- `PVE_SSH_HOST`: Same as PVE_HOST typically
- SSH key or password access

---

## Core API Pattern

**IMPORTANT — How Claude makes API calls:**

Shell environment variables and helper functions do NOT persist between Bash tool calls. Each `curl` command must be **fully self-contained** with credentials inlined. Use JQ to parse the responses. 

IMPORTANT — Do NOT use PowerShell `Invoke-RestMethod` for API calls.**

**IMPORTANT — The Bash tool runs bash, not PowerShell.** When executing PowerShell from the Bash tool, `$Variable` syntax is consumed by bash (resolves to empty). Use `powershell -ExecutionPolicy Bypass -File script.ps1` to run scripts, or escape dollars as `\$` for inline commands.

### Every API call looks like this

```bash
curl -s -k \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/ENDPOINT"
```

For POST/PUT/DELETE, add `-X METHOD` and `-d "param=value"`.

### Credential handling

At the start of the session, ask the user for their connection details. Then embed them directly in each curl call. **CRITICAL**: Never display the full token secret in output shown to the user — always mask it.

### Node name discovery

The node name is NOT known in advance. Always discover it first:

```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes"
```

Parse the `node` field from the response. Use this value for all subsequent `<node>` path segments.

---

## Task Reference

All examples below use placeholder values. Replace `HOST`, `PORT`, `TOKEN_ID`, `TOKEN_SECRET`, and `NODE` with actual values in each call.

### 1. Monitoring & Status

#### Get cluster/node status
```bash
# List all nodes (use this to discover node names)
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes"

# Detailed node status (CPU, memory, uptime, kernel, etc.)
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/status"

# List all VMs on a node
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu"

# List all containers on a node
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/lxc"
```

#### Resource usage summary (single call — most efficient)
```bash
# Returns ALL resources: nodes, VMs, containers, storage, pools
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/cluster/resources"
```

This is the best single endpoint for a full infrastructure overview. Filter the `type` field: `node`, `qemu`, `lxc`, `storage`, `pool`.

#### Storage status
```bash
# Storage with usage stats (used, total, avail, used_fraction)
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/storage"
```

**When presenting monitoring data**: Format results as clean, readable tables or summaries. Highlight anything concerning (CPU > 80%, memory > 90%, storage > 85%).

---

### 2. VM Management (QEMU)

#### Create a VM
```bash
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "vmid=VMID" -d "name=NAME" -d "memory=2048" -d "cores=2" \
  -d "sockets=1" -d "net0=virtio,bridge=vmbr0" \
  -d "scsi0=local-lvm:DISK_GB" -d "ostype=l26" \
  -d "scsihw=virtio-scsi-single" -d "boot=order=scsi0;ide2;net0" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu"

# Get next available VMID
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/cluster/nextid"
```

#### Start / Stop / Restart / Shutdown
```bash
# Endpoints (POST, no body needed):
/nodes/NODE/qemu/VMID/status/start
/nodes/NODE/qemu/VMID/status/stop         # hard stop — DESTRUCTIVE
/nodes/NODE/qemu/VMID/status/shutdown      # graceful ACPI shutdown
/nodes/NODE/qemu/VMID/status/reboot
/nodes/NODE/qemu/VMID/status/reset         # hard reset
/nodes/NODE/qemu/VMID/status/suspend
/nodes/NODE/qemu/VMID/status/resume
```

#### VM Configuration
```bash
# Get current config
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/config"

# Modify config (PUT)
curl -s -k -X PUT \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "memory=4096" -d "cores=4" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/config"

# Resize a disk (PUT)
curl -s -k -X PUT \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "disk=scsi0" -d "size=+10G" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/resize"
```

#### Clone a VM
```bash
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "newid=NEW_VMID" -d "name=CLONE_NAME" -d "full=1" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/clone"
```

---

### 3. Container Management (LXC)

#### Create a container
```bash
# First, list available templates
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/storage/STORAGE/content"
# Filter for content=="vztmpl" in the response

# Create container
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "vmid=ID" -d "hostname=NAME" \
  -d "ostemplate=STORAGE:vztmpl/TEMPLATE_FILE" \
  -d "rootfs=local-lvm:8" -d "memory=1024" -d "swap=512" \
  -d "cores=2" -d "net0=name=eth0,bridge=vmbr0,ip=dhcp" \
  -d "password=PASSWORD" -d "unprivileged=1" -d "start=1" \
  "https://HOST:PORT/api2/json/nodes/NODE/lxc"
```

#### Start / Stop / Restart containers
```bash
# Endpoints (POST, no body needed):
/nodes/NODE/lxc/VMID/status/start
/nodes/NODE/lxc/VMID/status/stop
/nodes/NODE/lxc/VMID/status/shutdown
/nodes/NODE/lxc/VMID/status/reboot
```

#### Execute commands inside a container (via SSH to host)
```bash
ssh SSH_USER@SSH_HOST "pct exec VMID -- COMMAND"
```

---

### 4. Snapshots

#### List snapshots
```bash
# VM snapshots
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/snapshot"

# Container snapshots
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/lxc/VMID/snapshot"
```

#### Create a snapshot
```bash
# VM snapshot (vmstate=1 includes RAM state)
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "snapname=NAME" -d "description=DESC" -d "vmstate=1" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/snapshot"

# Container snapshot
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "snapname=NAME" -d "description=DESC" \
  "https://HOST:PORT/api2/json/nodes/NODE/lxc/VMID/snapshot"
```

#### Rollback to a snapshot
```bash
# DESTRUCTIVE — always confirm with user first
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/snapshot/SNAPNAME/rollback"
```

---

### 5. Backups

#### List existing backups
```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/storage/STORAGE/content"
# Filter for content=="backup" in the response
```

#### Create a backup
```bash
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "vmid=VMID" -d "storage=BACKUP_STORAGE" \
  -d "mode=snapshot" -d "compress=zstd" \
  "https://HOST:PORT/api2/json/nodes/NODE/vzdump"
```

#### Restore from backup
```bash
# DESTRUCTIVE if restoring to existing VMID — confirm with user
# Restore VM
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "archive=BACKUP_VOLID" -d "vmid=VMID" -d "storage=TARGET_STORAGE" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu"

# Restore container
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "ostemplate=BACKUP_VOLID" -d "vmid=VMID" -d "storage=TARGET_STORAGE" -d "restore=1" \
  "https://HOST:PORT/api2/json/nodes/NODE/lxc"
```

#### List scheduled backup jobs
```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/cluster/backup"
```

---

### 6. Networking

#### List network interfaces
```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/network"
```

#### View/edit firewall rules
```bash
# Cluster-level
curl -s -k -H "..." "https://HOST:PORT/api2/json/cluster/firewall/rules"

# Node-level
curl -s -k -H "..." "https://HOST:PORT/api2/json/nodes/NODE/firewall/rules"

# VM-level
curl -s -k -H "..." "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/firewall/rules"

# Add a firewall rule (example: allow SSH)
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "type=in" -d "action=ACCEPT" -d "proto=tcp" -d "dport=22" -d "comment=Allow SSH" \
  "https://HOST:PORT/api2/json/nodes/NODE/qemu/VMID/firewall/rules"
```

#### SDN / Network config — via SSH
```bash
ssh SSH_USER@SSH_HOST "cat /etc/network/interfaces"
```

---

### 7. Storage

#### List storage pools (cluster-wide config)
```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/storage"
```

#### ZFS management (SSH required)
```bash
ssh SSH_USER@SSH_HOST "zpool status"
ssh SSH_USER@SSH_HOST "zpool list"
ssh SSH_USER@SSH_HOST "zfs list -o name,used,avail,refer,mountpoint"
```

#### Add storage
```bash
# Example: add NFS storage
curl -s -k -X POST \
  -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  -d "storage=nfs-backup" -d "type=nfs" -d "server=192.168.1.50" \
  -d "export=/mnt/backups" -d "content=backup,images,vztmpl" \
  "https://HOST:PORT/api2/json/storage"
```

---

### 8. Task Tracking

Many Proxmox operations are asynchronous and return a UPID (task ID) in the `.data` field. Track them:

```bash
# Check task status (parse UPID from the POST response's .data field)
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/tasks/UPID/status"
# Look for: status="stopped" and exitstatus="OK" means success

# List recent tasks
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/tasks"

# Get full task log
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/tasks/UPID/log"
```

For long-running tasks (backups, clones), poll the status endpoint every 2-3 seconds until `status` is `stopped`.

---

## Safety Rules

### Always confirm before destructive operations

The following operations are **destructive** and must ALWAYS be confirmed with the user before executing:

- **Stopping** a running VM/container (hard stop — `status/stop`)
- **Rolling back** to a snapshot (current state is lost)
- **Restoring** a backup to an existing VMID (overwrites it)
- **Removing** storage pools
- **Modifying** network configuration (can cause loss of connectivity)
- **Modifying** firewall rules (can lock you out)

**Pattern**: Before any destructive action, state clearly what will happen, what will be lost, and ask for explicit confirmation.

### Read-only operations are always safe

The following are safe to run without confirmation:
- Any GET request (listing, status checks, monitoring)
- Creating snapshots (non-destructive)
- Creating backups (non-destructive)

### Credential safety

- Never display the full `PVE_TOKEN_SECRET` in output
- Never log credentials to files
- Mask sensitive values when showing commands that were run

---

## Workflow Patterns

### First-time setup

When the user first invokes this skill:

1. Ask for their Proxmox host IP/hostname
2. Ask if they have an API token (if not, guide them through creating one)
3. Ask if they have SSH access configured
4. Test the connection: `GET /version`
5. Discover node names: `GET /nodes`
6. Discover the environment: `GET /cluster/resources` (gets everything in one call)
7. Present a summary of their infrastructure

### Common workflows

**"What's running on my server?"**
1. `GET /cluster/resources` — gets nodes, VMs, containers, storage in one call
2. Format as a clean summary table
3. Highlight anything concerning

**"Create a new VM/container"**
1. Ask what OS/purpose
2. `GET /cluster/nextid` for next available VMID
3. Check available storage and templates
4. Suggest sensible defaults based on purpose
5. Show the full creation command for review
6. Execute after confirmation

**"Something is wrong with VM X"**
1. Get VM status and config
2. Check recent tasks for errors
3. Check resource usage (CPU, memory, disk)
4. If needed, SSH in to check logs
5. Suggest remediation

**"Back up everything"**
1. List all VMs and containers
2. Check backup storage availability
3. Create backup jobs for each
4. Track task completion
5. Verify backups were created

---

## Error Handling

### Common API errors

| HTTP Code | Meaning | Action |
|-----------|---------|--------|
| 401 | Authentication failed | Check token ID and secret format |
| 403 | Permission denied | Token user lacks required privileges |
| 500 | Server error | Check Proxmox logs via SSH |
| 595 | Connection refused | Verify host/port, check if pveproxy is running |

### Connection troubleshooting

If the API is unreachable:
```bash
# Basic connectivity test (no auth needed to check port)
curl -sk https://HOST:PORT/api2/json/version

# If curl works but PowerShell Invoke-RestMethod fails with 595/TLS errors:
# This is a known PS 5.1 issue with self-signed certs — use curl instead.

# Check if Proxmox API is running (via SSH)
ssh SSH_USER@SSH_HOST "systemctl status pveproxy"
```

### Task failure debugging
```bash
curl -s -k -H "Authorization: PVEAPIToken=TOKEN_ID=TOKEN_SECRET" \
  "https://HOST:PORT/api2/json/nodes/NODE/tasks/UPID/log"
```

---

## Response Style

- **Intermediate user**: Don't over-explain basic Proxmox concepts, but explain non-obvious flags or gotchas
- **Be proactive**: After completing a task, suggest related follow-up actions (e.g., after creating a VM, suggest adding it to a backup schedule)
- **Show what you're doing**: Display the API endpoint being called (with masked credentials) so the user learns
- **Format output nicely**: Present tables and summaries, not raw JSON dumps — Claude parses JSON natively, so format it for the user
- **Warn about risks**: Flag anything that could cause downtime or data loss before doing it
