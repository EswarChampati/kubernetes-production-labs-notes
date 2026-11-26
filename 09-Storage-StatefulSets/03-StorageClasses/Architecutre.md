# Kubernetes Storage Architecture – AWS EBS and EFS

## 1. AWS Storage Types

### Amazon EBS (Elastic Block Store)
- Block storage.
- Typically attached to one EC2 instance at a time for EKS workloads.
- Suitable for databases.
- Commonly uses ReadWriteOnce (RWO).
- Generally restricted to a single Availability Zone.

### Amazon EFS (Elastic File System)
- Shared file storage.
- Multiple worker nodes can mount it simultaneously.
- Suitable for shared application files.
- Supports ReadWriteMany (RWX).
- Can be accessed across multiple Availability Zones.

---

## 2. Complete Component Classification

| Component | Where does it run? | Installed by default? |
|---|---|---|
| API Server | Control plane | Yes |
| etcd | Control plane | Yes, in self-managed clusters; managed by EKS |
| PV Controller | Controller Manager | Yes |
| Scheduler | Control plane | Yes |
| Attach/Detach Controller | Controller Manager | Yes |
| External Provisioner | CSI controller Pod | No |
| External Attacher | CSI controller Pod | No |
| CSI Controller Plugin | CSI controller Pod | No |
| CSI Node Plugin | Worker nodes (DaemonSet) | No |
| Kubelet | Every worker node | Yes |
| VolumeAttachment | Kubernetes API object | Built-in resource; created when required |

---

## 3. Understand the Two Major Layers

### Layer 1: Kubernetes Core Components

**Control Plane**
- API Server
- etcd
- Scheduler
- Controller Manager
- PV Controller
- Attach/Detach Controller

### Layer 2: CSI Driver Components

**CSI Controller Deployment**
- External Provisioner
- External Attacher
- AWS EBS CSI Controller Plugin

**CSI Node Deployment**
- AWS EBS CSI Node Plugin
- Runs as a DaemonSet on eligible worker nodes.

---

## 4. Dynamic Volume Provisioning

### Complete Workflow

1. Developer creates a PVC and Pod.

   PVC references StorageClass (`gp3-storage`).

2. Scheduler's VolumeBinding Plugin:

   Selects a suitable worker node when using `WaitForFirstConsumer`.

3. External Provisioner (CSI sidecar):

   Detects the PVC and reads the StorageClass.

   Identifies the CSI driver and storage parameters.

4. External Provisioner calls `CreateVolume()` on the CSI Controller Plugin through CSI gRPC.

5. CSI Controller Plugin communicates with the AWS EC2 API.

6. AWS creates the EBS volume.

   Example:

   - Size: 20Gi
   - Type: gp3
   - Zone: ap-south-1a

7. External Provisioner creates the PV through the Kubernetes API Server.

8. Kubernetes binds the PV to the PVC.

---

## 5. Volume Attachment – Attach EBS to Worker Node

Once the PV is bound and the Pod's scheduling is completed, Kubernetes must attach the EBS volume to the EC2 instance running the selected worker node.

### Complete Workflow

1. Pod gets scheduled to Worker Node 2.

2. Attach/Detach Controller (Kubernetes Controller Manager):

   Identifies that the PV needs attachment to Worker Node 2.

3. Creates a VolumeAttachment Kubernetes API resource.

   Specifies the PV and target worker node.

4. External Attacher (CSI sidecar container):

   Watches VolumeAttachment objects.

5. Calls `ControllerPublishVolume()` on the CSI Controller Plugin.

6. CSI Controller Plugin communicates with the AWS EC2 API (`AttachVolume`).

7. EBS volume gets attached to the EC2 instance running Worker Node 2.

8. VolumeAttachment status becomes:

   `attached: true`

### Component Responsibilities

- **Attach/Detach Controller:** Identifies attachment requirements and manages the desired attachment state.
- **VolumeAttachment:** Kubernetes API resource representing the volume-to-node attachment.
- **External Attacher:** CSI sidecar that processes VolumeAttachment requests.
- **CSI Controller Plugin:** Executes the actual attachment operation through AWS.

