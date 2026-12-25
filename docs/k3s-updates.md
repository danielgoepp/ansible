# K3s Updates

How k3s itself, Calico and the k3s applications are updated, including the Vault
upgrade workflow. Read this before changing `update-app.yaml`,
`k3s_applications.yml`, any `tasks/k3s-update-*` file, or the Vault pod delete
and unseal playbooks. Command syntax is in the
[README](../README.md#k3s-application-updates).

## Standalone K3s Upgrade

In-place k3s version upgrade with no drain and no reboot. The upstream installer
stages the new binary and restarts the k3s service in place; the embedded
containerd reattaches to running container shims, so workloads keep running
across the restart (brief control-plane blip only). Use this when only k3s needs
upgrading; use the full cluster upgrade when the Ubuntu VMs also need a kernel/
apt dist-upgrade (which requires a reboot). Nodes upgrade one at a time
(`serial: 1`), each waiting for cluster Ready before the next.

This reuses `tasks/ops-upgrade-cluster-k3s-install.yaml` with
`k3s_skip_start=false` (the cluster upgrade keeps the default `true` and
restarts k3s via the VM reboot).

## Calico CNI Upgrade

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

## Task-Based Architecture

K3s application updates use a unified, configuration-driven approach:

- **inventories/group_vars/all/k3s_applications.yml**: Centralized application
  configuration defining all K3s applications, their deployment methods (helm,
  manifest, manifest-apply-only, manifest-cnpg, manifest-rollout-restart,
  calico-operator), and deployment-specific parameters
  - `update-app.yaml` also supports manifest-multi, manifest-multi-cnpg and
    rollout-restart, which no app currently uses
  - Apps on the remote Pi clusters are separate `{app}-{instance}` entries with
    `k8s_context: k3s-morgspi` / `k3s-mudderpi` (e.g. `homeassistant-mudderpi`,
    `cert-manager-mudderpi`); entries without `k8s_context` use
    `k3s_default_context` (`k3s-prod`)
  - Helm entries with no `helm_chart_version` install the newest chart in the
    repo on every run
  - `update-app.yaml` re-clones k3s-config from GitHub `main` each run, so a new
    or changed values file/manifest must be pushed to k3s-config before its job
    will pick it up
- **playbooks/k3s/update-app.yaml**: Unified playbook that loads application
  config and routes to appropriate task file based on deployment method
- **tasks/k3s-update-manifest.yaml**: Reusable task file for single manifest
  deployments
- **tasks/k3s-update-manifest-apply-only.yaml**: Reusable task file for applying
  operator-managed custom resources, with no rollout handling
- **tasks/k3s-update-manifest-rollout-restart.yaml**: Reusable task file for a
  manifest apply followed by a rollout restart
- **tasks/k3s-update-manifest-multi.yaml**: Reusable task file for
  multi-instance manifest deployments
- **tasks/k3s-update-manifest-cnpg.yaml**: Reusable task file for CloudNative-PG
  manifest deployments
- **tasks/k3s-update-manifest-multi-cnpg.yaml**: Reusable task file for
  multi-instance CNPG deployments
- **tasks/k3s-update-helm.yaml**: Reusable task file for Helm deployments
- **tasks/k3s-update-rollout-restart.yaml**: Reusable task file for rollout
  restart deployments
- **tasks/k3s-update-calico.yaml**: Reusable task file for the Calico CNI
  operator-based upgrade (stale ReplicaSet cleanup, versioned CRD + operator
  manifest apply with server-side force-conflicts, wait for TigeraStatus
  `Available`); see [Calico CNI Upgrade](#calico-cni-upgrade).
- **playbooks/k3s/delete-vault-pod.yaml**: Deletes the Vault server pod(s) so
  the StatefulSet (OnDelete update strategy) recreates them on the new version
  after a Helm upgrade. The new pod comes up sealed; runs as the middle node of
  the Vault upgrade workflow, between the `vault-prod` update and the unseal.
  The delete task intentionally does not `wait:` for the pod to disappear — the
  StatefulSet recreates a pod with the same name almost immediately, so a
  label-selector-based wait-for-absent check can keep matching the replacement
  and time out (a real false failure seen in production that silently blocked
  the downstream unseal step and left Vault sealed for hours). The next task
  polls for the replacement to come up `Running` instead. That poll records the
  old pod UID(s) before the delete and only passes once a pod with a different
  UID has a running container; the terminating pod keeps its name, labels, and
  `phase: Running`, so a phase-only check matched it immediately, letting the
  unseal node reach the still-unsealed old pod, report "already unsealed", and
  succeed while the new pod stayed sealed.
- **playbooks/ops-vault-unseal.yaml**: Final node of the Vault upgrade workflow.
  Before submitting keys it gates on connectivity: locally it waits for the
  Vault server container to be running before starting `kubectl port-forward`
  (which exits immediately if no pod backs the service), then in both modes it
  polls `/v1/sys/seal-status` until Vault returns a valid response
  (`vault_connect_retries` × `vault_connect_delay`, default 30 × 10s; `awx_*`
  overrides). This prevents the false failure where the unseal ran before the
  freshly recreated pod was answering.
- **playbooks/k3s/update-calico.yaml**: Thin wrapper around `update-app.yaml`
  with `app_name: calico` (same pattern as `update-cnpg-operator.yaml`), for CLI
  convenience.
- **Benefits**: Single playbook for all updates, eliminates code duplication,
  consistent behavior, configuration-driven, easy to add new applications
- **Pattern**: Applications are referenced by name (`app_name=<application>`),
  configuration is automatically loaded and used
