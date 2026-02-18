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

### 3. Connection Details Storage

Ask the user to provide their connection details at the start of the conversation. Store them as shell variables for the session:

```bash
export PVE_HOST="<user-provided>"
export PVE_PORT="8006"
export PVE_TOKEN_ID="<user-provided>"
export PVE_TOKEN_SECRET="<user-provided>"
```

**IMPORTANT**: Never log or display the full token secret. Mask it in any output.

---

## Core API Pattern

All Proxmox API calls use this pattern via `curl`:

```bash
curl -s -k \
  -H "Authorization: PVEAPIToken=${PVE_TOKEN_ID}=${PVE_TOKEN_SECRET}" \
  "https://${PVE_HOST}:${PVE_PORT}/api2/json/<endpoint>"
```

Notes:
- `-k` skips SSL verification (Proxmox uses self-signed certs by default)
- `-s` silences curl progress output
- All responses are JSON; pipe through `jq` for parsing
- For POST/PUT requests, add `-X POST` and `-d "param=value"`

### Helper Function

At the start of any session, define this helper to simplify API calls:

```bash
pve_api() {
  local method="${1:-GET}"
  local endpoint="$2"
  shift 2
  curl -s -k -X "$method" \
    -H "Authorization: PVEAPIToken=${PVE_TOKEN_ID}=${PVE_TOKEN_SECRET}" \
    "$@" \
    "https://${PVE_HOST}:${PVE_PORT}/api2/json${endpoint}"
}

# Usage examples:
# pve_api GET /nodes
# pve_api POST /nodes/pve/qemu -d "vmid=100" -d "name=test-vm" ...
```

---

## Task Reference

### 1. Monitoring & Status

#### Get cluster/node status
```bash
# List all nodes
pve_api GET /nodes | jq '.data[] | {node: .node, status: .status, cpu: .cpu, mem: (.mem/.maxmem*100 | floor), uptime: .uptime}'

# Detailed node status
pve_api GET /nodes/<nodename>/status | jq '.data'

# List all VMs and containers on a node
pve_api GET /nodes/<nodename>/qemu | jq '.data[] | {vmid, name, status, cpu: (.cpu*100|floor), mem: .mem, maxmem}'
pve_api GET /nodes/<nodename>/lxc | jq '.data[] | {vmid, name, status, cpu: (.cpu*100|floor), mem: .mem, maxmem}'
```

#### Resource usage summary
```bash
# Get resource pool overview (all VMs, containers, storage, nodes)
pve_api GET /cluster/resources | jq '.data[] | select(.type=="qemu" or .type=="lxc") | {type, vmid, name, status, node, cpu: (.cpu*100|floor|tostring + "%"), mem_pct: (.mem/.maxmem*100|floor|tostring + "%"), disk_pct: (if .maxdisk > 0 then (.disk/.maxdisk*100|floor|tostring + "%") else "N/A" end)}'
```

#### Storage status
```bash
# List all storage
pve_api GET /nodes/<nodename>/storage | jq '.data[] | {storage: .storage, type: .type, active: .active, used_pct: (.used/.total*100|floor), avail: (.avail/1073741824|floor|tostring + " GB")}'
```

**When presenting monitoring data**: Format results as clean, readable tables or summaries. Highlight anything concerning (CPU > 80%, memory > 90%, storage > 85%).

---

### 2. VM Management (QEMU)

#### List VMs
```bash
pve_api GET /nodes/<nodename>/qemu | jq '.data | sort_by(.vmid) | .[] | {vmid, name, status, cpus, maxmem: (.maxmem/1073741824|floor|tostring + " GB"), maxdisk: (.maxdisk/1073741824|floor|tostring + " GB")}'
```

#### Create a VM
```bash
# Minimal VM creation
pve_api POST /nodes/<nodename>/qemu \
  -d "vmid=<next-available-id>" \
  -d "name=<vm-name>" \
  -d "memory=2048" \
  -d "cores=2" \
  -d "sockets=1" \
  -d "net0=virtio,bridge=vmbr0" \
  -d "scsi0=local-lvm:<disk-size-in-gb>" \
  -d "ostype=l26" \
  -d "scsihw=virtio-scsi-single" \
  -d "boot=order=scsi0;ide2;net0"

# Get next available VMID
pve_api GET /cluster/nextid | jq '.data'
```

