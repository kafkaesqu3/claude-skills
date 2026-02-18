---
name: ssh-command
description: Use when the user asks to run commands on a remote server, check server status, troubleshoot a remote machine, or interact with homelab infrastructure over SSH
---

# SSH Command

## Overview

Run commands on remote servers via SSH with connection multiplexing. First command to a host establishes a persistent connection; subsequent commands reuse it with near-zero overhead.

## Multiplexing

If `~/.ssh/config` already has `ControlMaster` configured globally, just run commands directly:

```bash
ssh <host> <command>
```

If no global multiplexing is configured, add flags explicitly:

```bash
ssh -o ControlMaster=auto \
    -o ControlPath=/tmp/ssh-claude-%r@%h:%p \
    -o ControlPersist=600 \
    <host> <command>
```

**On first use:** Check once whether multiplexing is already configured:

```bash
ssh -G <host> | grep -i controlmaster
```

If the output shows `controlmaster auto`, skip the `-o` flags for the rest of the session.

## Quick Reference

| Task | Command |
|------|---------|
| Run remote command | `ssh <host> '<cmd>'` |
| List available hosts | `grep "^Host " ~/.ssh/config \| awk '{print $2}'` |
| Check multiplexing config | `ssh -G <host> \| grep -i controlmaster` |
| Check if connection is open | `ssh -O check <host>` |
| Close connection explicitly | `ssh -O exit <host>` |
| Run multiple independent commands | Make parallel Bash tool calls, multiplexing handles it |

## Host Discovery

Hosts are defined in `~/.ssh/config`. Before connecting, verify the host exists:

```bash
grep "^Host " ~/.ssh/config | awk '{print $2}'
```

If the user references a server by a name not in SSH config, ask them to clarify which host to use.

## Common Mistakes

### Ignoring stderr
- **Problem:** SSH errors (host key changed, connection refused) go to stderr and get missed
- **Fix:** Read stderr output carefully - it contains connection diagnostics

### Quoting remote commands
- **Problem:** Shell expansion happens locally instead of remotely
- **Fix:** Wrap complex remote commands in single quotes: `ssh host 'ps aux | grep nginx'`
