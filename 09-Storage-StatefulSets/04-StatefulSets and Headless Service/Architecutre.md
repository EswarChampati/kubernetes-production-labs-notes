# StatefulSet and Headless Service – Complete Storage Architecture

## 1. How Does volumeClaimTemplates Create Storage?

Suppose we have a StatefulSet named `postgres` with three replicas.

```yaml
replicas: 3

volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: gp3-storage
      resources:
        requests:
          storage: 5Gi
```

The StatefulSet Controller creates an individual PVC for every Pod.

### Complete Dynamic Provisioning Workflow

```text
1. StatefulSet Controller creates PVCs
   |
   v
2. PVC references StorageClass
   (gp3-storage)
   |
   v
3. Scheduler's VolumeBinding Plugin
   coordinates Pod scheduling
   (WaitForFirstConsumer)
   |
   v
4. External Provisioner (CSI Sidecar)
   detects PVC and reads StorageClass
   |
   v
5. External Provisioner calls CreateVolume()
   on CSI Controller Plugin
   |
   v
6. CSI Controller Plugin communicates
   with AWS EC2 API
   |
   v
7. AWS creates separate EBS volumes
   for each PVC
   |
   v
8. External Provisioner creates PVs
   |
   v
9. Kubernetes binds PVs to PVCs
```

### Result

| StatefulSet Pod | PVC | PV | EBS Volume |
|---|---|---|---|
| postgres-0 | postgres-data-postgres-0 | PV-1 | EBS-1 |
| postgres-1 | postgres-data-postgres-1 | PV-2 | EBS-2 |
| postgres-2 | postgres-data-postgres-2 | PV-3 | EBS-3 |

**Important:** Each StatefulSet Pod gets its own PVC and, with dynamic provisioning, its own PV and underlying EBS volume.

With `WaitForFirstConsumer`, storage provisioning is coordinated with Pod scheduling and topology selection.

---

## 2. Volume Attachment – Attach EBS to Worker Node

Suppose `postgres-0` gets scheduled to Worker Node 2.

```text
Pod postgres-0 gets scheduled
          |
          v
Attach/Detach Controller
          |
          v
Creates VolumeAttachment
          |
          v
External Attacher (CSI Sidecar)
          |
          v
ControllerPublishVolume()
          |
          v
CSI Controller Plugin
          |
          v
AWS AttachVolume API
          |
          v
EBS Volume-1 attached to EC2 Node
```

### Component Responsibilities

- Attach/Detach Controller identifies the required volume attachment.
- VolumeAttachment represents the PV-to-node attachment relationship.
- External Attacher processes the VolumeAttachment.
- CSI Controller Plugin communicates with AWS.
- AWS attaches the EBS volume to the EC2 instance.

---

## 3. Volume Mounting – Make Storage Available to PostgreSQL

After the EBS volume is attached to the worker node:

```text
Kubelet
   |
   v
CSI Node Plugin
   |
   v
NodeStageVolume()
   |
   v
Filesystem mounted at staging location
   |
   v
NodePublishVolume()
   |
   v
Pod-specific volume directory
   |
   v
PostgreSQL container
   |
   v
/var/lib/postgresql/data
```

### Component Responsibilities

- **Kubelet:** Coordinates volume operations on the worker node.
- **CSI Node Plugin:** Performs node-level storage operations.
- **NodeStageVolume():** Prepares the volume and mounts it at a staging location.
- **NodePublishVolume():** Makes the staged volume available to the specific Pod.

PostgreSQL accesses the mounted volume and stores its database data there.

---

## 4. What Happens When a StatefulSet Pod Is Deleted?

Suppose we execute:

```bash
kubectl delete pod postgres-0 -n database
```

The StatefulSet Controller detects that the desired replica is missing and recreates it.

### Complete Workflow

```text
postgres-0 deleted
       |
       v
StatefulSet Controller
       |
       v
Recreates postgres-0
       |
       v
Uses existing PVC:
postgres-data-postgres-0
       |
       v
Existing PV remains bound
       |
       v
Existing EBS volume is attached
to the appropriate worker node
       |
       v
NodeStageVolume()
       |
       v
NodePublishVolume()
       |
       v
PostgreSQL starts with existing data
```

### What Happens to Storage?

| Resource | Result |
|---|---|
| Old Pod | Deleted |
| Replacement Pod | Created with the same identity |
| PVC | Reused |
| PV | Remains bound |
| EBS volume | Preserved |
| Database data | Preserved |

**Important interview point:**

Deleting a StatefulSet Pod does not normally delete its PVC. The replacement Pod reuses the existing PVC and persistent storage.

The EBS volume may be attached to a different worker node if the replacement Pod is scheduled elsewhere, provided the new node is in a compatible Availability Zone.

---

## 5. What Happens When a StatefulSet Is Scaled Down?

Suppose:

```bash
kubectl scale sts postgres --replicas=3 -n database
```

Now reduce the replicas:

```bash
kubectl scale sts postgres --replicas=2 -n database
```

With the default `OrderedReady` policy, the highest ordinal Pod is removed first.

```text
Before scaling:

postgres-0  → PVC-0 → PV-0 → EBS-0
postgres-1  → PVC-1 → PV-1 → EBS-1
postgres-2  → PVC-2 → PV-2 → EBS-2

After scaling down:

postgres-0  → PVC-0 → PV-0 → EBS-0
postgres-1  → PVC-1 → PV-1 → EBS-1
postgres-2  → Deleted
```

The PVC retention policy determines whether the PVC belonging to the scaled-down Pod is retained or deleted.

By default, StatefulSet PVCs are retained when scaling down.

---

## 6. StatefulSet Storage Architecture – Complete Overview

```text
                  StatefulSet
                       |
                       v
                volumeClaimTemplates
                       |
             +---------+---------+
             |         |         |
             v         v         v
           PVC-0     PVC-1     PVC-2
             |         |         |
             v         v         v
        StorageClass (gp3-storage)
             |
             v
        External Provisioner
             |
             v
        CSI Controller Plugin
             |
             v
           AWS EBS
             |
        +----+----+
        |    |    |
        v    v    v
      PV-0 PV-1 PV-2
        |    |    |
        v    v    v
     postgres-0 postgres-1 postgres-2
        |    |    |
        v    v    v
     PostgreSQL Containers
```

Each StatefulSet replica maintains its own storage identity.

**Key takeaway:** StatefulSet provides stable Pod identity and per-Pod persistent storage through `volumeClaimTemplates`. The CSI driver handles the underlying storage provisioning, attachment and mounting.