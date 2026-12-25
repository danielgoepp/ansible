# Cluster Upgrade Internals

Behavior and internals of `playbooks/ops-upgrade-cluster.yaml`, its
`tasks/ops-upgrade-cluster-*` files, and the alert management they share with
maintenance mode. Read this before changing any of them.

## Cluster Upgrade

Rolling upgrade of the Proxmox cluster, the Ubuntu k3s VMs, and k3s itself.
Safety-critical playbook with operator confirmation prompts at each major step.
Commands, options, and operator checklist (both Ansible and manual fallback):
[`docs/runbook-cluster-upgrade.md`](runbook-cluster-upgrade.md).

Pair upgrade order is hardcoded: `pve15+k3s-prod-15` → `pve13+k3s-prod-13` →
`pve12+k3s-prod-12` → `pve11+k3s-prod-11`. opnsense is migrated `pve11→pve12`
before the pve11 pair, then back after.

Pre-flight runs once, after a confirmation to start: snapshots of the k3s-prod
VMs, a health gate (opnsense on pve11), then an operator pause before any
cluster-wide changes. At the pause the operator can answer `yes` to run the full
maintenance setup (mute alerts, stop iotawatt-sync, set Ceph `noout`) or `skip`
to bypass setup when resuming after a failure where maintenance is already
active. iotawatt-sync is stopped via `kubectl delete deployment` (not
`kubectl delete -f`) to avoid cascading deletion of the management namespace.

