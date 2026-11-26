# Kubernetes StorageClass – Understanding

## 1. StorageClass YAML Manifest

**Environment:** AWS EKS using the AWS EBS CSI Driver.

**File:** `storageclass.yaml`

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: ebs-gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"

provisioner: ebs.csi.aws.com

parameters:
  type: gp3
  fsType: ext4
  encrypted: "true"

reclaimPolicy: Retain

allowVolumeExpansion: true

volumeBindingMode: WaitForFirstConsumer

mountOptions:
  - discard

allowedTopologies:
  - matchLabelExpressions:
      - key: topology.ebs.csi.aws.com/zone
        values:
          - ap-south-1a
          - ap-south-1b
```

---

## 2. Mandatory vs Optional Fields

| YAML Field | Mandatory / Optional | Default / Requirement |
|---|---|---|
| apiVersion | Mandatory | storage.k8s.io/v1 |
| kind | Mandatory | StorageClass |
| metadata | Mandatory | Resource metadata |
| metadata.name | Mandatory | User-defined name |
| metadata.annotations | Optional | No annotation required |
| provisioner | Mandatory | CSI driver or other provisioner name |
| parameters | Optional | Driver-specific configuration |
| reclaimPolicy | Optional | Delete |
| allowVolumeExpansion | Optional | false |
| volumeBindingMode | Optional | Immediate |
| mountOptions | Optional | No mount options |
| allowedTopologies | Optional | No topology restriction |

---

## 3. Provisioner

<text>**Mandatory**</text>

Defines which provisioner is responsible for dynamically provisioning storage.

### Popular Provisioners

| Provisioner | Storage Provider |
|---|---|
| ebs.csi.aws.com | AWS EBS CSI |
| efs.csi.aws.com | AWS EFS CSI |
| disk.csi.azure.com | Azure Disk CSI |
| file.csi.azure.com | Azure Files CSI |
| pd.csi.storage.gke.io | Google Persistent Disk CSI |
| kubernetes.io/no-provisioner | No dynamic provisioning |

---

## 4. Parameters

<text>**Optional**</text>

Defines storage-specific configuration. The accepted parameters depend on the provisioner. There is no universal list of parameter names.

### AWS EBS Parameters

| Parameter | Example Value | Explanation |
|---|---|---|
| type | gp3, gp2, io1, io2, st1, sc1 | AWS EBS volume type. |
| csi.storage.k8s.io/fstype | ext4, xfs | Filesystem type. |
| encrypted | "true", "false" | Enables or disables EBS encryption. |
| kmsKeyId | KMS key ARN | Specifies the encryption key. |
| iops | "3000" | Configures IOPS for supported volume types. |
| throughput | "125" | Configures throughput for supported volume types. |

**Important:** The accepted parameter names and values depend on the CSI driver. For example, `fsType` and `csi.storage.k8s.io/fstype` are not interchangeable in every driver configuration. Use the parameter names supported by the installed AWS EBS CSI driver version.

---

## 5. allowVolumeExpansion

<text>**Optional**</text>

Defines whether a PVC can request expansion of its storage capacity.

| Value | Explanation |
|---|---|
| true | Allows supported volume expansion. |
| false | Disables volume expansion. |

Example:

```yaml
allowVolumeExpansion: true
```

When enabled, a PVC can request more storage by increasing its `spec.resources.requests.storage` value, provided the storage driver supports expansion.

---

## 6. reclaimPolicy

<text>**Optional**</text>

Defines what happens to dynamically provisioned storage after its PVC is deleted and the PV is released.

| Option | Explanation |
|---|---|
| Delete | Deletes the PV and underlying storage, if supported. |
| Retain | Preserves the underlying storage for manual recovery. |
| Recycle | Deprecated basic cleanup mechanism; avoid using it. |

Example:

```yaml
reclaimPolicy: Retain
```

**Important:** The StorageClass reclaim policy is used for dynamically provisioned PVs. A statically created PV can have its own reclaim policy.

---

## 7. volumeBindingMode

<text>**Optional**</text>

Controls when the PV is provisioned and bound to the PVC.

| Option | Explanation |
|---|---|
| Immediate | Provisions and binds storage as soon as the PVC is created. |
| WaitForFirstConsumer | Delays provisioning and binding until a Pod referencing the PVC is scheduled. |

### Immediate

When a PVC is created, storage provisioning starts immediately without waiting for a Pod.

### WaitForFirstConsumer

When a PVC is created, Kubernetes waits until a Pod references the PVC.

The scheduler evaluates the Pod's scheduling requirements, such as:
- Node affinity.
- Available resources.
- Topology constraints.
- Availability Zone.

After selecting a suitable node, storage provisioning proceeds using compatible topology.

**Why do we use WaitForFirstConsumer?**

For example, AWS EBS volumes are Availability Zone-specific. If storage is provisioned in one Availability Zone but the Pod is scheduled in another, the Pod cannot normally attach that EBS volume.

WaitForFirstConsumer helps Kubernetes select compatible storage topology based on the Pod's scheduling requirements.

---

## 8. mountOptions

<text>**Optional**</text>

Defines additional filesystem mount options used when mounting the volume.

Example:

```yaml
mountOptions:
  - discard
```

Mount options depend on the storage driver and filesystem. Kubernetes does not validate whether every supplied mount option is supported by the underlying storage system.

---

## 9. allowedTopologies

<text>**Optional**</text>

Defines the topology restrictions for dynamically provisioned storage.

Example:

```yaml
allowedTopologies:
  - matchLabelExpressions:
      - key: topology.ebs.csi.aws.com/zone
        values:
          - ap-south-1a
          - ap-south-1b
```

Here, storage provisioning is restricted to the specified Availability Zones.

For AWS EBS:
- `ap-south-1a` represents one Availability Zone.
- `ap-south-1b` represents another Availability Zone.

**Important:** The topology key and values must be supported by the CSI driver and match the topology labels registered on the Kubernetes nodes.

---

## 10. Complete StorageClass Revision

| Field | Purpose |
|---|---|
| provisioner | Identifies the storage driver. |
| parameters | Defines storage-specific properties. |
| reclaimPolicy | Controls storage cleanup after PVC deletion. |
| allowVolumeExpansion | Enables supported storage expansion. |
| volumeBindingMode | Controls when storage provisioning occurs. |
| mountOptions | Specifies filesystem mount options. |
| allowedTopologies | Restricts storage provisioning to specific topologies. |

**Interview revision:**

StorageClass acts as a storage provisioning template. It defines which provisioner should create the storage, what type of storage should be created, how it should be mounted, when it should be provisioned, and what should happen when the PVC is deleted.