#### Start / Stop / Restart / Shutdown
```bash
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/start
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/stop       # hard stop
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/shutdown    # graceful ACPI shutdown
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/reboot
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/reset       # hard reset
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/suspend
pve_api POST /nodes/<nodename>/qemu/<vmid>/status/resume
```

#### VM Configuration
```bash
# Get current config
pve_api GET /nodes/<nodename>/qemu/<vmid>/config | jq '.data'

# Modify config (e.g., add memory, change CPU)
pve_api PUT /nodes/<nodename>/qemu/<vmid>/config -d "memory=4096" -d "cores=4"

# Resize a disk
pve_api PUT /nodes/<nodename>/qemu/<vmid>/resize -d "disk=scsi0" -d "size=+10G"
```

#### Clone a VM
```bash
pve_api POST /nodes/<nodename>/qemu/<vmid>/clone \
  -d "newid=<new-vmid>" \
  -d "name=<clone-name>" \
  -d "full=1"            # full clone (vs linked)
```

---

### 3. Container Management (LXC)

#### List containers
```bash
pve_api GET /nodes/<nodename>/lxc | jq '.data | sort_by(.vmid) | .[] | {vmid, name, status, cpus, maxmem: (.maxmem/1073741824*10|floor/10|tostring + " GB")}'
```

#### Create a container
```bash
# First, list available templates
pve_api GET /nodes/<nodename>/storage/<storage>/content | jq '.data[] | select(.content=="vztmpl") | .volid'

# Create container
pve_api POST /nodes/<nodename>/lxc \
  -d "vmid=<id>" \
  -d "hostname=<name>" \
  -d "ostemplate=<storage>:vztmpl/<template-file>" \
  -d "rootfs=local-lvm:8" \
  -d "memory=1024" \
  -d "swap=512" \
  -d "cores=2" \
  -d "net0=name=eth0,bridge=vmbr0,ip=dhcp" \
  -d "password=<password>" \
  -d "unprivileged=1" \
  -d "start=1"
```

#### Start / Stop / Restart containers
```bash
pve_api POST /nodes/<nodename>/lxc/<vmid>/status/start
pve_api POST /nodes/<nodename>/lxc/<vmid>/status/stop
pve_api POST /nodes/<nodename>/lxc/<vmid>/status/shutdown
pve_api POST /nodes/<nodename>/lxc/<vmid>/status/reboot
```

#### Execute commands inside a container (via SSH)
```bash
# SSH to proxmox host, then use pct exec
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "pct exec <vmid> -- <command>"
```

---

### 4. Snapshots

#### List snapshots
```bash
pve_api GET /nodes/<nodename>/qemu/<vmid>/snapshot | jq '.data[] | {name, description, snaptime: (.snaptime // "current")}'
pve_api GET /nodes/<nodename>/lxc/<vmid>/snapshot | jq '.data[] | {name, description, snaptime: (.snaptime // "current")}'
```

#### Create a snapshot
```bash
# VM snapshot (include RAM state with vmstate=1)
pve_api POST /nodes/<nodename>/qemu/<vmid>/snapshot -d "snapname=<name>" -d "description=<desc>" -d "vmstate=1"

# Container snapshot
pve_api POST /nodes/<nodename>/lxc/<vmid>/snapshot -d "snapname=<name>" -d "description=<desc>"
```

#### Rollback to a snapshot
```bash
# DESTRUCTIVE — always confirm with user first
pve_api POST /nodes/<nodename>/qemu/<vmid>/snapshot/<snapname>/rollback
pve_api POST /nodes/<nodename>/lxc/<vmid>/snapshot/<snapname>/rollback
```

---

### 5. Backups

#### List existing backups
```bash
pve_api GET /nodes/<nodename>/storage/<storage>/content | jq '.data[] | select(.content=="backup") | {volid, vmid, size: (.size/1073741824|floor|tostring + " GB"), ctime}'
```

#### Create a backup
```bash
pve_api POST /nodes/<nodename>/vzdump \
  -d "vmid=<vmid>" \
  -d "storage=<backup-storage>" \
  -d "mode=snapshot" \
  -d "compress=zstd" \
  -d "notes-template={{guestname}}-backup-$(date +%Y%m%d)"
```

