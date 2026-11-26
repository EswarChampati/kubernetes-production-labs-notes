# Kubernetes StorageClasses, CSI Drivers and VolumeAttachment – Commands

## 1. StorageClass Commands

### A. Get / List

```bash
# List all StorageClasses
kubectl get storageclass

# Short form
kubectl get sc

# Display StorageClasses in wide format
kubectl get sc -o wide

# Display StorageClass configuration in YAML
kubectl get sc -o yaml

# Get a specific StorageClass
kubectl get sc <sc-name>
```

### B. Describe

```bash
# Display detailed StorageClass information
kubectl describe sc <sc-name>
```

| Field | What to Observe |
|---|---|
| Name | StorageClass name. |
| Provisioner | CSI driver or provisioner responsible for storage creation. |
| Parameters | Storage configuration, such as AWS EBS gp3. |
| ReclaimPolicy | Delete or Retain. |
| VolumeBindingMode | Immediate or WaitForFirstConsumer. |
| AllowVolumeExpansion | Whether volume expansion is enabled. |
| MountOptions | Filesystem mount options, if configured. |
| Events | Any StorageClass-related events, if available. |

### C. Create / Apply

```bash
# Create or update a StorageClass
kubectl apply -f storageclass.yaml

# Create a StorageClass without applying it
kubectl create -f storageclass.yaml --dry-run=client -o yaml
```

### D. Edit / Delete

```bash
# Edit an existing StorageClass
kubectl edit sc <sc-name>

# Delete a specific StorageClass
kubectl delete sc <sc-name>

# Delete using YAML
kubectl delete -f storageclass.yaml
```

### E. Check Default StorageClass

```bash
# List all StorageClasses
kubectl get sc
```

Look for `(default)` beside the StorageClass name.

**Important:** StorageClass is generally created by the cluster administrator. Once created, developers reference it through PVCs.

---

## 2. CSIDriver Commands

### A. Get / List

```bash
# List all registered CSI drivers
kubectl get csidrivers

# Display CSI driver details
kubectl get csidrivers -o wide

# Display a specific CSI driver
kubectl get csidriver <driver-name>

# Display all CSI driver configurations in YAML
kubectl get csidrivers -o yaml
```

### B. Describe

```bash
# Display detailed CSI driver information
kubectl describe csidriver <driver-name>
```

| Field | Explanation |
|---|---|
| Name | CSI driver name, e.g. ebs.csi.aws.com. |
| AttachRequired | Whether Kubernetes should perform volume attachment. |
| PodInfoOnMount | Whether Pod information is passed during mounting. |
| VolumeLifecycleModes | Supported volume lifecycle modes. |
| StorageCapacity | Whether the driver supports capacity-aware scheduling. |
| FSGroupPolicy | How the driver handles filesystem group ownership. |
| Events | Relevant driver events, if available. |

### C. Create / Delete

```bash
# Create or update a CSIDriver object
kubectl apply -f csidriver.yaml

# Delete a CSIDriver object
kubectl delete csidriver <driver-name>
```

**Important:** Deleting the CSIDriver object does not uninstall the actual driver software or CSI Pods.

---

## 3. CSINode Commands

A CSINode resource stores information about CSI drivers registered on individual Kubernetes nodes.

**Important:** CSINode is cluster-scoped, and its object name corresponds to the Kubernetes node name.

### A. Get / List

```bash
# List all CSINode resources
kubectl get csinodes

# Display a specific CSINode
kubectl get csinode <node-name>

# Display all CSINode configurations in YAML
kubectl get csinodes -o yaml
```

### B. Describe

```bash
# Display detailed CSINode information
kubectl describe csinode <node-name>
```

| Field | Explanation |
|---|---|
| Name | Kubernetes node name. |
| Drivers | CSI drivers registered on the node. |
| Driver Name | CSI driver identifier. |
| Node ID | Storage provider's node identifier. |
| Topology Keys | Node topology information, such as Availability Zone. |
| Allocatable Count | Maximum number of volumes supported by the driver on that node. |

### C. Important Relationship

The CSI Node Driver Registrar sidecar registers the CSI driver with kubelet. Kubelet then populates the CSINode object.

---

## 4. VolumeAttachment Commands

### A. Get / List

```bash
# List all VolumeAttachment objects
kubectl get volumeattachments

# Display additional details
kubectl get volumeattachments -o wide

# Display a specific VolumeAttachment
kubectl get volumeattachment <attachment-name>

# Display complete attachment configurations
kubectl get volumeattachments -o yaml

# Watch attachment changes
kubectl get volumeattachments -w
```

### B. Describe

```bash
# Display detailed VolumeAttachment information
kubectl describe volumeattachment <attachment-name>
```

| Field | Explanation |
|---|---|
| Name | VolumeAttachment resource name. |
| Attacher | CSI driver responsible for attachment. |
| PV Name | PV associated with the volume. |
| Node Name | Worker node where the volume is being attached. |
| Attached | `true` means attachment is reported successful. |
| AttachError | Error encountered during attachment, if any. |
| DetachError | Error encountered during detachment, if any. |

### C. Delete

```bash
# Delete a VolumeAttachment object
kubectl delete volumeattachment <attachment-name>
```

**Important:** Do not use this as a normal detach command. Let Kubernetes and the CSI driver manage attachment and detachment. Manually deleting the object can interfere with that workflow.