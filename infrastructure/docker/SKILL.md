---
name: docker
description: Use when the user asks to manage Docker containers, check container status, view logs, work with Docker Compose stacks, or troubleshoot containers — locally or on remote servers
---

# Docker Container Management

## Overview

Manage Docker containers and Compose stacks on local or remote hosts. For remote hosts, compose with the SSH skill (`@skills/ssh-command/SKILL.md`) — wrap commands as `ssh <host> '<docker command>'`.

## Host Routing

- If the user specifies a remote host (e.g., "check containers on pve1"), use SSH: `ssh <host> 'docker ps'`
- If no host is specified, run docker commands locally
- If ambiguous, ask which host

## Status & Inspection

| Task | Command |
|------|---------|
| List running containers | `docker ps` |
| List all containers (including stopped) | `docker ps -a` |
| Container resource usage | `docker stats --no-stream` |
| Inspect container details | `docker inspect <container>` |
| Check container health | `docker inspect --format='{{.State.Health.Status}}' <container>` |
| View container logs | `docker logs --tail 100 <container>` |
| Follow logs live | `docker logs -f <container>` |
| List images | `docker images` |
| Disk usage summary | `docker system df` |

When the user asks something vague like "how are my containers doing", default to `docker ps` + `docker stats --no-stream` for a combined overview.

## Lifecycle Control

| Task | Command |
|------|---------|
| Start a container | `docker start <container>` |
| Stop a container | `docker stop <container>` |
| Restart a container | `docker restart <container>` |
| Remove a stopped container | `docker rm <container>` |
| Force remove a running container | `docker rm -f <container>` |
| Remove an image | `docker rmi <image>` |
| Prune stopped containers | `docker container prune -f` |
| Prune unused images | `docker image prune -f` |
| Prune everything (containers, images, networks, cache) | `docker system prune -af` |

### Safety

- Before removing or force-stopping a container, confirm with the user
- Before running any `prune` command, confirm and show what would be affected
- `docker system prune -af` is especially dangerous on production hosts — always warn explicitly
- Never run destructive commands on a remote host without double-checking which host

## Docker Compose

| Task | Command |
|------|---------|
| Start a stack | `docker compose up -d` |
| Stop a stack | `docker compose down` |
| Stop and remove volumes | `docker compose down -v` |
| Restart a stack | `docker compose restart` |
| View stack status | `docker compose ps` |
| View stack logs | `docker compose logs --tail 100` |
| Follow stack logs | `docker compose logs -f` |
| Pull latest images | `docker compose pull` |
| Pull and recreate | `docker compose pull && docker compose up -d` |
| Validate compose file | `docker compose config` |

### Compose File Discovery

If the user references a stack by name, search for a matching compose file:

```bash
find /opt /home /root -maxdepth 4 \( -name 'docker-compose.yml' -o -name 'compose.yml' \) 2>/dev/null | grep -i <stack-name>
```

On remote hosts:

```bash
ssh <host> "find /opt /home /root -maxdepth 4 \( -name 'docker-compose.yml' -o -name 'compose.yml' \) 2>/dev/null"
```

All compose commands need to run from the directory containing the compose file, or use `-f <path>`.

`docker compose down -v` destroys volumes — always confirm before running.

## Troubleshooting

| Task | Command |
|------|---------|
| Exec into a container (bash) | `docker exec -it <container> bash` |
| Exec into a container (sh fallback) | `docker exec -it <container> sh` |
| Run a one-off command in container | `docker exec <container> <cmd>` |
| Check container IP | `docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container>` |
| List networks | `docker network ls` |
| Inspect a network | `docker network inspect <network>` |
| List volumes | `docker volume ls` |
| Inspect a volume | `docker volume inspect <volume>` |
| Check why a container exited | `docker inspect --format='{{.State.ExitCode}} {{.State.Error}}' <container>` |
| View events | `docker events --since 1h` |

### Troubleshooting Flow

When a container is unhealthy or down:

1. `docker ps -a` — find the container and its status
2. `docker logs --tail 200 <container>` — check recent logs for errors
3. `docker inspect <container>` — check state, exit code, restart policy
4. If networking issue: inspect the container's networks and ports
5. If the container keeps restarting: check logs across restarts with `docker logs --tail 500`

### Remote Exec Limitation

Interactive exec (`-it`) won't work well over SSH since there's no real TTY. For remote troubleshooting, prefer non-interactive commands:

```bash
ssh <host> 'docker exec <container> cat /etc/nginx/nginx.conf'
```

## Common Mistakes

### Forgetting to specify the host
- **Problem:** Running docker commands locally when the user meant a remote host
- **Fix:** If the user has been working with a remote host, ask before switching to local

### Using interactive exec over SSH
- **Problem:** `ssh host 'docker exec -it container bash'` fails without a TTY
- **Fix:** Use non-interactive exec or add `-t` to SSH for TTY allocation: `ssh -t <host> 'docker exec -it <container> bash'`

### Compose file not found
- **Problem:** Running `docker compose` without being in the right directory
- **Fix:** Always use `-f <path>` or `cd` to the compose file's directory first
