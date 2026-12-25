# Runbook: Cluster Upgrade

Operator checklist for a maintenance window covering Proxmox, the k3s-prod
Ubuntu VMs, and k3s itself. This is the "what I actually do, in order" list,
and the reference for the playbook's commands and options. For internal
behavior and pause counts see
[`cluster-upgrade-internals.md`](cluster-upgrade-internals.md#cluster-upgrade).

Use the **Ansible** section for a normal run. Use the **Manual** section only
if Ansible/AWX itself is unavailable, or you need to pick up a step by hand
mid-run.

---

## Before starting

- [ ] Launch the Proxmox web UI for **pve11** and **pve12** in browser tabs
      (pve12 is opnsense's landing spot during the pve11 pair)
- [ ] Check for a newer k3s version (in the sibling `version-checker` repo):
  ```bash
  ./check_versions.py --app k3s
  ```

---

## Ansible (normal path)

```bash
# Full upgrade: PVE + Ubuntu + k3s
ansible-playbook playbooks/ops-upgrade-cluster.yaml -e k3s_target_version=<version>

# Resume after an interruption (maintenance setup already active)
ansible-playbook playbooks/ops-upgrade-cluster.yaml -e k3s_target_version=<version> -e skip_preflight=true

# Full upgrade, unattended (no operator prompts)
ansible-playbook playbooks/ops-upgrade-cluster.yaml -e k3s_target_version=<version> -e interactive_mode=false

# PVE + Ubuntu only - omit k3s_target_version to skip the k3s install step
# (add -e interactive_mode=false to run unattended)
ansible-playbook playbooks/ops-upgrade-cluster.yaml

# Concurrent network upgrade: extra pause per pair after each PVE node reboots,
# before its VMs/LXCs and k3s VM start back up (manual network steps go here)
ansible-playbook playbooks/ops-upgrade-cluster.yaml -e k3s_target_version=<version> -e network_upgrade_pause=true
```

When resuming without `skip_preflight=true`, answer `skip` at the pre-flight
pause if maintenance setup (alerts muted, iotawatt-sync stopped, Ceph `noout`
set) is already active. Answer `yes` on a fresh run.

CNPG primaries are moved off each node by switchover before its drain and put
back where they started at post-flight. Each drain also moves the node's
MetalLB L2 IPs off before the VM goes down.

### Checking status (during or after)

```bash
# Pods on a specific node
kubectl get pods --all-namespaces --field-selector spec.nodeName=k3s-prod-13

# All pods, grouped by node
kubectl get pods --all-namespaces -o wide --sort-by='{.spec.nodeName}'

# CNPG cluster health, and where each primary is
kubectl get cluster -A
kubectl cnpg status homeassistant-prod -n cnpg-homeassistant
kubectl cnpg status grafana-prod -n cnpg-grafana
kubectl cnpg status doholm-prod -n cnpg-doholm

# Which node announces each MetalLB LoadBalancer IP
kubectl get servicel2statuses -A

kubectl get nodes
```

---

## Manual (fallback)

Mirrors what `ops-upgrade-cluster.yaml` does automatically. Pair order is
**15 → 13 → 12 → 11** (matching PVE node to its k3s VM by last two digits).

### 1. Pre-flight

- [ ] Health check: Ceph HEALTH_OK, no open alerts/down servers in Uptime
      Kuma, Alertmanager, Grafana
- [ ] Confirm opnsense is running on **pve11**
- [ ] Silence monitoring — Uptime Kuma / Alertmanager / Grafana maintenance
      windows (`ops-maintenance-mode.yaml` if Ansible is reachable, otherwise
      by hand in each UI)
- [ ] Stop `iotawatt-sync` (`management` namespace):
  ```bash
  kubectl delete deployment iotawatt-sync -n management
  ```
- [ ] Set Ceph `noout` (once, from any PVE node):
  ```bash
  ssh root@pve11
  ceph osd set noout
  ```
- [ ] Note which node each CNPG primary is on (`kubectl get cluster -A`
      shows the primary pod; `-o wide` on its pods shows the node), to put
      them back at the end
- [ ] If a PVE upgrade is in scope, shut down: **ui-network, dev, smb,
      backup**

### 2. Per pair (repeat for 15, 13, 12, 11)

- [ ] **pve11 pair only:** migrate opnsense `pve11 → pve12`, confirm
      connectivity (`ping google.com`)
- [ ] Check for any other running VMs/LXCs on this PVE node besides the
      paired k3s VM (matters mainly for pve15) — shut them down
- [ ] Check all CNPG clusters are healthy (`kubectl get cluster -A`: "Cluster
      in healthy state", all instances ready). For each primary on this node,
      switch over to its replica on another node, then check healthy again:
  ```bash
  kubectl cnpg promote -n cnpg-<db> <db>-prod <db>-prod-<n>
  ```
- [ ] Drain the node:
  ```bash
  kubectl drain k3s-prod-XX --ignore-daemonsets --delete-emptydir-data
  ```
  Confirm all pods rescheduled before continuing.
- [ ] Move its MetalLB L2 IPs off before the node goes down (drain leaves the
      speaker running, so they'd stop answering until it goes NotReady):
  ```bash
  kubectl label node k3s-prod-XX node.kubernetes.io/exclude-from-external-load-balancers=true
  kubectl get servicel2statuses -A   # nothing left on k3s-prod-XX
  ```
  Check the traefik IP still answers (e.g. `nc -z -G 3 <traefik-ip> 443`).
- [ ] Ubuntu upgrade (only if in scope):
  ```bash
  apt update && apt dist-upgrade
  ```
- [ ] Optional: `zinit self-update && zinit update --all` (as root and as
      dang, from an interactive shell)
- [ ] k3s upgrade — **no `--server` flag** on an upgrade (only used for a
      fresh install; the existing server URL is retained). Skip this step
      entirely if not upgrading k3s this run:
  ```bash
  curl -sfL https://get.k3s.io | \
    K3S_TOKEN=k3s-prod \
    INSTALL_K3S_VERSION=<version> \
    INSTALL_K3S_SKIP_START=true \
    INSTALL_K3S_EXEC="server" \
    sh -s - --disable servicelb --disable traefik --flannel-backend=none --disable-network-policy
  ```
- [ ] Shut down the k3s VM:
  ```bash
  shutdown -h now
  ```
  (If only k3s is being upgraded — no PVE step — `reboot` instead so the VM
  comes back up on its own.)
- [ ] Upgrade Proxmox on the paired PVE node via the web UI, reboot at the
      end
  - [ ] Wait for the node to come back up, Ceph to go HEALTH_OK (noout
        warning expected and fine)
- [ ] **If doing a concurrent network upgrade:** node is up but nothing has
      been started back up yet — do the manual network upgrade steps for
      this node now
- [ ] Start the VMs/LXCs that were shut down on this node, **then** the k3s
      VM (so SMB mounts are available first)
  - [ ] Wait for the k3s VM to settle (idle CPU/load) before continuing
- [ ] Uncordon and let the node announce again:
  ```bash
  kubectl uncordon k3s-prod-XX
  kubectl label node k3s-prod-XX node.kubernetes.io/exclude-from-external-load-balancers-
  ```
- [ ] Wait until all CNPG clusters are healthy again before the next pair
- [ ] **pve11 pair only:** migrate opnsense back `pve12 → pve11`, confirm
      connectivity

### 3. Post-flight

- [ ] Switch CNPG primaries back to the nodes noted in pre-flight
      (`kubectl cnpg promote`), then confirm all clusters are healthy
- [ ] Unset Ceph `noout`:
  ```bash
  ceph osd unset noout
  ```
- [ ] Confirm opnsense is back on pve11
- [ ] Re-apply `iotawatt-sync` (manifest at
      `files/k3s-config/iotawatt-sync/manifests/iotawatt-sync-prod.yaml`)
- [ ] Restore monitoring — remove the Uptime Kuma / Alertmanager / Grafana
      maintenance windows
- [ ] Final health check — Ceph, all nodes, and specifically **Postgres
      (CNPG), Zigbee, Home Assistant**
