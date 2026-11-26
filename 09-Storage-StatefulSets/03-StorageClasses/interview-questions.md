# Kubernetes StorageClass and Dynamic Provisioning – Interview Questions

## 1. What is the problem with static provisioning?

Suppose you have 100 applications requiring 100 PersistentVolumes.

With static provisioning:
- Administrator must arrange the underlying storage.
- Administrator must manually create 100 PVs.
- Developers create 100 PVCs.
- Managing capacity, storage lifecycle and scaling becomes operationally complex.

That's one of the main reasons dynamic provisioning is preferred in cloud environments.

## 2. What is StorageClass and how does it solve the problem?

A StorageClass defines how Kubernetes should dynamically provision storage.

For example, instead of manually creating 100 PVs, the administrator creates one StorageClass with the CSI provisioner configured.

Whenever developers create PVCs requesting that StorageClass, the provisioner automatically creates the underlying storage and corresponding PVs.

### Without Dynamic Provisioning

Administrator manually creates 100 PVs.

Developers create 100 PVCs.

### With Dynamic Provisioning

Administrator configures one StorageClass.

Developers create 100 PVCs.

CSI provisioner automatically creates storage and PVs.

## 3. Who does what? Static vs Dynamic Provisioning

| Responsibility | Static Provisioning | Dynamic Provisioning |
|---|---|---|
| Manage cloud storage infrastructure | Administrator | Administrator |
| Create actual storage | Administrator | CSI provisioner |
| Create PV | Administrator | External Provisioner |
| Create StorageClass | Not required | Administrator |
| Create PVC | Developer | Developer |
| Bind PV to PVC | Kubernetes PV Controller | Kubernetes PV Controller |
| Mount storage into Pod | CSI Node Plugin (if CSI is used) | CSI Node Plugin |

## 4. Is StorageClass cluster-scoped?

Yes. StorageClass is a cluster-scoped resource, meaning it does not belong to any particular namespace.

| Kubernetes Resource | Scope |
|---|---|
| StorageClass | Cluster-scoped |
| PersistentVolume (PV) | Cluster-scoped |
| PersistentVolumeClaim (PVC) | Namespace-scoped |