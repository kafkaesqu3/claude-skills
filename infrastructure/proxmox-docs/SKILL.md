---
name: proxmox-docs
description: Look up Proxmox VE official documentation to answer questions about Proxmox configuration, features, administration, networking, storage, clustering, and troubleshooting. Use this skill when the user asks "how does Proxmox do X?", needs reference information, or wants to understand Proxmox concepts. Triggers on keywords like "documentation", "docs", "how does proxmox", "PVE guide", "admin guide", "reference", or when deeper Proxmox knowledge is needed beyond API usage.
---

# Proxmox VE Documentation Reference

## Overview

This skill provides access to the official Proxmox VE Administration Guide for answering questions about Proxmox configuration, features, and best practices. Use it to look up authoritative information rather than relying on general knowledge.

## Reference Material

The full Proxmox VE Administration Guide is located at:

```
skills/proxmox-docs/references/Proxmox VE Administration Guide.htm
```

This is a single-page HTML export of the official documentation covering all Proxmox VE topics.

## How to Use

When the user asks a question about Proxmox:

1. **Use Grep** to find specific topics within the file (e.g., grep for "ZFS", "Ceph", "firewall", "backup")
2. **Provide the answer** with reference to the specific section of the documentation
3. If the documentation doesn't cover the topic, say so explicitly

## Topics Covered

The Administration Guide covers:

- **Installation** — ISO installer, requirements, boot loaders
- **Host System Administration** — network config, time sync, firmware updates, kernel
- **Graphical User Interface** — web UI navigation, dashboards, resource trees
- **Cluster Manager** — creating/joining clusters, corosync, quorum
- **Proxmox Cluster File System (pmxcfs)** — distributed config storage
- **User Management & Access Control** — users, groups, roles, permissions, API tokens, realms (LDAP, AD, OpenID)
- **Two-Factor Authentication** — TOTP, WebAuthn, recovery keys
- **Permission Management** — roles, paths, pools, privilege separation
- **Virtual Machines (QEMU/KVM)** — creation, hardware config, CPU models, memory, disks, PCI passthrough, migration
- **Container Management (LXC)** — creating CTs, templates, bind mounts, resource limits, unprivileged containers
- **Storage** — ZFS, LVM, Ceph, NFS, CIFS, GlusterFS, iSCSI, directory storage, storage replication
- **Ceph** — OSD, monitor, MDS, CephFS, pools, RADOS block devices
- **Network Configuration** — bridges, bonds, VLANs, routed setups, SDN, DHCP/IPAM
- **Software-Defined Networking (SDN)** — zones, VNets, controllers, EVPN, VXLAN
- **Firewall** — cluster/node/VM firewall rules, IP sets, security groups, macros
- **High Availability (HA)** — HA manager, fencing, groups, resources, recovery
- **Backup & Restore** — vzdump, backup modes (snapshot, suspend, stop), schedules, Proxmox Backup Server integration
- **Notifications** — sendmail, SMTP, gotify, notification matchers
- **Metric Server** — Graphite, InfluxDB
- **Certificates** — ACME/Let's Encrypt, custom certificates
- **Cloud-Init** — cloud-init support for VM templates
- **Resource Mapping** — PCI and USB device mapping for clusters
- **CPU Models** — QEMU CPU types, host passthrough, custom models

## Response Style

- **Quote or paraphrase** the documentation rather than guessing
- **Reference the section name** so the user can find it themselves
- Keep answers focused on what the documentation says
- If the docs are ambiguous or incomplete on a topic, note that
