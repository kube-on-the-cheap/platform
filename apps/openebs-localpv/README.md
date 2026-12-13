# OpenEBS LocalPV

Local persistent storage for Kubernetes clusters using [OpenEBS](https://openebs.io/) with the rawfile CSI driver.

## Architecture

The deployment uses the OpenEBS Helm chart (`openebs ~4.4`) managed by FluxCD, with the **rawfile** and **LVM** engines enabled on understairs. ZFS and Mayastor are disabled. Rawfile is being phased out in favour of LVM LocalPV: `openebs-lvm` is the default StorageClass and no workload uses rawfile any more.

### Components

- **rawfile-localpv-controller** -- StatefulSet (1 replica) managing volume lifecycle
- **rawfile-localpv-node** -- DaemonSet running on workers only (post-render node affinity in the understairs overlay)
- **localpv-provisioner** -- Handles hostPath provisioning (not actively used)

### StorageClass

| Name | Provisioner | Default | Volume Binding | Expansion |
|------|-------------|---------|----------------|-----------|
| `openebs-rawfile` | `rawfile.csi.openebs.io` | No | `WaitForFirstConsumer` | Yes |
| `openebs-lvm` | `local.csi.openebs.io` | Yes | `WaitForFirstConsumer` | Yes |

`openebs-rawfile` parameters: `basePath=/var/mnt/openebs-rawfiles` (ignored by rawfile v0.12), `fsType=xfs`.

`openebs-lvm` creates thick LVM logical volumes (xfs) in the `vg-openebs` volume group on minipc1's NVMe. The partition is a Talos `RawVolumeConfig` (`r-openebs-lvm`, onprem-infra); the LVM physical volume and volume group were created once by hand, and Talos activates them at boot. The lvm-localpv node plugin runs on minipc1 only (`lvm-localpv.lvmNode.nodeSelector`), and the StorageClass restricts topology to minipc1. The lvm-localpv controller holds no data and runs on the control plane (pi1) with the other cluster-level controllers (`lvm-localpv.lvmController`).

## Directory Structure

```
apps/openebs-localpv/
  base/
    helmrelease.yaml        # HelmRelease (chart: openebs ~4.4, namespace: openebs)
    helmrepository.yaml     # HelmRepository (openebs.github.io/openebs)
    kustomization.yaml
    namespace.yaml          # Namespace with privileged PodSecurity
  overlays/
    understairs/
      kustomization.yaml
      kustomizeconfig.yaml  # nameReference for ConfigMap -> HelmRelease valuesFrom
      openebs-localpv-values.yaml  # Helm values (rawfile only, Talos tolerations)
      storageclass.yaml     # openebs-rawfile StorageClass definition
    freeloader/
      ...                   # Separate cluster overlay
```

## Talos Prerequisites

The rawfile CSI driver requires a dedicated volume mounted at `/var/mnt/openebs-rawfiles` on each node. This is configured outside this repository in the Talos machine configuration:

**Repository:** `onprem-infra/config/understairs/talos/`

- `minipc1-volumes.yaml` -- `UserVolumeConfig` that provisions an ext4 filesystem on an NVMe disk (1 GiB - 750 GiB) via Talos disk selector (`disk.transport == "nvme"`)

This volume is mounted by Talos before kubelet starts; the rawfile node plugin's data directory (`node.dataDirPath`) points at it, and it holds the sparse image file backing each PersistentVolume.

## Notes

- The rawfile node DaemonSet runs on workers only (`node-role.kubernetes.io/control-plane DoesNotExist`, added with a HelmRelease post-renderer because the chart has no placement values). The control plane reports no rawfile capacity, so `WaitForFirstConsumer` never provisions a PV there.
- PV image files live in `rawfile-localpv.node.dataDirPath: /var/mnt/openebs-rawfiles`, the NVMe user volume. The chart default `/var/csi/rawfile` is on the Talos EPHEMERAL partition. The StorageClass `basePath` parameter is not used by rawfile-localpv v0.12.
- Monitoring (Alloy, Loki) is disabled in the Helm values; the cluster uses a centralized Grafana Alloy deployment instead.
