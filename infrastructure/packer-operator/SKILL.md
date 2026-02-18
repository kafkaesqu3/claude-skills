---
name: packer-operator
description: Manage HashiCorp Packer image builds for creating VM templates on Proxmox. Use this skill when the user mentions Packer, building templates, creating images, provisioning VMs, or working with infrastructure as code. Triggers on keywords like "packer", "template", "image build", "provisioner", "HCL", "ISO", "cloud-init", "autoinstall", or "VM template".
---

# Packer Template Builder

## Overview

This skill enables Claude to manage HashiCorp Packer builds for creating immutable VM templates on Proxmox. It covers the complete lifecycle: writing and validating HCL2 templates, running builds, troubleshooting failures, and managing the provisioner chain.

**Primary use case**: Building hardened, production-ready VM templates for Linux and Windows systems on Proxmox VE that can be cloned and deployed via cloud-init or other methods.

## Prerequisites

Before using this skill, ensure the following are configured.

### 1. Packer Installation

Verify Packer is installed:
```bash
packer version
```

If not installed, install via package manager:
```bash
# Debian/Ubuntu
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install packer

# macOS
brew tap hashicorp/tap
brew install hashicorp/tap/packer
```

### 2. Proxmox Connection Details

Packer needs to authenticate to Proxmox. Reuse the same environment variables as the proxmox-manager skill:

- `PVE_HOST`: Proxmox host IP/hostname (e.g., `192.168.1.100`)
- `PVE_TOKEN_ID`: API token ID in format `user@realm!tokenname` (e.g., `root@pam!packer-token`)
- `PVE_TOKEN_SECRET`: The token secret UUID

If these aren't set, ask the user to provide them:
```bash
export PVE_HOST="<proxmox-host>"
export PVE_TOKEN_ID="<user@realm!tokenname>"
export PVE_TOKEN_SECRET="<token-secret>"
```

### 3. Required Plugins

The Proxmox builder plugin must be initialized before building. This happens automatically when you run `packer init`.

### 4. Project Structure

This project organizes Packer files as follows:
- `/mnt/c/Users/david/Projects/homelab/proxmox-files/templating/` - HCL2 template files
  - `linux_template.hcl` - Ubuntu/Debian Linux template with cloud-init
  - `windows_template.hcl` - Windows Server template with WinRM
- `/mnt/c/Users/david/Projects/homelab/proxmox-files/templating/scripts/` - Provisioner scripts
  - `cleanup-linux.sh` - Linux cleanup and optimization
  - `cleanup-windows.ps1` - Windows cleanup and Sysprep preparation
  - `setup-winrm.ps1` - Windows WinRM configuration
  - `autounattend.xml` - Windows unattended installation answer file

---

## Core Commands

### 1. Initialize Plugins

Always run this first in a new template directory or when adding/updating plugins:

```bash
packer init /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

This installs required plugins defined in the `required_plugins` block.

### 2. Format Templates

Format all HCL files to ensure consistent style:

```bash
packer fmt -diff /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/
```

Use `-check` to verify formatting without modifying files:
```bash
packer fmt -check /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/
```

### 3. Validate Templates

ALWAYS validate before building:

```bash
packer validate \
  -var "proxmox_host=${PVE_HOST}" \
  -var "proxmox_username=${PVE_TOKEN_ID%%!*}" \
  -var "proxmox_token=${PVE_TOKEN_ID##*!}" \
  -var "proxmox_token_secret=${PVE_TOKEN_SECRET}" \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

This checks for syntax errors, missing variables, and plugin compatibility issues.

### 4. Inspect Templates

View template details without building:

```bash
packer inspect /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

Shows variables, sources, provisioners, and post-processors.

### 5. Build Templates

Execute the build:

```bash
packer build \
  -var "proxmox_host=${PVE_HOST}" \
  -var "proxmox_username=${PVE_TOKEN_ID%%!*}" \
  -var "proxmox_token=${PVE_TOKEN_ID##*!}" \
  -var "proxmox_token_secret=${PVE_TOKEN_SECRET}" \
  -var "proxmox_node=pve" \
  -var "ssh_public_key=$(cat ~/.ssh/id_rsa.pub)" \
  -var "timezone=America/New_York" \
  -var "admin_username=admin" \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

Useful build flags:
- `-force`: Delete existing VM with same ID before building
- `-on-error=ask`: Prompt for action on build failure (useful for debugging)
- `-on-error=abort`: Stop immediately on error (default)
- `-only='source.proxmox-iso.ubuntu'`: Build only specific source
- `-except='source.proxmox-iso.test'`: Skip specific sources

