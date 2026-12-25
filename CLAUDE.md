# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## Git Commit Policy

**IMPORTANT**: Never create git commits without explicitly asking the user
first. Always present changes and wait for user approval before committing.

## Must-Know Rules

- **Never reboot an undrained `k3s_prod` host**: it hangs in shutdown on its
  Ceph mounts. Use `ops-upgrade-cluster.yaml`, which drains first.
- **A k3s node must be on the HWE 7.0 kernel before the common role runs on
  it.**
- **Push k3s-config changes before running an update job**: `update-app.yaml`
  re-clones k3s-config from GitHub `main` on each run, so it only sees what has
  been pushed there. It deletes the local `files/k3s-config/` first, so
  uncommitted work in it is lost.
- **Never pass `-e k3s_config_base_path` to `update-app.yaml`**: it deletes that
  directory and clones k3s-config into it, and app paths ignore the override.

## Detailed Docs

Read the matching doc before working in its area:

<!-- markdownlint-disable MD013 -->

| Doc | Covers | Read it |
| --- | --- | --- |
| [docs/cluster-upgrade-internals.md](docs/cluster-upgrade-internals.md) | Upgrade sequence, pauses, CNPG switchover, MetalLB handover, task naming, alert muting | Before changing `ops-upgrade-cluster.yaml`, any `ops-upgrade-cluster-*` task, or the maintenance mode playbooks |
| [docs/host-configuration.md](docs/host-configuration.md) | Kernel cleanup, zsh setup, apt reboots, `services`, node_exporter, k3s node sysctls, SATA power policy, SMB/Ceph mounts, Samba | Before changing the common or samba roles, `ops-cleanup-kernels.yaml`, or anything that upgrades, reboots or mounts storage on a host |
| [docs/k3s-updates.md](docs/k3s-updates.md) | `update-app.yaml` and its deployment methods, standalone k3s upgrade, Calico, Vault pod delete and unseal | Before adding or changing a k3s app entry, a `k3s-update-*` task, `ops-k3s-upgrade.yaml`, or the Vault playbooks |
| [docs/runbook-cluster-upgrade.md](docs/runbook-cluster-upgrade.md) | Cluster upgrade commands, options, operator checklist, manual fallback | Before running or resuming a cluster upgrade, or when changing its options or steps |

<!-- markdownlint-enable MD013 -->

## Commands

See [README.md](README.md) for the full command reference: SSH host/group
operations, ESPHome updates, K3s application updates, standalone k3s upgrade,
Calico CNI upgrade, maintenance mode, and supporting operations (vault,
inventory, validation). Cluster upgrade commands and options are in
[docs/runbook-cluster-upgrade.md](docs/runbook-cluster-upgrade.md).

## Configuration Management

- **k3s-config submodule** (`files/k3s-config/`): Kubernetes manifests, managed
  as a separate Git repository
- **Relative paths**: All playbooks use `{{ playbook_dir }}` for portable
  submodule references
- **Vault password**: Automatically loaded from `~/.ansible/.vault-pass`
- **Vault variables**: Automatically loaded for all playbooks from
  `inventories/group_vars/all/vault.yml`, next to the inventory file. On AWX
  they come from its credential system instead and need no explicit loading.
- **SSH optimization**: ControlMaster enabled for connection reuse
- **Python interpreter**: Set to `auto_silent` to suppress discovery warnings
- **Host key checking**: Enabled (Ansible default)

## Dual-Environment Playbook Design

**IMPORTANT**: All playbooks must be designed to run in both local Ansible and
AWX environments.

1. All configurable values check for an `awx_*` variable first, then fall back
   to a sensible local default:
   `k3s_context: "{{ awx_k3s_context | default('k3s-prod') }}"`
2. Avoid hardcoded paths or values that differ between environments
3. Document both usage patterns in the playbook header comments:

```yaml
# Usage:
#   Local:  ansible-playbook playbooks/k3s/example.yaml
#   AWX:    Run as job template (no additional configuration required)
```

**K3s config paths**: `k3s_config_base_path` in
`inventories/group_vars/all/common.yml` is relative to `playbook_dir`, so it is
only correct for playbooks directly in `playbooks/`; `update-app.yaml` sets its
own. Manifests follow
`{k3s_config_base_path}/{service_name}/manifests/{service_name}-{context_suffix}.yaml`.
In playbooks:

- **Manifest playbooks**: Use
  `{{ playbook_dir }}/../../files/k3s-config/{service}/manifests/{service}-{context}.yaml`
- **Helm playbooks**: Use
  `{{ playbook_dir }}/../../files/k3s-config/{service}/helm/` for chart paths
  and values files

**Overrides**: Configuration can be overridden per-playbook or via command line:

```bash
# Override the default context (ignored by apps that set k8s_context)
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=grafana-prod \
  -e k3s_default_context="k3s-dev"
```

## Secret Management

All secrets follow one pattern that works in both local Ansible (vault
variables) and AWX (injected `awx_*` variables take precedence):

1. Store the secret in `inventories/group_vars/all/vault.yml` with a descriptive
   `vault_*` name
2. In the playbook/role, use `set_fact` to check the AWX variable first, then
   fall back to the vault variable
3. Use the fact in your tasks

```yaml
- name: Set credentials from AWX or vault
  ansible.builtin.set_fact:
    proxmox_api_token_id: >-
      {{ awx_proxmox_api_token_id
         | default(vault_proxmox_api_token_id | default('')) }}
    proxmox_api_token_secret: >-
      {{ awx_proxmox_api_token_secret
         | default(vault_proxmox_api_token_secret | default('')) }}

- name: List virtual machines
  community.proxmox.proxmox_vm_info:
    api_token_id: "{{ proxmox_api_token_id }}"
    api_token_secret: "{{ proxmox_api_token_secret }}"
```

**Proxmox API host**: `community.proxmox` >= 2.0.0 verifies TLS certificates by
default, and the Proxmox node certs are only valid for the FQDN. Always pass
`api_host: "<node>.{{ proxmox_api_domain }}"` (defined in `common.yml`), never
the bare short name; `node:` stays the short Proxmox node name.

**Examples in the codebase**:

- [roles/backup/tasks/main.yml](roles/backup/tasks/main.yml): OPNsense and SSH
  credentials
- [roles/common/tasks/mount-smb.yaml](roles/common/tasks/mount-smb.yaml): CIFS
  credentials
- [roles/ui-network/tasks/main.yaml](roles/ui-network/tasks/main.yaml): SSH
  public key
- [playbooks/ops-proxmox-maintenance-on.yaml](playbooks/ops-proxmox-maintenance-on.yaml):
  Proxmox API credentials

## Playbook Naming Conventions

- **SSH playbooks** (`playbooks/ssh/`): idempotent (initial setup and ongoing
  management), with usage headers that include invocation examples
  - `common-{group}.yaml`: Apply the common role to a host group
  - `host-{hostname}.yaml`: Configure one specific server
  - `-e apt_dist_upgrade=true` runs apt update/dist-upgrade on any playbook using
    the common role; check playbook headers for role-specific upgrade variables
- **K3s application updates** (`playbooks/k3s/`): Use `update-app.yaml` with
  `-e app_name=<application>` (unified, configuration-driven approach)
- **Operations** (`playbooks/ops-*.yaml`): Follow the
  `ops-{action}-{target}.yaml` pattern
- Use `ls playbooks/` and `ls playbooks/ssh/` to discover available playbooks

## Markdown Standards

Follow all markdownlint standards when creating or maintaining Markdown files in
this project.
