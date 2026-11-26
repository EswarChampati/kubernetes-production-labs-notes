# Kubernetes PersistentVolumes (PV) and PersistentVolumeClaims (PVC) – Interview Questions

## 1. What is a PersistentVolume (PV)?

A PersistentVolume (PV) is a cluster-level storage resource provisioned by an administrator or dynamically through a StorageClass.

It provides persistent storage to Kubernetes Pods independently of their lifecycle, so data survives even if a Pod is deleted or recreated.

## 2. What is the purpose of storageClassName in PV?

`storageClassName` associates a PersistentVolume with a StorageClass.

During PVC binding, Kubernetes uses it as one of the matching criteria. It also helps distinguish static provisioning from dynamic provisioning.

## 3. What are the types of provisioning?

### Static Provisioning

Yes, the administrator manually creates the underlying storage and PV using YAML.

### Dynamic Provisioning

No, you don't manually create PVs. You create a StorageClass and PVC, and the CSI provisioner automatically creates the storage and PV.

**Industry practice:**

- Dynamic provisioning is commonly preferred in cloud environments like AWS EKS.
- Static provisioning is used when you already have existing storage that needs to be connected to Kubernetes.

## 4. What is a PersistentVolumeClaim (PVC)?

A PersistentVolumeClaim (PVC) is a request for storage made by a user or application.

Kubernetes matches the PVC with a suitable PersistentVolume (PV) based on storage capacity, access modes, StorageClass and other requirements.

**Interview answer:** PV represents the actual storage resource, whereas PVC represents the application's request for that storage.

## 5. What is the PV Controller (PersistentVolume Controller)?

The PersistentVolume (PV) Controller is a Kubernetes control-plane controller responsible for managing the lifecycle of PVs and PVCs.

It continuously watches PVs and PVCs and attempts to bind a suitable available PV to each PVC.

## 6. Explain the PV and PVC matching process.

When a PVC is created, the PV Controller checks whether an available PV satisfies the PVC's requirements.

### Matching Criteria

1. **Capacity:** PV capacity must be equal to or greater than the PVC's requested storage.
2. **AccessModes:** PV must support the access modes requested by the PVC.
3. **StorageClass:** PV and PVC must have matching StorageClass names.
4. **VolumeMode:** PV and PVC must have compatible volume modes (Filesystem or Block).
5. **Selector:** If the PVC specifies a selector, the PV must have matching labels.
6. **VolumeName:** If the PVC specifies a particular PV name, that PV must be available and compatible.

### What happens after matching?

- **If a suitable PV is found:** The PV Controller binds the PV to the PVC, and both resources enter the Bound state.
- **If no suitable PV is found:** The PVC remains in the Pending state. If dynamic provisioning is configured, Kubernetes can request a provisioner to create suitable storage.

## 7. Can multiple PVCs bind to one PV?

No. A PV can be bound to only one PVC at a time.

## 8. What are the PV lifecycle phases?

| Phase | Explanation |
|---|---|
| Available | PV is created and ready to be claimed. |
| Bound | PV is successfully associated with a PVC. |
| Released | PVC is deleted, but the PV has not yet been made available for another claim. |
| Failed | Automatic reclamation has failed. |

## 9. What are the PersistentVolumeClaim (PVC) lifecycle phases?

A PVC has three main phases:

1. **Pending:** PVC is created, but Kubernetes has not yet found or provisioned suitable storage.
2. **Bound:** PVC is successfully associated with a PV and can be consumed by a Pod.
3. **Lost:** The previously bound PV is no longer available to the PVC.

## 10. How do you reuse a retained PV?

For a statically provisioned PV, the general recovery procedure is:

```bash
kubectl get pv
kubectl describe pv <pv-name>
```

Then:

1. Verify the underlying storage and its data.
2. Remove the old claim reference (`claimRef`) from the PV after confirming the old PVC is deleted.
3. Create a new PVC with matching storage requirements.
4. Verify that the new PVC binds to the PV.

### How to remove the old claim reference?

```bash
kubectl edit pv <pv-name>
```

Remove the `spec.claimRef` section and save.

**Important:** Verify the underlying data and ensure the old claim is no longer in use before clearing the claim reference.