# Kubernetes Storage Provisioners

Kubernetes supports different storage provisioners and storage solutions depending on the environment, storage requirements and application architecture.

## 1. Rancher Local Path Provisioner

**Category:** Local Persistent Storage

- **What it does:** Dynamically creates PersistentVolumes (PVs) using directories on Kubernetes worker nodes.
- **Local kind:** Very easy to install and practise with.
- **Cloud:** Can run on cloud VMs, but storage remains tied to individual node disks.
- **Where to use:** Learning PV, PVC, StorageClass, dynamic provisioning and reclaim policies.
- **Limitation:** Not distributed storage. Node failure or rescheduling can make the data unavailable.

## 2. OpenEBS

**Category:** Kubernetes Storage and CSI

- **What it does:** Provides Kubernetes storage solutions, including local and replicated storage engines.
- **Local kind:** Can be installed, depending on the selected engine and cluster resources.
- **Cloud:** Can run on supported cloud VMs or bare-metal infrastructure.
- **Where to use:** Learning CSI, local persistent storage, storage engines and, with suitable engines, replicated storage.
- **Limitation:** Different OpenEBS engines have different capabilities. LocalPV is not the same as replicated storage.

## 3. Longhorn

**Category:** Distributed Storage

- **What it does:** Provides distributed block storage with replication across Kubernetes nodes.
- **Local kind:** Possible, but needs suitable node resources and configuration; it is heavier than Rancher Local Path.
- **Cloud:** Can run on supported cloud VMs or bare-metal nodes with suitable disks.
- **Where to use:** Persistent volumes that need replication, volume snapshots, backups and storage management.
- **Limitation:** Requires multiple suitable nodes for meaningful replication and has additional resource overhead.

## 4. Rook + Ceph

**Category:** Advanced Production Storage

- **What it does:** Uses Rook to orchestrate Ceph storage within Kubernetes.
- **Local kind:** Technically possible, but resource-intensive and not ideal for a small local cluster.
- **Cloud:** Can run on supported cloud VMs or bare-metal infrastructure with appropriate disks.
- **Where to use:** Large-scale distributed storage, block storage, shared file storage and object storage.
- **Limitation:** More complex to install, operate, monitor and troubleshoot.

## 5. NFS Provisioner

**Category:** Shared File Storage

- **What it does:** Dynamically provisions PVs using directories on an NFS server.
- **Local kind:** Works if you have an accessible NFS server.
- **Cloud:** Works with an NFS server or managed NFS service.
- **Where to use:** Shared file storage for applications that need multiple Pods to access the same files.
- **Limitation:** Depends on NFS server availability, network connectivity and performance.

## 6. Cloud Provider CSI Drivers

**Category:** Cloud-Native Production Storage

- **What it does:** Connects Kubernetes to the cloud provider's storage services through CSI.
- **Local kind:** Not normally useful without access to the relevant cloud infrastructure.
- **Cloud:** Supported directly when configured with the required IAM permissions, networking and cloud resources.
- **Where to use:** Production workloads requiring managed block or file storage.
- **Limitation:** Provider-specific configuration, permissions, costs and storage constraints apply.

### Comparison of Storage Provisioners

| Provisioner | Storage Type | Primary Purpose |
|---|---|---|
| Rancher Local Path | Local storage | Dynamic local PV provisioning |
| OpenEBS | Local / Replicated | Kubernetes storage and CSI |
| Longhorn | Distributed block storage | Replication and high availability |
| Rook + Ceph | Distributed block, file and object | Advanced production storage |
| NFS Provisioner | Shared file storage | Shared access across Pods |
| Cloud CSI Drivers | Cloud block / file | Managed cloud storage |

---

# Installing Rancher Local Path Provisioner

<badge color="success">Recommended for your kind lab</badge>

The upstream stable deployment currently documented in this lab uses version `v0.0.37`.

## 1. Install the Provisioner

```bash
kubectl apply -f \
https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.37/deploy/local-path-storage.yaml
```

This manifest creates the `local-path-storage` namespace and installs the provisioner resources.

## 2. Verify Installation

### Check Namespace

```bash
kubectl get namespace local-path-storage
```

### Check Provisioner Pods

```bash
kubectl get pods -n local-path-storage
```

### Check Deployment

```bash
kubectl get deployment -n local-path-storage
```

### Check StorageClass

```bash
kubectl get storageclass
```

### Check Provisioner Logs

```bash
kubectl logs -n local-path-storage \
-l app=local-path-provisioner
```

## 3. Wait for Provisioner Deployment

Wait until the provisioner Deployment becomes Available.

```bash
kubectl wait \
  --for=condition=Available \
  deployment/local-path-provisioner \
  -n local-path-storage \
  --timeout=120s
```

## 4. Expected Result

Verify that:

- `local-path-storage` namespace exists.
- Local Path Provisioner Pod is Running and Ready.
- Provisioner Deployment is Available.
- StorageClass is registered.

```bash
kubectl get pods -n local-path-storage
kubectl get deployment -n local-path-storage
kubectl get sc
```

---

# Learning Recommendation

For a local kind Kubernetes lab, follow this progression:

1. **Rancher Local Path Provisioner:** Learn dynamic provisioning, PV, PVC, StorageClass and reclaim policies.
2. **OpenEBS:** Understand CSI architecture and different storage engines.
3. **Longhorn:** Learn distributed storage, replication, snapshots and backups.
4. **Rook + Ceph:** Explore advanced distributed storage architecture.
5. **NFS Provisioner:** Practise shared storage and RWX access.
6. **Cloud Provider CSI Drivers:** Understand production cloud storage integration, such as AWS EBS CSI and EFS CSI.

**Important:** These solutions do not all provide the same storage architecture. Local storage, shared file storage and distributed replicated block storage solve different problems.