### 6. Debug Mode

Enable verbose logging for troubleshooting:

```bash
PACKER_LOG=1 packer build \
  -var "proxmox_host=${PVE_HOST}" \
  ... \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

Save logs to file:
```bash
PACKER_LOG=1 PACKER_LOG_PATH=./packer.log packer build ...
```

---

## Template Management

### Understanding the User's Templates

#### Linux Template (`linux_template.hcl`)

**Builder**: `proxmox-iso`
- Uses Ubuntu autoinstall via boot command
- Serves HTTP directory for cloud-init configuration
- SSH communicator with 20-minute timeout
- Creates cloud-init enabled template

**Key variables**:
- `proxmox_host`, `proxmox_node`, `proxmox_username`, `proxmox_token`, `proxmox_token_secret`
- `ssh_public_key`, `timezone`, `admin_username`, `enable_docker`

**Provisioner chain**:
1. Wait for cloud-init completion
2. Install QEMU guest agent
3. Configure timezone
4. Install essential packages
5. Create admin user
6. Configure SSH keys
7. Harden SSH configuration
8. Configure fail2ban
9. Install Docker (conditional)
10. Configure automatic security updates
11. Install monitoring tools (sysstat, node_exporter)
12. Configure log rotation
13. Run cleanup script
14. Display system information

**Boot command**: Boots into Ubuntu installer, passes autoinstall datasource via HTTP

#### Windows Template (`windows_template.hcl`)

**Builder**: `proxmox-iso`
- Uses autounattend.xml for unattended Windows installation
- Mounts VirtIO drivers ISO and setup CD
- WinRM communicator with SSL (insecure mode)
- Includes EFI and TPM configuration

**Key variables**:
- Same Proxmox variables as Linux template
- `winrm_username`, `winrm_password`

**Provisioner chain**:
1. Install QEMU guest agent from VirtIO ISO
2. Run cleanup script
3. Execute Sysprep to generalize the image

**Additional ISOs**: VirtIO drivers, custom CD with autounattend.xml and setup scripts

### Creating New Templates

When creating a new template:

1. **Start with an existing template** as a base (copy `linux_template.hcl` or `windows_template.hcl`)
2. **Modify variables** for the new OS/configuration
3. **Adjust the boot command** if using a different OS or installer
4. **Update provisioners** to install required software
5. **Test incrementally**: validate, then build with `-on-error=ask`

### Variables Best Practices

**Always use variables for**:
- Credentials (mark as `sensitive = true`)
- Node names, storage pools, network bridges
- VM IDs, VM names, resource allocations
- ISO file paths (use data sources for AMI-style source image selection)

**Use locals for**:
- Computed values (e.g., `local.timestamp = formatdate("YYYY-MM-DD", timestamp())`)
- String interpolation and templating

**Use data sources for**:
- Dynamically selecting source ISOs or base images (not used in current templates, but recommended)

---

## Common Workflows

### Building a Linux Template

1. **Set connection details**:
```bash
export PVE_HOST="192.168.1.100"
export PVE_TOKEN_ID="root@pam!packer-token"
export PVE_TOKEN_SECRET="<your-secret>"
```

2. **Initialize plugins**:
```bash
packer init /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

3. **Validate**:
```bash
packer validate \
  -var "proxmox_host=${PVE_HOST}" \
  -var "proxmox_username=${PVE_TOKEN_ID%%!*}" \
  -var "proxmox_token=${PVE_TOKEN_ID##*!}" \
  -var "proxmox_token_secret=${PVE_TOKEN_SECRET}" \
  -var "proxmox_node=pve" \
  -var "ssh_public_key=$(cat ~/.ssh/id_rsa.pub)" \
  -var "timezone=America/New_York" \
  -var "admin_username=admin" \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

4. **Build**:
```bash
packer build \
  -var "proxmox_host=${PVE_HOST}" \
  -var "proxmox_username=${PVE_TOKEN_ID%%!*}" \
  -var "proxmox_token=${PVE_TOKEN_ID##*!}" \
  -var "proxmox_token_secret=${PVE_TOKEN_SECRET}" \
  -var "proxmox_node=pve" \
  -var "ssh_public_key=$(cat ~/.ssh/id_rsa.pub)" \
  -var "timezone=America/New_York" \
  -var "admin_username=admin" \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