---

## 6. Volume Mounting – Make Storage Available to PostgreSQL

After the EBS volume is attached to the worker node, the CSI Node Plugin prepares and publishes it for the Pod.

### Complete Workflow

1. Kubelet detects Pod volume requirements.

2. `NodeStageVolume()`:

   CSI Node Plugin prepares the EBS device and mounts the filesystem at a staging location.

3. `NodePublishVolume()`:

   Publishes the staged volume to the Pod-specific volume directory.

4. Kubelet makes the volume available to the application container.

5. PostgreSQL accesses storage at:

   `/var/lib/postgresql/data`

6. PostgreSQL starts writing database data to the EBS persistent volume.

### Component Responsibilities

- **Kubelet:** Coordinates volume operations on the worker node.
- **CSI Node Plugin:** Implements `NodeStageVolume()` and `NodePublishVolume()`.
- **NodeStageVolume:** Prepares and mounts the filesystem at the node-level staging location.
- **NodePublishVolume:** Makes the staged volume available to the specific Pod.

---

## 7. Pod Deletion – Volume Unmounting and Detachment

Suppose you execute:

```bash
kubectl delete pod postgres
```

### Complete Cleanup Workflow

1. Pod gets deleted.
2. Kubelet stops the application container.
3. `NodeUnpublishVolume()`:
   - CSI Node Plugin removes the Pod-specific mount.
4. `NodeUnstageVolume()`:
   - Unmounts the node-level staging location.
5. Attach/Detach Controller identifies that volume detachment is required.
6. VolumeAttachment enters its deletion lifecycle.
7. External Attacher processes the deletion and calls `ControllerUnpublishVolume()`.
8. CSI Controller Plugin communicates with the AWS EC2 API (`DetachVolume`).
9. EBS volume gets detached from the EC2 instance.

### Data Preservation

**Important:** When only the Pod is deleted:

| Resource | Result |
|---|---|
| Pod | Deleted |
| PVC | Remains |
| PV | Remains |
| EBS volume | Remains |
| Database data | Preserved |

The volume can subsequently be attached to another suitable worker node when a replacement Pod is scheduled.

---

## 8. EBS Volume Created in AWS

The CSI Controller Plugin communicates with AWS and creates:

```text
Volume ID: vol-0123456789abcdef0
Size:      20Gi
Type:      gp3
Zone:      ap-south-1a
```

### PV Created by External Provisioner

After successful volume creation, the External Provisioner creates the PV through the Kubernetes API Server.

Important PV fields:

```yaml
persistentVolumeReclaimPolicy: Delete

csi:
  driver: ebs.csi.aws.com
  volumeHandle: vol-0123456789abcdef0
  fsType: ext4
```

### What is External Provisioner?

**Interview answer:**

External Provisioner is a CSI sidecar container that runs alongside the CSI Controller Plugin in the CSI controller Pod.

Its responsibilities are:

1. Watches PVC provisioning requirements.
2. Reads the associated StorageClass.
3. Identifies the CSI driver and storage parameters.
4. Calls `CreateVolume()` on the CSI Controller Plugin.
5. Creates the PV object after successful volume provisioning.

---

## 9. What is VolumeAttachment?

VolumeAttachment is a Kubernetes API resource that represents the attachment relationship between a PersistentVolume and a worker node.

It is not a physical volume or a sidecar.

## 10. What is External Attacher?

External Attacher is a sidecar container running inside the CSI controller Pod.

It watches VolumeAttachment resources and calls `ControllerPublishVolume()` on the CSI Controller Plugin.

VolumeAttachment specifies which EBS volume needs to be attached to which worker node.

The External Attacher invokes `ControllerPublishVolume()` on the CSI Controller Plugin, which communicates with AWS to attach that specific EBS volume to the respective EC2 worker node.

## 11. What is Attach/Detach Controller?

It is a Kubernetes control-plane controller responsible for managing the desired volume attachment state.

It identifies which volumes need to be attached or detached from worker nodes and coordinates the VolumeAttachment workflow.