# Kubernetes PersistentVolumes (PV) and PersistentVolumeClaims (PVC) – Understanding

# Part 1: PersistentVolume (PV)

## 1. PV YAML Manifest

### pv.yaml

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: pv-storage
  labels:
    type: local

spec:
  capacity:
    storage: 5Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
```

## 2. Mandatory vs Optional YAML Fields

| YAML Key | Mandatory / Optional | Explanation |
|---|---|---|
| apiVersion | Mandatory | Defines the Kubernetes API version. |
| kind | Mandatory | Defines the resource type (PersistentVolume). |
| metadata | Mandatory | Contains resource metadata. |
| metadata.name | Mandatory | Unique PV name. |
| metadata.labels | Optional | Used for selecting PVs using labels and selectors. |
| spec | Mandatory | Defines the PV configuration. |
| spec.capacity | Mandatory | Storage capacity must be specified. |
| spec.capacity.storage | Mandatory | Defines storage size, such as 5Gi. |
| spec.volumeMode | Optional | Defaults to Filesystem. |
| spec.accessModes | Mandatory | Defines supported access modes. |
| spec.persistentVolumeReclaimPolicy | Optional | Defaults to Retain for statically provisioned PVs. |
| spec.storageClassName | Optional | Can be omitted or explicitly set to an empty string. |
| spec.hostPath | Conditional | Required if you choose hostPath as the volume source. |
| hostPath.path | Mandatory within hostPath | Defines the node directory. |
| hostPath.type | Optional | Defines the expected type of filesystem path. |

**Important:** A PV must specify a valid volume source, such as hostPath, nfs, local, or csi. The exact configuration depends on the chosen source.

## 3. AccessModes Options

| Access Mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Volume can be mounted as read-write by a single node. Multiple Pods on that node may access it. |
| ReadOnlyMany (ROX) | Volume can be mounted as read-only by multiple nodes. |
| ReadWriteMany (RWX) | Volume can be mounted as read-write by multiple nodes. |
| ReadWriteOncePod (RWOP) | Volume can be mounted as read-write by a single Pod cluster-wide. |

**Interview point:** AccessModes describe how a volume can be mounted, not necessarily application-level access restrictions.

## 4. PersistentVolumeReclaimPolicy Options

| Policy | Explanation |
|---|---|
| Retain | PV and underlying data are retained after PVC deletion. Manual cleanup is required. |
| Delete | PV and its underlying storage are deleted when the PVC is released, if supported by the provisioner. |
| Recycle | Performs basic directory cleanup (rm -rf) before making the volume available again. Deprecated. |

**Interview point:** Retain is useful when you want to preserve important data even after deleting the PVC.

## 5. VolumeMode Options

| Option | Explanation |
|---|---|
| Filesystem | Storage is mounted as a filesystem inside the container. This is the default. |
| Block | Storage is exposed as a raw block device without a filesystem. |

## 6. Volume Source Options

A PV needs a storage source. Some common options are:

| Volume Source | Explanation |
|---|---|
| hostPath | Uses a directory on the Kubernetes node. Mainly for local testing. |
| nfs | Uses a Network File System shared across nodes. |
| csi | Uses a Container Storage Interface driver to integrate external storage. |
| local | Uses locally attached storage on a particular Kubernetes node. |
| awsElasticBlockStore | Legacy in-tree AWS EBS volume integration; CSI is preferred. |
| persistentVolumeClaim | Not a valid PV volume source; this is used in Pod specifications to consume a PVC. |

### Examples of Volume Sources

**hostPath**

```yaml
hostPath:
  path: /mnt/data
  type: DirectoryOrCreate
```

**NFS**

```yaml
nfs:
  server: 192.168.1.100
  path: /exports/data
```

**CSI**

```yaml
csi:
  driver: ebs.csi.aws.com
  volumeHandle: vol-0123456789abcdef0
  fsType: ext4
