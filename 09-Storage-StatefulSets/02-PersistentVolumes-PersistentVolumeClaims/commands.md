# Kubernetes PersistentVolumes (PV) and PersistentVolumeClaims (PVC) – Commands

## 1. PersistentVolume (PV) Commands

```bash
# List all PersistentVolumes in the cluster
kubectl get pv

# Display a specific PersistentVolume
kubectl get pv <pv-name>

# Create or update a PV using YAML
kubectl apply -f pv.yaml

# Delete a specific PV
kubectl delete pv <pv-name>

# Watch PV status changes continuously
kubectl get pv -w

# Display detailed information about a PV
kubectl describe pv <pv-name>
```

### Important Fields to Check in PV Description

| Field | What to Observe |
|---|---|
| Name | PV resource name. |
| Labels | Labels assigned to the PV. |
| Status | Available, Bound, Released or Failed. |
| Claim | PVC name and namespace bound to this PV. |
| Reclaim Policy | Retain, Delete or Recycle (deprecated). |
| StorageClass | Associated StorageClass name. |
| Capacity | Total storage capacity. |
| Access Modes | RWO, ROX, RWX or RWOP. |
| VolumeMode | Filesystem or Block. |
| Source | Storage backend, such as CSI, NFS, hostPath or local. |
| Events | Any provisioning, binding or storage-related errors. |

---

## 2. PersistentVolumeClaim (PVC) Commands

```bash
# List PVCs in the current namespace
kubectl get pvc

# List PVCs across all namespaces
kubectl get pvc -A

# Display a specific PVC
kubectl get pvc <pvc-name>

# Create or update a PVC using YAML
kubectl apply -f pvc.yaml

# Delete a specific PVC
kubectl delete pvc <pvc-name>

# Watch PVC status changes continuously
kubectl get pvc -w

# Display detailed information about a PVC
kubectl describe pvc <pvc-name>
```

### Important Fields to Check in PVC Description

| Field | What to Observe |
|---|---|
| Name | PVC resource name. |
| Namespace | Namespace where PVC exists. |
| Status | Pending, Bound or Lost. |
| Volume | Name of the PV bound to this PVC. |
| StorageClass | Requested StorageClass. |
| Access Modes | Requested access mode. |
| VolumeMode | Filesystem or Block. |
| Capacity | Capacity of the bound PV. |
| Used By | Pods currently referencing this PVC. |
| Events | Binding failures, provisioning errors or other warnings. |

---

## 3. Verify PV and PVC Binding

```bash
# Check all PersistentVolumes
kubectl get pv

# Check all PersistentVolumeClaims
kubectl get pvc

# Check detailed PV information
kubectl describe pv <pv-name>

# Check detailed PVC information
kubectl describe pvc <pvc-name>

# Check PV configuration in YAML
kubectl get pv <pv-name> -o yaml

# Check PVC configuration in YAML
kubectl get pvc <pvc-name> -o yaml
```

**Important:** A PVC is namespace-scoped, whereas a PV is cluster-scoped. A PV can be bound to only one PVC at a time.