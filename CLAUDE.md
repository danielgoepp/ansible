# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Git Commit Policy

**IMPORTANT**: Never create git commits without explicitly asking the user first. Always present changes and wait for user approval before committing.

## Commands

See [README.md](README.md) for the full command reference — SSH host/group
operations, ESPHome updates, K3s application updates, standalone k3s upgrade,
Calico CNI upgrade, maintenance mode, and supporting operations (vault,
inventory, validation). Cluster upgrade commands and options are in
[`docs/runbook-cluster-upgrade.md`](docs/runbook-cluster-upgrade.md). The
subsections below cover behavior and internals worth knowing before modifying
these playbooks, not command syntax.

### Cluster Upgrade

Rolling upgrade of the Proxmox cluster, the Ubuntu k3s VMs, and k3s itself.
Safety-critical playbook with operator confirmation prompts at each major step.
Commands, options, and operator checklist (both Ansible and manual fallback):
[`docs/runbook-cluster-upgrade.md`](docs/runbook-cluster-upgrade.md).

Pair upgrade order is hardcoded: `pve15+k3s-prod-15` → `pve13+k3s-prod-13` →
`pve12+k3s-prod-12` → `pve11+k3s-prod-11`. opnsense is migrated `pve11→pve12`
before the pve11 pair, then back after.

Pre-flight runs once: a health gate (opnsense on pve11), then an operator
pause before any changes. At the pause the operator can answer `yes` to run
the full maintenance setup (mute alerts, stop iotawatt-sync, set Ceph `noout`)
or `skip` to bypass setup when resuming after a failure where maintenance is
already active. iotawatt-sync is stopped via
`kubectl delete deployment` (not `kubectl delete -f`) to avoid cascading
deletion of the management namespace.

