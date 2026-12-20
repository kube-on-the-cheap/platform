# OpenEBS LocalPV

Local persistent storage for Kubernetes clusters using [OpenEBS](https://openebs.io/) LVM LocalPV.

## Architecture

The deployment uses the OpenEBS Helm chart managed by FluxCD. The shared base pins `openebs ~4.4`; the understairs overlay pins `4.6.2` (lvm-localpv 1.10.1). On understairs only the **LVM** engine is enabled; rawfile (retired 2026-12-20), hostpath, ZFS and Mayastor are disabled.

### Components (understairs)

- **lvm-localpv-controller** -- Deployment (1 replica) on the control plane (pi1), managing volume lifecycle
- **lvm-localpv-node** -- DaemonSet on minipc1 only, where the volume group lives

### StorageClass

| Name | Provisioner | Default | Volume Binding | Expansion |
|------|-------------|---------|----------------|-----------|
| `openebs-lvm` | `local.csi.openebs.io` | Yes | `WaitForFirstConsumer` | Yes |

`openebs-lvm` creates thick LVM logical volumes (xfs) in the `vg-openebs` volume group on minipc1's NVMe. The partition is a Talos `RawVolumeConfig` (`r-openebs-lvm`, onprem-infra); the LVM physical volume and volume group were created once by hand, and Talos activates them at boot. The lvm-localpv node plugin runs on minipc1 only (`lvm-localpv.lvmNode.nodeSelector`), and the StorageClass restricts topology to minipc1. The lvm-localpv controller holds no data and runs on the control plane (pi1) with the other cluster-level controllers (`lvm-localpv.lvmController`). `shared: "yes"` lets several pods on the node mount one ReadWriteOnce volume.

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
      helmrelease.patch.yaml       # pins chart 4.6.2 for understairs
      openebs-localpv-values.yaml  # Helm values (LVM only, placement)
      storageclass-lvm.yaml        # openebs-lvm StorageClass (default)
    freeloader/
      ...                   # Separate cluster overlay
```

## Talos Prerequisites

Configured outside this repository, in `onprem-infra/config/understairs/talos/`:

- `minipc1-volumes.yaml` -- `RawVolumeConfig` `openebs-lvm` (partition label `r-openebs-lvm`) on the NVMe, selected by disk serial. Talos only creates the partition; `pvcreate` and `vgcreate vg-openebs` were run once by hand from the lvm node plugin container.

## Notes

- Draining minipc1 blocks on the single-instance CNPG primary PDBs; see the Kubernetes notes in the KB for the `nodeMaintenanceWindow` workaround.
- Monitoring (Alloy, Loki) is disabled in the Helm values; the cluster uses a centralized Grafana Alloy deployment instead.
