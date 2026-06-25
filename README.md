# Argo CD Rook/Ceph repo

This repository bootstraps a Rook/Ceph storage cluster from Argo CD. It installs:

1. `rook-ceph` operator Helm chart
2. `ceph-csi-drivers` Helm chart
3. A `CephCluster` that consumes partitions exposed through `/dev/disk/by-partlabel/r-rookdata*`
4. Block, file, and object storage resources:
   - `rook-ceph-block` StorageClass for RBD block PVCs
   - `rook-cephfs` StorageClass for CephFS RWX PVCs
   - `rook-ceph-bucket` StorageClass for S3 ObjectBucketClaims
   - RGW service `rook-ceph-rgw-ceph-objectstore` in namespace `rook-ceph`

## Important assumptions

This repo is deliberately configured to work on one or more Kubernetes nodes by using single-replica Ceph pools and one monitor. That makes bootstrap possible on any node count, including one node, but it is **not highly available**. For production on 3+ storage nodes, increase pool replication size and monitor count as described below.

Rook will only use partitions/devices matching:

```text
/dev/disk/by-partlabel/r-rookdata*
```

Prepare each storage partition with a GPT PARTLABEL such as `r-rookdata` or a unique suffix like `r-rookdata-1`. The partition must be empty and must not be mounted.

Example preparation, replacing `/dev/sdb` with the correct disk:

```bash
sudo sgdisk --zap-all /dev/sdb
sudo sgdisk -n 1:0:0 -c 1:r-rookdata /dev/sdb
sudo partprobe /dev/sdb
ls -l /dev/disk/by-partlabel/r-rookdata*
```

## Install

Commit this repo and update the `repoURL` placeholders in:

```text
argocd/apps.yaml
```

Then apply the app-of-apps manifest:

```bash
kubectl apply -f argocd/apps.yaml
```

The applications use Argo CD sync waves:

- wave 0: Rook operator
- wave 1: Ceph CSI drivers
- wave 2: Ceph cluster and storage resources

## Verify

```bash
kubectl -n rook-ceph get pods
kubectl -n rook-ceph get cephcluster
kubectl get storageclass rook-ceph-block rook-cephfs rook-ceph-bucket
kubectl -n rook-ceph get svc rook-ceph-rgw-ceph-objectstore
```

## Use block storage

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: block-test
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: rook-ceph-block
  resources:
    requests:
      storage: 10Gi
```

## Use file storage

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cephfs-test
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: rook-cephfs
  resources:
    requests:
      storage: 10Gi
```

## Use object storage

```yaml
apiVersion: objectbucket.io/v1alpha1
kind: ObjectBucketClaim
metadata:
  name: bucket-test
spec:
  generateBucketName: bucket-test
  storageClassName: rook-ceph-bucket
```

## Production hardening for 3+ nodes

For real HA, edit `manifests/rook-ceph-cluster/cluster.yaml` and storage manifests:

- set `spec.mon.count: 3`
- set pool `replicated.size: 3`
- keep `failureDomain: host`
- consider enabling encryption, monitoring, resource requests/limits, topology labels, backups, and an ingress/load balancer for RGW

Do not increase replication size until you have enough usable OSD failure domains, or Ceph will not become healthy.