5. **Verify**: After build completes, check Proxmox UI for the new template

### Building a Windows Template

Similar to Linux, but with Windows-specific variables:

```bash
packer build \
  -var "proxmox_host=${PVE_HOST}" \
  -var "proxmox_username=${PVE_TOKEN_ID%%!*}" \
  -var "proxmox_token=${PVE_TOKEN_ID##*!}" \
  -var "proxmox_token_secret=${PVE_TOKEN_SECRET}" \
  -var "proxmox_node=pve" \
  -var "winrm_username=Administrator" \
  -var "winrm_password=YourSecurePassword" \
  /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/windows_template.hcl
```

### Formatting All Templates

```bash
packer fmt -recursive /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/
```

### Debugging a Failed Build

1. **Enable debug logging**:
```bash
PACKER_LOG=1 PACKER_LOG_PATH=./packer-debug.log packer build ...
```

2. **Use `-on-error=ask`** to pause on failure:
```bash
packer build -on-error=ask ...
```

3. **Check the log file** for the exact error
4. **Connect to the VM** if it's still running (SSH/WinRM) to inspect state
5. **Fix the issue** in the template or provisioner script
6. **Re-validate and rebuild**

---

## Proxmox Builder Specifics

### Connection Configuration

The `proxmox-iso` builder connects to Proxmox via API:

```hcl
source "proxmox-iso" "example" {
  proxmox_url              = "https://${var.proxmox_host}:8006/api2/json"
  username                 = "${var.proxmox_username}"
  token                    = "${var.proxmox_token}!${var.proxmox_token_secret}"
  insecure_skip_tls_verify = true

  node = "${var.proxmox_node}"
  # ...
}
```

**Key settings**:
- `insecure_skip_tls_verify = true`: Required for self-signed certs (Proxmox default)
- Token format: `token_name!token_secret`
- Username format: `user@realm` (not including the token name)

### Storage and Disk Configuration

```hcl
disks {
  disk_size    = "20G"
  storage_pool = "local-lvm"
  type         = "scsi"
  format       = "raw"
  ssd          = true
  discard      = true
  io_thread    = true
}
```

**Best practices**:
- Use `raw` format for performance
- Enable `ssd`, `discard`, and `io_thread` for NVMe/SSD storage
- Use SCSI controller (`scsi_controller = "virtio-scsi-pci"`) for better performance

### Network Configuration

```hcl
network_adapters {
  model    = "virtio"
  bridge   = "vmbr0"
  firewall = false
}
```

**Best practices**:
- Use `virtio` model for best performance
- Disable firewall during build (`firewall = false`) to avoid connectivity issues

### Cloud-Init (Linux)

```hcl
cloud_init              = true
cloud_init_storage_pool = "local-lvm"
```

Creates a cloud-init drive that allows post-deployment customization (hostname, SSH keys, network config).

### EFI and TPM (Windows)

```hcl
efi_config {
  efi_storage_pool  = "local-lvm"
  efi_type          = "4m"
  pre_enrolled_keys = true
}

tpm_storage_pool = "local-lvm"
```

Required for modern Windows installations (Windows 11, recent Server versions).

### Boot Commands

#### Linux (Ubuntu autoinstall)

```hcl
boot_command = [
  "<wait><wait><wait>",
  "c<wait>",
  "linux /casper/vmlinuz --- autoinstall ds='nocloud-net;s=http://{{ .HTTPIP }}:{{ .HTTPPort }}/' ",
  "<enter><wait>",
  "initrd /casper/initrd<enter><wait>",
  "boot<enter>"
]

boot      = "c"
boot_wait = "5s"

http_directory = "http"
```

**How it works**:
- Interrupts GRUB by pressing `c`
- Passes kernel parameters including autoinstall datasource URL
- Packer serves `http_directory` on `{{ .HTTPIP }}:{{ .HTTPPort }}`
- Place `user-data` and `meta-data` files in the `http/` directory

#### Windows (autounattend.xml)

```hcl
additional_iso_files {
  device           = "sata4"
  iso_storage_pool = "local-lvm"
  cd_files = [
    "./scripts/autounattend.xml",
    "./scripts/setup-winrm.ps1"
  ]
  cd_label = "SETUP"
}
```

**How it works**:
- Windows installer automatically searches for `autounattend.xml` on all drives
- The XML file provides answers to installation prompts
- Runs `setup-winrm.ps1` at first boot to enable WinRM for Packer

### Communicators

