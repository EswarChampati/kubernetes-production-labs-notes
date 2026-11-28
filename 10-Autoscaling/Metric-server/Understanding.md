# Metrics Server and Kubernetes Autoscaling

## 1. What is Autoscaling in Kubernetes?

Autoscaling automatically adjusts application Pods or cluster nodes based on resource requirements and workload demand.

| Type | Purpose | Managed by |
|---|---|---|
| HPA (Horizontal Pod Autoscaler) | Increases or decreases Pod replicas. | Kubernetes HPA Controller |
| VPA (Vertical Pod Autoscaler) | Adjusts CPU and memory requests/limits recommendations or values. | VPA components |
| Cluster Autoscaler | Adds or removes worker nodes based on scheduling capacity. | Cluster Autoscaler |

### Who manages it?

- **Developer:** Defines HPA/VPA configurations and application scaling requirements.
- **Cluster Administrator / DevOps Engineer:** Installs, configures and manages autoscaling components and cluster infrastructure.

## 2. What is Metrics Server?

Metrics Server collects CPU and memory usage from Kubernetes Nodes and Pods and exposes those metrics through the Kubernetes Metrics API.

**Main use:** HPA uses Metrics Server to decide when to increase or decrease Pod replicas based on CPU/memory utilization.

## 3. Do we need to install it by default?

No. Metrics Server is not installed by default in every Kubernetes cluster.

- **Minikube:** Can be enabled using an addon.
- **kind:** Usually needs manual installation.
- **Managed Kubernetes:** Availability depends on the provider and configuration.

## 4. Install and Verify Metrics Server

Download the Metrics Server manifest:

```bash
curl -LO https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Check the Deployment:

```bash
kubectl get deployment metrics-server -n kube-system
```

Check the Pods:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

Check node metrics:

```bash
kubectl top nodes
```

Check Pod metrics across all namespaces:

```bash
kubectl top pods -A
```

> **Note for kind labs:** A standard kind cluster may require the Metrics Server manifest to be configured with the appropriate kubelet TLS settings for the lab environment. Follow the Metrics Server installation guidance for your cluster rather than assuming the unmodified manifest will work in every setup.

## 5. Can we have custom metrics?

Yes. Kubernetes autoscaling supports different metric types.

| Metric type | Example | Used by |
|---|---|---|
| Resource metrics | CPU, Memory | HPA, VPA |
| Custom metrics | Requests per second, active requests | HPA |
| External metrics | Queue length, cloud monitoring metrics | HPA |

## 6. Why do we need Metrics Server in Kubernetes?

Kubernetes API Server does not collect or provide real-time CPU and memory usage metrics by itself. Metrics Server collects resource usage from Kubelets on worker nodes, processes it and exposes it through the Kubernetes Metrics API (`metrics.k8s.io`) in a format that HPA and other consumers can understand.
