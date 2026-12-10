# Ansible Home Lab Infrastructure

Infrastructure automation for home lab environment managing Ubuntu servers,
Raspberry Pi devices, Proxmox VE hypervisors, and Kubernetes clusters.

Against my better judgement, I'm making this repository public. I have removed
all the secrets. Yes, it does contain information that is specific to, and
provides knowledge of, my internal network, but I don't think anything too bad.

This is a far from complete project, very much a work in progress. It doesn't
include all of my work yet, just stuff that I had put in this directory already
as tested(ish). I will continue over time to migrate more of my lab work here
as I get a chance to clean it up.

## Operations

### Host and Group Configuration

```bash
# Configure host groups (common role)
ansible-playbook playbooks/ssh/common-ubuntu.yaml
ansible-playbook playbooks/ssh/common-k3s-prod.yaml
ansible-playbook playbooks/ssh/common-rpi.yaml

# Configure specific individual hosts
ansible-playbook playbooks/ssh/host-adambalm.yaml
ansible-playbook playbooks/ssh/host-backup.yaml
ansible-playbook playbooks/ssh/host-smb.yaml

# Include system updates
ansible-playbook playbooks/ssh/common-ubuntu.yaml -e apt_dist_upgrade=true
ansible-playbook playbooks/ssh/host-backup.yaml -e apt_dist_upgrade=true

# Target specific hosts or groups
ansible-playbook playbooks/ssh/common-ubuntu.yaml -l <hostname>
ansible-playbook playbooks/ssh/common-ubuntu.yaml -l <host1>,<host2>

# LLM host upgrades (AMD GPU setup, Docker, Ollama, Open WebUI, Portainer)
ansible-playbook playbooks/ssh/host-<llm-host>.yaml -e llm_upgrade_all=true
ansible-playbook playbooks/ssh/host-<llm-host>.yaml -e llm_upgrade_component=<component>
# Available components: docker, ollama, openwebui, portainer

# UniFi OS Server upgrade (ui-network host)
ansible-playbook playbooks/ssh/host-ui-network.yaml -e ui_network_upgrade=true

# Discovery commands
ls playbooks/ssh/          # List all SSH playbooks
ansible-inventory --graph  # View host organization
```

### K3s Application Updates

```bash
# Unified update playbook for all K3s applications
# app_name is the {app}-{instance} key from k3s_applications.yml
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=grafana-prod
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=traefik-prod

# Apps on other clusters have their own {app}-{instance} entries with k8s_context set
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=<app>-<instance>
```

### ESPHome Device Updates

```bash
# Upgrade all ESPHome devices
ansible-playbook playbooks/esphome/upgrade-esphome.yaml

# Upgrade specific device or pattern
ansible-playbook playbooks/esphome/upgrade-esphome.yaml -e target_pattern=<device-name>

# Skip build cache cleanup
ansible-playbook playbooks/esphome/upgrade-esphome.yaml -e esphome_clean_build=false
```

### Proxmox Snapshot Management

```bash
# Snapshot all k3s-prod VMs (creates pre-upgrade-YYYYMMDD snapshots)
ansible-playbook playbooks/ops-proxmox-snapshot-k3s.yaml

# Same, without the Todoist cleanup reminder (or change its due date)
ansible-playbook playbooks/ops-proxmox-snapshot-k3s.yaml -e snapshot_todoist_reminder=false
ansible-playbook playbooks/ops-proxmox-snapshot-k3s.yaml -e snapshot_reminder_days=5

# List all VM/LXC snapshots cluster-wide
ansible-playbook playbooks/ops-proxmox-snapshots.yaml

# Delete all snapshots cluster-wide
ansible-playbook playbooks/ops-proxmox-snapshots.yaml -e delete_snapshots=true
```

The k3s snapshot step (standalone or as part of the cluster upgrade pre-flight)
is safe to re-run: VMs that already have a `pre-upgrade-*` snapshot are
skipped. When it does take snapshots, it also adds a Todoist task, due in 2
days by default, as a reminder to remove them, so each set of snapshots gets
exactly one reminder. The reminder is best-effort: if Todoist is unreachable,
the playbook prints a warning and continues.

### Cluster Upgrade

Rolling upgrade of the Proxmox cluster, the Ubuntu k3s VMs, and k3s itself.
Includes a pre-flight health gate (with automatic k3s-prod VM snapshots),
post-drain pod snapshots, and operator confirmation prompts throughout.

```bash
# With a k3s upgrade
ansible-playbook playbooks/ops-upgrade-cluster.yaml \
  -e k3s_target_version=<version>

# PVE/VM upgrade only - omit k3s_target_version to skip the k3s install step
ansible-playbook playbooks/ops-upgrade-cluster.yaml

# Run unattended (skip pause prompts)
ansible-playbook playbooks/ops-upgrade-cluster.yaml \
  -e k3s_target_version=<version> -e interactive_mode=false

# Resume after a failure (maintenance already active)
ansible-playbook playbooks/ops-upgrade-cluster.yaml \
  -e k3s_target_version=<version> -e skip_preflight=true

# Concurrent network upgrade: extra pause per pair after each Proxmox node
# reboots, before its VMs/LXCs and k3s VM are started back up
ansible-playbook playbooks/ops-upgrade-cluster.yaml \
  -e k3s_target_version=<version> -e network_upgrade_pause=true
```