#### SSH (Linux)

```hcl
ssh_username           = "packer"
ssh_password           = "packer"
ssh_timeout            = "20m"
ssh_handshake_attempts = 20
```

**Best practices**:
- Use a temporary SSH user created during installation (deleted in cleanup)
- Set generous timeout (20m+) for cloud-init to complete
- Increase `ssh_handshake_attempts` if SSH service starts slowly

#### WinRM (Windows)

```hcl
communicator   = "winrm"
winrm_username = "${var.winrm_username}"
winrm_password = "${var.winrm_password}"
winrm_timeout  = "30m"
winrm_use_ssl  = true
winrm_insecure = true
```

**Best practices**:
- Enable WinRM in autounattend.xml or via script
- Use SSL but set `winrm_insecure = true` (self-signed cert)
- Set long timeout (30m+) for Windows updates and reboots

---

## Provisioners

### Shell Provisioner (Linux)

**Inline commands**:
```hcl
provisioner "shell" {
  inline = [
    "sudo apt-get update",
    "sudo apt-get install -y qemu-guest-agent"
  ]
}
```

**Script file**:
```hcl
provisioner "shell" {
  script = "scripts/cleanup-linux.sh"
}
```

**Best practices**:
- Use `inline` for simple commands
- Use `script` for complex logic or reusable tasks
- Always use `sudo` if needed (Packer doesn't run as root by default)
- Add `pause_before = "10s"` if a service needs time to start

### PowerShell Provisioner (Windows)

**Inline commands**:
```hcl
provisioner "powershell" {
  inline = [
    "Write-Host 'Installing software...'",
    "Install-WindowsFeature -Name Web-Server"
  ]
}
```

**Script file**:
```hcl
provisioner "powershell" {
  script = "scripts/cleanup-windows.ps1"
}
```

### File Provisioner

Upload files before executing scripts:

```hcl
provisioner "file" {
  source      = "files/config.json"
  destination = "/tmp/config.json"
}
```

### Provisioner Order

Provisioners run in the order defined. Common pattern:

1. **Wait for system readiness** (cloud-init, Windows updates)
2. **Install guest agent** (QEMU guest agent)
3. **System configuration** (timezone, hostname, users)
4. **Install software** (Docker, monitoring tools, etc.)
5. **Harden configuration** (SSH, firewall, updates)
6. **Cleanup** (logs, temp files, history, SSH keys)
7. **Finalize** (Sysprep for Windows, cloud-init cleanup for Linux)

---

## Error Handling

### Common Build Failures

#### 1. SSH/WinRM Timeout

**Error**: `Timeout waiting for SSH/WinRM to become available`

**Causes**:
- Firewall blocking port 22 (SSH) or 5986 (WinRM)
- SSH/WinRM service not started
- Wrong username/password
- Network configuration issue

**Debugging**:
```bash
# Check Proxmox VM console (via UI or SSH)
ssh root@proxmox-host "qm terminal <vmid>"

# Verify network connectivity
ping <vm-ip>

# Check if SSH port is open
nc -zv <vm-ip> 22

# Check Packer debug logs
PACKER_LOG=1 packer build ...
```

**Fixes**:
- Increase `ssh_timeout` or `winrm_timeout`
- Verify boot command is correct (OS installer starts)
- Check `autounattend.xml` or cloud-init config
- Ensure network bridge is correct (`vmbr0`)
- For Windows: verify WinRM setup script runs successfully

#### 2. Boot Command Issues

**Error**: Installer doesn't start, wrong kernel parameters, GRUB timeout

**Causes**:
- Wrong boot command for OS version
- `http_directory` not accessible
- Typo in boot parameters

**Debugging**:
- Use Proxmox console to watch boot process
- Check Packer HTTP server logs (shown in debug output)
- Manually type boot command in GRUB to test

**Fixes**:
- Adjust `boot_wait` if GRUB appears too quickly/slowly
- Verify `http_directory` contains correct files
- Check boot command syntax (e.g., `<enter>` vs `<return>`)

#### 3. Provisioner Script Failures

**Error**: Provisioner exited with non-zero status

**Causes**:
- Script error (syntax, missing dependency, permission denied)
- File not found
- Network issue (can't download packages)

**Debugging**:
```bash
# Use -on-error=ask to keep VM running
packer build -on-error=ask ...

# SSH into the VM manually
ssh packer@<vm-ip>

# Run the failing script manually
sudo bash -x /tmp/script.sh
```

**Fixes**:
- Add error handling to scripts (`set -e`, check exit codes)
- Verify file paths are correct
- Add retries for network operations (apt-get, curl)
- Use `pause_before` to ensure services are ready

#### 4. Authentication Failures

**Error**: `401 Unauthorized` or `Permission denied`

**Causes**:
- Wrong API token
- Token user lacks permissions
- Token expired

**Fixes**:
```bash
# Test API token manually
curl -k -H "Authorization: PVEAPIToken=${PVE_TOKEN_ID}=${PVE_TOKEN_SECRET}" \
  "https://${PVE_HOST}:8006/api2/json/version"

# Verify token permissions (on Proxmox host)
pveum user token list root@pam

# Create new token with correct permissions
pveum user token add root@pam packer-token --privsep=0
```

#### 5. ISO Not Found

**Error**: `ISO file not found` or `Storage pool does not exist`

**Causes**:
- ISO not uploaded to Proxmox
- Wrong storage pool name
- Wrong ISO filename

**Fixes**:
```bash
# List ISOs on Proxmox storage
ssh root@proxmox-host "pvesm list local --content iso"

# Upload ISO to Proxmox
scp ubuntu-22.04.iso root@proxmox-host:/var/lib/vz/template/iso/

# Verify storage pool exists
ssh root@proxmox-host "pvesm status"
```

#### 6. VM ID Already Exists

**Error**: `VM <vmid> already exists`

**Causes**:
- Previous build didn't clean up
- Conflicting VM ID

**Fixes**:
- Use `-force` flag to delete existing VM before building
- Choose a different `vm_id`
- Manually delete the VM via Proxmox UI or API

---

## Safety Rules

### Always validate before building

**NEVER** run `packer build` without first running `packer validate`. Validation catches syntax errors, missing variables, and plugin issues before wasting time on a build.

### Confirm before overwriting templates

If a template with the same VM ID already exists:
1. Ask the user if they want to overwrite it
2. Explain what will be deleted
3. Use `-force` flag only after confirmation

### Never hardcode credentials

- Use variables for all credentials
- Mark sensitive variables: `sensitive = true`
- Never commit credentials to version control
- Use environment variables or `.pkrvars.hcl` files (add to `.gitignore`)

### Test incrementally

When creating a new template:
1. Start with minimal provisioners
2. Build and verify each step works
3. Add more provisioners incrementally
4. Use `-on-error=ask` during development

### Clean up failed builds

Packer doesn't always clean up VMs on failure. After a failed build:
```bash
# Check for leftover VMs
ssh root@proxmox-host "qm list | grep packer"

# Delete if needed
ssh root@proxmox-host "qm destroy <vmid>"
```

### Back up working templates

Before making major changes to a working template:
1. Create a backup copy of the HCL file
2. Use version control (git) to track changes
3. Tag working versions: `git tag packer-linux-v1.0`

---

## Variable Files

Instead of passing variables via `-var` flags, use variable files:

**Create `variables.auto.pkrvars.hcl`**:
```hcl
proxmox_host          = "192.168.1.100"
proxmox_node          = "pve"
proxmox_username      = "root@pam"
proxmox_token         = "packer-token"
proxmox_token_secret  = "your-secret-here"

ssh_public_key = "ssh-rsa AAAAB3..."
timezone       = "America/New_York"
admin_username = "admin"
enable_docker  = true
```

**Add to `.gitignore`**:
```
*.auto.pkrvars.hcl
```

**Build with variable file** (auto-loaded):
```bash
packer build /mnt/c/Users/david/Projects/homelab/proxmox-files/templating/linux_template.hcl
```

Or specify explicitly:
```bash
packer build -var-file=variables.pkrvars.hcl ...
```

---

## Upgrade JSON to HCL2

If you have legacy JSON templates, convert them to HCL2:

```bash
packer hcl2_upgrade template.json
```

This creates `template.json.pkr.hcl`. Review and refine the output (the converter is not perfect).

---

## Response Style

- **Intermediate user**: Assume familiarity with Packer concepts; explain Proxmox-specific details
- **Be proactive**: After a successful build, suggest testing the template (clone and deploy)
- **Show commands**: Display the full `packer build` command with all variables so the user can reproduce it
- **Format output**: Present validation errors and build logs clearly
- **Warn about destructive actions**: Confirm before using `-force` or overwriting existing templates
- **Debug systematically**: When builds fail, check in order: network → auth → boot command → provisioners