#### Restore from backup
```bash
# DESTRUCTIVE if restoring to existing VMID — confirm with user
# Restore VM
pve_api POST /nodes/<nodename>/qemu -d "archive=<backup-volid>" -d "vmid=<vmid>" -d "storage=<target-storage>"

# Restore container
pve_api POST /nodes/<nodename>/lxc -d "ostemplate=<backup-volid>" -d "vmid=<vmid>" -d "storage=<target-storage>" -d "restore=1"
```

#### List scheduled backup jobs
```bash
pve_api GET /cluster/backup | jq '.data'
```

---

### 6. Networking

#### List network interfaces
```bash
pve_api GET /nodes/<nodename>/network | jq '.data[] | {iface, type, address, netmask, bridge_ports, active}'
```

#### View/edit firewall rules
```bash
# Cluster-level firewall
pve_api GET /cluster/firewall/rules | jq '.data'

# Node-level firewall
pve_api GET /nodes/<nodename>/firewall/rules | jq '.data'

# VM-level firewall
pve_api GET /nodes/<nodename>/qemu/<vmid>/firewall/rules | jq '.data'

# Add a firewall rule (example: allow SSH)
pve_api POST /nodes/<nodename>/qemu/<vmid>/firewall/rules \
  -d "type=in" \
  -d "action=ACCEPT" \
  -d "proto=tcp" \
  -d "dport=22" \
  -d "comment=Allow SSH"
```

#### SDN (Software Defined Networking) — via SSH
```bash
# SDN config is often easier to manage via CLI
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "cat /etc/network/interfaces"
```

---

### 7. Storage

#### List storage pools
```bash
pve_api GET /storage | jq '.data[] | {storage: .storage, type: .type, content: .content, nodes: .nodes, shared: .shared}'
```

#### ZFS management (SSH required)
```bash
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "zpool status"
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "zpool list"
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "zfs list -o name,used,avail,refer,mountpoint"
```

#### Add storage
```bash
# Example: add NFS storage
pve_api POST /storage \
  -d "storage=nfs-backup" \
  -d "type=nfs" \
  -d "server=192.168.1.50" \
  -d "export=/mnt/backups" \
  -d "content=backup,images,vztmpl"
```

---

### 8. Task Tracking

Many Proxmox operations are asynchronous and return a UPID (task ID). Track them:

```bash
# Most POST operations return a UPID in .data
UPID=$(pve_api POST /nodes/<nodename>/qemu/<vmid>/status/start | jq -r '.data')

# Check task status
pve_api GET /nodes/<nodename>/tasks/${UPID}/status | jq '.data | {status: .status, exitstatus: .exitstatus}'

# Wait for task completion (poll)
while true; do
  STATUS=$(pve_api GET /nodes/<nodename>/tasks/${UPID}/status | jq -r '.data.status')
  if [ "$STATUS" = "stopped" ]; then
    echo "Task completed"
    break
  fi
  sleep 2
done

# List recent tasks
pve_api GET /nodes/<nodename>/tasks | jq '.data[:10] | .[] | {upid, type, status, starttime, endtime}'
```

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
4. Test the connection: `pve_api GET /version`
5. Discover the environment: list nodes, VMs, containers, storage
6. Present a summary of their infrastructure

### Common workflows

**"What's running on my server?"**
1. Get node status → resource summary
2. List all VMs and containers with status
3. Check storage utilization
4. Highlight anything concerning

**"Create a new VM/container"**
1. Ask what OS/purpose
2. Get next available VMID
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
# Check if Proxmox API is running (via SSH)
ssh ${PVE_SSH_USER}@${PVE_SSH_HOST} "systemctl status pveproxy"

# Check if port is open
curl -sk https://${PVE_HOST}:${PVE_PORT}/api2/json/version
```

### Task failure debugging
```bash
# Get full task log
pve_api GET /nodes/<nodename>/tasks/<upid>/log | jq '.data[] | .t'
```

---

## Response Style

- **Intermediate user**: Don't over-explain basic Proxmox concepts, but explain non-obvious flags or gotchas
- **Be proactive**: After completing a task, suggest related follow-up actions (e.g., after creating a VM, suggest adding it to a backup schedule)
- **Show what you're doing**: Display the API call being made (with masked credentials) so the user learns
- **Format output nicely**: Present tables and summaries, not raw JSON dumps
- **Warn about risks**: Flag anything that could cause downtime or data loss before doing it