Pre-flight snapshots all k3s-prod VMs, checks opnsense location, then pauses
for operator confirmation. At the pre-flight pause, answer `skip` if resuming
after a failure where maintenance setup (alerts muted, noout set, etc.) is
already active. Setup order: mute alerts, stop iotawatt-sync, set Ceph noout,
enable CNPG maintenance. Each pair opens with a pre-pair status snapshot, a
live discovery of any other running VMs/LXCs on that Proxmox node (with an
operator confirmation before shutdown), and an operator pause; after drain a
pod snapshot is shown before the Ubuntu upgrade begins; a second pause gates
the PVE reboot; after the PVE reboots (and, optionally, an extra pause there
for a concurrent network upgrade's manual steps, before anything is started
back up), the discovered VMs/LXCs on that node
are started before the k3s VM to ensure mounts are available. The pve11 pair
additionally migrates opnsense to pve12 with a network connectivity test
before and after. Post-flight pauses for a final
cluster review, then reverses maintenance gates and waits for Ceph HEALTH_OK;
alerts are unmuted last.

### Standalone K3s Upgrade

In-place k3s version upgrade with no drain and no reboot - workloads keep
running across the restart. Use this when only k3s needs upgrading; use the
full cluster upgrade above when the Ubuntu VMs also need a kernel/apt
dist-upgrade (which requires a reboot). Nodes upgrade one at a time, each
waiting for cluster Ready before the next.

```bash
# Upgrade all k3s-prod nodes in place
ansible-playbook playbooks/ops-k3s-upgrade.yaml -e k3s_target_version=<version>

# Target a single node (or comma-separated list)
ansible-playbook playbooks/ops-k3s-upgrade.yaml -e k3s_target_version=<version> -l k3s-prod-13
```

### Calico CNI Upgrade

Upgrades Calico following Tigera's operator-based upgrade procedure (CRDs +
operator manifest applied server-side, then waits for the Calico
TigeraStatus to report `Available`).

```bash
ansible-playbook playbooks/k3s/update-calico.yaml -e calico_target_version=<version>
```

### Maintenance Mode

```bash
# Enable maintenance mode (mutes all alerts: Graylog, Alertmanager, Uptime Kuma, Home Assistant)
ansible-playbook playbooks/ops-maintenance-mode.yaml -e maintenance_action=enable

# Disable maintenance mode (unmutes all alerts)
ansible-playbook playbooks/ops-maintenance-mode.yaml -e maintenance_action=disable

# Target specific alert system (graylog, alertmanager, uptime-kuma, home-assistant)
ansible-playbook playbooks/ops-maintenance-mode.yaml \
  -e maintenance_action=enable -e target=graylog

# Customize silence duration (default: 2 hours)
ansible-playbook playbooks/ops-maintenance-mode.yaml \
  -e maintenance_action=enable -e duration_hours=4

# Silence a single Alertmanager alert (default: 1 hour)
ansible-playbook playbooks/ops-maintenance-mode-single.yaml \
  -e 'alert_name="Node Exporter - CPU High"'
ansible-playbook playbooks/ops-maintenance-mode-single.yaml \
  -e 'alert_name="Node Exporter - CPU High"' -e duration_hours=2

# Remove a single alert silence early
ansible-playbook playbooks/ops-maintenance-mode-single.yaml \
  -e 'alert_name="Node Exporter - CPU High"' -e silence_action=disable
```

### Kernel Cleanup

Removes old kernels from Ubuntu servers that have moved to the HWE kernel. The
GA kernel meta-packages are removed (so old-series kernels stop being pulled in
on upgrade), every kernel package below the minimum major version is purged,
and leftover config-only kernel entries are cleaned up. The running kernel and
one previous kernel of the current series are kept. Only the `ubuntu` group is
targeted; hosts not running a new enough kernel fail the safety check and are
left untouched.

```bash
# Preview, then run across all Ubuntu servers (one host at a time)
ansible-playbook playbooks/ops-cleanup-kernels.yaml --check
ansible-playbook playbooks/ops-cleanup-kernels.yaml

# Single host, or a different minimum kernel major version (default: 7)
ansible-playbook playbooks/ops-cleanup-kernels.yaml -l dev
ansible-playbook playbooks/ops-cleanup-kernels.yaml -e kernel_cleanup_min_major=8
```

### Shell Environment