Per pair: operator pause to confirm → discover other running VMs/LXCs on this
Proxmox node (live query via `community.proxmox.proxmox_vm_info`, not a
hardcoded list — excludes this pair's k3s VM and, on the opnsense pair, opnsense
itself) → operator pause to confirm the discovered shutdown list (only shown
when the list is non-empty) → shut them down → CNPG switchover → drain (with
MetalLB L2 handover) → post-drain pod snapshot + operator pause → apt
dist-upgrade on the k3s VM (includes a best-effort zinit and plugin update; see
[Shell Environment](host-configuration.md#shell-environment)) → in-place k3s
install (no `--server` flag, upgrade only; skipped entirely when
`k3s_target_version` is not set) → shutdown VM → operator pause before PVE
upgrade → apt dist-upgrade + reboot PVE → (when `network_upgrade_pause=true`, an
extra operator pause here — the node is back up but nothing has been started,
giving a window for a concurrent network upgrade's manual steps) → start this
node's discovered VMs/LXCs back up (ensures SMB mount is available before the
k3s VM starts) → start k3s VM → uncordon (removes the MetalLB exclusion) → wait
for pods ready (operator prompt on timeout) → wait for CNPG clusters healthy. On
the pve11 pair only: opnsense migrates `pve11→pve12` with a `ping google.com`
connectivity test and operator pause before the drain, then migrates back after
uncordon with another connectivity test (displayed, no pause — pve11 is the last
pair in the hardcoded order, so there's nothing left to confirm before
post-flight). Post-flight: operator pause with cluster-wide health snapshot →
switch CNPG primaries back to their recorded nodes (displays
`kubectl get cluster -A`) → disable Ceph `noout` → wait for Ceph HEALTH_OK
(currently a no-op, see the note below) → verify all VMs/LXCs discovered during
the run are running (safety net; each pair already starts its own node's
VMs/LXCs back up) → re-apply iotawatt-sync → unmute alerts.

CNPG (`tasks/ops-upgrade-cluster-cnpg.yaml`): the primary PDBs allow 0
disruptions and storage is local-path, so instead of CNPG maintenance mode each
primary on the node is moved by a controlled switchover (`kubectl cnpg promote`)
to a ready replica on another schedulable node before the drain. Replicas on the
drained node wait for it to come back. Before the first pair the playbook
records each cluster's primary node, and post-flight promotes back to it (on a
resumed run, it records wherever the primaries are at the resume). The health
wait (`ops-upgrade-cluster-cnpg-health.yaml`) requires phase "Cluster in healthy
state", all instances ready, and `currentPrimary == targetPrimary`. It runs
before and after each switchover and after each pair, so the next pair never
starts while a replica is still catching up. On timeout the operator must type
`continue`; a bare Enter aborts. A switchover fails if a primary has no ready
replica on another node. The health wait lives in its own file because including
the main file with `cnpg_action: health` from inside the switchover block would
also change that block's `when` and skip the include.

MetalLB (`tasks/ops-upgrade-cluster-drain.yaml`): drain leaves the speaker
DaemonSet running, so a drained node keeps announcing its L2 LoadBalancer IPs
(traefik's IP carries ingress, MQTT, SMTP, syslog and the `k3s-prod` API name)
until it goes NotReady, and they stop answering until MetalLB notices. After the
drain the node gets
`node.kubernetes.io/exclude-from-external-load-balancers=true`, the task waits
until `servicel2statuses` shows nothing announced from it, then checks every
LoadBalancer IP answers on its first TCP port. Uncordon removes the label; IPs
that moved stay where they are.

The uncordon and pods-ready checks read empty `kubectl` output as success, so
their `until` conditions also require `rc == 0`. Otherwise an API error (e.g. a
503 while k3s restarts after boot) ends the retries early or passes as "ready".

Note: every Ceph health check is currently disabled
(`tasks/ops-upgrade-cluster-ceph-health.yaml` is a no-op). That covers the
pre-flight, per-pair and post-PVE-reboot checks and the post-flight wait for
HEALTH_OK, so check Ceph by hand at the operator pauses.

Interactive mode (default) has 20 operator pause points in a full run:

- 3 for the run: start, after pre-flight, and before post-flight cleanup
- 4 per pair: start of the pair, after the drain, before the PVE upgrade, and
  "Continue to next pair?". The last pair skips that final one because there's
  nothing left to confirm, so this comes to 15.
- 1 on the pve11 pair for the opnsense migrate-away network test (the
  migrate-back test only displays its result, no pause — see above)
- 1 for the VM shutdown list. It is conditional: it only fires on whichever
  pair's Proxmox node actually has other running VMs/LXCs discovered on it
  (currently just pve15).

Failures add prompts: opnsense not on pve11, pods not ready, and CNPG not
healthy. With `network_upgrade_pause=true`, one additional pause fires per pair
(4 more total) right after each Proxmox node comes back up, before anything is
started back up on it.

All yes/no-style pauses (including "Continue to next pair?") default to "yes" on
a bare Enter — an operator must type `n`/`no` to stop. The
opnsense-location-retry and pods-not-ready-timeout prompts aren't yes/no — they
only check for `r`/`retry` or `a`/`abort`, so a bare Enter falls through to
continuing without matching either.

## Cluster Upgrade Task Naming Convention

All cluster upgrade task files use the prefix `ops-upgrade-cluster-` for
consistency and are located in the `tasks/` directory.

**Pattern**: `tasks/ops-upgrade-cluster-{component}.yaml`

**Task Categories**:

- Alert and monitoring management (alerts wrapper + per-system: graylog,
  alertmanager, uptime-kuma, home-assistant)
- Ceph storage operations (`ceph-noout`, `ceph-health` disabled no-op
  placeholder)
- CNPG primary switchover, restore and health wait (`cnpg`, `cnpg-health`)
- Node lifecycle (drain with MetalLB L2 handover, shutdown via Proxmox API,
  startup via Proxmox API, uncordon)
- Health validation (`health` for k3s, `preflight` for full cluster gate)
- VM/LXC operations (`vm`, using `community.proxmox` modules)
- Ubuntu apt dist-upgrade (`ubuntu`)
- K3s in-place version install (`k3s-install`)
- iotawatt-sync deployment management (`iotawatt`)
- Proxmox node upgrade (`proxmox`)
- Pre-upgrade snapshot of k3s-prod VMs (`snapshot-k3s`, called as first step of
  preflight; idempotent across re-runs — VMs that already have any
  `pre-upgrade-*` snapshot are skipped, and the Todoist reminder lives in the
  same block as snapshot creation so it is only created by the run that takes
  the snapshots; creates a best-effort Todoist task, due in
  `snapshot_reminder_days` (default 2), to remove the snapshots, using
  `awx_todoist_api_token`/`vault_todoist_api_token`; disable with
  `snapshot_todoist_reminder=false`)
- Orchestration (`paired` for per-pair sequencing)

Use `ls tasks/ops-upgrade-cluster-*.yaml` to see all cluster upgrade tasks.

## Modular Architecture

The cluster upgrade system uses a highly modular approach:

- **Main playbook**: Orchestrates overall upgrade flow and maintenance mode
- **Paired upgrade**: Coordinates upgrade of matched PVE+K3s pairs
- **Component modules**: Specialized task files for each type of operation
- **Action-based**: Modules that do more than one thing (`alerts`, `ceph-noout`,
  `cnpg`, `drain`, `health`, `iotawatt`, `k3s`, `vm`) take an action parameter;
  single-purpose ones (`ubuntu`, `proxmox`, `k3s-install`, `preflight`,
  `snapshot-k3s`) don't

## Alert Management System

The alert management system provides centralized control over monitoring alerts
during maintenance:

- **playbooks/ops-maintenance-mode.yaml**: Standalone playbook with simple
  interface (maintenance_action=enable/disable)
- **playbooks/ops-maintenance-mode-single.yaml**: Silence a single Alertmanager
  alert by name (default: 1 hour)
- **Native Ansible implementation**: Uses uri module for REST APIs, Python
  library for Socket.io APIs
- **Modular task files**: Separate task files for each alert system
  - **tasks/ops-upgrade-cluster-alerts-graylog.yaml**: Manages Graylog event
    definitions
  - **tasks/ops-upgrade-cluster-alerts-alertmanager.yaml**: Manages Alertmanager
    silences with timed expiration
  - **tasks/ops-upgrade-cluster-alerts-uptime-kuma.yaml**: Manages Uptime Kuma
    maintenance windows (requires `pip install uptime-kuma-api`)
  - **tasks/ops-upgrade-cluster-alerts-homeassistant.yaml**: Enables/disables
    Home Assistant automations via the native REST API (used to mute
    `automation.zigbee_bridge_disconnected`, which trips spuriously when
    zigbee2mqtt pods are drained/restarted during a pair upgrade)
- **Configuration split**: Non-sensitive URLs in common.yml, credentials in
  vault.yml
- **AWX compatible**: Uses native Ansible date/time filters instead of
  platform-specific shell commands
- **Targeted control**: Can manage all systems or target specific ones (graylog,
  alertmanager, uptime-kuma, home-assistant)
