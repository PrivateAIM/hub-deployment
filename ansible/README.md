# Debian 13 MicroK8s

Installs and configures an independent MicroK8s host. Requires Ansible Core 2.15+, SSH access, and
passwordless `sudo` (or `--ask-become-pass`) on the Debian 13 targets.

## Inventory

```bash
cp inventory/hosts.example.yml inventory/hosts.yml
```

Shared variables belong under `microk8s_hosts.vars`; host-specific values can be set below each
host. Important variables:

```yaml
microk8s_channel: 1.36/stable
# Optional: dedicated data volume. Empty keeps MicroK8s data on the root disk.
microk8s_snap_data_device: /dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_<volume-id>
microk8s_snap_data_path: /mnt/microk8s
microk8s_users:
  - debian
# Optional: run Kubernetes on the private network instead of the NAT NIC.
microk8s_node_ip: 192.168.126.10
microk8s_calico_ip_autodetection_method: cidr=192.168.126.0/24
```

### Data device

`microk8s_snap_data_device` is optional. When set, it must be a dedicated block device. Use a
stable `/dev/disk/by-id/…` path: `/dev/sdX` and `/dev/vdX` names change between reboots. If the
device has no filesystem, the role formats it as ext4 with 1 % reserved blocks
(`microk8s_snap_data_reserved_percent`). Existing filesystems are preserved. Devices with child
partitions or unexpected mounts are rejected.

The role mounts the device by UUID at `microk8s_snap_data_path` and bind-mounts
`<path>/microk8s/common` onto `/var/snap/microk8s/common`. The fstab lines carry systemd ordering,
and drop-ins (`snap.microk8s.daemon-{containerd,kubelite}.service.d/10-data-mount.conf`) keep
containerd and kubelite from starting without the data mount:

```
UUID=<uuid> /mnt/microk8s ext4 defaults,nofail,x-systemd.device-timeout=30s 0 2
/mnt/microk8s/microk8s/common /var/snap/microk8s/common none bind,x-systemd.requires-mounts-for=/mnt/microk8s,x-systemd.before=snap.microk8s.daemon-containerd.service,x-systemd.before=snap.microk8s.daemon-kubelite.service 0 0
```

Existing lines for the same mount points are replaced in place (a backup of `/etc/fstab` is kept),
so a re-run is a no-op.

### Kubelet

Every host gets:

- `--eviction-hard="memory.available<100Mi,nodefs.available<5Gi,imagefs.available<5Gi"`
  (`microk8s_kubelet_eviction_hard`; the flag replaces all kubelet defaults).
- `imageMaximumGCAge: 168h` (`microk8s_image_maximum_gc_age`) through
  `--config-dir=${SNAP_DATA}/args/kubelet.conf.d` and `kubelet.conf.d/10-image-gc.conf`. An existing
  `--config=` line is left alone; the drop-in directory merges on top of it.

`microk8s_node_ip` additionally sets kubelet `--node-ip` and kube-apiserver `--advertise-address`.
`microk8s_calico_ip_autodetection_method` sets Calico's `IP_AUTODETECTION_METHOD` in
`args/cni-network/cni.yaml` and on the `calico-node` DaemonSet.

Changes restart kubelite, which also restarts the node's API server. The restart is throttled to one
host at a time; on an HA control plane, still run against one node at a time (`--limit`) and wait
until it has settled. The role ends by reading `configz` and asserting the eviction and image GC
values.

## Install MicroK8s

```bash
ansible-playbook -i inventory/hosts.yml microk8s.yml --check --diff
ansible-playbook -i inventory/hosts.yml microk8s.yml --diff
```

Reconnect after the run so new `microk8s` group membership takes effect.

## Upgrade Debian

```bash
ansible-playbook -i inventory/hosts.yml upgrade.yml --diff
```

This upgrades packages and reports whether a reboot is required. It does not drain or reboot
hosts.
