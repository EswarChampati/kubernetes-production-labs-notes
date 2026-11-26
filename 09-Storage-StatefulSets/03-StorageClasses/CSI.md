# Container Storage Interface (CSI) – Understanding

## 1. What is CSI?

CSI stands for Container Storage Interface.

It is a standard interface that allows Kubernetes to communicate with external storage systems through vendor-provided drivers.

### Popular CSI Drivers

| Cloud / Storage Provider | CSI Driver |
|---|---|
| AWS EBS | `ebs.csi.aws.com` |
| AWS EFS | `efs.csi.aws.com` |
| Azure Disk | `disk.csi.azure.com` |
| Azure Files | `file.csi.azure.com` |
| Google Persistent Disk | `pd.csi.storage.gke.io` |
| Ceph | `rook-ceph.rbd.csi.ceph.com` |

## 2. CSI Controller Plugin vs CSI Node Plugin

| Component | Kubernetes Workload | Responsibility |
|---|---|---|
| CSI Controller Plugin | Deployment | Volume provisioning, deletion, attachment and detachment. |
| CSI Node Plugin | DaemonSet | Volume staging, mounting and unmounting on worker nodes. |

### CSI Controller Plugin

Runs as a Deployment and handles storage operations that interact with the storage provider.

Examples:
- CreateVolume()
- DeleteVolume()
- ControllerPublishVolume()
- ControllerUnpublishVolume()

### CSI Node Plugin

Runs as a DaemonSet on eligible worker nodes.

Examples:
- NodeStageVolume()
- NodePublishVolume()
- NodeUnpublishVolume()
- NodeUnstageVolume()

---

## 3. Find CSI Controller Plugin

### A. Get Deployments

```bash
# List Deployments in kube-system
kubectl get deployments -n kube-system

# List system Pods and their node placement
kubectl get pods -n kube-system -o wide

# Filter CSI-related Pods
kubectl get pods -n kube-system | grep csi

# Display CSI Controller Deployment configuration
kubectl describe deployment ebs-csi-controller -n kube-system
```

### B. Check Controller Logs

```bash
# Display logs from the CSI controller driver container
kubectl logs <controller-pod-name> -n kube-system -c ebs-plugin

# Follow controller logs continuously
kubectl logs -f <controller-pod-name> -n kube-system -c ebs-plugin
```

---

## 4. Find CSI Node Plugin

### A. Get DaemonSets

```bash
# List DaemonSets in kube-system
kubectl get daemonsets -n kube-system

# Identify CSI Pods and their worker nodes
kubectl get pods -n kube-system -o wide | grep csi

# Display CSI Node Plugin DaemonSet configuration
kubectl describe daemonset ebs-csi-node -n kube-system
```

### B. Check Node Plugin Logs

```bash
# Display logs from the CSI Node Plugin container
kubectl logs <node-pod-name> -n kube-system -c ebs-plugin

# Follow node plugin logs continuously
kubectl logs -f <node-pod-name> -n kube-system -c ebs-plugin
```

**Important:** Deployment names, container names and namespaces can vary depending on the CSI driver installation and Helm chart configuration.