```

## 7. Are manual, fast, standard and premium default Kubernetes values?

No. These are not built-in Kubernetes StorageClass names.

They are user-defined names.

| Name | Meaning | Built-in Default? |
|---|---|---|
| manual | Usually used for manually provisioned storage. | No |
| fast | Usually represents SSD/high-performance storage. | No |
| standard | Usually represents general-purpose storage. | No |
| slow | Could represent lower-performance storage. | No |
| premium | Could represent premium storage. | No |

## 8. What should you use for static provisioning?

For your Kubernetes practice, I recommend explicitly using an empty StorageClass name if you want a static PV/PVC example without default StorageClass interference.

- `manual` → A user-defined StorageClass name, not a Kubernetes default.
- `""` → Explicitly requests no StorageClass.

### Interview Question: How do you ensure a PVC binds to a statically created PV without triggering dynamic provisioning?

Set `storageClassName: ""` explicitly in both the PV and PVC.

This prevents default StorageClass assignment for that claim and allows matching against a PV without a StorageClass.

---

# Part 2: PersistentVolumeClaim (PVC)

## 9. PVC YAML Manifest

### pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: pvc-storage
  namespace: default

spec:
  accessModes:
    - ReadWriteOnce

  volumeMode: Filesystem

  resources:
    requests:
      storage: 5Gi

  storageClassName: ""

  selector:
    matchLabels:
      type: local
```

## 10. Mandatory vs Optional YAML Fields

| YAML Key | Mandatory / Optional | Explanation |
|---|---|---|
| apiVersion | Mandatory | API version used to create the PVC (v1). |
| kind | Mandatory | Defines the resource type (PersistentVolumeClaim). |
| metadata | Mandatory | Contains PVC metadata. |
| metadata.name | Mandatory | Unique PVC name within its namespace. |
| metadata.namespace | Optional | Namespace where PVC is created. Defaults to default. |
| spec | Mandatory | Defines storage requirements. |
| spec.accessModes | Mandatory | Defines the required access mode. |
| spec.volumeMode | Optional | Defaults to Filesystem. |
| spec.resources | Mandatory | Defines storage resource requirements. |
| spec.resources.requests.storage | Mandatory | Specifies requested storage capacity, such as 5Gi. |
| spec.storageClassName | Optional | Specifies the required StorageClass. |
| spec.selector | Optional | Restricts matching PVs using labels. |
| spec.volumeName | Optional | Explicitly requests a particular PV by name. |

## 11. What is selector in PVC?

`selector` is used to select PVs based on their labels.

### Example

PVC:

```yaml
selector:
  matchLabels:
    type: local
```

Suppose your PV has:

```yaml
metadata:
  labels:
    type: local
```

The PVC will consider PVs matching this label.

## 12. What is volumeName in PVC?

`volumeName` is used when you want to bind a PVC to a specific PV.

### Example

```yaml
spec:
  volumeName: pv-storage
```

This tells Kubernetes to look for the PV named `pv-storage`, subject to compatibility requirements.

---

# Part 3: Important Interview Revision

| Concept | Key Point |
|---|---|
| PV | Represents the actual storage resource. |
| PVC | Represents the application's storage request. |
| PV Controller | Manages PV and PVC binding. |
| Static Provisioning | Administrator manually creates storage and PV. |
| Dynamic Provisioning | Storage is automatically provisioned through StorageClass and PVC. |
| AccessModes | Defines how a volume can be mounted. |
| VolumeMode | Defines Filesystem or Block storage. |
| Reclaim Policy | Defines what happens to storage after PVC deletion. |
| Selector | Matches PV labels. |
| VolumeName | Requests a specific PV by name. |
| StorageClassName | Specifies the StorageClass used for provisioning or matching. |

**Important distinction:**

- PV is cluster-scoped.
- PVC is namespace-scoped.
- One PV can bind to only one PVC at a time.
- A Pod consumes storage through a PVC, not by directly referencing a PV.