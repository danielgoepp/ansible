# Host Configuration

What the SSH playbooks and the common role set up on hosts, and why: kernels,
shell, per-host services and node settings, storage mounts and Samba. Read this
before changing the common or samba roles, apt upgrade or reboot behavior,
kernel cleanup, or mounts.

## Kernel Cleanup

`playbooks/ops-cleanup-kernels.yaml` targets the `ubuntu` and `k3s_prod` groups
(`serial: 1`, stops on first failure). `pve`, `rpi`, `lxc`, and `ui_protect` are
deliberately excluded. It never reboots, so k3s nodes need no drain. Plain
`apt autoremove` is not enough on these hosts, for two reasons:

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

## Shell Environment

`roles/common/tasks/shell.yaml` (run by the common role on every non-PVE host,
or alone via `playbooks/ops-configure-shell.yaml`) sets up zsh + zinit +
starship + zoxide + fzf, mirroring the Mac setup. Starship, zoxide and fzf come
from GitHub release tarballs (Ubuntu 24.04/Debian 12 have no starship package
and very old zoxide/fzf), extracted to `/opt/shell-tools/<tool>-<ver>/` and
symlinked into `/usr/local/bin`. The role also forces `/usr/local/bin` to
`0755`: on a host where it was `0700`, non-root users couldn't see the links and
every login printed `command not found` for all three tools. Versions are in
`roles/common/defaults/main.yml`; the per-arch asset names (x86_64, aarch64,
armv7l) are in `roles/common/vars/main.yml`. Per user in `shell_users` (root,
dang) it clones zinit and deploys `templates/zshrc.j2` and
`files/starship/starship.toml`. The `.zshrc` sets the history options itself
because Debian/Ubuntu ship no zsh history defaults. The starship config adds
`user@host` to the Mac format. zinit fetches its plugins on each user's first
interactive login. The standalone playbook is safe on hosts where the full
common role must not run.

`apt-dist-upgrade.yaml` imports `zinit-update.yaml`, a best-effort
`zinit self-update` plus `zinit update --all` (plugins and snippets) for each
`shell_users` entry that has zinit installed (PVE hosts skip it); failures are
ignored. The plugin update always reports `ok` because zinit re-downloads every
snippet on each run, so its output can't show whether anything changed. Every
dist-upgrade path gets it: `apt_dist_upgrade=true`, `ops-upgrade-server.yaml`,
and the cluster upgrade.

`apt-dist-upgrade.yaml` reboots when `/var/run/reboot-required` exists, which
any package can trigger (e.g. `libc6`), not just a kernel. It never reboots
`k3s_prod` hosts: an undrained node hangs in shutdown on its Ceph mounts. It
reports the pending reboot instead; use `ops-upgrade-cluster.yaml`, which drains
first.

## Service-Based Configuration

Hosts use a `services` variable to define what runs on each system:

```yaml
morgspi:
  services: ['nut', 'homeassistant']
mudderpi:
  services: ['nut', 'homeassistant']
rockyledge:
  services: ['nut']
```

Tasks use conditionals like `when: "'nut' in (services | default([]))"` to run
service-specific configuration.

Optional node_exporter collectors are enabled per host with
`node_exporter_extra_collectors` (e.g. `['drm']` on adambalm for amdgpu load and
VRAM metrics). The common role writes them to `ARGS` in
`/etc/default/prometheus-node-exporter` and restarts the service. GPU
temperature, power, and fan metrics already come from the default `hwmon`
collector.

On `k3s_prod` hosts the common role also raises the inotify limits
(`fs.inotify.max_user_instances=8192`, `fs.inotify.max_user_watches=524288` in
`/etc/sysctl.d/99-k3s-inotify.conf`, via `roles/common/tasks/k3s-node.yaml`). At
the Ubuntu default of 128 instances, the kubelet can't open a watcher to follow
container logs ("failed to create fsnotify watcher: too many open files"). AWX
jobs then fail with "Failed to JSON parse a line from worker stream" even though
the playbook keeps running in the job pod.

The same task file sets the Thread/Matter IPv6 sysctls in
`/etc/sysctl.d/60-otbr.conf`: `net.ipv6.conf.all.forwarding=1`, plus
`accept_ra=2`, `accept_ra_rt_info_max_plen=64` and `accept_ra_from_local=1` on
the uplink (`k3s_node_uplink_interface`, default `eth0`). With forwarding on,
the kernel ignores router advertisements unless `accept_ra=2`. The rt_info and
from_local settings let nodes learn the Thread mesh routes that OTBRs advertise.
`playbooks/ops-configure-k3s-node.yaml` applies only these node settings,
without the rest of the common role.

On `pve` hosts the common role sets the SATA link power management policy
(`roles/common/tasks/pve.yaml`, `pve_sata_lpm_policy`, default
`max_performance`). Under `min_power_with_partial` (the kernel's mobile LPM
default here) some SATA SSDs drop their link between commands, which shows up as
`hard resetting link` errors and ~30s stalled Ceph OSD I/O. A udev rule in
`/etc/udev/rules.d/60-sata-lpm.rules` covers boot; it only matches SCSI hosts
that expose `link_power_management_policy`, so HBAs and USB hosts are skipped. A
udev `add` rule doesn't fire on a running system, so the role also writes the
policy to sysfs at runtime for any host not already on it.

## Storage Architecture

- **SMB mounts** (`roles/common/tasks/mount-smb.yaml`): k3s_prod hosts mount
  media storage at `/mnt/smb_media` and Kopia storage at `/mnt/kopia-hdd`.
  Raspberry Pis mount `/mnt/backups` from the smb `backups` share instead of
  CephFS (their kernels can't use `aes256k` Ceph keys), by IP because the remote
  Pis resolve via Tailscale MagicDNS, which doesn't serve `goepp.net`. The share
  forces root ownership on the smb side. probepi gets no `/mnt/backups`.
- **Ceph mounts** (`roles/common/tasks/mount-ceph.yaml`): Kubernetes data (prod
  and lab), homes, Kopia SSD storage, and backups, on every host that runs the
  common role except PVE hosts, Raspberry Pis, adambalm, gru and ui-network.
  That leaves the k3s_prod nodes, backup, dev and smb. Hosts mount as the
  `cephfs-ubuntu` CephFS user, whose `aes256k` key needs a 7.0+ kernel *and* a
  ceph-common new enough to parse it (Ubuntu 24.04's 19.2.3 `mount.ceph` rejects
  it as "not valid base64"). The role defaults set `ceph_client_name`,
  `ceph_secret_file` (a vault-encrypted file in `roles/common/files/ceph/`,
  gitignored like every `*.secret`) and `ceph_upstream_release: tentacle`, which
  adds the `download.ceph.com` repo and installs ceph-common from it (set it to
  `''` to keep the distro package). A k3s node must be on the HWE 7.0 kernel
  before the common role runs on it. Changing the user only rewrites fstab — the
  mount module's in-place remount keeps the old user, so each mount needs an
  explicit `umount` + `mount` afterwards.
- **Exclusions**: Hosts are excluded by hostname in the `when` conditions of the
  common role (`tasks/main.yml`, `mount-smb.yaml`, `mount-ceph.yaml`), not in
  host_vars
- **Samba shares**: Shares live in the static `roles/samba/files/smb.conf`. The
  `scansnap` share (`/mnt/homes/scansnap` on CephFS) is shared by two users
  through the `scansnap` group (setgid dir + `force group`). Samba passwords
  (`smbpasswd`) are set by hand, not by Ansible.