Per pair: operator pause to confirm → discover other running VMs/LXCs on
this Proxmox node (live query via `community.proxmox.proxmox_vm_info`, not a
hardcoded list — excludes this pair's k3s VM and, on the opnsense pair,
opnsense itself) → operator pause to confirm the discovered shutdown list
(only shown when the list is non-empty) → shut them down → CNPG switchover
→ drain (with MetalLB L2 handover) → post-drain pod snapshot + operator pause → apt dist-upgrade on the k3s VM
(includes a best-effort zinit and plugin update; see
[Shell Environment](#shell-environment)) →
in-place k3s install (no `--server` flag, upgrade only; skipped entirely when
`k3s_target_version` is not set) → shutdown VM →
operator pause before PVE upgrade → apt dist-upgrade + reboot PVE →
(when `network_upgrade_pause=true`, an extra operator pause here — the node
is back up but nothing has been started, giving a window for a concurrent
network upgrade's manual steps) → start
this node's discovered VMs/LXCs back up (ensures SMB mount is available before
the k3s VM starts) → start k3s VM → uncordon (removes the MetalLB exclusion)
→ wait for pods ready (operator prompt on timeout) → wait for CNPG clusters
healthy. On the
pve11 pair only: opnsense migrates `pve11→pve12` with a `ping google.com`
connectivity test and operator pause before the drain, then migrates back
after uncordon with another connectivity test (displayed, no pause — pve11 is
the last pair in the hardcoded order, so there's nothing left to confirm
before post-flight). Post-flight: operator pause
with cluster-wide health snapshot → switch CNPG primaries back to their
recorded nodes (displays `kubectl get cluster -A`) → disable Ceph `noout` → wait for Ceph HEALTH_OK →
verify all VMs/LXCs discovered during the run are running (safety net; each
pair already starts its own node's VMs/LXCs back up) → re-apply
iotawatt-sync → unmute alerts.

CNPG (`tasks/ops-upgrade-cluster-cnpg.yaml`): the primary PDBs allow 0
disruptions and storage is local-path, so instead of CNPG maintenance mode
each primary on the node is moved by a controlled switchover
(`kubectl cnpg promote`) to a ready replica on another schedulable node before
the drain. Replicas on the drained node wait for it to come back. Before the
first pair the playbook records each cluster's primary node, and post-flight
promotes back to it (on a resumed run, it records wherever the primaries are
at the resume). The health wait (`ops-upgrade-cluster-cnpg-health.yaml`)
requires phase "Cluster in healthy state", all instances ready, and
`currentPrimary == targetPrimary`. It runs before and after each switchover and
after each pair, so the next pair never starts while a replica is still
catching up. On timeout the operator must type `continue`; a bare Enter
aborts. A switchover fails if a primary has no ready replica on another node.
The health wait lives in its own file because including the main file with
`cnpg_action: health` from inside the switchover block would also change that
block's `when` and skip the include.

MetalLB (`tasks/ops-upgrade-cluster-drain.yaml`): drain leaves the speaker
DaemonSet running, so a drained node keeps announcing its L2 LoadBalancer IPs
(traefik's IP carries ingress, MQTT, SMTP, syslog and the `k3s-prod`
API name) until it goes NotReady, and they stop answering until MetalLB
notices. After the drain the node gets
`node.kubernetes.io/exclude-from-external-load-balancers=true`, the task waits
until `servicel2statuses` shows nothing announced from it, then checks every
LoadBalancer IP answers on its first TCP port. Uncordon removes the label; IPs
that moved stay where they are.

The uncordon and pods-ready checks read empty `kubectl` output as success, so
their `until` conditions also require `rc == 0`. Otherwise an API error (e.g. a
503 while k3s restarts after boot) ends the retries early or passes as "ready".

Note: the per-pair and post-PVE-reboot Ceph health checks are currently
disabled (`tasks/ops-upgrade-cluster-ceph-health.yaml` is a no-op).

Interactive mode (default) has approximately 16 operator pause points across
the full run (15 for non-pve11 pairs + 1 extra for the opnsense migrate-away
network test on the pve11 pair (the migrate-back test only displays its
result, no pause — see above) + 1 extra for the pve15 pair's VM shutdown-list
confirmation, minus 1 because the last pair's "Continue to next pair?" pause
is skipped — there's nothing left to confirm after the final pair), plus
additional prompts for pods-ready failures. The VM shutdown-list pause is
conditional — it only fires on whichever pair's Proxmox node actually has
other running VMs/LXCs discovered on it (currently just pve15). With
`network_upgrade_pause=true`, one additional pause fires per pair (4 more
total) right after each Proxmox node comes back up, before anything is
started back up on it.

All yes/no-style pauses (including "Continue to next pair?") default to "yes"
on a bare Enter — an operator must type `n`/`no` to stop. The
opnsense-location-retry and pods-not-ready-timeout prompts aren't yes/no —
they only check for `r`/`retry` or `a`/`abort`, so a bare Enter falls through
to continuing without matching either.

### Standalone K3s Upgrade

In-place k3s version upgrade with no drain and no reboot. The upstream installer
stages the new binary and restarts the k3s service in place; the embedded
containerd reattaches to running container shims, so workloads keep running
across the restart (brief control-plane blip only). Use this when only k3s needs
upgrading; use the full cluster upgrade when the Ubuntu VMs also need a kernel/
apt dist-upgrade (which requires a reboot). Nodes upgrade one at a time
(`serial: 1`), each waiting for cluster Ready before the next.

This reuses `tasks/ops-upgrade-cluster-k3s-install.yaml` with `k3s_skip_start=false`
(the cluster upgrade keeps the default `true` and restarts k3s via the VM reboot).

### Calico CNI Upgrade

Upgrades Calico following Tigera's operator-based Kubernetes upgrade procedure
(CRDs + operator manifest applied server-side with force-conflicts, from the
`projectcalico/calico` GitHub repo at the target tag). Routed through the
unified `update-app.yaml` framework like any other app, via the
`calico-operator` deployment method (`tasks/k3s-update-calico.yaml`) — the
`calico` entry in `k3s_applications.yml` has no other parameters since the
manifest URLs are computed from `calico_target_version` at runtime.

Steps: delete stale (0-replica) ReplicaSets in the `tigera-operator` and
`calico-system` namespaces → download `operator-crds.yaml` and
`tigera-operator.yaml` for the target version → apply both server-side with
`force_conflicts: true` → wait for the `calico` TigeraStatus to report
`Available`.

### Kernel Cleanup

`playbooks/ops-cleanup-kernels.yaml` targets the `ubuntu` group only (`serial: 1`,
stops on first failure). `k3s_prod`, `pve`, `rpi`, `lxc`, and `ui_protect` are
deliberately excluded. Plain `apt autoremove` is not enough on these hosts, for
two reasons:

- The GA meta-packages (`linux-virtual`, `linux-image-generic`, etc.) depend on
  the old 6.x kernel and reinstall each new 6.x build on dist-upgrade, so they
  are purged (after `apt-mark manual linux-generic-hwe-<release>`).
- apt's built-in kernel protection always keeps the running, newest, and one
  previous kernel, so with a single 7.x installed the last 6.x would survive
  autoremove. Every `linux-*-<major>.x.y-z` package below
  `kernel_cleanup_min_major` (default 7, `awx_kernel_cleanup_min_major`) is
  purged explicitly, then autoremove runs normally.

A host fails the safety check unless its running kernel is at least the minimum
major version and the HWE meta is installed; a post-check asserts the running
kernel image is still present. In `--check` mode the `command` steps (apt-mark,
rc purge) are skipped and the post-check is not asserted.

### Shell Environment

`roles/common/tasks/shell.yaml` (run by the common role on every non-PVE host,
or alone via `playbooks/ops-configure-shell.yaml`) sets up zsh + zinit +
starship + zoxide + fzf, mirroring the Mac setup. Starship, zoxide and
fzf come from GitHub release tarballs (Ubuntu 24.04/Debian 12 have no starship
package and very old zoxide/fzf), extracted to `/opt/shell-tools/<tool>-<ver>/`
and symlinked into `/usr/local/bin`. The role also forces `/usr/local/bin` to
`0755`: on a host where it was `0700`, non-root users couldn't see the links
and every login printed `command not found` for all three tools. Versions are in
`roles/common/defaults/main.yml`; the per-arch asset names (x86_64, aarch64,
armv7l) are in `roles/common/vars/main.yml`. Per user in `shell_users` (root,
dang) it clones zinit and deploys
`templates/zshrc.j2` and `files/starship/starship.toml`. The `.zshrc` sets the
history options itself because Debian/Ubuntu ship no zsh history defaults. The
starship config adds `user@host` to the Mac format. zinit fetches its plugins
on each user's first interactive login. The standalone playbook is safe on
hosts where the full common role must not run.

`apt-dist-upgrade.yaml` imports `zinit-update.yaml`, a best-effort
`zinit self-update` plus `zinit update --all` (plugins and snippets) for each
`shell_users` entry that has zinit installed (PVE hosts skip it); failures are
ignored. The plugin update always reports `ok` because zinit re-downloads
every snippet on each run, so its output can't show whether anything changed. Every dist-upgrade path gets it:
`apt_dist_upgrade=true`, `ops-upgrade-server.yaml`, and the cluster upgrade.

`apt-dist-upgrade.yaml` reboots when `/var/run/reboot-required` exists, which any
package can trigger (e.g. `libc6`), not just a kernel. It never reboots `k3s_prod`
hosts: an undrained node hangs in shutdown on its Ceph mounts. It reports the
pending reboot instead; use `ops-upgrade-cluster.yaml`, which drains first.

## Architecture

### Repository Structure

- **inventories/hosts.yml**: Main inventory with host groups (ubuntu, rpi, k3s_prod, pve, lxc)
- **playbooks/**: Organized by operation type (matching the three primary operation types)
  - **ssh/**: SSH-based host configuration and updates
    - **common-{group}.yaml**: Group playbooks (apply common role to host groups)
    - **host-{hostname}.yaml**: Host-specific playbooks
    - All playbooks are idempotent and support optional system updates via `-e apt_dist_upgrade=true`
  - **esphome/**: ESPHome device firmware updates
    - **upgrade-esphome.yaml**: Main upgrade playbook for ESPHome devices
  - **k3s/**: Kubernetes application updates
    - **update-app.yaml**: Unified update playbook (routes to appropriate deployment method)
  - **ops-*.yaml**: Additional operational tasks (cluster upgrades, maintenance, testing)
- **roles/**: Ansible roles for modular configuration
  - **backup/**: Backup server configuration (OPNsense, SSH backups)
  - **common/**: Shared configuration (packages, users, mounts, rsyslog, zsh shell)
  - **llm/**: GPU server setup (AMD GPU kernel/grub settings, Docker, Ollama, Open WebUI, Portainer)
  - **rpi/**: Raspberry Pi configuration (NUT UPS, Wyoming satellite)
  - **samba/**: Samba file server configuration. Shares live in the static
    `files/smb.conf`. The `scansnap` share (`/mnt/homes/scansnap` on CephFS)
    is shared by two users through the `scansnap` group (setgid dir +
    `force group`). Samba passwords (`smbpasswd`) are set by hand, not by Ansible.
  - **ui-network/**: UniFi Network controller
  - **ui-protect/**: UniFi Protect
- **tasks/**: Reusable task files
  - **k3s-update-helm.yaml**: Helm chart deployments
  - **k3s-update-manifest.yaml**: Single manifest deployments
  - **k3s-update-manifest-multi.yaml**: Multi-instance manifest deployments
  - **k3s-update-manifest-cnpg.yaml**: CloudNative-PG manifest deployments
  - **k3s-update-manifest-multi-cnpg.yaml**: Multi-instance CNPG deployments
  - **k3s-update-rollout-restart.yaml**: Rollout restart deployments
  - **esphome-discover-devices.yaml**: ESPHome device discovery
  - **esphome-upgrade-devices.yaml**: ESPHome firmware upgrades
  - **ops-upgrade-cluster-***: Cluster upgrade tasks
  - **ops-upgrade-cluster-alerts-***: Alert management task modules (Graylog, Alertmanager, Uptime Kuma)
- **files/k3s-config/**: Git submodule containing Kubernetes manifests
- **files/**: Static files and configuration templates
- **inventories/group_vars/all/common.yml**: Common variables (k3s_config_base_path, contexts) - automatically loaded for all hosts
- **inventories/group_vars/all/vault.yml**: Encrypted secrets using ansible-vault - automatically loaded for all hosts
- **host_vars/**: Host-specific variables

### Configuration Management

- **k3s-config submodule**: Kubernetes manifests managed as a separate Git repository
- **Relative paths**: All playbooks use `{{ playbook_dir }}` for portable submodule references
- **Vault password**: Automatically loaded from `~/.ansible/.vault-pass`
- **SSH optimization**: ControlMaster enabled for connection reuse
- **Python interpreter**: Set to `auto_silent` to suppress discovery warnings
- **Host key checking**: Disabled for lab environment

**Vault Variable Auto-Loading**: Vault variables are automatically loaded from `inventories/group_vars/all/vault.yml` for all playbooks, regardless of their location in the directory structure. The vault file is placed next to the inventory file (`inventories/hosts.yml`), following Ansible best practices.

**AWX Compatibility**: When running on AWX, vault variables are managed through AWX's credential system and do not need to be explicitly loaded.

### Dual-Environment Playbook Design

**IMPORTANT**: All playbooks must be designed to run in both local Ansible and AWX environments.

**Required Pattern for Variables**:

- Use `awx_*` prefix for AWX-injected variables with fallback to local defaults
- Example: `k3s_context: "{{ awx_k3s_context | default('k3s-prod') }}"`

**Implementation Checklist**:

1. All configurable values should check for AWX variables first
2. Provide sensible defaults for local execution
3. Document both usage patterns in playbook header comments
4. Avoid hardcoded paths or values that differ between environments

**Example Header**:

```yaml
# Usage:
#   Local:  ansible-playbook playbooks/k3s/example.yaml
#   AWX:    Run as job template (no additional configuration required)
```

**Manifest Path Resolution**: The system uses a standardized pattern:
`{k3s_config_base_path}/{service_name}/manifests/{service_name}-{context_suffix}.yaml`

**Common Variables**: The `k3s_config_base_path` is defined in `inventories/group_vars/all/common.yml` and automatically available to all playbooks.

**Override Capability**: Configuration can be overridden per-playbook or via command line:

```bash
# Override base path for different environment
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=grafana -e k3s_config_base_path="/path/to/dev/config"

# Override context for different cluster
ansible-playbook playbooks/k3s/update-app.yaml -e app_name=grafana -e k3s_default_context="k3s-dev"
```

**Path Patterns for K3s Config References**:

- **Manifest playbooks**: Use `{{ playbook_dir }}/../../files/k3s-config/{service}/manifests/{service}-{context}.yaml`
- **Helm playbooks**: Use `{{ playbook_dir }}/../../files/k3s-config/{service}/helm/` for chart paths and values files

### Secret Management

**Preferred Pattern**: All secrets should follow the AWX-friendly pattern that works seamlessly with both local Ansible and AWX.

**Implementation Pattern**:

1. Store secrets in `inventories/group_vars/all/vault.yml` with descriptive names (e.g., `vault_proxmox_api_token_id`, `vault_proxmox_api_token_secret`)
1. In playbooks/roles, use `set_fact` to check for AWX variables first, then fall back to vault variables:

```yaml
- name: Set credentials from AWX or vault
  ansible.builtin.set_fact:
    proxmox_api_token_id: "{{ awx_proxmox_api_token_id | default(vault_proxmox_api_token_id | default('')) }}"
    proxmox_api_token_secret: "{{ awx_proxmox_api_token_secret | default(vault_proxmox_api_token_secret | default('')) }}"
```

1. Use the fact variables in your tasks:

```yaml
- name: List virtual machines
  community.general.proxmox_vm_info:
    api_token_id: "{{ proxmox_api_token_id }}"
    api_token_secret: "{{ proxmox_api_token_secret }}"
```

**Benefits**:

- **Local Ansible**: Uses vault variables automatically
- **AWX**: Credentials injected as `awx_*` variables take precedence
- **Consistent**: Same pattern across all secrets
- **Flexible**: Easy to override for testing

**Proxmox API host**: `community.proxmox` >= 2.0.0 verifies TLS certificates
by default, and the Proxmox node certs are only valid for the FQDN. Always pass
`api_host: "<node>.{{ proxmox_api_domain }}"` (defined in `common.yml`), never
the bare short name; `node:` stays the short Proxmox node name.

**Examples in Codebase**:

- [roles/backup/tasks/main.yml](roles/backup/tasks/main.yml) - OPNsense, and SSH credentials
- [roles/common/tasks/mount-smb.yaml](roles/common/tasks/mount-smb.yaml) - CIFS credentials
- [roles/ui-network/tasks/main.yaml](roles/ui-network/tasks/main.yaml) - SSH public key
- [playbooks/ops-proxmox-maintenance-on.yaml](playbooks/ops-proxmox-maintenance-on.yaml) - Proxmox API credentials

### Host Organization

The infrastructure is organized into logical groups defined in `inventories/hosts.yml`:

- **ubuntu**: Ubuntu servers
- **rpi**: Raspberry Pi devices with service-specific roles
- **k3s_prod**: Kubernetes production cluster nodes
- **pve**: Proxmox VE hypervisor hosts
- **lxc**: LXC containers

Use `ansible-inventory --graph` to view the current host organization.

### Service-Based Configuration

Hosts use a `services` variable to define what runs on each system:

```yaml
morgspi:
  services: ['nut', 'homeassistant']
mudderpi:
  services: ['nut', 'homeassistant']
rockyledge:
  services: ['nut']
```

Tasks use conditionals like `when: "'nut' in (services | default([]))"` to run service-specific configuration.

Optional node_exporter collectors are enabled per host with
`node_exporter_extra_collectors` (e.g. `['drm']` on adambalm for amdgpu load and
VRAM metrics). The common role writes them to `ARGS` in
`/etc/default/prometheus-node-exporter` and restarts the service. GPU
temperature, power, and fan metrics already come from the default `hwmon` collector.

On `k3s_prod` hosts the common role also raises the inotify limits
(`fs.inotify.max_user_instances=8192`, `fs.inotify.max_user_watches=524288`
in `/etc/sysctl.d/99-k3s-inotify.conf`, via `roles/common/tasks/k3s-node.yaml`).
At the Ubuntu default of 128 instances, the kubelet can't open a watcher to
follow container logs ("failed to create fsnotify watcher: too many open
files"). AWX jobs then fail with "Failed to JSON parse a line from worker
stream" even though the playbook keeps running in the job pod.

The same task file sets the Thread/Matter IPv6 sysctls in
`/etc/sysctl.d/60-otbr.conf`: `net.ipv6.conf.all.forwarding=1`, plus
`accept_ra=2`, `accept_ra_rt_info_max_plen=64` and `accept_ra_from_local=1` on
the uplink (`k3s_node_uplink_interface`, default `eth0`). With forwarding on, the
kernel ignores router advertisements unless `accept_ra=2`. The rt_info and
from_local settings let nodes learn the Thread mesh routes that OTBRs advertise.
`playbooks/ops-configure-k3s-node.yaml` applies only these node settings, without
the rest of the common role.

On `pve` hosts the common role sets the SATA link power management policy
(`roles/common/tasks/pve.yaml`, `pve_sata_lpm_policy`, default
`max_performance`). Under `min_power_with_partial` (the kernel's mobile LPM
default here) some SATA SSDs drop their link between commands, which shows up
as `hard resetting link` errors and ~30s stalled Ceph OSD I/O. A udev rule in
`/etc/udev/rules.d/60-sata-lpm.rules` covers boot; it only matches SCSI hosts
that expose `link_power_management_policy`, so HBAs and USB hosts are skipped.
A udev `add` rule doesn't fire on a running system, so the role also writes the
policy to sysfs at runtime for any host not already on it.

### Storage Architecture

- **SMB mounts**: Media storage available to k3s_prod hosts at `/mnt/smb_media`
  (`roles/common/tasks/mount-smb.yaml`). Raspberry Pis mount `/mnt/backups` from
  the smb `backups` share instead of CephFS (their kernels can't use `aes256k`
  Ceph keys), by IP because the remote Pis resolve via Tailscale MagicDNS, which
  doesn't serve `goepp.net`. The share forces root ownership on the smb side.
  probepi gets no `/mnt/backups`.
- **Ceph mounts**: Production Kubernetes data, homes, and backups for k3s_prod hosts
  (`roles/common/tasks/mount-ceph.yaml`). Not used on Raspberry Pis. Hosts mount
  as the `cephfs-ubuntu` CephFS user, whose `aes256k` key needs a 7.0+ kernel
  *and* a ceph-common new enough to parse it (Ubuntu 24.04's 19.2.3
  `mount.ceph` rejects it as "not valid base64"). The role defaults set
  `ceph_client_name`, `ceph_secret_file` (a vault-encrypted file in
  `roles/common/files/ceph/`, gitignored like every `*.secret`) and
  `ceph_upstream_release: tentacle`, which adds the `download.ceph.com` repo and
  installs ceph-common from it (set it to `''` to keep the distro package). A
  k3s node must be on the HWE 7.0 kernel before the common role runs on it.
  Changing the user only rewrites fstab — the mount module's in-place remount
  keeps the old user, so each mount needs an explicit `umount` + `mount`
  afterwards.
- **Security exclusions**: Certain hosts may be excluded from sensitive operations (check host_vars)

### Multi-Play Structure

Playbooks typically have multiple plays:

1. System-level tasks (`become: true`) for root operations
2. User-level tasks (`become: false`, `remote_user: dang`) for user configuration
3. Service-specific tasks with conditionals based on host groups or services

### Task-Based Architecture

K3s application updates use a unified, configuration-driven approach:

- **inventories/group_vars/all/k3s_applications.yml**: Centralized application configuration defining all K3s applications, their deployment methods (helm, manifest, manifest-multi, manifest-cnpg, manifest-multi-cnpg, rollout-restart, calico-operator), and deployment-specific parameters
  - Apps on the remote Pi clusters are separate `{app}-{instance}` entries with `k8s_context: k3s-morgspi` / `k3s-mudderpi` (e.g. `homeassistant-mudderpi`, `cert-manager-mudderpi`); entries without `k8s_context` use `k3s_default_context` (`k3s-prod`)
  - Helm entries with no `helm_chart_version` install the newest chart in the repo on every run
  - `update-app.yaml` re-clones k3s-config from GitHub `main` each run, so a new or changed values file/manifest must be pushed to k3s-config before its job will pick it up
- **playbooks/k3s/update-app.yaml**: Unified playbook that loads application config and routes to appropriate task file based on deployment method
- **tasks/k3s-update-manifest.yaml**: Reusable task file for single manifest deployments
- **tasks/k3s-update-manifest-multi.yaml**: Reusable task file for multi-instance manifest deployments
- **tasks/k3s-update-manifest-cnpg.yaml**: Reusable task file for CloudNative-PG manifest deployments
- **tasks/k3s-update-manifest-multi-cnpg.yaml**: Reusable task file for multi-instance CNPG deployments
- **tasks/k3s-update-helm.yaml**: Reusable task file for Helm deployments
- **tasks/k3s-update-rollout-restart.yaml**: Reusable task file for rollout restart deployments
- **tasks/k3s-update-calico.yaml**: Reusable task file for the Calico CNI operator-based upgrade (stale ReplicaSet cleanup, versioned CRD + operator manifest apply with server-side force-conflicts, wait for TigeraStatus `Available`); see [Calico CNI Upgrade](#calico-cni-upgrade).
- **playbooks/k3s/delete-vault-pod.yaml**: Deletes the Vault server pod(s) so the StatefulSet (OnDelete update strategy) recreates them on the new version after a Helm upgrade. The new pod comes up sealed; runs as the middle node of the Vault upgrade workflow, between the `vault-prod` update and the unseal. The delete task intentionally does not `wait:` for the pod to disappear — the StatefulSet recreates a pod with the same name almost immediately, so a label-selector-based wait-for-absent check can keep matching the replacement and time out (a real false failure seen in production that silently blocked the downstream unseal step and left Vault sealed for hours). The next task polls for the replacement to come up `Running` instead. That poll records the old pod UID(s) before the delete and only passes once a pod with a different UID has a running container; the terminating pod keeps its name, labels, and `phase: Running`, so a phase-only check matched it immediately, letting the unseal node reach the still-unsealed old pod, report "already unsealed", and succeed while the new pod stayed sealed.
- **playbooks/ops-vault-unseal.yaml**: Final node of the Vault upgrade workflow. Before submitting keys it gates on connectivity: locally it waits for the Vault server container to be running before starting `kubectl port-forward` (which exits immediately if no pod backs the service), then in both modes it polls `/v1/sys/seal-status` until Vault returns a valid response (`vault_connect_retries` × `vault_connect_delay`, default 30 × 10s; `awx_*` overrides). This prevents the false failure where the unseal ran before the freshly recreated pod was answering.
- **playbooks/k3s/update-calico.yaml**: Thin wrapper around `update-app.yaml` with `app_name: calico` (same pattern as `update-cnpg-operator.yaml`), for CLI convenience.
- **Benefits**: Single playbook for all updates, eliminates code duplication, consistent behavior, configuration-driven, easy to add new applications
- **Pattern**: Applications are referenced by name (`app_name=<application>`), configuration is automatically loaded and used

### Playbook Naming Conventions

- **SSH playbooks** (`playbooks/ssh/`): Two types with clear naming
  - **Group playbooks** (`common-{group}.yaml`): Apply common role to host groups
  - **Host playbooks** (`host-{hostname}.yaml`): Configure specific individual servers
  - All playbooks are idempotent (handle both initial setup and ongoing management)
  - Common variables for selective operations:
    - `apt_dist_upgrade=true`: Run apt update/dist-upgrade (available on all playbooks using common role)
    - Role-specific upgrade variables may be available (check playbook headers)
  - All playbooks include usage headers with invocation examples
- **K3s application updates** (`playbooks/k3s/`): Use `update-app.yaml` with `-e app_name=<application>` (unified, configuration-driven approach)
- **Operations** (`playbooks/ops-*.yaml`): Operational tasks following `ops-{action}-{target}.yaml` pattern
- Use `ls playbooks/` and `ls playbooks/ssh/` to discover available playbooks

### Cluster Upgrade Task Naming Convention

All cluster upgrade task files use the prefix `ops-upgrade-cluster-` for consistency and are located in the `tasks/` directory.

**Pattern**: `tasks/ops-upgrade-cluster-{component}.yaml`

**Task Categories**:

- Alert and monitoring management (alerts wrapper + per-system: graylog, alertmanager, uptime-kuma, home-assistant)
- Ceph storage operations (`ceph-noout`, `ceph-health` disabled no-op placeholder)
- CNPG primary switchover, restore and health wait (`cnpg`, `cnpg-health`)
- Node lifecycle (drain with MetalLB L2 handover, shutdown via Proxmox API, startup via Proxmox API, uncordon)
- Health validation (`health` for k3s, `preflight` for full cluster gate)
- VM/LXC operations (`vm`, using `community.proxmox` modules)
- Ubuntu apt dist-upgrade (`ubuntu`)
- K3s in-place version install (`k3s-install`)
- iotawatt-sync deployment management (`iotawatt`)
- Proxmox node upgrade (`proxmox`)
- Pre-upgrade snapshot of k3s-prod VMs (`snapshot-k3s`, called as first step of preflight; idempotent across re-runs — VMs that already have any `pre-upgrade-*` snapshot are skipped, and the Todoist reminder lives in the same block as snapshot creation so it is only created by the run that takes the snapshots; creates a best-effort Todoist task, due in `snapshot_reminder_days` (default 2), to remove the snapshots, using `awx_todoist_api_token`/`vault_todoist_api_token`; disable with `snapshot_todoist_reminder=false`)
- Orchestration (`paired` for per-pair sequencing)

Use `ls tasks/ops-upgrade-cluster-*.yaml` to see all cluster upgrade tasks.

### Modular Architecture

The cluster upgrade system uses a highly modular approach:

- **Main playbook**: Orchestrates overall upgrade flow and maintenance mode
- **Paired upgrade**: Coordinates upgrade of matched PVE+K3s pairs
- **Component modules**: Specialized task files for each type of operation
- **Action-based**: Each module accepts an action parameter to specify what operation to perform

### Alert Management System

The alert management system provides centralized control over monitoring alerts during maintenance:

- **playbooks/ops-maintenance-mode.yaml**: Standalone playbook with simple interface (maintenance_action=enable/disable)
- **playbooks/ops-maintenance-mode-single.yaml**: Silence a single Alertmanager alert by name (default: 1 hour)
- **Native Ansible implementation**: Uses uri module for REST APIs, Python library for Socket.io APIs
- **Modular task files**: Separate task files for each alert system
  - **tasks/ops-upgrade-cluster-alerts-graylog.yaml**: Manages Graylog event definitions
  - **tasks/ops-upgrade-cluster-alerts-alertmanager.yaml**: Manages Alertmanager silences with timed expiration
  - **tasks/ops-upgrade-cluster-alerts-uptime-kuma.yaml**: Manages Uptime Kuma maintenance windows (requires `pip install uptime-kuma-api`)
  - **tasks/ops-upgrade-cluster-alerts-homeassistant.yaml**: Enables/disables Home Assistant automations via the native REST API (used to mute `automation.zigbee_bridge_disconnected`, which trips spuriously when zigbee2mqtt pods are drained/restarted during a pair upgrade)
- **Configuration split**: Non-sensitive URLs in common.yml, credentials in vault.yml
- **AWX compatible**: Uses native Ansible date/time filters instead of platform-specific shell commands
- **Targeted control**: Can manage all systems or target specific ones (graylog, alertmanager, uptime-kuma, home-assistant)

## Markdown Standards

Follow all markdownlint standards when creating or maintaining Markdown files in this project.