Sets up zsh with [zinit](https://github.com/zdharma-continuum/zinit),
[Starship](https://starship.rs/), [zoxide](https://github.com/ajeetdsouza/zoxide)
and [fzf](https://github.com/junegunn/fzf) for `root` and `dang`. The common
role runs this as part of a normal run; this playbook runs only the shell part.

```bash
ansible-playbook playbooks/ops-configure-shell.yaml
ansible-playbook playbooks/ops-configure-shell.yaml -l morgspi

# Upgrade a tool (or bump the default in roles/common/defaults/main.yml)
ansible-playbook playbooks/ops-configure-shell.yaml -e shell_fzf_version=<version>
```

### K3s Node Kernel Settings

Applies the k3s node sysctls (inotify limits, and IPv6 forwarding and router
advertisement handling for Thread/Matter) without running the rest of the
common role. The common role applies the same settings on a normal run.

```bash
ansible-playbook playbooks/ops-configure-k3s-node.yaml --check --diff
ansible-playbook playbooks/ops-configure-k3s-node.yaml
ansible-playbook playbooks/ops-configure-k3s-node.yaml -l <host>
```

### Supporting Operations

```bash
# Vault operations
ansible-vault edit inventories/group_vars/all/vault.yml
ansible-vault view inventories/group_vars/all/vault.yml
ansible-vault encrypt inventories/group_vars/all/vault.yml

# Inventory and connectivity
ansible-inventory --list
ansible-inventory --graph
ansible all -m ping
ansible <group> -m ping

# Validate a playbook without running it
ansible-playbook <playbook>.yaml --syntax-check

# Discover operational playbooks (cluster upgrades, maintenance, testing)
ls playbooks/ops-*.yaml
```

## Infrastructure Overview

- **Ubuntu Servers**: General purpose servers (ui-network, backup, dev, adambalm)
- **Raspberry Pi**: IoT and edge services (Home Assistant, NUT UPS monitoring)
- **Kubernetes**: k3s production cluster with Ceph storage
- **Proxmox VE**: Virtualization platform hosts
- **LXC Containers**: Lightweight application containers (smb)

## Key Features

- **Clear playbook naming**: `common-*` for groups, `host-*` for specific servers
- **Service-based configuration**: Hosts define their roles via `services` variables
- **Unified update architecture**: Single playbook for all K3s application updates
- **Per-host node_exporter collectors**: Set `node_exporter_extra_collectors`
  (e.g. `['drm']` for AMD GPU load/VRAM) in the inventory
- **Optional system updates**: Add `-e apt_dist_upgrade=true` to any playbook using
  common role (also runs a best-effort zinit and zinit plugin update)
- **Centralized alert management**: Control alerts across Graylog, Alertmanager,
  and Uptime Kuma
- **Secure secret management**: ansible-vault encrypted credentials
- **Automated storage mounting**: SMB media shares and Ceph distributed storage
- **AWX compatible**: Native Ansible implementation works in both local and AWX
  environments

## Documentation

- **[CLAUDE.md](CLAUDE.md)**: AI assistant working instructions, plus
  playbook behavior/internals not covered here
- **[ANSIBLE.md](ANSIBLE.md)**: Detailed technical documentation and
  architecture
- **[docs/runbook-cluster-upgrade.md](docs/runbook-cluster-upgrade.md)**:
  Operator checklist for a cluster upgrade maintenance window, both via
  Ansible and manual fallback

## Repository Structure

```text
├── inventories/
│   ├── hosts.yml           # Host inventory and group definitions
│   └── group_vars/         # Group-specific variables
│       └── all/
│           ├── common.yml          # Common variables
│           ├── k3s_applications.yml # K3s app definitions
│           └── vault.yml           # Encrypted secrets
├── playbooks/              # Main execution playbooks
│   ├── ssh/                # SSH host configuration
│   ├── k3s/                # Kubernetes app updates
│   ├── esphome/            # ESPHome device updates
│   └── ops-*.yaml          # Operational tasks
├── roles/                  # Ansible roles
│   ├── backup/             # Backup server configuration
│   ├── common/             # Shared configuration (packages, users, mounts)
│   ├── llm/                # GPU/AI server setup
│   ├── rpi/                # Raspberry Pi configuration
│   ├── samba/              # Samba file server
│   ├── ui-network/         # UniFi Network controller
│   └── ui-protect/         # UniFi Protect
├── tasks/                  # Reusable task modules
├── files/                  # Static configuration files
└── host_vars/              # Host-specific overrides
```

## Requirements

- Ansible 2.9+
- SSH key authentication configured
- Vault password file at `~/.ansible/.vault-pass` (for local execution)
- Git submodules initialized:
  - `files/k3s-config/` - Kubernetes manifest configurations

## AWX/Tower Compatibility

Playbooks are designed to run both locally and on AWX/Ansible Tower. Variables
use an `awx_*` prefix pattern with fallback to vault/local defaults, allowing
AWX to use its native credential management while maintaining local vault file
support.
